# Shopee - 算法工程师 - 提前批笔试

> 岗位介绍：
>
> 1、基于公司丰富的业务场景与海量数据积累，使用数据挖掘，运筹优化与机器学习等方法，寻找解决业务问题，沉淀解决方案，帮助提升业务效率，降低成本；
>
> 2、分析业务的运营与经营情况，寻找可以优化点，提出切实可行的策略，通过科学的实验设计证明商业效果，并推动落地实施；
>
> 3、使用算法模型，沉淀行业解决方案，协助拓展业务边界；
>
> 4、负责将优化技术和机器学习等技术有效结合并应用于公司产品的资源调度与分配、个性化搜索推荐、计算机视觉及NLP等领域，降低成本，提升业务转化效率，增强用户体验和粘性，协助提高核心竞争力。
>
> 任职要求：
>
> 1、2022届本科及以上学历，运筹学、工业工程、计算机、人工智能、应用数学、统计学相关专业；
>
> 2、具有较好的编程能力，至少熟练掌握R/Python/C++/Java等一门语言；
>
> 3、熟悉统计/机器学习模型或者运筹学等领域的算法应用和理论，理解模型与理论的基本原理，能够熟练的阅读英语文献，寻找合适的解决问题的方法；
>
> 4、具备较强的逻辑分析能力和数学建模能力，能够从较为复杂的业务场景中抽象出能够准确描述业务的指标与模型；
>
> 5、具有良好的沟通能力和团队协同能力。

### 选择题

#### 堆内存与栈内存

1. 程序的内存分配
   - 栈
     - **编译器自动分配释放**，存放函数的参数，局部变量，临时变量，函数返回地址
   - 堆
     - 由**程序员分配释放**，如果没有手动释放，java将在程序结束时自动释放，c++则会引起**内存泄漏**
2. 申请后系统的响应
   - 栈
     - 栈的剩余空间大于申请空间则正常分配，否则提示栈溢出
   - 堆
     - 在记录空闲内存地址的链表中寻找一个空间大于所申请空间的堆结点，然后将该结点从空闲结点链表中删除，并将该结点的空间分配给程序
3. 申请大小的限制
   - 栈
     - 在Windows下,栈是**向低地址扩展**的数据结构，是一块**连续的内存区域**。这句话的意思是栈顶的地址和栈的最大容量是系统预先规定好的，栈的大小是2M（也有的说是1M，总之是一个编译时就确定的常数），如果申请的空间超过栈的剩余空间时，将提示overflow。因此，能从栈获得的空间较小
   - 堆
     - 堆是**向高地址扩展**的数据结构，是**不连续的内存区域**。这是由于系统是用链表来存储空闲内存地址的，自然不连续，而链表的遍历方向是由低地址向高地址。堆的大小受限于计算机系统中有效的虚拟内存。由此可见，**堆获得的空间比较灵活，也比较大**
4. 分配效率
   - 栈
     - 由**系统自动分配**，速度较快。但程序员是无法控制的 
   - 堆
     - 由new分配的内存，一般**速度比较慢**，而且容易产生内存碎片,不过**用起来最方便**
5. 存储内容
   - 栈
     - 在栈中，第一个进栈的**是主函数下一条指令的地址**，然后是**函数的各个参数**，在大多数编译器中，参数是**由右往左入栈，然后是函数中的局部变量**。注意，**静态变量不入栈**。出栈则刚好顺序相反。 
   - 堆
     -  一般在堆的头部用一个字节存放堆的大小，具体内容由程序员安排。 



附：在C++中，内存分成5个区，他们分别是**堆，栈，自由存储区，全局/静态存储区，常量存储区。** 

- 栈
  - 内存由编译器在需要时**自动分配和释放**。通常用来存储**局部变量和函数参数**。栈运算分配内置于处理器的指令集中，效率很高，但是分配的内存容量有限。 
- 堆
  - 内存使用**new**进行分配，使用**delete**或delete[]释放。如果未能对内存进行正确的释放，会造成**内存泄漏**。但在程序结束时，会由操作系统自动回收。 
