# MCP primitives

MCP server 暴露给客户端的能力叫 primitives。一共三种：tools、prompts、resources。

平时主要用 tools。它最常用，也最有用。prompts 和 resources 在特定场景有用，但大多数时候只需要 tools。

## Resources

Resource 是数据，不是动作。它可以是静态的，也可以是动态的。

适合放进 resource 的内容：

- 静态或动态数据源
- 持续更新的实时数据
- 结构化内容，例如 JSON、XML、txt
- 可搜索的信息库
- 实时数据流和监控数据

常见例子：文件内容、数据库记录、API 响应、实时指标、文档。

使用方可以是大模型，也可以是应用、host，或 MCP client。只要是它们要读取的数据，就可以是一个 resource。

## Tools

Tool 是可执行的函数。在代码里写成普通函数，再用 `@mcp.tool()` 装饰。MCP 读到这个装饰后，会把它登记成大模型可以调用的工具。

Tool 通常具备这些特点：

- 带参数的动作
- 在隔离环境里执行
- 返回结构化的结果
- 可以管理状态

常见例子：文件操作、API 调用、数据库查询、代码执行、计算。

大模型或 client 通过 MCP server 去调用别的东西，这个调用本身就是 tool。

## Prompts

Prompt 是可复用的 prompt 模板。用户通过 MCP server 拿到这些模板，不用每次从头写。

模板可以做这些事：

- 变量插值：模板里留一个占位符，用户输入什么就填进什么。例如占位符是 pilot，用户输入的内容就会替换它，得到一条带上下文的 prompt。
- 条件逻辑：根据输入决定模板里包含哪一段说明。
- Prompt 库：一个 server 可以同时暴露多条不同用途的模板。

常见例子：code review 模板、分析类 prompt、专用指令。

## 官方文档里的定义

规范在 Model Context Protocol 文档站。Documentation 用来入门。Specification 用来看协议本身：主要变更、架构、授权，以及更细的概念。架构页会画出应用和 MCP server 的核心组件。

和写 server 直接相关的是 Specification 里的 Server features，先看 Overview。三种 primitive 的官方说法：

- Prompts：预先写好的模板或指令，用来引导模型和用户的交互。
- Resources：结构化的数据或内容，用来给模型补充上下文。
- Tools：可执行函数，让模型做动作或取回信息。

点进 Prompts，可以看到用户怎么和它交互、不同 host 怎么访问、capability 怎么声明和初始化，以及协议层怎么列出 prompts。Inspector 里的 List Prompts、List Tools 走的就是这套列表请求。动手写之前值得先读这一页。

## 写一个只提供 prompt 的 server

新建 `mcp_prompt.py`。开头和 tool server 一样：导入 `FastMCP`，再实例化。名字可以自取，示例里是 `Prompt Tester`。

函数接收一个 `topic: str`，返回拼好的 prompt 字符串。文档字符串要写清楚：这个 prompt 会对给定主题做详细分析，参数 `topic` 就是要分析的主题。

主题用 f-string 插进模板。用户传入 `pilots`，返回的文本里就是 `the topic of pilots`。用户只传主题，详细指令由模板提供。示例很短，实际可以写成更长、更能约束对话的模板。

装饰器换成 `@mcp.prompt()`，这样它会被读成 prompt，而不是 tool。文件末尾同样是：

```python
if __name__ == "__main__":
    mcp.run()
```

对应的函数是：

```python
@mcp.prompt()
def get_prompt(topic: str) -> str:
    """Returns a prompt for the given topic which will do a detailed analysis on the topic."""
    return (
        f"Do a comprehensive, detailed analysis on the topic of {topic}. "
        "and provide a summary of the key points. "
        "The analysis should be thorough and cover all relevant aspects of the topic. "
        "The summary should be concise and highlight the most important findings. "
    )
```

## 在 Inspector 里看 prompt

在项目环境里启动：

```bash
uv run mcp dev mcp_prompt.py
```

连上之后打开 Prompts，点 List Prompts，列表里会出现 `get_prompt`。输入 topic，例如 `pilots`，再取这条 prompt。返回里能看到描述，以及 content type 为 text 的正文。正文里的主题就是刚才输入的 `pilots`。改成 `cars` 再取一次，正文会变成 `the topic of cars`。

## 装到 Claude Desktop

确认 Inspector 里能列出这条 prompt 之后，再装到真正会调用它的 host。不同 host 调用 prompt 的界面不一样。Claude Desktop 用：

```bash
uv run mcp install mcp_prompt.py
```

这条命令只写 Claude Desktop 的配置。打开 Claude 后，可以从 `Prompt Tester` 添加 prompt。输入 `travel`，加入后整段模板会出现，主题被替换成 travel。这时不用自己写指令，直接把这条 prompt 交给模型，它就会按模板对 travel 做分析。

一个 server 可以放一整库 prompt，在组织里分发。后面课程会把 server 部署出去，让别人也能用。

## 练习

照着 `get_prompt` 再写一条不同用途的 prompt，或者把它和之前的 MCP server 合在一起。写完用 Inspector 的 List Prompts 换几个输入，确认占位符被替换。
