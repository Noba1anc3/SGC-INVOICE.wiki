## Software Dev Engineer

你想通过创新技术解决业务挑战吗?你喜欢与团队一起研究尖端的、可扩展的服务技术吗?你愿意参与可以推动行业发展的核心项目吗?

为了服务亚⻢逊的客户，我们正在寻找顶尖的技术人才进行创新。顾客至尚的理念使我们成为 全球最受欢迎的品牌之一，这一观念已成为我们公司DNA的一部分。我们的软件开发工程师(Software Development Engineer)擅⻓运用尖端技术来解决复杂的问题，影响着数以亿计的用户，并亲眼目睹其工作对世界产生的影响。

作为SDE在亚⻢逊需要面对巨大的技术挑战，能否解决这些挑战将影响全球的数百万的买家，卖家和产品。我们正在寻找对从头开始研发新产品，新功能，新服务充满热情的年轻人。

岗位描述

- 与经验丰富的团队合作，构思，设计创新的产品和服务，将其推向市场。
- 在大型分布式计算环境中设计和构建创新技术，并帮助引领行业的变革。
- 规模化、快速地使用创新技术，在分布式系统上创建解决方案进行预测。
- 构建可扩展，容错，低成本且易于管理的分布式存储、索引、查询系统。
- 设计解决方案并进行编码，解决广泛的技术问题。
- 在敏捷环境中工作，交付高质量的软件。

### 基本任职资格

- 熟悉Java，C / C++或Python等语言。
- 具备计算机科学基础知识，例如面向对象设计，算法设计，数据结构和复杂性分析。

### 优先任职资格

加分项

- 有技术实习经历。
- 具有分布式，多层系统，算法或关系数据库的经验。
- 在数学方面的经验，例如线性规划或非线性优化。
- 可以有效表述技术问题并提供解决方案。
- 具备抽象思考的能力，善于解决复杂的问题。

投递须知：
1 填写简历申请时，请把必填和非必填项都填写完整。提交简历之后就无法修改了哦！

2 学校的英文全称请准确填写。

亚马逊致力于打造多元化和包容性的工作场所。亚马逊是一家机会均等的雇主，不因种族、国籍、性别、性别身份、性取向、残疾、年龄或其他受法律保护的身份而歧视。如有残疾人士需要口译员或任何现场支持，请通知我们的团队。

## Applied Scientist

亚马逊云科技上海人工智能实验室招募机器学习领域的应用科学家（Applied Scientist）。欢迎有激情、才华 、创新力的人才加入。