- 自由存储区
  -  使用**malloc**进行分配，使用**free**进行回收。和堆类似。 
- 全局/静态存储区
  - 全局变量和静态变量被分配到同一块内存中，C语言中区分初始化和未初始化的，C++中不再区分了。 
- 常量存储区
  - 存储常量，不允许被修改。 



在一些资料中是这样定义C++内存分配的，**可编程内存**在基本上分为这样的几大部分：**静态存储区、堆区和栈区**。

- 静态存储区
  - 内存在程序编译的时候就已经分配好，这块内存在程序的整个运行期间都存在。它主要存放静态数据、全局数据和常量。 
- 栈区
  - 在执行函数时，函数内局部变量的存储单元都可以在栈上创建，函数执行结束时这些存储单元自动被释放。栈内存分配运算内置于处理器的指令集中，效率很高，但是分配的内存容量有限。 

- 堆区
  - 亦称**动态内存分配**。程序在运行的时候用**malloc**或**new**申请任意大小的内存，程序员自己负责在适当的时候用**free**或**delete**释放内存。动态内存的生存期可以由我们决定，如果我们不释放内存，程序将在最后才释放掉动态内存。 但是，良好的编程习惯是：如果某动态内存不再使用，需要将其释放掉，否则，我们认为发生了内存泄漏现象。



#### 线程之间共享哪些进程资源

**线程运行的本质其实就是函数的执行**， 函数运行时的信息保存在栈帧中，栈帧中保存了函数的返回值、调用其它函数的参数、该函数使用的局部变量以及该函数使用的寄存器信息等。

![](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9tbWJpei5xcGljLmNuL21tYml6X3BuZy84ZzNyd0pQbXlhMlBOcHRtWEVudE03Z1BLQ25rbkkzVU5zWmh6YUdkakVBWDdVcmhROVptNmMwYkMzdEhZa2FoZ2lhdEZEN004RVlpYlRRRGlhSng1THRKUS82NDA?x-oss-process=image/format,png)

由于线程运行的本质是函数运行，函数运行信息保存在栈帧中，因此**每个线程都有自己独立的、私有的栈区**。 

![](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9tbWJpei5xcGljLmNuL21tYml6X3BuZy84ZzNyd0pQbXlhMlBOcHRtWEVudE03Z1BLQ25rbkkzVUtFQ1RvY1p6NVJCYUZzU2ljaWJTZUtMc21rS2NhbFRpYzAxeUppY2Y5SWcxSnBWSDdKRVlpY1RhaWM4US82NDA?x-oss-process=image/format,png)

所属线程的栈区、栈指针、程序计数器以及函数运行使用的寄存器是线程私有的，以上这些信息有一个统一的名字，就是**线程上下文**。

线程共享进程地址空间中除线程上下文信息中的所有内容，意思就是说线程可以**直接读取**接下来这些区域：



**代码区**

进程地址空间中的代码区保存的是我们写的代码，**更准确的是编译后的可执行机器指令**。

![](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9tbWJpei5xcGljLmNuL21tYml6X3BuZy84ZzNyd0pQbXlhMlBOcHRtWEVudE03Z1BLQ25rbkkzVXRDaWNnaWFxaWFGVTVxck1pYmUyWFBjR1hNOUE3eDNKNjlDbDJuY2dmNmFmQ24zaWFZWkNNMlkyRll3LzY0MA?x-oss-process=image/format,png)

线程之间共享代码区，**这意味着程序中的任何一个函数都可以放到线程中去执行，不存在某个函数只能被特定线程执行的情况**。 



**数据区**

进程地址空间中的数据区，这里存放的是**全局变量**。

什么是全局变量？所谓全局变量就是那些你定义在函数之外的变量，在C语言中就像这样：

```c++
char c; // 全局变量
void func() {    }
```

![](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9tbWJpei5xcGljLmNuL21tYml6X3BuZy84ZzNyd0pQbXlhMlBOcHRtWEVudE03Z1BLQ25rbkkzVUV0aWJOVGU3Z0M5WDlldHQwZ0E4RWNEVTlUVGc5M0NxR1FLb3FjNGU4MVJHOXA4S0RZWndnU1EvNjQw?x-oss-process=image/format,png)

