# GFlink: An In-Memory Computing Architecture  on Heterogeneous CPU-GPU Clusters  for Big Data

发表在 IEEE TPDS 2018

## 针对的问题

### 背景

在分布式系统中，常见的分布式框架都存在一些问题：Hadoop通过磁盘完成MapRefuce过程，io代价高；Flink和Spark使用分布式内存架构来处理数据密集应用，更适合数据挖掘和机器学习，但只能在CPU上运行，无法利用集群节点的GPU的资源

先行工作有一些问题：
1. 异构CPU-GPU Spark，使用RMI的套接字API，基于TCP/IP协议栈，在GPU和Spark中通信。但带来了序列号和反序列化的协议开销
2. Spark-GPU，使用Java的本地接口（JNI）实现java虚拟机和GPU的通信，但数据需要从JVM堆到物理内存再到显存中，进行多次复制，同时JVM的数据布局和GPU的缓冲区布局不一致，无法实现数据局部性的优势。
3. SWAT，将GPU集成到Spark中，同时使用JNI通信，但需要单独的线程负责将JVM对象转换成缓冲区的对象，降低通信效率
4. Mars等GPU的MapReduce框架，通过Hadoop的流传输，但由于借助Hadoop完成，无法受益于内存计算模型的优势。

### 具体问题

1. 通信：CUDA驱动只支持C/C++的接口模型，而Flink在JVM中运行，二者的内存空间相对独立，且JVM的虚拟地址和物理地址不固定（GC机制），带来数据传输的困难；GPU与内存的PCIe通信链路带宽有限；
2. 数据布局：数据布局不同，需要选择合适的数据布局
3. 编程模型：CUDA的编程模型与Flink很不同，使用Flink时，程序与只需要关注高层接口如Map和Reduce，不需要考虑通信、数据同步等问题
4. 执行模型：Flink使用迭代器执行模型，每次只处理一个元素对象，CUDA使用SIMT架构，一次处理多个元素对象，需要指出适当的块级批处理。

### 主要贡献

1. 分析：分析当前分布式内存数据处理系统利用GPU的挑战
2. 设计GFlink：兼容Flink的编译和运行时，继承Flink的优点，同时扩展器编程模型以方便编程
3. 提出了高效通信策略：提出用户自定义数据布局的方案和JVM-GPU的通信策略
4. 自适应局部性感知调度：同时实现GPU间的负载平衡和因此PCIe传输开销，同时避免不必要的PCIe传输。

## 设计

### 核心方法

1. 用户自定义数据布局：在Flink的DataSet（DST）抽象之上提出 GDST（GPU-based DST），用户以 C 风格结构 GStruct 定义数据，按定义顺序顺序存储。默认布局为 AoS，如果定义了数组就改成 SoA，把 SoA 中的数组再拆开则成为 AoP。
2. 高效通信策略：GStruct 直接存放在堆外内存，无需 JVM 堆和物理内存之间的数据搬运，且布局与 CUDA 要求完全一致，避免序列化和反序列化过程。此外还有异步传输与软件缓存来提升性能。
3. 执行模型：生产者-消费者方案，并设计GStreamManager。由工作节点的TaskManager生成任务，GStreamManager消费任务。此外为实现负载均衡，提出自适应局部性感知调度，包括局部性感知调度算法和局部性感知工作窃取，以在异构 GPU 间负载均衡、避免不必要的 PCIe 传输。

### 总体架构

沿用Flink的客户端、主节点、工作节点的架构，沿用Flink的运行时（HDFS、JobManager、DAGScheduler、TaskManager）。在工作节点中新增了一个GPUManager，管理GPU中的计算。

客户端通过GFlink的api向主节点发布任务，主节点将任务拆解，分发给工作节点。工作节点的TaskManager接收任务，根据GPUManager提供的GPU资源，完成分发的任务，并将结果告诉主节点。

GPUManager中CUDAWrapper和CUDAStub拦截JNI通信并重定向到GPU，GMemoryManager管理显存使用，GStreamManager管理CUDA流。

### 数据布局

由于java的对象储存方式与CUDA不同，因此在Flink的DST基础上设计GDST，命名为GStruct。同时定义了一些基本数据类型。

运行过程中，通过java的注解和反射的技术，能够知道GStruct的布局细节，然后自动映射到直接缓冲区。程序员可以通过GStruct的成员函数直接访问缓冲区，与CUDA的数据布局一致。

