## 淘系技术部 - 多模态理解 & 搜索推荐 - P8直面

- 能简单介绍一下你自己觉得最有代表性的一个NLP实际业务问题的解法么？尤其是你的思路和创新？

  - 具体到业务的话，我想起来之前做的一次算是多模态文档理解与信息抽取的工作
  - 难点的话我觉得主要是针对的场景是公司制作的海关通关发票票据，不同公司的发票都不同，版面变动很大，用传统的方法很难作到比较好的信息抽取效果。
  - 起初是领导想让我复现一篇那年CVPR新发布的文章，文章里是使用CBOW这种语义特征与图像特征联合学习，那一年正好BERT刚出来，我看到在很多学术界和工业界的任务上表现都很好，就想着拿来试一试
  - 由于BERT产出的是768维的特征向量，按照文章里的思路直接**和低维度的图像特征做拼接时会损失掉很多的图像信息**，并且还需要**做微调才能比较好的适应领域数据集**。我当时想的是尝试**用PCA将BERT产生的语义向量进行数据降维，而且还能让产出的向量领域相关一些**。后面实验后发现，这样做确实能更好的和图像特征进行融合，并且准确率也有了更好的提升。

- 最后能达到多少的精度呢？

  - 起初用论文当中的原始方法去做，在我们100多种票据上只有60+%的准确率，采用BERT替换并融入主成分分析的方法后优化到了86%。

- 使用了多少训练数据呀？是人工标注好的（图像-键值对）么？

  - 当时一共有大概1万多张数据，但有标注的不太多，我**根据一些布局特点实现了一个基于规则的信息抽取方式，并开发了一个标注工具，在规则产出的基础上做一些微小调整能降低一些标注成本**。还有就是**基于特征工程用lightGBM这种GBDT模型去预测**，省下了一些标注成本。

- 如果只用BERT，精度提升多少呢？

  - 我记得如果直接拿来用还不如原文章，因为在比较大影响到了相比之下维度低很多的图像特征的学习

- 业务场景是否和你简历里提及的这篇layoutLM相似？

  - 嗯嗯 业务场景比较类似
  - 不过LayoutLM这篇文章里**还融入了我在工程中关于布局特征的想法**，这个提升还是挺大的
  - 此外是**设计了[CLS]这种全局特征，能够抽取整个文档的特征，进行文档分类**

- 全局特征是BERT模型的标配吧？这里的文档分类是指？

  - 嗯嗯是的，但是**此前学术界在针对这种富视觉文档的信息抽取时没有充分利用到这个信息**，大家基本是用Faster RCNN这种纯粹的图像特征来计算文档特征

  - 类似于有10家公司制作票据，我们通过分类去判断这个票据属于哪家公司

- 然后不同类别的文档调用不同的检测规则么？

  - 嗯嗯，以前在公司里去做的时候由于模型泛化性不强，所以需要先去计算文档特征，然后使用针对性的模型去进行下游的信息抽取。不过**在LayoutLM实现之后比较大的缓解了这个问题。因为是在一个富视觉文档数据集上进行训练的，泛化性有了很大提升**

- “LayoutLM这篇文章里还融入了我在工程中关于布局特征的想法”是指这篇文章中使用了你的建议吗？具体在哪个part呢？

  - 这个想法主要是来自于我实现基于规则的方法时想到的，通过**分析文字行之间的相对位置关系**，我发现键值对之间大体有一种明显的 左上 - 右下的相对位置关系。而后在使用LightGBM进行实验时，我发现这个布局特征加入到其中对效果提升很明显，算是进一步验证了我的想法。
  - 恰好BERT这种语义模型可以对每一个文字进行特征提取，很适合在其中**融入布局信息，对语义和布局特征联合建模**，就进行了尝试。发现相比于纯粹的文字特征，确实带来了明显的效果提升~

- 嗯嗯，明白了。是很有趣的发现和实践，也是很恰当的业务打法。

- 想了解一下：1）你觉得BERT最大的优缺点分别是什么？2）除了BERT之外，对现在比较sota的模型改进有在持续跟踪和实践么

  - 我觉得BERT最大的优点是它是**在很大的数据集上通过无监督的方式训练得到的**，提出的**MLM学习任务**很好的实现了一个预训练模型，让下游任务可以以比较小的代价实现自己的任务。
  - 并且引入了attention机制，把效果作到了很好
  - 缺点的话，我记得以前去看BERT模型的case时发现有一个特点是它只基于attention，像是传统NLP任务当中的**词性**信息需要通过学习的方式隐形得到。一个明显的缺点是有时我们人眼去看时，只要考虑到词性信息就能比较好得到结论的情况，bert做出了错误的分类。
  - 原本应该是一个动词词性的词由于语义的缘故被判定为了名词，我们就针对性的用统计机器学习的方式计算词性，这个问题得到了一些缓解

