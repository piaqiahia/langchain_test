# 🌟 我的第一个 LangChain 示例

本项目演示如何使用 LangChain 调用大语言模型（LLM）完成简单问答。

---

## 🧠 功能说明
- 使用 `PromptTemplate` 构造结构化提示
- 通过 LangChain Chain 调用本地 LLM（Ollama）
- 输出模型对固定问题的回答（例如：“Python 中列表和元组的区别是什么？”）

---

## ⚙️ 技术栈
- Python 3.11+
- LangChain (`langchain`, `langchain-ollama`)
- Ollama（本地 LLM 运行时）
- 模型：`qwen:0.5b`（轻量中文模型）

> 💡 无需 API Key，完全本地运行！

---

## 📦 安装依赖

1. **安装 Ollama**（如未安装）  
   访问 [https://ollama.com/](https://ollama.com/) 下载并安装。  
   安装后，在终端拉取模型：
   ```bash
   ollama pull qwen:0.5b