此外，还设计了基于GPU的Mapper和Reducer，以及对GPU进行计算的GWorker，目的都是为了方便程序员编写，而不需要更多关注GPU的上下文和内存等信息。

### JVM-GPU之间通信

#### 通信通道

将JVM到GPU的通信拆成两部分：控制通道和传输通道。

控制通道：用于传输小数据和控制命令。CUDAStub和CUDAWrapper将CUDA的API封装在JAVA中，GFlink可以之间调用GPU完成控制命令操作

传输通道：用于传输大量的数据。通过控制通道的控制接口完成。

为了减少数据从JVM堆到堆外内存的移动，GFlink将数据缓存放在堆外，由操作系统直接管理。此外，为了与GPU的SIMT执行方式向匹配，需要GPU内核以大量线程启动，同时GPU线程访问连续的GPU内存位置。GFlink采用了块处理与数据批量传输共存的方案。

此外，采用了异步通信方案，允许流并发或乱序执行。因此，一个流的通信可以与当前流的计算或其他流的通信并发执行，从而提高性能。

#### 设备内存管理

CUDAWrapper将CUDA的内存管理接口封装在了JAVA中，因此GWork可以自动在提交后，通过GMemoryManager使用这个接口，自动在GPU中分配和管理内存空间。

为了缓存数据，提出了一种软件缓存方案。每个任务都有一片缓存区域，在任务启动时分配。通过哈希表来维护GPU缓存的数据，键为分区id+块id，值为缓冲区位置偏移和大小。由于GPU内存有限，设计了两种GC机制，FIFO策略：清除最先使用的缓存；缓冲区慢不再缓存：适用于一次迭代中GPU需要缓存的数据超过了缓冲区容量。

### 执行模型

在组件上，将GPU上的工作节点的执行流程拆分为生产者-消费者模型，将各个组件解耦。原始的Flink的TaskManager是生产者，自己定义的GStreamManager为消费者。GStreamManager管理CUDA提供的流，并整理成类似CPU线程的计算资源，不同流乱序执行，满足GPU的工作需求。Flink的JobManager和DAGScheduler负责处理依赖关系，TaskManager不关注。

在一个流的处理过程中，GFlink采取三阶段流水线执行模型：主机到设备的输入传输、GPU执行、设备到主机的输出传输。多个异步流可以重叠，需要页面锁保证同步

优势：将Flink与GPU解耦，同时让一个GPU可以在多个任务之间共享，每个GPU也可以执行多个CUDA内核多个线程。

#### 数据分区

FLink依据CPU核心数量决定分区数，来分配任务槽，每个任务槽处理一个分区，实现工作负载平衡。但这种执行模型不适合GPU，因为分区可能大于GPU内存，无法整个分区都传输到GPU中；分区内的数据处理时，逐元素的迭代器模型也不适合GPU的运算。

因此提出块处理，将分区内划分为多个块，块大小< GPU内存，与Flink内存管理的页大小一致。这样，能实现三阶段流水线各应用于一个分区，从而实现数据的计算和传输并发进行。

#### GStreamManager组件

包括：GWork调度器（对提交的GWork调度）、Gwork池（缓存还没被GPU执行的任务，为每个GPU维护FIFO队列）、GStream池（每GPU一个流组，一个流组包括多个流，每个流对应一个任务线程，完成三阶段流水线执行过程）

GStreamManager接收生产者发送的任务，由GWork调度器完成调度，将任务放入GStream池，通过通信层与GPU通信，发送到GPU中按照三阶段流水线并发执行，多余的任务在Gwork池中缓存。

#### 自适应局部性感知调度

在异构环境下，各GPU计算能力不同，不同应用的复杂度也不同。此外，还需要考虑传输过程的开销。为实现负载均衡，提出这个调度算法。

1. 先通过GMemoryManager判断是否已有数据的缓存，选择显存中缓存命中最多的GPU。
2. 在对应GPU的GStream流池中选择空闲流。
3. 没有空闲流时，选择保留空闲流最多的流组。
4. 没有空闲流组时，放入GWork池。

在一个流对应的线程完成任务后，通过工作窃取来从GWork池中取出任务，优先取出当前GPU的任务，为空时可以取对应任务最多的GPU的任务。

通过自适应局部性感知调度和工作窃取，实现负载平衡。