- 如果要从文案中抽取比较复杂的话题，或者进行比较抽象的分类，你感觉BERT可以胜任么？

  - 我觉得还不太能胜任，在面对比较长的文本时，bert并不能抽取到很好的，篇章级的特征。我觉得可能可以通过基于句子级特征进一步做跨行，跨句的学习能好一些。

- 就是**增大上下文**是么？

  - 嗯嗯，我是这样设想的，可以模仿cv里残差链接的想法

- 您好，我个人觉得很认可你的业务打法和热情态度。但和同事讨论之后，反馈都是“这个岗位想招的是对应p6的，有较深厚技术和项目积累的，有A类会议和比赛的优先。”真的非常非常遗憾。

## 阿里妈妈事业群 - 广告产品技术事业部 - 算法工程师 - 机器学习

职位描述

我们专注于大数据之上的机器学习算法研究与应用，如果你了解机器学习、深度学习、强化学习、迁移学习、主动学习、特征提取与稀疏学习、等级学习等相关知识，对人工智能抱有极大的热情，勇于挑战各种实际应用难题，欢迎加入我们！

具体职责包括但不限于：

1、负责机器学习、深度学习领域的技术研发工作，包括但不限于神经元网络模型设计与优化、强化学习、迁移学习、主动学习、维度降低、核方法、谱方法、特征提取与稀疏学习、等级学习、推荐、随机优化等的算法和系统研发等；

2、负责机器学习尤其是深度学习前沿问题的探索与研究，结合未来实际应用场景，提供全面的技术解决方案；

3、负责提供分布式的算法实现的解决方案，大幅提升算法计算规模和性能；

4、负责提供大数据分析建模方案，沉淀行业解决方案，协助拓展业务边界。

职位要求

1、本科及以上学历，硕士博士优先，计算机、数学、电子工程、通信等相关专业；

2、熟悉常用机器学习算法，对模式识别、深度学习、增强学习等相关领域，极佳的工程实现能力，精通C/C++、Java、Python等至少一门编程语言；

3、候选人有数理分析方面良好的素养以及数理统计基础；

4、良好的数据敏感能力、较强的逻辑分析能力；

5、有实际成果并发表在国际顶级会议、期刊者优先，有在KDDCUP、ImageNet、MSCOCO、ICDAR等权威比赛中取得优异成绩者优先。

6、有deeplearning的经验，有linux下开发经验的，大规模数据处理经验优先。



同时，我们还希望你：

1. 学习能力强，对新事物保有好奇心，并能快速适应新环境

2. 良好的沟通能力和团队协同能力；能与他人合作，共同完成目标

3. 对所在领域有热情，相信方法总比困难多，善于独立思考并反思总结



投递BU

- 阿里妈妈事业群

- 支付宝事业线

- 高德事业群

### 笔试

