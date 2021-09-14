# Finished Docs

度小满一面

顺丰一面

虎牙三面

# Machine Learning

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

  ​	![](https://www.zhihu.com/equation?tex=cos%28%5Ctheta%29+%3D+%5Cfrac%7B%5Csum_%7Bk%3D1%7D%5E%7Bn%7D%7Bx_%7B1k%7D%7Dx_%7B2k%7D%7D%7B%5Csqrt%7B%5Csum_%7Bk%3D1%7D%5E%7Bn%7D%7Bx_%7B1k%7D%7D%5E2%7D%5Csqrt%7B%5Csum_%7Bk%3D1%7D%5E%7Bn%7D%7Bx_%7B2k%7D%7D%5E2%7D%7D)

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

## Gradient Vanishing & Gradient Exploding

![](https://www.zhihu.com/equation?tex=%5Cbegin%7Balign%7D%0A%26%5Cfrac%7B%5Cpartial+C%7D%7B%5Cpartial+b_1%7D%3D%5Cfrac%7B%5Cpartial+C%7D%7B%5Cpartial+y_4%7D%5Cfrac%7B%5Cpartial+y_4%7D%7B%5Cpartial+z_4%7D%5Cfrac%7B%5Cpartial+z_4%7D%7B%5Cpartial+x_4%7D%5Cfrac%7B%5Cpartial+x_4%7D%7B%5Cpartial+z_3%7D%5Cfrac%7B%5Cpartial+z_3%7D%7B%5Cpartial+x_3%7D%5Cfrac%7B%5Cpartial+x_3%7D%7B%5Cpartial+z_2%7D%5Cfrac%7B%5Cpartial+z_2%7D%7B%5Cpartial+x_2%7D%5Cfrac%7B%5Cpartial+x_2%7D%7B%5Cpartial+z_1%7D%5Cfrac%7B%5Cpartial+z_1%7D%7B%5Cpartial+b_1%7D%5C%5C%0A%26%3D%5Cfrac%7B%5Cpartial+C%7D%7B%5Cpartial+y_4%7D%5Csigma%27%5Cleft%28z_4%5Cright%29w_4%5Csigma%27%5Cleft%28z_3%5Cright%29w_3%5Csigma%27%5Cleft%28z_2%5Cright%29w_2%5Csigma%27%5Cleft%28z_1%5Cright%29%0A%5Cend%7Balign%7D)

![](https://www.zhihu.com/equation?tex=%5Csigma%27%5Cleft%28x%5Cright%29)的最大值为1/4, 初始化的网络权值通常都小于1。因此，![](https://www.zhihu.com/equation?tex=%7C%5Csigma%27%5Cleft%28z%5Cright%29w%7C%5Cleq%5Cfrac%7B1%7D%7B4%7D)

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