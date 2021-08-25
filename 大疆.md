## 单选

- 给出先验与类条件概率，利用贝叶斯公式计算后验概率
- 强化学习
  - 通过不断激励与惩罚，达到最终目的。 
  - 强化学习的目标与监督学习的目标不一样，强化学习看重行为序列下的长期收益，而监督学习关注的是和标签或已知输出的误差。
  - 强化学习的奖惩概念是没有正确或错误之分的，而监督学习标签就是正确的，并且强化学习是一个学习+决策的过程，有和环境交互的能力（交互的结果以惩罚的形式返回），而监督学习不具备。
- 给出卷积和池化的kernel size，padding和stride，求卷积 - 池化 - 卷积后的感受野大小

## 多选

- 提高训练准确率的方法
  - 减少正则化
  - ~~early stopping~~
  - 插入更多卷积层
  - 增加网络通道数
- 一个分类网络训练集表现91%，测试集表现33%，下列哪个有可能
  - 训练集容量扩大到10倍，测试集表现不变
  - ~~训练集容量扩大到10倍，测试集95%~~
  - 训练集容量扩大到10倍，训练集93%，测试集25%
  - 训练集容量扩大到10倍，训练集66%，测试集65%
- SVM特性
  - 对噪声敏感
- 可以把数值映射到（-1，1）的函数
  - ~~sigmoid~~
  - ~~relu~~
  - tanh
  - leaky
- 解决过拟合的方法
  - 减少网络层数
  - 增大batchsize

## 简答

- 用户场景千变万化，我们又不能将用户数据回传，怎样能比较好的解决这种场景的问题

  - 引入无监督学习，辅助估计数据分布
  - 利用迁移学习，解决已有样本不能cover到的情况

- 有一批数据，每个数据的数据点个数不同（在某个数附近波动），每个数据点是一个K维向量，怎么训练一个分类器

  - 可以理解为面对有缺失特征的数据集时怎样训练模型
  - 如果特征缺失量太大，直接将该特征舍弃掉，否则会带来比较大的noise，对结果造成影响
  - 对特征缺失较少的情况
    - 用0或NaN填充
    - 用均值，中位数或众数填充
    - 用其他特征去预测该缺失特征。但根本缺陷在于如果其他变量与缺失变量无关，则预测结果无意义，如果预测结果很准确，说明这个变量没必要进行建模
    - 把变量映射到高维空间，诸如把性别映射成是否男，是否女和是否缺失。Google与百度的ctr预估模型在预处理时都会这样处理。其好处是保留了原始数据全部信息，不用考虑缺失值，缺点是计算量大幅提升。
    - 使用诸如XGBoost或LightGBM这种自带特征值处理的GBDT模型
    - 使用随机森林的相似度矩阵方法处理特征缺失问题

- 简述Batch Norm，Layer Norm，Instance Norm和Group Norm的特点与区别

  ![](https://img-blog.csdn.net/20180714183939113?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xpdXhpYW8yMTQ=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)

  将输入的图像shape记为[N, C, H, W]，这几个方法主要的区别就是在：

  - Batch Norm
    - 在batch上，对NHW做归一化，就是对每个单一通道输入进行归一化，缺点是对小batchsize效果不好；
    - BN的提出，就是要解决在训练过程中，中间层数据分布发生改变的情况。在传入网络的数据每一层网络都进行一次BN，将数据拉回正态分布，这样做使得数据分布一致且避免梯度消失。
    - 使用时需要计算并且保存某一层神经网络batch的均值和方差等统计信息，对于一个固定深度的前向神经网络（DNN，CNN）使用BN，很方便；但对于RNN来说，sequence的长度是不一致的，换句话说RNN的深度不是固定的，不同的time-step需要保存不同的statics特征，可能存在一个特殊sequence比其他sequence长很多，这样training时，计算很麻烦。
  - Layer Norm
    - 在通道方向上，对CHW归一化，就是对每个深度上的输入进行归一化，主要对RNN作用明显；
    - LN不依赖于batch的大小和输入sequence的深度，因此可以用于batchsize为1和RNN中对边长的输入sequence的normalize操作。
  - Group Norm
    - 将channel分组，每个group内做归一化；
    - 针对Batch Normalization对小batchsize效果差，GN将channel方向分group，然后每个group内做归一化，算(C//G) * H * W的均值，这样与batchsize无关，不受其约束 
  - Instance Norm
    - 在图像像素上，对HW做归一化，对一个图像的长宽即对一个像素进行归一化，用在风格化迁移；
    - 在图像风格中，生成结果主要依赖某个图像实例，所以此时对整个batch归一化不适合，需要对单像素进行归一化，可以加速模型的收敛，并且保持每个图像实例之间的独立性

  Tensorflow Code （字节跨部门面要求写出代码）

  ```python
  def GroupNorm(x, gamma, beta, G, eps = 1e-5):
  	# x: input features with shape [N,C,H,W]
      # gamma, beta: scale and offset, with shape [1,C,1,1]
      # G: number of groups for GN
      
      N, C, H, W = x.shape
      x = tf.reshape(x, [N, G, C // G, H, W])
      mean, var = tf.nn.moments(x, [2, 3, 4], keep_dims = True)
      x = (x - mean) / tf.sqrt(var + eps)
      x = tf.reshape(x, [N, C, H, W])
      
      return x * gamma + beta
  ```

## 编程

- [三数之和](https://github.com/Noba1anc3/Leetcode/blob/master/015%20ThreeSum.md)

