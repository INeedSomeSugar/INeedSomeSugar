# 姜其恒

华中科技大学 智能科学与技术 硕士在读（2028 届），研究方向为大模型算法及应用，正在寻找大模型算法实习。

## 代表项目

| 项目 | 方向 | 核心内容 |
| --- | --- | --- |
| [GaugeRAG](https://github.com/INeedSomeSugar/gauge-rag) | 预算感知 RAG 与图文检索 | BM25/E5 混合召回，按双路重合度触发 BGE，并逐字核验引用。41 道开发题上重排调用减少 61.0%，完整证据覆盖与全量重排同为 37/41。用 CLIP/BLIP 在 Flickr8k 上评测图文双向检索。 |
| [YieldRL](https://github.com/INeedSomeSugar/yield-rl) | 推理后训练与 GRPO 采样 | 在 Qwen3-1.7B 上诊断 LoRA SFT 学习率退化，按采样成功率固定预筛。64 题池等预算对照中，零优势组从 81.1% 降至 51.9%，计入探测和评测后每秒有效样本提升约 72%。256 题池完整成本子集提升 65.06%，1,024 道开发题准确率差区间跨 0。 |
| [PatchAnchor](https://github.com/INeedSomeSugar/patch-anchor) | 可恢复代码修复 Agent | Native、LangChain、LangGraph 共用工具与隔离评分，通过持久化状态和文件事务恢复执行。五个内置任务的三路固定回放 15/15 通过，工具结果落盘后的恢复探针 6/6 通过。 |

## 技术栈

Python · PyTorch · Transformers / PEFT / TRL · FastAPI · Docker · LangChain / LangGraph
