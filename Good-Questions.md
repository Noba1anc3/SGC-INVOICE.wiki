# Finished Docs

度小满一面

顺丰一面

虎牙三面

360二面

Bigo笔试

# Mathematics

n对括号有多少种合法的组合方式: C(n, 2n) - C(n+1, 2n)

整数A左移1位得到的结果为A*2，右移1位为A/2取整

n && n-1 == 0: n为2的倍数

极大似然估计可能并不存在，存在也可能不唯一

一个字长为6位的有符号二进制数能表示的十进制数值范围是多少
- 原码 & 反码：-31 ~ 31
- 补码：-32 ~ 31

-2的无符号数，即其补码为2在符号位设置1，取反码后+1
- 如5位即为：10010 => 11101 => 11110

# Computer Composition Principle

## I/O Multiplexing in Linux

- 阻塞与非阻塞
  - 阻塞调用是指调用后对方一直没有给你回复，你**一直等着**，什么事都不能干（太惨了）
  - 非阻塞调用指在调用后一直没有给你回复，你每一段时间就问一次，你在这期间**可以干别的**
- 同步与异步
  - 同步："甲方请求一次，乙方应答一次" 这样的有序序列处理业务，只有当“一次请求一次应答”的过程结束才可以发生下一次的“一次请求一次应答”，那么就说他们采用的是同步。
  - 异步：如果甲方只要有需要，就会发送请求，不管上次请求有没有得到乙方应答。而乙方只要甲方有请求就会接受，不是等这次请求处理完毕再接受甲方新请求。这样请求应答分开的序列，就可以认为是异步。异步情况下，请求和应答不需要一致进行，可能甲方后请求的业务，却先得到乙方的应答。同步是线性的，而异步可以认为是并发的。
- I/O多路复用
  - I/O多路复用即多个进程共同使用一个I/O输入输出流。
  - 通过一种机制，一个进程可以监视多个描述符，一旦某个描述符就绪，就通知程序进行相应的操作
  - **select，poll，epoll**都是I/O多路复用机制
    - select
      - 监视**3类文件描述符**，分别是writefds、readfds和exceptfds
      - 调用后select函数会阻塞，直到有描述符就绪（有数据可读、可写或except）或超时，函数返回
      - 当select函数返回后，可以通过**遍历fdset，来找到就绪的描述符** 
    - poll
      - 与select一致
    - epoll
      - 支持水平触发和边缘触发
      - 最大的特点在于**边缘触发**，它只告诉进程哪些fd刚刚变为就绪态，并且只会通知一次 
    - select & poll:  老李去火车站买票，委托黄牛（内核中），然后每隔6小时**电话黄牛询问**，黄牛三天内买到票，然后老李去火车站交钱领票。 
    - epoll:  老李去火车站买票，委托黄牛，黄牛买到后**通知老李去领**，然后老李去火车站交钱领票。 

# Operation System

## Ways of Processes Synchronization

- 匿名管道(Pipes)：用于具有**亲缘关系**的父子进程间或者兄弟进程之间的通信，以内存文件的形式存在。
- 有名管道(Named Pipes)：遵循先进先出，以磁盘文件的形式存在，可以实现本机任意两个进程通信。
- 消息队列(Message Queuing)：消息队列是消息的链表，由消息队列标识符标识。管道和消息队列的通信数据都是先进先出的原则。消息队列存放在**内核**中，克服了信号承载信息量少，管道只能承载无格式字节流以及缓冲区大小受限等缺点。
- 信号(Signal)：信号用于通知接收进程某个事件已经发生；对于**异常情况下的工作模式**，就需要用信号来通知进程，信号事件的来源主要有**硬件来源（如键盘 Ctrl+C ）**和**软件来源（如 kill 命令）**。
- 信号量(Semaphores)：信号量是一个计数器，用于**多进程对共享数据的访问**，主要用于解决与同步相关的问题并避免竞争条件。
- 共享内存(Shared memory)：多个进程可以访问同一块内存空间，不同进程可以及时看到对方对共享内存中数据的更新。这种方式需要依靠同步操作，如互斥锁和信号量等，是最有用的进程间通信方式。
- 套接字(Sockets): 用于客户端和服务器之间通过网络通信，是支持 TCP/IP 的网络通信的基本操作单元。

## Distributed Mutex

