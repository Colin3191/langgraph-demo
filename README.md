# langgraph-demo

这是一个记录 Agent 开发学习过程的项目。

我主要用它来学习 Python 生态里的 LangChain / LangGraph，并把一些最小可运行的练习代码沉淀下来。当前阶段重点不是做一个完整产品，而是把 Agent 的基础运行模型拆开看清楚：

- Python 项目和依赖管理
- LangChain 的 model / tool 写法
- LangGraph 的 `StateGraph`
- `state`、`node`、`edge`、conditional edge
- tool calling 循环
- `HumanMessage`、`AIMessage`、`ToolMessage` 的消息流转

## 当前内容

当前 `main.py` 是一个最小 tool-calling Agent 示例：

```text
用户消息
-> LLM 节点
-> 如果模型请求工具调用，进入 tool_node
-> tool_node 执行工具并返回 ToolMessage
-> 回到 LLM
-> 模型生成最终回答
-> END
```

这个例子主要用来理解 LangGraph 如何通过 `messages` 维护上下文，以及如何用条件边控制 Agent 是否继续调用工具。

## 环境配置

项目使用 `uv` 管理依赖：

```bash
uv sync
```

复制环境变量示例：

```bash
cp .env.example .env
```

然后在 `.env` 中填写你的模型配置：

```bash
OPENAI_API_KEY=
OPENAI_BASE_URL=
OPENAI_MODEL=
```

`.env` 已经被 `.gitignore` 忽略，不要提交真实密钥。

## 运行

```bash
uv run python main.py
```

如果你之前激活了别的虚拟环境，建议先退出：

```bash
deactivate
```

然后再运行：

```bash
uv run python main.py
```

## Notebook

项目也可以配合 Jupyter Notebook 使用，适合学习阶段逐块运行、查看图结构和中间状态。

安装 kernel 依赖：

```bash
uv add ipykernel ipython
```

注册当前项目的 kernel：

```bash
uv run python -m ipykernel install --user --name langgraph-demo --display-name "Python (langgraph-demo)"
```

然后在 VSCode 的 notebook 右上角选择：

```text
Python (langgraph-demo)
```

## 学习计划

后续会继续补充：

- checkpoint
- interrupt
- human-in-the-loop
- multi-agent supervisor
- MCP 工具接入

这个仓库会保持偏学习记录的形式，代码会尽量简单，优先服务于理解每个概念是怎么跑起来的。