上海AI实验室率先研究和开发了世界领先的深度图学习库[Deep Graph Library](https://www.dgl.ai/)，结合了深度学习和图结构表示的优势。这一新兴研究方向将影响许多重要应用领域，是推动人工智能前沿研究的新动力。

作为人工智能研究实验室的新成员，您将加入一个在机器学习和系统研究方面拥有多元化的专业知识和充满活力的团队，并与全球范围內的AWS机器学习团队，以及其他世界级科学家和工程师合作。

我们将着重开源项目，为世界各地的研究者做出贡献。工作职责包括为客戶设计、提供新的解決方案，在专业研究上不断创新。团队成员将获得的科研经验包括构建使用大量数据的模型，利用超大规模计算资源，以及快速构建和发展技术平台等。

我们正在招聘AI所有领域的研究者：深度图计算（deep graph），自然语言处理（Natural Language Processing），计算机视觉（Computer Vision），大規模规模社交网络和产品网络（Large-scale Social and Product Networks）等，尤其注重发现并利用数据中隐结构的能力。我们也寻找具有建立大规模、高性能系统的经验与专业知识的人才。

### 基本任职资格

- 在机器学习的子应用领域（例如NLP，CV，语音，网络分析）有经验和成果，能熟练使用Python。或有机器学习的系统构建的经验并能熟练使用Python和C ++。

### 优先任职资格

- 具备批判性和科学性思维，有发明创新的能力，有领导者思维且做出过推动领域发展的贡献。
- 能独立开发深度学习模型，拥有培训和调试经历。
- 良好的书面和口头沟通能力。
- 拥有在NLP，计算机视觉，大型网络分析等一个或多个AI堆栈的创新经验，扎实的软件开发经验。

## 笔试

### 第一题

#### Question

> Martin is a commander in the army .An undercover agent shares some secret information with him. The secret information consists of a text and the name of a terrorist. With the given information, Martin needs to find the number of terrorists who are going to attack the army base. The agent gave Martin a hint   that the number of terrorists is the number of times the terrorist's name occurs in the text.
>
>
> Write an algorithm to help Martin find the number of terrorists who are going to attack the army base.
>
> Input
>
> text
> name
>
> Output
>
> print an integer representing the number of terrorists who are going to attack the army base.
>
> Note
>
> The name matching is case insensitive.
>
> Overlapping instances of the name may appear in the text.

#### Solution

```c++
string S, P;
cin >> S >> P;
int count = 0, begin = -1;

while ((begin = S.find(P, begin + 1)) != string::npos){
    count++;
}
```

### 第二题

#### Question

> Random game is being played in teams by N kids, each with strength Xi .The kids stand in a line with the first kid position 1, the second at 2, and so on. A person draws M card randomly from a box, each card containing a pair of numbers that represents the position of kids belonging to the same team. For example, if a card contains [1, 4] and another contains [4,3], then the kids at positions [1, 4, 3] belongs to the same team. The kids whose positions do not come up on any of the cards participate as one-person teams
>
> Each team's power is determined by the strengths of the kids on the team. The team with the highest power wins. Design an algorithm that outputs the power of the winning team

> Input
>
> The first ine of the input consists of two space separated integers N and M representing the number of times and the number of times the cards are drawn, respectively.
>
> The next M lines consist of two space-separated integers, representing the positions of the students that make a pair.
>
> The last line consists of N space-separated integers, representing the kids strength.
>
> Output
>
> Print an integer representing the power of the wining team.

```
Example

Input:
6 3
1 2
2 3
4 5
11 2 3 15 8 22

Output:
23

Input:
6 5 
1 2
2 3
3 4
4 5
5 6
10 4 3 20 5 12

Output:
54
```

#### Solution

```c++
class UnionFindSet{
private:
    int N;
    vector<int> parent, height, strengths;
    vector<pair<int, int>> links;

public:
    UnionFindSet(int N, vector<int> strengths, vector<pair<int, int>> links) : 
    	N(N), strengths(strengths), links(links){};
    
    void createSet(){
        parent.resize(N);
        height.resize(N);

        for (int i = 0; i < N; i++){
            parent[i] = i;
            height[i] = 0;
        }
    }

    int FindSet(int x){
        while (x != parent[x])
            x = parent[x];
        return x;
    }

    void UnionSet(int x, int y){
        int ROOT1 = FindSet(x), ROOT2 = FindSet(y);
        if (ROOT1 == ROOT2) return;
        if (height[ROOT1] <= height[ROOT2]){
            if (height[ROOT1] == height[ROOT2])
                height[ROOT1]++;
            parent[ROOT1] = ROOT2;
            strengths[ROOT2] += strengths[ROOT1];
        }
        else{
            parent[ROOT2] = ROOT1;
            strengths[ROOT1] += strengths[ROOT2];
        }
    }

    int getAns(){
        createSet();
        for (const pair<int, int>& p : links)
            UnionSet(p.first - 1, p.second - 1);
        return *max_element(strengths.begin(), strengths.end());
    }
};

int main(){
    int N, M;
    vector<int> strengths;
    vector<pair<int, int>> links;
    cin >> N >> M;
    int member1, member2, power;
    
    for (int i = 0; i < M; i++){
        cin >> member1 >> member2;
        links.push_back(make_pair(member1, member2));
    }

    for (int i = 0; i < N; i++){
        cin >> power;
        strengths.push_back(power);
    }

    UnionFindSet UFS = UnionFindSet(N, strengths, links);
    cout << UFS.getAns();
    return 0;
}
```

### 第三题

#### Question

> Richard manages garden that contains plants aligned a straight path. Each day, he comes and moves from left to right to identify and mark the plants whose heights greater than the plant to their left. After he completes his walk, he uproots all the marked plants. He repeats this process every day until he finds no more plants to uproot. He wishes to determine the number of days he would require to reach the stage at which he would have no more plants to uproot.
>
> Write an algorithm to help Richard determine the number of days he would require to reach the stage at which he would have no more plants to uproot.

> Input
>
> The first line of the input consists of an integer N, representing the number of plants in the garden.
>
> The second line consists of N space-separated integers - height1, height2, ... heightN representing the height of each plant
>
> Output
>
> Print an integer representing the number of days after which no plant is uprooted.

```
Example
Input
4
3 6 9 8

Output
2

Input
14
6 4 5 7 3 2 10 8 6 7 2 1 3 0

Output
3

Input
16
10 8 5 7 9 4 11 4 2 8 5 7 3 2 9 1

Output
3
```

#### Solution

思路：

首先遍历高度列表，找到第一个上升区间(height[i] < height[i+1])，其原因在于
- 第一个上升区间之前的所有下降区间均为无效区间，无法影响结果
- 如果出现了上升区间，意味着最少需要一天处理高出来的这棵植物，天数+1
- 得到当前的最低点，也就是比较高度时的基准线

而后，遍历所有下降区间（上升区间的右端点一定会在第一天就被被解决，下降区间的右端点可能需要新的一天，可能无法处理）
- 对下降区间的右端点高于当前最低点的情况，需要额外的一天去处理
- 对下降区间的右端点低于当前最低点的情况，更新当前最低点为该右端点

```c++
class UprootDays{
private:
    int day = 0, head = 0, curLow = INT_MAX, N;
    vector<int> heights;

public:
    UprootDays(int N, vector<int> heights) : 
    	N(N), heights(heights) {};
    
    void _cal_valid_head(){
        for (int i = 0; i < N - 1; i++){
            if (heights[i] < heights[i+1]){
                day++;
                head = i;
                curLow = heights[i];
                break;
            }
        }
    }

    int _uproot_days(){
        if (N <= 1)
            return day;

        _cal_valid_head();
        for (int i = head; i < N-1; i++){
            if (heights[i] > heights[i+1]){
                if (heights[i+1] > curLow)
                    day++;
                else
                    curLow = heights[i + 1];
            }
        }

        return day;
    }
};

int main(){
    int N, height;
    vector<int> heights;
    cin >> N;
    for (int i = 0; i < N; i++){
        cin >> height;
        heights.push_back(height);
    }

    UprootDays UD = UprootDays(N, heights);
    cout << UD._uproot_days();
    return 0;
}
```

