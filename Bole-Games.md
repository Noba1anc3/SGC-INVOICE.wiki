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