- 第一题

  牛牛和他的两个好朋友在一起玩牌，每个人有n张牌，他们每次都会各自出一张牌，然后把这三张牌中牌面最小的那张放在滞留区，另外两张放进牌堆里。n个回合结束之后，大家手里的牌打完了，滞留区有n张牌，现在牛牛想知道滞留区这n张牌的总和最小是多少。

  > 输入描述：
  >
  > 第一行一个正整数n，表示每个人有n张牌
  >
  > 接下来3行每行n个正整数a_i，每行表示一个人的手牌
  >
  > 1 ≤ n ≤ 10^5
  >
  > 1 ≤ a_i ≤ 10^9

  输入示例：

  ```
  3
  1 2 3
  1 2 3
  1 2 3
  
  答案：6
  ```

  ```
  2
  4 5
  2 3
  3 4
  
  答案：5
  ```

  - 解题

    - 初步思考：将三个人手中的牌依次排序，每次每个人都出最小的一张牌互相比较，最小的牌加入解中
    - 进一步思考：实则考察求数组中最小的n个数
      - 可以使用：基于单侧快排的方法 、 基于最大堆的方法
    - 方法一

    ```c++
    #include <iostream>
    #include <vector>
    #include <algorithm>
    
    using namespace std;
    
    class Cards{
    private:
        int n, ptrA = 0, ptrB = 0, ptrC = 0;
        vector<vector<int>> cards;
        long minsum = 0; // 很重要，注意解的大小，如用int定义通过率为0%
    
    public:
        Cards(int n, vector<vector<int>> cards):
            n(n), cards(cards){ }
        
        int minSum(){
            for (int i = 0; i < n; i++){
                if (cards[0][ptrA] <= min(cards[1][ptrB], cards[2][ptrC]))
                    minsum += cards[0][ptrA++];
                else if (cards[1][ptrB] <= min(cards[0][ptrA], cards[2][ptrC]))
                    minsum += cards[1][ptrB++];
                else if (cards[2][ptrC] <= min(cards[0][ptrA], cards[1][ptrB]))
                    minsum += cards[2][ptrC++];
            }
            return minsum;
        }
    };
    
    int main(){
        int n, card;
        cin>>n;
        vector<vector<int>> cards(3, vector<int>());
        for (int i = 0; i < 3; i++){
            for (int j = 0; j < n; j++){
                cin>>card;
                cards[i].push_back(card);
            }
            sort(cards[i].begin(), cards[i].end());
        }
        Cards slt = Cards(n, cards);
        cout<<slt.minSum();
    }
    ```

  - 方法二（基于单侧快速排序）

    ```c++
    #include <iostream>
    #include <vector>
    #include <numeric> // accumulate
    
    using namespace std;
    
    class Cards{
    private:
        int n;
        long minsum = 0;
        vector<int> nums;
    
    public:
        Cards(int n, vector<int> cards):
            n(n), nums(cards){ }
        
        int partition(int p, int q){
            int randIndex = rand() % (q - p + 1) + p;
            swap(nums[randIndex], nums[q]);
            
            int i = p-1, pivot = nums[q];
            
            for (int j = p; j < q; j++)
                if (nums[j] < pivot)
                    swap(nums[++i], nums[j]);
    
            swap(nums[++i], nums[q]);
            
            return i;
        }
        
        void QuickSort(int p, int q, int k){
            if (p < q){
                int r = partition(p, q);
                int num = r - p + 1;
                if (num == k) return;
                else if (num > k) QuickSort(p, r-1, k);
                else QuickSort(r+1, q, k-num);
            }
        }
        
        int minSum(){
            QuickSort(0, 3*n - 1, n);
            minsum = accumulate(nums.begin(), nums.begin() + n, 0);
            return minsum;
        }
    };
    
    int main(){
        int n, card;
        cin>>n;
        vector<int> cards;
        for (int i = 0; i < 3; i++){
            for (int j = 0; j < n; j++){
                cin>>card;
                cards.push_back(card);
            }
        }
        Cards slt = Cards(n, cards);
        cout<<slt.minSum();
    }
    ```

  - 方法三（基于最大堆）

    ```c++
    #include <iostream>
    #include <vector>
    #include <queue>
    
    using namespace std;
    
    class Cards{
    private:
        int n;
        long minsum = 0;
        vector<int> nums;
    
    public:
        Cards(int n, vector<int> cards):
            n(n), nums(cards){ }
        
        int minSum(){
            priority_queue<int> Heap;
            
            for (int i = 0; i < n; i++)
                Heap.push(nums[i]);
            for (int i = n; i < 3*n; i++)
                if (nums[i] < Heap.top()){
                    Heap.pop();
                    Heap.push(nums[i]);
                }
            
            for (int i = 0; i < n; i++){
              	minsum += Heap.top();
            	Heap.pop();
     	   	}
            return minsum;
        }
    };
    ```

- 第二题

  > 在沙漠中有n个存水点，编号从1到n，第i个存水点的存水量为w_i升。
  >
  > 在某些存水点之间存在一条道路，表示这两个存水点之间可以互相到达。现在牛牛想选择一个存水点作为核心存水点，他现在有一台运水车，以及P升油，牛牛需要驾驶运水车从核心存水点触发，到达某一个存水点，将该存水点的所有水装到运水车上，再驾驶运水车回到核心存水点将车上的所有的水注入核心存水点，再继续前往下一个存水点......, 直到牛牛的运水车的油量不足以支持一次来回的路程。
  >
  > 注意：运水车一次最多只能搬运一个存水点的所有水，当一个存水点的水被搬运之后，该存水点的水量会变成0. 已知运水车一升油可以跑一公里，现在牛牛想使核心存水点最终的存水量尽可能的多，请你帮牛牛选择核心存水点并计算出最终核心存水点最多的存水量。

  输入描述：

  > 第一行三个正整数n, m, P 表示存水点的个数，车的总油量。
  >
  > 接下来一行输入n个正整数，第i个正整数w_i表示i号存水点的存水量。
  >
  > 接下来m行，每行三个正整数a, b, c表示a号存水点和b号存水点存在一条距离为c公里的双向道路。
  >
  > 1 ≤ n ≤ 500, 0 ≤ m ≤ n * (n-1) / 2, 1 ≤ w_i ≤ 10^9, 1 ≤ a, b ≤ n (a != b), 1 ≤ c ≤ 100, 0 ≤= P ≤ 500
  >
  > (数据保证两个不同的存水点之间最多只有一条道路)

  输出描述：

  > 输出一行由空格隔开的两个数字x, y
  >
  > x 表示核心存水点的编号，y表示核心存水点最多的存水量。
  >
  > 如果由多个满足要求的核心存水点，选择编号最小的那个。

  解题

  - 思考：floyd求最短路径 + 0-1背包

    - 存水量就是物品价值
    - 距离x2就是物品重量
    - 总油量就是背包容量

