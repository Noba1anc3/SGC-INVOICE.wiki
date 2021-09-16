## 苏州 - 机器学习软件工程师

**部门介绍:**

思科协作部门主要是提供了一个基于互联网的包含语音视频，IM，应用程序共享等功能的协作服务，以帮助客户达到手机，平板，电脑和其他思科会议终端在内的即时通讯及协作。我们的部门负责建立并维护整个协作云的运维支撑平台以及数据分析平台，以期通过通过分析后端的产生的海量数据，改善我们的产品和服务。

**工作职责:**

作为工具开发团队的成员，您将有机会通过利用机器学习/深度学习来并利用我们的大数据平台展开数据分析，服务于我们的客户。

**职位要求:**

- 深入理解高维空间中机器学习技术的理论和实践理解， 掌握机器学习/深度学习等相关知识，有该领域算法的研究或开发经验，熟悉统计学习算法及模型（如支持向量机、Boosting等）
- 在计算机视觉、自然语言处理、机器学习等领域有研究或项目经验
- 熟悉至少一种深度学习框架，比如Pytorch、Tensorflow、Caffe等
- 熟悉至少一种编程语言，比如python、C++等
- 有强大的沟通能力和团队合作精神
- 责任心强，具有钻研和创造力，愿意接受挑战和承受工作压力要求
- 有良好的中英文写作和沟通能力

**特别欢迎具有以下技能或经验：**

- 熟悉opencv、图像分割、图像识别、目标检测、目标跟踪、图像复原、图像增强等中一个或者多个
- 有处理大规模数据集经验者优先

##  C/C++工程师-上海-硕士（全职） 

**Cisco Webex app**是全球领先的企业通信软件，为企业用户提供即时消息（IM），语音，视频，语音留言，桌面共享和会议等功能，支持在所有主流平台（Win，Mac，iOS，Android，Linux）上运行。上海团队独立承担产品研发，是全球研发的主要基地，并为全球客户提供支持。

**工作职责:**

- 协助客户支持团队解决客户遇到的问题，保持高度的客户满意度
- 参加敏捷开发实践, 提升用户体验和产品质量

**职位要求:**

- 具有良好的中英文写作和沟通能力
- 团队合作，渴望在工作中学习
- 强烈的技术求知欲
- 具备C/C++编程经验
- 有多线程，网络编程经验

**教育背景:**

- 2022届或毕业不超过一年的硕士
- 计算机、通信、电子相关专业

## 面试岗位：iOS开发工程师

### 电话面

#### 简历项目

- 介绍一个你最得意，学习到最多内容的项目
  - 消重合并实验

#### 语言特性

- C++中数组与指针的区别
- C++中的内存分配方式
- C++中的多态是什么
- C++中volatile关键字是干什么用的

#### 代码能力

