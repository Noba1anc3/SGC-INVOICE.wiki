## 游戏开发工程师 

- 岗位职责

  1. 负责游戏客户端各模块开发；

  2. 负责游戏相关工具的开发；

  3. 与策划、美工共同讨论并实现产品开发细节；

  4. 根据测试人员提出的意见对程序进行修改，确保游戏的高品质；

  5. 在团队中做好产品开发强有力的技术支持工作。

- 岗位要求
  1. 计算机、软件、通讯等相关专业优先；
  2. 熟练掌握一门编程语言；
  3. 热爱技术，热爱游戏行业，喜欢挑战，认真负责。

### 笔试

#### 第一题

[在一个乱序的数组中，可以任取两个数字，他们的和最大并且小于k，如果不存在这么一组数字，返回-1](https://github.com/Noba1anc3/Leetcode/blob/master/1099.%20Two%20Sum%20Less%20Than%20K.md)

```c++
class Solution {
public:
    int twoSumLessThanK(vector<int>& nums, int k) {
        sort(nums.begin(), nums.end());
        int l = 0, r = nums.size() - 1;
        int result = -1;
        while (l < r){
            int tmp = nums[l] + nums[r];
            if (tmp < k){
                l++;
                result = max(result, tmp);
            }
            else{
                r--;
            }
        }
        return result;
    }
};
```



#### 第二题

一个二维数组，全部由0和1组成，为每个单元的1求出离他们最近的0的距离

```c++
class Solution {
public:
    int row, col, found;
    
    bool in_matrix(int i, int j){
        return i >= 0 && i < row && j >= 0 && j < col;
    }
    
    int bfs(vector<vector<int>>& matrix, int i, int j){
        int found = 0;
        queue<pair<pair<int, int>, int>> Q;
        Q.push(make_pair(make_pair(i, j), 0));

        while(!Q.empty()){
            auto cur = Q.front();
            Q.pop();
            if ((cur.first.first != i || cur.first.second != j) && !matrix[cur.first.first][cur.first.second]){
                found = 1;
                return cur.second;
            }
            if (in_matrix(cur.first.first - 1, cur.first.second))
                Q.push(make_pair(make_pair(cur.first.first - 1, cur.first.second), cur.second + 1));
            if (in_matrix(cur.first.first + 1, cur.first.second))
                Q.push(make_pair(make_pair(cur.first.first + 1, cur.first.second), cur.second + 1));
            if (in_matrix(cur.first.first, cur.first.second - 1))
                Q.push(make_pair(make_pair(cur.first.first, cur.first.second - 1), cur.second + 1));
            if (in_matrix(cur.first.first, cur.first.second + 1))
                Q.push(make_pair(make_pair(cur.first.first, cur.first.second + 1), cur.second + 1));
        }
        return 0;
    }
    
    vector<vector<int> > UpdateMatrix(vector<vector<int> >& matrix) {
        // write code here
        if (matrix.empty()) return matrix;
        
        row = matrix.size();
        col = matrix[0].size();
        
        vector<vector<int>> rsp(row, vector<int>(col, 0));
        for (int i = 0; i < row; i++)
            for (int j = 0; j < col; j++)
                if (matrix[i][j])
                    rsp[i][j] = bfs(matrix, i, j);
        return rsp;
    }
};
```

#### 第三题

[Dijkstra算法](https://github.com/Noba1anc3/Leetcode/blob/master/Graph%20-%20Dijkstra.md)

```c++
class Solution {
public:
    int CalDelayTime(vector<vector<int> >& network, int N, int K) {
        // write code here
        vector<int> color(N, 0), dists(N, INT_MAX); dists[K-1] = 0;
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> Q;
        pair<int, int> node = make_pair(0, K-1);
        Q.push(node);
        while (!Q.empty()){
            auto n = Q.top(); Q.pop();
            for (const vector<int>& edge : network){
                if (edge[0]-1 == n.second){
                    if (color[edge[1]-1] == 0 && n.first + edge[2] < dists[edge[1]-1]){
                        dists[edge[1]-1] = n.first + edge[2];
                        Q.push(make_pair(n.first + edge[2], edge[1]-1));
                    }
                }
            }
            color[n.second] = 1;
        }
        int rsp = INT_MIN;
        for (const int& dist : dists){
            if (dist == INT_MAX) return -1;
            rsp = max(rsp, dist);
        }
        return rsp;
    }
};

int main(){
    vector<vector<int>> i = {{2, 1, 4}, {2, 3, 3}, {3, 4, 2}};
    Solution s = Solution();
    s.CalDelayTime(i, 4, 2);
}
```

#### 第四题

[N皇后](https://github.com/Noba1anc3/Leetcode/blob/master/051%20N-Queens.md)

```c++
class Solution {
public:
    int rows, rsp = 0;
    bool attack_check(vector<vector<int>> Q, int i, int j){
        for (int p = 0; p < Q.size(); p++){
            if (Q[p][j]) return false;
            if (Q[i][p]) return false;
        }
        for (int p = 1; p < rows; p++)
            if (i + p < rows && j + p < rows)
                if (Q[i+p][j+p]) return false;
        for (int p = 1; p < rows; p++)
            if (i - p >= 0 && j + p < rows)
                if (Q[i-p][j+p]) return false;
        for (int p = 1; p < rows; p++)
            if (i + p < rows && j - p >= 0)
                if (Q[i+p][j-p]) return false;
        for (int p = 1; p < Q.size(); p++)
            if (i - p >= 0 && j - p >= 0)
                if (Q[i-p][j-p]) return false;
        return true;
    }
            
    void backtrack(vector<vector<int>>& Q, int i){
        if (i == rows) {
            rsp++;
            return;
        }
        for (int j = 0; j < rows; j++){
            if (Q[i][j] == 0 && attack_check(Q, i, j)){
                Q[i][j] = 1;
                backtrack(Q, i+1);
                Q[i][j] = 0;
            }
        }
    }
            
    int queens(int n) {
        rows = n;
        vector<vector<int>> Queens(n, vector<int>(n, 0));
        backtrack(Queens, 0);
        return rsp;
    }
};
```

### 一面

#### 代码能力

- 求数组第二小的数

  - 容量为2的最大堆
  - 基于单侧快速排序
  - 维护两个变量记录最小和第二小的数
    - 如果新来的数大于第二小的数，不处理
    - 如果新来的数介于最小和第二小的数之间，更新第二小的数
    - 如果新来的数小于等于最小的数，最小的数赋值第二小的数，当前数赋值最小的数

- 求字符串的最大子序列

  ```
  规则：
  ab < b
  ab < ac
  ab < abc
  ```

  ```c++
  string findMaxSubstring(string s){
      string substring = "";
      int i = 0, curIdx = -1;
      char curMax = s[0];
      
      while (true){
          int tmpIdx = curIdx;
          i = curIdx + 1;
          curMax = char(int('a') - 1);
          while(i < s.size()){
              if (s[i] > curMax){
                  curIdx = i;
                  curMax = s[i];
              }
              i++;
          }
          if (curIdx == tmpIdx) break;
          substring += curMax;
          i = curIdx + 1;
          while(i < s.size()){
              if (s[i] == curMax){
                  substring += curMax;
                  curIdx = i;
              }
              i++;
          }
      }
      return substring;
  }
  ```

#### 提问环节

- 怎么学习coco2dx
  - 游戏引擎
  - 官网 demo
  - 能了解到游戏是怎么运作起来的
  - 用lua

- 部门在做什么工作
  - 老虎机
  - 有很多活动，新人做功能（商店购买，给用户做活动）
  - 慢慢独立做一些复杂的功能
  - 以后去学引擎，修改引擎，
  - 学习sdk的接入，了解平台相关 android & ios（java，oc）  coco2dx，unity3d跨平台

### 二面

#### 代码能力

一次遍历实现以下功能

```python
def func(str)
    str = str.replace("\r\n","\n")
    return str.split("\n")
```

```python
def func(str):
    rsp = list()
    while str.find("\n") >= 0:
        split_str = str[:str.find("\n")]
        if split_str[-1] == "\r":
            split_str = split_str[:-1]
        rsp.append(split_str)
        str = str[str.find("\n") + 1:]
    rsp.append(str)
    return rsp
```

### 三面

#### 提问环节

- 新人培养
  - 技能相关的培训根据工作来，分配一个老员工来教，我做的事情他可以cover
  - 沟通，职场上的技能：hr安排新员工进行培训
- 公司
  - social casino 重度休闲游戏  不是打擦边球
  - 可预见的未来，专注于这个品类，不排除未来向泛休闲做出新尝试
  - 有可能做一些新的休闲游戏，偏向于老年人，消除（全年龄全性别），品类不是很多
  - 泛休闲：wart，bingo球
  - 公司做长生命周期的游戏，每个产品有100~200人在做
  - 总体策略：不能狂开发新品类（不理智）
  - 14-21年，做到第一之后，再尝试新游戏

- 产品
  - 老虎机  
  - 前端：coco2d，unity，网页平台的内容，coco2js
- 成长
  - 很长时间在实现小功能 -> 逻辑的实现 -> 小功能 -> 中 -> 大功能- > 框构搭了很久（重写可能性不大）-> 架构优化 -> 新项目需要负责人 -> 