- 集中式算法
  - 在所有节点中引入**协调者**，负责所有节点申请资源请求的调度。节点申请资源需要向协调者发送请求，协调者维护一个队列，用先来后到的顺序为没有申请到资源的节点排序，当得到资源的节点执行完毕以后返回一个**消息**代表使用完毕，这时协调者再次分配。
  - 一次申请资源的交互中需要**三次消息交互**
    1. 节点向协调者请求资源
    2. 协调者给予权限
    3. 节点完成以后返回释放消息
  - 优点
    - 通信成本较低
    - 直观，简单
    - 所有的节点只需要与协调者通信 
  - 缺点
    - 可用性
      - 协调者宕机，整个服务直接不可用。假如重启后信息丢失，有可能**破坏一致性假设**。 
    - 效率瓶颈
      - 所有压力全部落在协调者
- 基于请求的算法
  - 节点互相连接，形成**网状拓扑**。使用资源时向其他节点发起申请，如获**全票同意**则获取资源使用权。在使用过程中可能有其他节点同样请求资源，发送请求的双方都可以得到对方使用资源的消息，这时对比**时间戳最小**的获取资源访问权。得到资源访问权的节点要**维护一个队列存储其他申请请求**，在完成资源访问后向其他申请资源的节点发送同意使用资源的消息。
  - 假设集群有N个节点:
    1. 向其他N-1个节点发送请求资源消息.需要N-1次交互.
    2. 需要接收N-1个节点的回复消息,需要N-1次交互.
    3. 每个节点每次申请资源需要2 * (N-1)次信息交互.而且当集群内每个节点都进行资源申请的时候会有2 * N * (N-1)次交互,也就是说**随着集群扩展,通信成本平方上涨** 
  - 当系统内需要访问临界资源的程序增多时,容易产生**“信令风暴”**,也就是程序收到的请求完全超过了自己的处理能力,而导致自己正常的业务无法开展.
  - **通信成本高**。适合**节点数目少,变动不频繁的系统**, 且适用于P2P结构,因为每个程序之间都需要互相交互. HDFS就是一个典型的运用场景. 
- 基于令牌的算法 (Token Based Algorithm)
  - 所有程序构成**逻辑上的环结构**，令牌按照顺或逆时针方向在程序之间传递。收到令牌的程序有权访问临界资源，访问完成后将令牌传送到下一个程序。若该程序不需要访问临界资源则直接把令牌传送给下一个程序。
  - 每个节点在使用资源前不需要向每一个节点请求，只需传递令牌。得到令牌的节点获取资源，这样在一个周期内全部节点都有机会使用资源。当然这也带来一些**无效的通信成本，降低实时性**。因为就算只有一个节点请求资源，全部节点都需要进行信息传递，**考虑到节点宕机，每个节点也不能仅存储自己的下一位节点**。
  - 优点
    - 通信效率高
    - 可用性不差
    - 适用于请求资源频繁且使用时间短的情况
  - 缺点
    - 容易带来大量的无用通信

# Computer Network

## cookie & session

- cookie数据存放在客户的浏览器上，session数据放在服务器上
- session id是存放在client的cookie 
- 客户端每次请求服务器的时候会发送当前会话的session_id，服务器根据当前session_id判断相应的用户数据标志
- cookie不是很安全，别人可以分析存放在本地的COOKIE并进行COOKIE欺骗。考虑到安全应当使用session
- 设置cookie时间可以使cookie过期。但是使用session-destory()，我们将销毁会话
- session会在一定时间内保存在服务器上。当访问增多，会比较占用服务器的性能时，应当使用cookie

## Ping

跨过传输层，使用网络层的ICMP

- ICMP用于在IP主机、路由器之间传递控制消息。
- 控制消息是指网络通不通、主机是否可达、路由是否可用等网络本身的消息。
- 这些控制消息虽然并不传输用户数据，但是对于用户数据的传递起着重要的作用 

## Private IP

- 10.0.0.0 - 10.255.255.255 
- 172.16.0.0 - 172.31.255.555
- 192.168.0.0 - 192.168.255.255 

# Data Structure & Algorithm

## Sort

### Insert Sort

将待排序的记录Ri，插入到已排好序的记录表R1, R2 ,…., Ri-1中，得到一个新的、记录数增加1的有序表。 直到所有的记录都插入完为止。

### Bubble Sort

每一轮迭代都在进行前后元素比较，把大的放到后面。这样每经过一轮迭代，未排序数组中最大的数“冒泡”到最顶端。

# Machine Learning

## LDA

- 基于**监督学习**的降维技术（PCA是无监督学习的降维技术）
- 思想：投影后**类内方差最小，类间方差最大**
- 原理
  - arg max J(w) = wT · (μ0 - μ1)(μ0 - μ1)T · w / wT (∑0 + ∑1) w
  - 广义瑞利商
