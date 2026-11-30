## 序：检索决定了生成的上限

`retrieval augmented generation` 的链路并不神秘：先把知识切成片段建索引，查询时召回候选，必要时重排，再把选中的片段拼进提示交给生成模型。真正要紧的是这条链的性质——生成模型再强，也只能在被送进上下文的片段里作答。片段没被召回，或被召回却被无关片段挤出了窗口，模型就无从答起。于是 `recall` 与 `rerank` 不是两个可选插件，而是决定整条链上限与利用率的两个闸门。

这也是本书的起点：把 `RAG` 当成一条可被分段归因的流水线，而不是一次神秘的向量搜索。综合报告口径下，企业知识库里大量答错的案例可追溯到检索阶段而非生成阶段，因此预算应优先投在检索与重排上，而不是一味换更大的生成模型；这是归纳性判断，不是某篇论文的统计结论。

**分工**：与《主流AI技术精读》不同，那本讲模型与方法地图；与《长上下文与KV缓存工程精读》也不同，那本讲位置编码与 token 侧缓存。这本只讲一条查询从进入到成为 `groundedness` 证据的十二道关——先问召回，再问编码与融合，最后问评测与边界。

## 一条查询的旅程

+----------------------------------------------------------------------+
|RAG: FROM QUERY TO GROUNDED ANSWER                                    |
|                                                                      |
|[1] ceiling -> [2] dense -> [3] lexical -> [4] hybrid                 |
|[5] rerank -> [6] late interaction -> [7] rewrite -> [8] self         |
|[9] chunking -> [10] graph -> [11] eval -> [12] limits                |
|                                                                      |
|query -> recall -> rerank -> ground -> answer                         |
+----------------------------------------------------------------------+

这张图不是模块调用顺序，而是「一次查询在哪些地方会丢失答案」：先问 `retrieval pipeline` 的上限由什么决定，再问召回用什么表示、怎么融合、怎么收紧，最后问切块、图结构与评测。越往后，代价越隐性，也越需要在上线前想清楚。可以顺着读，也可以按目录跳，每章自洽。

## 十二关速查表

| 关 | 主题 | 一句话 |
|---|---|---|
| 1 | 召回上限 | `retrieval quality` 决定生成上限，生成只能解释已召回的证据 |
| 2 | 稠密检索 | `bi-encoder` 离线编码文档，在线只编码查询，快而粗 |
| 3 | 词法稀疏 | `BM25` 靠 `term frequency` 与 `inverse document frequency` 打分，稳而窄 |
| 4 | 混合融合 | `hybrid retrieval` 并跑两路，`reciprocal rank fusion` 按排名合并 |
| 5 | 交叉重排 | `cross-encoder` 逐对交互，准而慢，只放在缩小后的候选集上 |
| 6 | 晚期交互 | `ColBERT` 用 `MaxSim` 做 token 级匹配，质量居中但吃存储 |
| 7 | 查询侧 | `query rewriting` 与 `HyDE` 改变检索的输入，收益与偏见同源 |
| 8 | 自反思 | `self-RAG` 与 `Corrective RAG` 把检索变成可评判、可纠正的动作 |
| 9 | 分块 | `small-to-big` 用小片段命中、父片段作答，`contextual retrieval` 补上下文 |
| 10 | 图检索 | `GraphRAG` 用 `community summary` 回答跨文档的全局问题 |
| 11 | 评测 | `NDCG` 看排序、`MRR` 看首位、`recall` 看漏召回，须配 `end-to-end evaluation` |
| 12 | 边界 | 模型知识足够或需要精确计算时，`RAG` 不是答案 |

## 三层读法：机制、工程、判断

看到一个新方法，先问它属于哪一层。`BM25`、`bi-encoder`、`cross-encoder`、`late interaction`、`reciprocal rank fusion`、`HyDE`、`self-RAG`、`GraphRAG` 是机制层，论文讨论检索与重排怎么成立；`HNSW`、`IVF`、`FAISS`、`Elasticsearch`、`bge-reranker`、`quantization` 是工程层，给出可运行的索引与接入方式；`recall`、`NDCG`、`MRR`、`latency`、`cost`、`groundedness`、`end-to-end evaluation` 是判断层，告诉你什么时候这些方法根本不该上。

三层不能互相替代。机制漂亮不等于工程上跑得稳，工程能跑也不等于这笔账划算。综合报告口径建议按「先分层评测定位故障、再收紧重排候选、最后才动召回与生成式环节」的顺序推进，每一步都用自己的数据与延迟预算做对照，而不是照搬别人的榜单分数。

## 一个可验收的出口

读完十二关，出口标准不是记住某个模型名，而是能对着一个具体知识库回答四句话：你的漏召回主要来自分块、查询表述还是表示能力；召回与重排的偏好是否一致，有没有端到端验证；有限的上下文窗口里送进去的是不是真正能支撑答案的证据；这项投入是改善了答案，还是只改善了离线指标。四句都答得出，说明这条链路已经能用于判断，而不只是读过一篇综述。

对做评测的人还要多一句：只优化 `recall` 而忽视重排后实际送入的内容，指标会好看，答案依旧出错。这一句答不出来，前面四句答得再好也算不对账。

## 语料边界与口径

一手论文逐字留存，用于机制与术语的精确写法：BM25/BM25F into Lucene、Dense Passage Retrieval for Open-Domain Question Answering、ColBERT、RocketQA、RIDER、Precise Zero-Shot Dense Retrieval without Relevance Labels、Query Rewriting for Retrieval-Augmented Large Language Models、Lost in the Middle、C-Pack（BGE）、Corrective Retrieval Augmented Generation、From Local to Global: A GraphRAG Approach、Graph Retrieval-Augmented Generation: A Survey、A Survey of Generative Information Retrieval、Reconstructing Context、Adaptive Chunking 等。官方文档给出接入形态：LangChain RAG、LlamaIndex Rerank、Haystack Retrievers、Elasticsearch Hybrid Search、Anthropic Contextual Retrieval、FlagEmbedding、ColBERT 与 GraphRAG 各自的项目说明。

十二关的顺序、场景、速查表与「一条查询的旅程」属于「延伸，非语料原文」，不加行内代码标记；行内代码只用语料中确实出现的标识符。综合报告只补工程判断，比例、成本、榜单与趋势一律标注「综合报告口径」。安全与合规内容只作工程提示，不构成法律意见。