- [给出一个字符串，怎样找到第一个只出现一次的字符](https://github.com/Noba1anc3/Leetcode/blob/master/Find%20First%20One%20Occurence%20Char%20in%20String.md)

  ```c++
  int get_minIdx(string s){
      unordered_map<char, pair<int, bool>> M;
      for (int i = 0; i < s.size(); i++)
          if (M.count(s[i]))
              M[s[i]].second = false;
          else
              M[s[i]] = make_pair(i, true);
  
      int minIdx = INT_MAX;
      unordered_map<char, pair<int, bool>>::iterator it;
      
      for (it = M.begin(); it != M.end(); it++)
          if ((*it).second.second)
              minIdx = min(minIdx, (*it).second.first);
      
      return minIdx;
  }
  ```

- [一次能上一个台阶或两个台阶，如何计算上n阶台阶的方法数](https://github.com/Noba1anc3/Leetcode/blob/master/070%20Climbing%20Stairs.md)

#### 智力题

- 有一个四分钟的沙漏和一个七分钟的沙漏,怎样来测九分钟
  - 步骤一：同时1号、2号两个沙漏正放计时，4分钟后，1号沙漏漏完，此时把一号倒放，再经过3分钟，2号沙漏漏完。（此时1号还剩下1分钟）历时：4+3=7分钟。
  - 步骤二：2号沙漏倒放，至1号沙漏的漏完，此时2号沙漏倒放已有一分钟沙漏流出。用时：1分钟。
  - 步骤三：再把2号沙漏正放，等到刚刚流出的沙漏流回来，正好1分钟。 用时：1分钟。

  - 总时间为：7+1+1=9分钟。

- 已知一圈蚊香能烧1个小时，用2圈蚊香如何判断烧了15分钟
  - 第一圈蚊香两头同时点燃，第二圈蚊香也同时点燃一头。
  - 第一圈蚊香烧完后，马上点燃第二圈蚊香的另一头，同时计时。
  - 当第二圈蚊香烧完时，就是15分钟。

### 二面

#### 代码能力

- [字符串中两字符之间的最短距离](https://github.com/Noba1anc3/Leetcode/blob/master/Min%20DIst%20of%20Chars%20in%20String.md)
- [LC 212](https://leetcode-cn.com/problems/word-search-ii/)

#### 提问环节

- 产品
  - WebEx音视频会议（1-1，多人会议）
  - 加入一些新功能：投票，聊天，控制
  - 目前有150-200人的团队
- 工作
  - iOS & mac端开发
  - 偏向UI
  - 平台层（UI层）：视图及用户交互
    - iOS : Swift
    - Android : KT
  - 业务层：common_head, service 用c++
- 学习方法
  - 由于苹果闭源的原因，iOS开发不太容易（API，SDK）
  - 可以看stanford的公开课，iOS开发的书
  - 工作中学习的速度是最快的，修复UI的Bug，比如button不对，能看出生命周期
  - 先去学习UI Bug，再来学习业务逻辑
  - 平时会有demo分享，知识分享

### 三面

#### 计算机网络

- TCP和UDP的区别
- TCP为什么要四次握手断开
- DHCP是什么
- VLAN是什么
- 域名解析的过程

#### 操作系统

- 栈和堆的区别
- malloc和new的区别
- 进程和线程的区别
- 线程地址空间
- 线程通信的方法
- 怎样保证数据一致性
- 有哪两种锁

#### 语言特性

- 虚函数是什么
- 多态是什么
- 纯虚函数是什么
- 指针和引用的区别是什么
- 结构和类的区别是什么
- 左值 & 右值
- vector动态变化发生在什么时候
- 增删元素时vector和list谁的效率更高
- 重载是什么
- 了解设计模式吗
  - 单例模式
  - 工厂模式
- 内联函数是什么

#### 代码能力

- 链表中数字出现的个数

  ```c++
  int get_num_occurence(ListNode* LN, int num){
      int occurence = 0;
      while (LN != nullptr){
          if (LN->val == num)
              occurence++;
          LN = LN->next;
      }
      return occurence;
  }
  ```

  

### 四面

#### 语言特性

- 实现一个拷贝构造函数
- 智能指针是什么
- 有一个父类和一个派生类，父类生成一个对象，派生类生成一个对象，把派生类的对象赋值给父类对象，执行的是父类还是子类的虚函数

#### 代码能力

- [合并两个链表](https://github.com/Noba1anc3/Leetcode/blob/master/021%20Merge%20Two%20Sorted%20Lists.md)

- [求二叉树所有的最右边结点]()

  ```c++
  vector<char> getRightSequence(TreeNode* T){
      queue<pair<TreeNode*, int>> Q;
      int level = 0;
      vector<char> right_seq;
      Q.push(make_pair(T, level));
  
      while (!Q.empty()){
          TreeNode* TN = Q.front().first;
          level = Q.front().second;
          Q.pop();
          
          if (TN->left) Q.push(make_pair(TN->left, level+1));
          if (TN->right) Q.push(make_pair(TN->right, level+1));
          
          if (Q.empty() || (!Q.empty() && Q.top().second > level))
              right_seq.push_back(TN->val);
      }
  
      return right_seq;
  }
  ```

#### 提问环节

- 前两年主要做UI，不涉及底层逻辑
- 后面会涉及底层更多，业务和协议相关
- 用Swift写UI
- 用C++写底层
- 苹果：UI Kit