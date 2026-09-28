# 数据集路径

以下路径已在本机查找到。已检查文件存在性、部分数组头及划分信息，尚未完成全量数据完整性和节点对齐验证。

## Reddit

### 推荐：原始 NPZ 格式

目录：`/home/hdd2/liuyx/graph_data/reddit/raw`

- 图结构：`/home/hdd2/liuyx/graph_data/reddit/raw/reddit_graph.npz`
- 特征、标签与划分：`/home/hdd2/liuyx/graph_data/reddit/raw/reddit_data.npz`

节点数为 232,965，原始边记录数为 114,615,892，特征维度为 602。原始特征类型为 float64，训练时应转换为 float32。

这两个文件符合 DGL RedditDataset 读取的原始文件格式，但当前目录是 PyG 的 raw 布局；直接使用 DGL 内置加载器时需适配目录布局，或显式读取 NPZ 构造图。

### 备选：NeutronTask 格式

- 边：`/home/hdd/liuyx/nts_data/reddit/reddit.edge`
- 特征：`/home/hdd/liuyx/nts_data/reddit/reddit.feat`
- 标签：`/home/hdd/liuyx/nts_data/reddit/reddit.label`
- 划分：`/home/hdd/liuyx/nts_data/reddit/reddit.mask`

该边文件按 uint32 节点对计算有 114,848,857 条记录，比原始图多出 232,965 条，疑似添加自环；使用前需确认。

## Products（ogbn-products）

### 推荐：OGB 格式

数据集目录：`/home/hdd/liuyx/nts_data/ogbn-products/dataset/ogbn_products`

OGB 加载器的 root：`/home/hdd/liuyx/nts_data/ogbn-products/dataset`

- 边：`/home/hdd/liuyx/nts_data/ogbn-products/dataset/ogbn_products/raw/edge.csv.gz`
- 特征：`/home/hdd/liuyx/nts_data/ogbn-products/dataset/ogbn_products/raw/node-feat.csv.gz`
- 标签：`/home/hdd/liuyx/nts_data/ogbn-products/dataset/ogbn_products/raw/node-label.csv.gz`
- 训练索引：`/home/hdd/liuyx/nts_data/ogbn-products/dataset/ogbn_products/split/sales_ranking/train.csv.gz`
- 验证索引：`/home/hdd/liuyx/nts_data/ogbn-products/dataset/ogbn_products/split/sales_ranking/valid.csv.gz`
- 测试索引：`/home/hdd/liuyx/nts_data/ogbn-products/dataset/ogbn_products/split/sales_ranking/test.csv.gz`
- DGL 缓存：`/home/hdd/liuyx/nts_data/ogbn-products/dataset/ogbn_products/processed/dgl_data_processed`

节点数为 2,449,029，原始边记录数为 61,859,140，特征维度为 100。缓存是否兼容当前安装的 DGL 版本需加载验证。

### 另一份 OGB 数据

数据集目录：`/home/hdd2/liuyx/graph_data/ogbn_products`

OGB 加载器的 root：`/home/hdd2/liuyx/graph_data`

该目录也包含 raw、split 和 PyG processed 文件。

## Papers（ogbn-papers100M）

### 推荐：OGB 原始格式

数据集目录：`/home/hdd2/liuyx/nts_partition_data/ogbn_papers100M`

OGB 加载器的 root：`/home/hdd2/liuyx/nts_partition_data`

- 图结构、特征等：`/home/hdd2/liuyx/nts_partition_data/ogbn_papers100M/raw/data.npz`
- 标签：`/home/hdd2/liuyx/nts_partition_data/ogbn_papers100M/raw/node-label.npz`
- 训练索引：`/home/hdd2/liuyx/nts_partition_data/ogbn_papers100M/split/time/train.csv.gz`
- 验证索引：`/home/hdd2/liuyx/nts_partition_data/ogbn_papers100M/split/time/valid.csv.gz`
- 测试索引：`/home/hdd2/liuyx/nts_partition_data/ogbn_papers100M/split/time/test.csv.gz`
- PyG 缓存：`/home/hdd2/liuyx/nts_partition_data/ogbn_papers100M/processed/geometric_data_processed.pt`

数组头显示：节点特征形状为 `(111059956, 128)`、类型为 float32；边索引形状为 `(2, 1615685872)`、类型为 int64；标签形状为 `(111059956, 1)`、类型为 float32。训练前需处理无效标签，不能直接将所有标签转换后用于损失计算。

### 不推荐：有问题的文本转换

目录：`/home/hdd2/liuyx/nts_partition_data/ogbn-papers`

- 边：`/home/hdd2/liuyx/nts_partition_data/ogbn-papers/papers100m.edge`
- 特征：`/home/hdd2/liuyx/nts_partition_data/ogbn-papers/papers100m.feat`
- 标签：`/home/hdd2/liuyx/nts_partition_data/ogbn-papers/papers100m.label`
- 划分：`/home/hdd2/liuyx/nts_partition_data/ogbn-papers/papers100m.mask`

**papers100m.label 为 0 字节，不能用于监督训练。**

`/home/hdd2/liuyx/graph_data/ogbn_papers100M` 也被找到，但缺少 raw 文件，不建议作为原始数据加载目录。

## 当前训练支持情况

ChebNetII 示例位于 `/home/liuyx/dgl/examples/pytorch/chebnetii`，目前训练脚本支持 Cora、Citeseer、Pubmed 和本地 Reddit NPZ；Products 和 Papers 仍需增加加载适配。Reddit 可通过 `--dataset reddit --raw-dir /home/hdd2/liuyx/graph_data/reddit/raw` 加载，添加 `--load-only` 可仅在 CPU 上检查数据，不启动训练。

Papers 的 float32 输入特征约占 53 GiB，不能直接使用当前单张 24GB GPU 的全图训练路径，需另行设计分块或多 GPU 执行方案。
