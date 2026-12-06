# 姜其恒

华中科技大学 智能科学与技术 硕士在读（2028 届），研究方向为大模型算法及应用，正在寻找大模型算法实习。

## 代表项目

| 项目 | 方向 | 核心内容 |
| --- | --- | --- |
| [Knowledge RAG Lab](https://github.com/INeedSomeSugar/knowledge-rag-lab) | 多版本文档 RAG 与图文检索 | 版本预过滤 + BM25/E5 混合检索 + 逐字引用核验；按需 BGE 重排在保持证据覆盖的同时减少 61% 重排调用，附 Flickr8k CLIP/BLIP 双向检索评测 |
| [ReasoningRL Lab](https://github.com/INeedSomeSugar/reasoning-rl-lab) | 小模型推理后训练 | Qwen3-1.7B 上的 LoRA SFT 与 GRPO；定位 SFT 学习率退化，固定预筛在共同预算下将零优势组从 81.1% 降至 51.9%、每秒有效样本提升 65%–72%，并在 1,024 题复验中检验准确率边界 |
| [RepoFix](https://github.com/INeedSomeSugar/repofix) | 代码修复与评测 Agent | 受限工具调用、三层测试隔离与隐藏测试评分，支持文件事务幂等恢复及 Native / LangChain / LangGraph 三路编排对照 |

## 技术栈

Python · PyTorch · Transformers / PEFT / TRL · FastAPI · Docker · LangChain / LangGraph