在程序员运行期间，**数据区中的全局变量有且仅有一个实例，所有的线程都可以访问到该全局变量**。

值得注意的是，在C语言中还有一类特殊的“全局变量”，那就是用static关键词修饰过的变量，就像这样：

```cs
void func(){ static int a = 10; }
```

注意到，**虽然变量a定义在函数内部，但变量a依然具有全局变量的特性**，也就是说变量a放在了进程地址空间的数据区域，**即使函数执行完后该变量依然存在**，而普通的局部变量随着函数调用结束和函数栈帧一起被回收掉了，但这里的变量a不会被回收，因为其被放到了数据区。

这样的变量对每个线程来说也是可见的，也就是说每个线程都可以访问到该变量。



**堆区**

堆区是程序员比较熟悉的，我们在C/C++中用malloc或者new出来的数据就存放在这个区域。很显然，**只要知道变量的地址，任何一个线程都可以访问指针指向的数据**，因此堆区也是线程共享的属于进程的资源。

![](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9tbWJpei5xcGljLmNuL21tYml6X3BuZy84ZzNyd0pQbXlhMlBOcHRtWEVudE03Z1BLQ25rbkkzVVkxelAzTzRubTYwUmFFMWlhUmo1bUhhV0FQTERZeVJWYXh1ZmxjM1FGelNsOFJZbGg5ZUs1aGcvNjQw?x-oss-process=image/format,png)



**栈区**

唉，等等！刚不是说栈区是线程私有资源吗，怎么这会儿又说起栈区了？

确实，从线程这个抽象的概念上来说，栈区是线程私有的，然而从实际的实现上看，**栈区属于线程私有这一规则并没有严格遵守**，这句话是什么意思？

通常来说，注意这里的用词是**通常**，栈区是线程私有，既然有通常就有不通常的时候。

不通常是因为不像进程地址空间之间的严格隔离，线程的栈区没有严格的隔离机制来保护，因此如果一个线程能拿到来自另一个线程栈帧上的指针，**那么该线程就可以改变另一个线程的栈区**，也就是说这些线程可以任意修改本属于另一个线程栈区中的变量。

![](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9tbWJpei5xcGljLmNuL21tYml6X3BuZy84ZzNyd0pQbXlhMlBOcHRtWEVudE03Z1BLQ25rbkkzVTZEd3RPNHJDY3hSR2N1NW9wb1RqZ1VqSGJFMFNwbFRKNWxEUGlhZ2hJQ3ozMHZ3a3V5ODlxWmcvNjQw?x-oss-process=image/format,png)

这从某种程度上给了程序员极大的便利，但同时，这也会导致极其难以排查到的bug。

试想一下你的程序运行的好好的，结果某个时刻突然出问题，定位到出问题代码行后根本就排查不到原因，你当然是排查不到问题原因的，因为你的程序本来就没有任何问题，是别人的问题导致你的函数栈帧数据被写坏从而产生bug，这样的问题通常很难排查到原因，需要对整体的项目代码非常熟悉，常用的一些debug工具这时可能已经没有多大作用了。

说了这么多，那么同学可能会问，一个线程是怎样修改本属于其它线程的数据呢？

接下来我们用一个代码示例讲解一下。

```c++
void thread(void* var) {
    int* p = (int*)var;
    *p = 2;
}
 
 
int main() {
    int a = 1;
    pthread_t tid;
    
    pthread_create(&tid, NULL, thread, (void*)&a);
    return 0;
}
```

这段代码是什么意思呢？

首先我们在主线程的栈区定义了一个局部变量，也就是 int a= 1这行代码，现在我们已经知道了，局部变量a属于主线程私有数据，但是，接下来我们创建了另外一个线程。

在新创建的这个线程中，我们将变量a的地址以参数的形式传给了新创建的线程，然后我来看一下thread函数。

在新创建的线程中，我们获取到了变量a的指针，然后将其修改为了2，也就是这行代码，我们在新创建的线程中修改了本属于主线程的私有数据。

