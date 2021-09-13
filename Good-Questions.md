## XGBoost

### 参数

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