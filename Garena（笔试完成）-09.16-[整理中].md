##  游戏服务器开发工程师 

岗位描述

1. 改进、优化已有的后台框架以确保它的稳定性和可扩展性

2. 根据项目需求开发新的后台功能

3. 研究最前沿的相关开发技术，并推动这些技术在项目中的运用

4. 提供日常的代码Review以及文档撰写

5. 为运营中的游戏提供技术支持以及快速的问题排查

6. 确保代码的运行效率和可靠性

任职要求

1. 应届毕业生计算机相关专业，本科及以上学历

2. 熟悉Client-server网络架构

3. 熟悉网络底层TCP/UDP协议及通用Online Game Service开发

4. 熟悉C/C++编程以及Visual Studio开发环境

5. 对代码质量有严格的自我要求

6. 了解MySQL数据库应用

7. 了解敏捷开发

### 笔试

#### 选择题

- 排序算法稳定性

- ```c++
  #pragma pack(4)
  typedef struct TS{
      char a_char;
      unsigned int a_int;
  } T_S;
  #pragma pack()
  
  sizeof(TS) = ?
  ```

#### 编程题

- [合并两有序链表并反转]()

  - [合并链表](https://github.com/Noba1anc3/Leetcode/blob/master/021%20Merge%20Two%20Sorted%20Lists.md)
  - [翻转链表](https://github.com/Noba1anc3/Leetcode/blob/master/%E5%89%91%E6%8C%87offer-24%20Reverse%20LinkedList.md)

- [合并区间](https://github.com/Noba1anc3/Leetcode/blob/master/056%20Merge%20Intervals.md)

  ```c++
  class Solution {
  public:
      vector<vector<int>> merge(vector<vector<int>>& intervals) {
          vector<vector<int>> merged;
          
          sort(intervals.begin(), intervals.end());
          for (const vector<int>& interval : intervals)
              if (merged.empty() || merged.back()[1] < interval[0])
                  merged.push_back(interval);
              else
                  merged.back()[1] = max(merged.back()[1], interval[1]);
  
          return merged;
      }
  };
  ```

  

- 绕过障碍物从起点到终点需要多少时间