- LDA vs PCA
  - 在降维时均使用了矩阵特征分解的思想
  - 都假设数据符合高斯分布
  - LDA降维最多降到**类别数-1**维，而PCA没有这个限制
  - LDA除了可以用于降维，还可以用于**分类**
  - LDA选择**分类性能最好**的投影方向，而PCA选择样本点**投影具有最大方差**的方向
- LDA算法小结
  - 在降维过程中使用类别先验知识，而像PCA这样的无监督学习则无法使用类别先验知识
  - LDA在样本分类信息依赖均值而不是方差的时候，比PCA之类的算法较优
  - LDA不适合对非高斯分布样本进行降维，PCA也有这个问题
  - LDA在样本分类信息依赖方差而不是均值的时候，降维效果不好
  - LDA可能过度拟合数据

## Cross Entropy

### Why Classification uses CE Loss

![](https://www.zhihu.com/equation?tex=z%28x%29+%3D+w%2Ax+%2B+b)

![](https://www.zhihu.com/equation?tex=a%28z%29+%3D+%5Csigma%28z%29+%3D+%5Cfrac%7B1%7D%7B1%2Be%5E%7B-z%7D%7D)

![](https://www.zhihu.com/equation?tex=L_%7Bmse%7D+%3D+%5Cfrac%7B1%7D%7B2%7D%28a+-+y%29%5E2)

![](https://www.zhihu.com/equation?tex=L_%7Bcee%7D+%3D+-%28y%2Aln%28a%29+%2B+%281-y%29%2Aln%281-a%29%29)

![](https://www.zhihu.com/equation?tex=%5Cfrac+%7B%5Cpartial+L_%7Bmse%7D%7D%7B%5Cpartial+w%7D+%3D+%5Cfrac+%7B%5Cpartial+L%7D%7B%5Cpartial+a%7D+%2A+%5Cfrac+%7B%5Cpartial+a%7D%7B%5Cpartial+z%7D+%2A+%5Cfrac+%7B%5Cpartial+z%7D%7B%5Cpartial+w%7D+%3D+%28a-y%29+%2A+%5Csigma%5E%7B%27%7D%28z%29%2A+x)

![](https://www.zhihu.com/equation?tex=%5Cfrac+%7B%5Cpartial+L_%7Bcee%7D%7D%7B%5Cpartial+w%7D+%3D+%28-%5Cfrac+%7By%7D%7Ba%7D+%2B+%5Cfrac+%7B1-y%7D%7B1-a%7D%29+%2A+%5Csigma%5E%7B%27%7D%28z%29%2A+x)

![](https://www.zhihu.com/equation?tex=%5Csigma%5E%7B%27%7D%28z%29+%3D+%5Csigma%28z%29+%2A+%281+-+%5Csigma%28z%29%29+%3D+a+%2A+%281-a%29)

![](https://www.zhihu.com/equation?tex=%5Cfrac+%7B%5Cpartial+L_%7Bcee%7D%7D%7B%5Cpartial+w%7D+%3D+%28ay-y%2Ba-ay%29%2Ax+%3D+%28a-y%29%2Ax)

## Similarity Calculation

- 欧几里得距离 Euclidean Distance 
  - 需要各维度指标在相同的刻度级别
- 曼哈顿距离  Manhattan Distance
- 明可夫斯基距离  Minkowski Distance

  ![](https://img-blog.csdn.net/20170411192555236)
  - p = 1时：曼哈顿距离
  - p = 2时：欧几里得距离
  - p = n时：切比雪夫距离  Chebyshev Distance
- 余弦相似度  Cosine Similarity

  ![](https://www.zhihu.com/equation?tex=cos%28%5Ctheta%29+%3D+%5Cfrac%7B%5Csum_%7Bk%3D1%7D%5E%7Bn%7D%7Bx_%7B1k%7D%7Dx_%7B2k%7D%7D%7B%5Csqrt%7B%5Csum_%7Bk%3D1%7D%5E%7Bn%7D%7Bx_%7B1k%7D%7D%5E2%7D%5Csqrt%7B%5Csum_%7Bk%3D1%7D%5E%7Bn%7D%7Bx_%7B2k%7D%7D%5E2%7D%7D)
  - 比起距离，更在意方向上的差异
- Jaccard Similarity
  - 交 比 并
- 皮尔森相关系数  Pearson  Correlation Coefficient
  - 衡量用户相似性
  - 找到共同评分过的项目集

    ![](https://www.zhihu.com/equation?tex=sim%28x_1%2Cx_2%29+%3D+%5Cfrac%7B%5Csum_%7Bk%3D1%7D%5E%7Bn%7D%7B%28x_%7B1k%7D+-+%5Cbar%7Bx_1%7D%29%7D%28x_%7B2k%7D+-+%5Cbar%7Bx_2%7D%29%7D%7B%5Csqrt%7B%5Csum_%7Bk%3D1%7D%5E%7Bn%7D%7B%28x_%7B1k%7D+-+%5Cbar%7Bx_1%7D%29%7D%5E2%7D%5Csqrt%7B%5Csum_%7Bk%3D1%7D%5E%7Bn%7D%7B%28x_%7B2k%7D+-+%5Cbar%7Bx_2%7D%29%7D%5E2%7D%7D)
  -  在计算夹角余弦之前将两个向量**减去各个样本的平均值**, 是**余弦相似度在维度缺失上面的一种改进方法**。 
- KL散度  Kullback-Leibler Divergence
  - 又称相对熵，表示两个随机分布之间的相关性
- 汉明距离  Hamming Distance
  - 编辑距离

## XGBoost

### Loss Function

![](https://upload-images.jianshu.io/upload_images/1371984-b6b91db419fc88d8.PNG?imageMogr2/auto-orient/strip|imageView2/2/w/526/format/webp)

泰勒展开：

![](https://upload-images.jianshu.io/upload_images/1371984-9fb62751565affe8.PNG?imageMogr2/auto-orient/strip|imageView2/2/w/655/format/webp)

![](https://upload-images.jianshu.io/upload_images/1371984-d8e0bc00374b8053.PNG?imageMogr2/auto-orient/strip|imageView2/2/w/254/format/webp)

### Params

- booster: gbtree / gbliner
- **nthread**: 多线程控制，输入系统的核数
- eta: 减少每一步的权重，增加模型鲁棒性（0.01 - 0.2）
- **max_depth**: 树的最大深度，防止过拟合
- max_leaf_nodes: 树上叶子的数量
- **gamma**: 结点分裂需要的最小损失函数下降值，默认为0
- **max_delta_step**: 每棵树权重改变的最大步长，通常不需要设置，默认为0，适合样本不均衡
- **subsample**: 控制每棵树随机采样的比例，默认为1，减少可以避免过拟合，但可能欠拟合
- **lambda**: L2正则化参数
- **alpha**: L1正则化参数
- **scale_pos_weight**: 解决样本不均衡，加速算法收敛

# Deep Learning

## Focal Loss

- 解决one-stage目标检测中正负样本比例严重失衡的问题，降低了大量简单负样本在训练中所占的权重
- Focal loss是在交叉熵损失函数基础上进行的修改，首先回顾二分类交叉上损失：
  ![](https://images2018.cnblogs.com/blog/1055519/201808/1055519-20180818162755861-24998254.png)

  `y'`是经过激活函数的输出，所以在0-1之间。可见普通的交叉熵对于正样本而言，输出概率越大损失越小。对于负样本而言，输出概率越小则损失越小。此时的损失函数在大量简单样本的迭代过程中比较缓慢且可能无法优化至最优。那么Focal loss是怎么改进的呢？

  ![](https://images2018.cnblogs.com/blog/1055519/201808/1055519-20180818174822290-765890427.png)

  首先在原基础上加了一个因子，其中gamma>0减少易分类样本的损失，更关注于困难、错分的样本。

  例如gamma为2，对于正类样本而言，预测结果为0.95肯定是简单样本，所以（1-0.95）的gamma次方就会很小，这时损失函数值就变得更小。而预测概率为0.3的样本其损失相对很大。对于负类样本而言同样，预测0.1的结果应当远比预测0.7的样本损失值要小得多。这样减少了简单样本的影响，大量预测概率很小的样本叠加起来后的效应才可能比较有效。

  此外，加入平衡因子alpha，用来平衡正负样本本身的比例不均：alpha取0.25，即正样本要比负样本占比小 

  ![](https://images2018.cnblogs.com/blog/1055519/201808/1055519-20180818174944824-933422059.png)

## Gradient Vanishing & Gradient Exploding

梯度爆炸和梯度消失问题都是因为网络太深，网络权值更新不稳定造成的，本质上是因为梯度反向传播中的连乘效应。

### Gradient Vanishing

产生的原因有：一是在**深层网络**中，二是采用了**不合适的损失函数**，比如sigmoid。当梯度消失发生时，接近于输出层的隐藏层由于其梯度相对正常，所以权值更新时也就相对正常，但是当越靠近输入层时，由于梯度消失现象，会导致靠近输入层的隐藏层权值更新缓慢或者更新停滞。这就导致在训练时，只等价于**后面几层的浅层网络的学习**。

![](https://www.zhihu.com/equation?tex=%5Cbegin%7Balign%7D%0A%26%5Cfrac%7B%5Cpartial+C%7D%7B%5Cpartial+b_1%7D%3D%5Cfrac%7B%5Cpartial+C%7D%7B%5Cpartial+y_4%7D%5Cfrac%7B%5Cpartial+y_4%7D%7B%5Cpartial+z_4%7D%5Cfrac%7B%5Cpartial+z_4%7D%7B%5Cpartial+x_4%7D%5Cfrac%7B%5Cpartial+x_4%7D%7B%5Cpartial+z_3%7D%5Cfrac%7B%5Cpartial+z_3%7D%7B%5Cpartial+x_3%7D%5Cfrac%7B%5Cpartial+x_3%7D%7B%5Cpartial+z_2%7D%5Cfrac%7B%5Cpartial+z_2%7D%7B%5Cpartial+x_2%7D%5Cfrac%7B%5Cpartial+x_2%7D%7B%5Cpartial+z_1%7D%5Cfrac%7B%5Cpartial+z_1%7D%7B%5Cpartial+b_1%7D%5C%5C%0A%26%3D%5Cfrac%7B%5Cpartial+C%7D%7B%5Cpartial+y_4%7D%5Csigma%27%5Cleft%28z_4%5Cright%29w_4%5Csigma%27%5Cleft%28z_3%5Cright%29w_3%5Csigma%27%5Cleft%28z_2%5Cright%29w_2%5Csigma%27%5Cleft%28z_1%5Cright%29%0A%5Cend%7Balign%7D)

![](https://www.zhihu.com/equation?tex=%5Csigma%27%5Cleft%28x%5Cright%29)的最大值为1/4, 初始化的网络权值通常都小于1。因此，![](https://www.zhihu.com/equation?tex=%7C%5Csigma%27%5Cleft%28z%5Cright%29w%7C%5Cleq%5Cfrac%7B1%7D%7B4%7D)

对于上面的链式求导，层数越多，求导结果越小，因而导致梯度消失的情况出现。

### Gradient Exploding

出现在**深层网络**和**权值初始化值太大**的情况下,误差的梯度可在更新中累积相乘。如果网络层之间的梯度值大于 1.0，那么重复相乘会导致梯度呈指数级增长，梯度变的非常大，然后导致网络权重的大幅更新，并因此使网络变得不稳定。

### Solution

- Pretraining + Fine-tuning

Hinton为了解决梯度的问题，提出采取无监督逐层训练方法，其基本思想是每次训练一层隐节点，训练时将上一层隐节点的输出作为输入，而本层隐节点的输出作为下一层隐节点的输入，此过程就是逐层“预训练”（pre-training）；在预训练完成后，再对整个网络进行“微调”（fine-tunning）。此思想相当于是先寻找局部最优，然后整合起来寻找全局最优，此方法有一定的好处，但是目前应用的不是很多了。

- Gradient Clipping (Exploding)

- Regularization (Exploding)

- ReLU (Exploding & Vanishing)

- Batch Normalization (Exploding & Vanishing)

- Shortcut (Vanishing)

- Gate Machenism in LSTM (Vanishing)

## Un-balanced Pos-Neg Sample

- 数据集
  - 扩大数据集
  - 数据集重采样
    - 小类数据过采样
      - 随机重复抽取样本
      - 可能过拟合
      - SMOTE通过插值的方式加入近邻数据点
    - 大类数据欠采样
      - 随机选择较少样本
      - 可能欠拟合
- 机器学习
  - 决策树在不均衡数据上的表现不错
  - 对小类错分进行加权惩罚
    - 类似过采样
    - penalized-SVM
    - penalized-LDA
  - 大类压缩为小类
  - 二分类 to 多分类
- 深度学习
  - OHEM
    - Online Hard Example Mining
    - 根据输入样本的损失筛选出hard example
    - 将原来的一个ROI Network扩充为两个ROI Network，这两个ROI Network共享参数
    - 其中前面一个ROI Network只有前向操作，主要用于计算损失
    - 后面一个ROI Network包括前向和后向操作，以hard example作为输入，计算损失并回传梯度
  - Focal Loss
    - One Stage目标检测中正负样本失衡问题
    - 衰减easy example的loss
    - OHEM只取3:1的负样本去计算loss，之外的负样本权重置零
    - focal loss取了所有负样本，根据难度给了不同的权重