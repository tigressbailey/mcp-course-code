# 调试 remote MCP

`stream_tester.py` 末尾用 `mcp.run(transport="streamable-http")` 把服务器暴露成 HTTP。默认地址是 `http://127.0.0.1:8000/mcp`。

本地 stdio 服务器由客户端直接拉起。remote 服务器自己先听在一个 URL 上，客户端再连过去。调试时要分清这两件事。

## 为什么 `mcp dev` 选不了 HTTP

`mcp dev stream_tester.py` 打开的就是 MCP Inspector，但它实际执行的是：

```bash
npx @modelcontextprotocol/inspector uv run --with mcp mcp run stream_tester.py
```

后面那段命令被 Inspector 当成一个现成的 stdio 服务器。页面会显示 Read-only session，传输方式锁在 STDIO，不能改成 HTTP。

这版 `mcp` CLI 里：

- `mcp dev` 没有传输参数，始终是 Inspector 加 stdio。
- `mcp run -t` 的帮助文档只写了 `stdio` 和 `sse`。它只启动服务器，不打开 Inspector。传入 `streamable-http` 时，CLI 会把这个字符串交给 `FastMCP.run()`。

`mcp run` 是导入服务器对象再调用 `run()`，不会执行文件末尾的 `if __name__` 块。所以不带 `-t` 时，即使源码里写了 `streamable-http`，跑起来仍是 stdio。

## 用 Inspector 连 HTTP

1. 停掉正在跑的 `mcp dev`。
2. 启动 HTTP 服务器：

```bash
uv run mcp run -t streamable-http stream_tester.py
```

也可以用 `uv run stream_tester.py`。这条会走到 `if __name__`，效果同样是 `streamable-http`。

3. 另开一个终端，只打开 Inspector，后面不要跟服务器命令：

```bash
npx @modelcontextprotocol/inspector
```

4. 在 Inspector 里把传输选成 Streamable HTTP，地址填 `http://127.0.0.1:8000/mcp`，然后连接。
5. 打开 Tools，调用 `get_random_name`。服务器日志里会出现 `CallToolRequest`，以及 `POST /mcp` 返回 200。

启动时如果看到 `/.well-known/oauth-protected-resource` 这些地址返回 404，这是客户端在探测登录信息。这个服务器没有做 OAuth，404 不影响后面的工具调用。

## 接到 Grok Build

Grok Build 的 `mcp.json` 里，stdio 服务器写的是启动命令。remote 服务器写的是它的 URL。当前这个本地 HTTP 服务器通过 `mcp-remote` 接入：

```json
"remote-example-random-name": {
  "command": "npx",
  "args": [
    "mcp-remote",
    "http://127.0.0.1:8000/mcp"
  ]
}
```

这段配置放在 `~/.cursor/mcp.json` 的 `mcpServers` 里。保存后到 Customize 里打开这个服务器。HTTP 服务器必须保持运行，Grok Build 才能连上。

连上之后，在聊天里让它调用 `get_random_name`。返回一个默认名单里的名字，就说明 remote 这条链路是通的。