![](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9tbWJpei5xcGljLmNuL21tYml6X3BuZy84ZzNyd0pQbXlhMlBOcHRtWEVudE03Z1BLQ25rbkkzVTdKVWliTGhRbno2VUxFS0VQcmdqSGJoekFpY1hDaWFQS2JvUlJNdnhOdElBa0ZQb1NXdFhZbmljTmcvNjQw?x-oss-process=image/format,png)

尽管栈区是线程的私有数据，但由于栈区没有添加任何保护机制，一个线程的栈区对其它线程是可以见的，也就是说我们可以修改属于任何一个线程的栈区。

就像我们上文说得到的，这给程序员带来了极大便利的同时也带来了无尽的麻烦，试想上面这段代码，如果确实是项目需要那么这样写代码无可厚非，但如果上述新创建线程是因bug修改了属于其它线程的私有数据的话，那么产生问题就很难定位了，**因为bug可能距离问题暴露的这行代码已经很远了**，这样的问题通常难以排查。



**动态链接库**

进程地址空间中除了以上讨论的这些实际上还有其它内容，还有什么呢？这就要从可执行程序说起了。

什么是可执行程序呢？在Windows中就是我们熟悉的exe文件，在Linux世界中就是ELF文件，这些可以被操作系统直接运行的程序就是我们所说的可执行程序。

那么可执行程序是怎么来的呢？有的同学可能会说，废话，不就是编译器生成的吗？这个答案只答对了一半。

假设我们的项目比较简单只有几个源码文件，编译器是怎么把这几个源代码文件转换为最终的一个可执行程序呢？

原来，编译器在将可执行程序翻译成机器指令后，接下来还有一个重要的步骤，这就是链接，链接完成后生成的才是可执行程序。

完成链接这一过程的就是链接器。

![](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9tbWJpei5xcGljLmNuL21tYml6X3BuZy84ZzNyd0pQbXlhMlBOcHRtWEVudE03Z1BLQ25rbkkzVXd2SWliS1VrcDNQRXhjQU10ZjFtdWdJY3dHWVIwQkx6a1QzUkh4RkNMTW9uMVNIdGVYeU0zTGcvNjQw?x-oss-process=image/format,png)

其中链接器可以有两种链接方式，这就是**静态链接**和**动态链接**。

**静态链接是说把所有的机器指令全部打包到可执行程序中，动态链接是我们不把动态链接的部分打包到可执行程序，而是在程序运行起来后去内存中找动态链接部分的代码**，这就是所谓的静态链接和动态链接。

动态链接一个显而易见的好处就是可执行程序的大小会很小，就像我们在Windows下看一个exe文件很小，**那么该exe很可能是动态链接的方式生成的**。

动态链接的部分生成的库就是动态链接库，在Windows下是以DLL结尾的文件，在Linux下是以so结尾的文件。

说了这么多，这和线程共享资源有什么关系呢？如果一个程序是动态链接生成的，**那么其地址空间中有一部分包含的就是动态链接库**，否则程序就运行不起来了，这一部分的地址空间也是被所有线程所共享的。

![](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9tbWJpei5xcGljLmNuL21tYml6X3BuZy84ZzNyd0pQbXlhMlBOcHRtWEVudE03Z1BLQ25rbkkzVUp0bnl3V0U4TklGandzR3dINlVWMEVsZEdYblpqUTdwMmZLVkRBdjNZS0NpY0dQMk1wQlpzWGcvNjQw?x-oss-process=image/format,png)



**文件**

最后，如果程序在运行过程中打开了一些文件，那么进程地址空间中还保存有打开的文件信息，进程打开的文件也可以被所有的线程使用，这也属于线程间的共享资源。