- 道路不通的话就是价值0重量0 

- 代码

  ```c++
  int n, m, p;
  cin>>n>>m>>P;
  vector<long long> water(n+1, -1);
    
    for (int i = 1; i <= n; i++){
        long long tmp;
        cin>>tmp;
        water[i] = tmp;
    }
    vector<vector<long long>> mat(n+1, vector<long long>(n+1, 1000000));
    for (int i = 1; i <= n; i++)
        mat[i][i] = 0;
    
    for (int i = 0; i < m; i++){
        long long a, b, c;
        cin>>a>>b>>c;
        mat[a][b] = c;
        mat[b][a] = c;
    }
    
    // floyd
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= n; j++)
            for (int k = 1; k <= n; k++)
                if (mat[j][i] + mat[i][k] < mat[j][k])
                    mat[j][k] = mat[j][i] + mat[i][k];
    
    // 0-1 KnapSack
    long long res = INT_MIN;
    int res_id = 0;
    for (int i = 1; i <= n; i++){
        vector<vector<long long> dp(n+1, vector<long long>(P+1, 0));
        for (int j = 1; j <= n; j++)
            for (int k = 0; k <= P; k++)
                if (k < 2*mat[i][j])
                    dp[j][k] = dp[j-1][k];
                else
                    dp[j][k] = max(dp[j-1][k], dp[j-1][k - 2*mat[i][j]] + water[j]);
        
        if (dp[n][P] > res){
            res = dp[n][P];
            res_id = i;
        }
    } 
  ```

### 面试

#### 简历项目

- 介绍一个你做的比较好的项目
  - 完整介绍字节实习项目
  - 整个项目过程中遇到了哪些难点（算法上）？
    - 搜后搜挖掘提供Query上下文
      - 海外运营表示Query常常不明所以，得不到上下文让他们不知怎样拟词
      - 联想到我们在微博热搜搜索新事时常常先搜索某个关键字，而后根据查询结果再进行进一步搜索。因此思考设计了**“搜后搜”挖掘**：通过SQL查询前后三小时内搜过该Query用户前后10分钟内搜索的其他Query，根据unique_uid总数进行倒排，返回top4含原Query+top2不含原Query
    - Bert Embedding消重
      - 起初使用字符串匹配的方式合并，但效果不甚理想，会有误合并的情况
      - 调用上游NLP提供的BERT服务，得到Query embedding后尝试了若干方法
        - **BERT CLS**：将两个句子连起来直接用BERT计算相似性： [CLS] A [SEP] B -> [CLS] sigmoid
        - **余弦相似度**：
          - 计算两个Query向量的余弦相似度，寻找一个合理的阈值 cos(a, b) = a · b / |a||b|
          - 直接用BERT词嵌入计算效果一般，通过**PCA降至128维**后再计算效果提升
        - **GBDT**：训练LightGBM模型发现效果很差，研究原理后发现原因在于LightGBM对特征的使用是随机选取768维向量中的一些进行学习，并非完整的特征
  - 这个项目针对很多海外国家，你是怎么做的
    - 英语国家用户搜索习惯很差，得到的很多都是没有上下文的Query，日本用户搜索习惯很好，Query可用性很高。**针对性地**，英语国家的消重阈值卡的更高，搜后搜条数和限制放的更开
    - 重构整个项目，使候选挖掘可以通过参数的配置很方便的增加新国家

#### 代码能力

- [求n个数的全排列](https://github.com/Noba1anc3/Leetcode/blob/master/046%20Permutations.md)
- 用tensorflow计算一个n维tensor两两维度之间的差值，存入矩阵当中

#### 机器学习

- 了解点估计吗

#### 深度学习

- 介绍BERT
  - 基本架构：双向Transformer的Encoder
  - 表达方式：先将句子tokenize，将每个token进行数字化表示
  - 训练方式：MLM & NSP
  - 下游任务：用[CLS]得到整个句子的表示，用token的embedding得到token级的表示
  - transformer标准版有多少层