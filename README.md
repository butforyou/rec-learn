# 推荐系统学习笔记

记录推荐系统学习过程中的核心概念、模型与工业实践。

## 目录

| 章节 | 内容 |
|------|------|
| [01](./chapters/01-基础概念与实验方法.md) | 基础概念、实验流程、推荐系统链路、A/B测试、Holdout机制、实验推全与反转实验 |
| [02](./chapters/02-协同过滤(ItemCF-UserCF).md) | 基于物品的协同过滤(ItemCF)、SWing模型、基于用户的协同过滤(UserCF) |
| [03](./chapters/03-离散特征处理与矩阵补充.md) | One-Hot、Embedding、矩阵补充、模型存储 |
| [04](./chapters/04-近似最近邻查找(ANN).md) | ANN概念、Milvus/Faiss/HnswLib |
| [05](./chapters/05-双塔模型.md) | 双塔模型架构、Pointwise/Pairwise/Listwise训练、样本选择、线上召回、模型更新、自监督学习 |
| [06](./chapters/06-Deep-Retrieval.md) | Deep Retrieval路径表征、预估模型、beam search |
| [07](./chapters/07-其他召回通道与曝光过滤.md) | GeoHash、同城、关注作者、缓存召回、Bloom Filter |
| [08](./chapters/08-精排：多目标模型与特征.md) | 多目标模型、MMOE、预估分数融合、图文vs视频、排序特征、特征处理 |
| [09](./chapters/09-粗排：三塔模型.md) | 粗排概念、三塔模型 |
| [10](./chapters/10-FM与特征交叉网络.md) | FM、深度交叉网络(DCN)、LHUC、SENet、FiBiNet |
| [11](./chapters/11-用户行为序列建模.md) | LastN特征、DIN模型、SIM模型 |
| [12](./chapters/12-多样性与重排.md) | 多样性度量、MMR、重排规则、DPP多样性算法 |
| [13](./chapters/13-物品冷启动.md) | 冷启动目标与指标、召回通道、流量调控、差异化保量 |

## 参考资料

- 小红书推荐系统实践
- Self-supervised Learning for Large-scale Item Recommendation
- YouTube时长建模