![](https://imgconvert.csdnimg.cn/aHR0cHM6Ly9tbWJpei5xcGljLmNuL21tYml6X3BuZy84ZzNyd0pQbXlhMlBOcHRtWEVudE03Z1BLQ25rbkkzVXV1UHNDNVNYR1I2bkFFSHlJc0hpYWpDQnhxaWNHUDhidlRnd0MxVUJCVFhGZTRUMHA2dVlRUGJnLzY0MA?x-oss-process=image/format,png)



#### 操作系统发展脉络

- 批处理系统
  - 多道：在内存中同时存放多个作业，一个时刻只有一个作业运行，这些作业共享CPU和外部设备等资源。
  - 成批：用户和作业之间**没有交互**。用户自己不能干预自己的作业运行，发现作业错误不能及时改正。
  - 批处理系统的目的是**提高系统吞吐量和资源的利用率**。
- 分时操作系统
  - 分时系统一般采用时间片轮转的方式，使每一台计算机为多个终端用户服务。
  - 特点：
    - **同时性**：计算机系统能被多个用户同时使用；
    - 独立性：用户和用户之间都是独立操作系统的，在同时操作时并不会发生冲突，破坏，混淆等现象；
    - 及时性：系统能以最快的速度将结果显示给用户；
    - **交互作用性**：用户能和电脑进行人机对话。
- 实时操作系统
  - 系统能**及时响应外部事件的请求**，在规定的时间内完成对该事件的处理，并控制所有实时任务协调一致的运行。其应用需求主要在实时控制和实时信息处理。
  - 特点：
    - 高精度计时
    - **多级中断机制**：一个实时应用系统通常需要处理多种外部信息或事件，但处理的紧迫程度有轻重缓急之分。有的必须立即作出反应，有的则可以延后处理。因此，需要建立多级中断嵌套处理机制，以确保对紧迫程度较高的实时事件进行及时响应和处理。
    - 实时调度机制
- 分时操作系统与实时操作系统
  - 实时操作系统，它是**可抢占性的内核**。高优先级任务就绪而低优先级任务正在执行没有sleep的时候，高优先级任务会打断低优先级任务而立即得到执行。
  - 分时系统中，CPU是不可抢占的，即便高优先级的任务就绪了，也不能马上中断低优先级任务而得到执行，必须要等到**低优先级任务主动挂起(sleep)或者时间片结束**才能得到执行。所以我们在使用PC的时候经常会遇到应用程序无响应的问题。即硬件资源被其他任务占用，本任务得不到立即执行。



#### HTTPS基于什么协议

HTTP是一个**C/S**架构，由终端用户通过使用浏览器或其它工具发起的一个http请求到服务器指定的端口上获取数据内容，**默认为80端口**，工作在OSI七层参考模型的应用层上。 

HTTP协议为**明文传输**，所有信息均为可见的，存在不安全特性，信息极易被篡改和劫持，也因此衍生出了相对更为安全的HTTPS。 

HTTPS（HyperText Transfer Protocol **over Secure Socket Layer**），从其名字也可以看出，是**在安全套接层之上的HTTP协议**。其中的S可以理解为**SSL/TLS**协议，其中TLS又是SSL的改进版本。HTTPS的安全数据传输就依赖于SSL/TLS协议。



#### IPSec

IPSec（Internet Protocol Security）：是一组基于网络层的，应用密码学的**安全通信协议族**。IPSec不是具体指哪个协议，而是一个开放的协议族。
IPSec协议的设计目标：是在IPv4和IPv6环境中**为网络层流量提供灵活的安全服务**。
IPSec VPN：是基于IPSec协议族构建的在IP层实现的安全虚拟专用网。通过在数据包中插入一个预定义头部的方式，来保障OSI上层协议数据的安全，主要用于保护TCP、UDP、ICMP和隧道的IP数据包。



#### ARP协议

- 地址解析协议，即ARP（Address Resolution Protocol），是**根据IP地址获取物理地址**的一个TCP/IP协议。
- 主机发送信息时将包含主机IP地址，硬件地址和目标IP地址的ARP请求**广播到局域网络上的所有主机**，并接收返回消息，以此确定目标的物理地址；收到返回消息后**将该IP地址和物理地址存入本机ARP缓存中**并保留一定时间，下次请求时直接查询ARP缓存以节约资源。
- 网络中所有主机在收到这个 ARP 请求后，会检查数据包中的目标 IP 地址是否和自己的 IP 地址一致，如果相同，该主机首先将**源端的 MAC 地址和 IP 地址的对应表项添加到自己的 ARP 列表中**。如果发现 ARP 表中已经存在该 IP 地址所对应的 MAC 地址表项信息，则将其覆盖，然后给源主机发送一个ARP 响应数据包，告诉对方自己是它需要查找的 MAC 地址主机。
- 地址解析协议是建立在网络中各个主机互相信任的基础上的，局域网络上的主机可以自主发送ARP应答消息，**其他主机收到应答报文**时不会检测该报文的真实性就会将其**记入本机ARP缓存**；
- 当发送主机和目的主机不在同一个局域网中时，即便知道目的主机的 MAC 地址，两者也不能直接通信，必须经过路由转发才可以。所以此时，发送主机通过 ARP 协议获得的将不是目的主机的真实 MAC 地址，而是一台**可以通往局域网外的路由器 MAC 地址**。于是此后发送主机发往目的主机的所有帧，都将发往该路由器，通过它向外发送。这种情况称为 **ARP 代理**。



- RARP协议

  - RARP 则是根据 MAC 地址找其对应 IP 地址，所以称之为"逆向 ARP"。具有本地磁盘的系统引导时，一般是从磁盘上的配置文件中读取 IP 地址，然后即可直接用 ARP 协议找出与其对应的主机 MAC 地址。但是**无盘机**，如 X 终端或无盘工作站，**启动时是通过 MAC 地址来寻址的**，这时就需要通过 RARP 协议获取 IP 地址。

  - RARP 的基本工作原理如下：
    - 发送端发送一个本地的 RARP 广播包，在此广播包中声明自己的 MAC 地址，并且请求**任何收到此请求的 RARP 服务器分配一个IP地址**。
    - 本地网段上的 RARP 服务器收到此请求后，检查其 RARP 列表，查找该 MAC 地址对应的 IP 地址。如果存在，RARP 服务器就给源主机发送一个响应数据包，并将此 IP 地址提供给对方主机使用；如果不存在，RARP 服务器对此不做任何响应。
    - 源端在收到从 RARP 服务器来的响应信息后，利用得到的 IP 地址进行通信；如果一直没有收到 RARP 服务器的响应信息，则表示初始化失败



#### 8个球当中有一个更重，最少要称重几次能称出来

最少要**称2次**才可以保证找出来

1. 第一次
   - 把3个球分成3个、3个、2个，共3堆；先在天平的两边各放3个称；如果一样重，表示重的那个在另外2个当中；如果一重一轻，要找的球就在重的这一堆。
2. 第二次
   - 如果确定要找的球在2个这堆，第二次称时在天平的两边各放一个称，重的这个就是要找的球。
   - 如果确定要找的球在3个这堆，第二次称时，在天平的两边先各放一个，如果一样重，表示另外的一个就是要找的球；如果一重一轻，的一个就是要找的球。 



#### 关于死锁的说法正确的是

F 死锁是操作系统中的问题，数据库中不存在

- 死锁在所有系统中都会发生

T 只有出现并发操作时，才有可能出现死锁

F 在数据库中防止死锁的方法是禁止两个用户同时操作数据库

- 数据库中防止死锁的方法是**可串行化控制**

F 当两个用户竞争相同的资源时不会发生死锁



在多道程序系统中，一组进程中的每个进程均无限期等待被该组进程中的另一进程占有且永远不会释放的资源，这种现象叫做死锁。

产生死锁的原因一是**系统提供的资源数量有限**，二是**多道程序运行时进程推进顺序不合理**。发生死锁可采用**资源剥夺法**和**撤销进程法**来解决。



####  某系统有n台互斥使用的同类设备，3个并发进程需要3,4,5台设备，可确保系统不发生死锁的设备数n最小为 

进程1(3台)：申请到2台，无法工作； 

进程2(4台)：申请到3台，无法工作； 

进程3(5台)：申请到4台，无法工作； 

申请总数：2+3+4=9，此时若只有9台，3个进程持续申请且申请不到，造成死锁。 

所以还必须要加多一台。



### 编程题

- 寻找数组的平衡点
  一个数组的“平衡点”满足 在它左边的所有数字的和等于在它右边的所有数字的和（不包括平衡点本身）。
  你的代码应该返回平衡数的下标，如果平衡数存在多个，返回最小的下标。

  ```c++
  class Solution {
  public:
      int findBalancedIndex(vector<int>& inputArray) {
          int sum = accumulate(inputArray.begin(), inputArray.end(), 0);
          int curSum = 0;
          for (int i = 0; i < inputArray.size() - 1; i++){
              curSum += inputArray[i];
              if (2*curSum + inputArray[i+1] == sum)
                  return i+1;
          }
      }
  };
  ```

- 提取XML的值
  给定一个简单XML字符串，可能包含XML嵌套，输入一个路径，输出对应路径的值，如果不存在则返回空字符串

  输入输出示例 

  示例1 输入  `"<people><name>shopee</name></people>"`, `"people.name"` 输出 `"shopee" `

  示例2 输入  `"<people><name>shopee</name></people>"`, `"people.age"` 输出  `"" `

  ```c++
  class Solution {
  private:
      list<string> V;
      string S;
  
  public:
      string GetXMLValue(string inxml, string path) {
          while (*inxml.begin() == '<'){
              int right_index = inxml.find('>');
              string title = inxml.substr(1, right_index-1);
              V.push_back(title);
              inxml = inxml.substr(right_index+1, inxml.size() - 2*right_index - 3);
          }
          
          S = inxml;
          
          while (path.find('.') != string::npos){
              string word = path.substr(0, path.find('.'));
              if (!V.empty() && V.front() != word) return "";
              V.pop_front();
              path = path.substr(path.find(".") + 1, path.size());
          }
          if (!V.empty() && V.front() == path) return S;
          return "";
      }
  };
  ```

- 数的划分

  将整数n分成k份，且每份不能为空，任意两种分法不能相同(不考虑顺序)。

  例如: n = 7, k = 3, 下面三种分法被认为是相同的：

  1, 1, 5; 1, 5, 1; 5, 1, 1。

  问有多少种不同的分法。

  输入: n, k (6 < n < 200, 1 < k < 7)

  输出: 一个整数 (所有可能的分法总数)

  - 回溯法（排序的缘故超时）

  ```c++
  class Solution {
  private:
      set<vector<int>> ans;
      vector<int> tmp;
      vector<int> sorted_tmp;
  
  public:
      void backtrack(int n, int k){
          if (k == 1){
              sorted_tmp.clear();
              sorted_tmp.insert(sorted_tmp.end(), tmp.begin(), tmp.end());
              sorted_tmp.push_back(n);
              sort(sorted_tmp.begin(), sorted_tmp.end());
              ans.insert(sorted_tmp);
          }
          else
              for (int i = 1; i <= n - k + 1; i++){
                  tmp.push_back(i);
                  backtrack(n-i, k-1);
                  tmp.pop_back();
              }
  
      }
  
      int divide(int n, int k) {
          backtrack(n, k);
          return ans.size();
      }
  };
  ```

  - 动态规划
    - 状态
      - 被划分的数字，用几个数字划分
    - 选择
      - 用含有1的数组划分数字
      - 用不含有1的数组划分数字
    - 状态数组
      - `int dp[n+1][k+1]`
      - `dp[i][j]` : 用`j`个数字划分`i`的方法数
    - 状态初始化
      - `dp[i][j] = 0; dp[0][0] = 1 `
    - 状态转移
      - `dp[i][j] = dp[i-1][j-1] + dp[i-j][j]`
    - 备注
      - `j`份中至少一个是1，方案数为`f(i-1,j-1)`
      - `j`份中一个1都没有，考虑将`i-j`分为`j`份，再往`j`份中的每一份+1 

  ```c++
  class Solution {
  public:
      int divide(int n, int k) {
          int dp[n+1][k+1];
          memset(dp, 0, sizeof(dp));
          dp[0][0] = 1;
          for (int i = 1; i <= n; i++)
              for (int j = 1; j <= min(k, i); j++)
                  dp[i][j] = (dp[i-j][j] + dp[i-1][j-1]);
  
          return dp[n][k];
      }
  };
  ```

  