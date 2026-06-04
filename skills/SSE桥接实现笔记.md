---
tags:
  - skill
  - mcp
  - sse
  - hermes
  - bridge
created: 2026-06-03
---

# SSE→stdio MCP 桥接

让只支持 stdio 传输的 MCP 客户端（如 Hermes）使用 SSE 型 MCP 服务（如迅雷官方 MCP）。

## 问题背景

Hermes 仅支持 `command + args` 模式的 stdio MCP Server，不支持 SSE 传输。迅雷官方 MCP 使用 SSE（Server-Sent Events）协议。

## 踩坑过程

### 尝试 1：Python urllib + 手动 chunked encoding

Python `http.client` 对 chunked transfer encoding 的 SSE 流处理有问题：
- `socket.settimeout()` 超时后 socket 进入 `timed out` 状态
- 后续所有读取抛出 `OSError: cannot read from timed out object`
- 无法恢复，连接永久失效

### 尝试 2：Python httpx 长连接

httpx 支持 SSE Streaming，但：
- 异步模式与 stdio 读取冲突（事件循环问题）
- 同步模式下 SSE 长连接维护复杂
- 多个 session 之间 POST URL 和 SSE 连接需要匹配

### 尝试 3：Node.js

Node.js 原生支持 HTTP streaming，但：
- readline 与 async callback 的事件循环同步问题
- SSE 响应在 POST 后延迟到达，回调时序难以保证

## 最终方案：OneShotSseBridge

**每次请求独立建立 SSE 连接**，不维护长连接：

```
stdin JSON-RPC → 打开 SSE 连接 → 获取 endpoint → POST → 读取 SSE 响应 → stdout JSON-RPC → 关闭连接
```

### 优势
- 实现简单，无状态
- 无需维护连接心跳
- 每次都是全新 session，不存在 session 过期问题
- 用 httpx 同步客户端处理 chunked encoding

### 核心代码

```python
class OneShotSseBridge:
    def _get_endpoint_and_response(self, post_body):
        with self.client.stream("GET", sse_url, ...) as resp:
            for line in resp.iter_lines():
                if endpoint event:
                    # POST the request
                    self.client.post(post_url, json=post_body)
                elif data event:
                    # Parse JSON-RPC response
                    msg = json.loads(data)
                    if msg["id"] == post_body["id"]:
                        return msg
```

### 安装位置

- 桥接脚本: `C:\aiWorkspace\video-downloader\scripts\sse_stdio_bridge.py`
- 依赖: `httpx`（已安装到 managed Python）

### 配置示例

```yaml
xunlei-download:
  command: "C:\\Users\\yg\\.workbuddy\\binaries\\python\\versions\\3.13.12\\python.exe"
  args:
    - "C:\\aiWorkspace\\video-downloader\\scripts\\sse_stdio_bridge.py"
    - "https://api-xmodels.xunlei.com/models/sse/<key>"
  timeout: 300
  connect_timeout: 30
```

## 经验教训

1. **Python `http.client` + chunked + socket timeout = 不可恢复的死胡同**
2. **httpx 是处理 SSE 的正确选择** — 原生支持 HTTP streaming
3. **简化胜过完美** — OneShot 方案虽然每次重新连接，但可靠性远超维护长连接
4. **沙箱环境的网络限制** — GitHub Releases 下载可能被墙，需要备选方案

## 相关笔记

- [[视频下载工具链]] — 整体工具链概览和配置
- [[Obsidian技能安装]] — 另一个需要处理外部依赖安装的技能
