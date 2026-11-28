# 你好，我是知更鸟 🐦

2026 届本科生（网络工程），专注 **AI 应用开发（RAG / 多 Agent 方向）**。

项目里的语料都是真实公开文档，指标都是自己跑实验测出来的，代码全部开源可复现。

## 正在维护的项目

| 项目 | 说明 | 技术栈 |
|---|---|---|
| [NetOps](https://github.com/Freedomchen-sj/NetOps) | 网络故障排查多 Agent：规划 → 并发执行 → 报告三段接力，工具带重试/降级，FastAPI 限流幂等 | LangGraph / FastAPI / qwen |
| [NetKB](https://github.com/Freedomchen-sj/NetKB) | 网络设备文档知识引擎：父子分块 + 混合检索 + 重排序，28 条真实社区提问做过四组对比实验（Recall@3 88.5%） | LangChain / Chroma / BM25 / gte-rerank |
| [ZhiHuTong](https://github.com/Freedomchen-sj/ZhiHuTong) | 智能硬件售后 Agent：用 ToolRuntime 上下文注入修掉身份错配（75%→100%），科沃斯/小米官方 FAQ 语料 | LangChain / Streamlit / Docker |

NetOps 通过 `/search` 接口调用 NetKB 查资料，这两个项目是连着的。

## 技术栈

`Python` `LangChain / LangGraph` `RAG（混合检索 / 重排 / query改写）` `FastAPI` `Django` `MySQL` `Docker / Dify 私有化部署` `DashScope / Ollama`

## 联系

邮箱：chenshijin0817@163.com
