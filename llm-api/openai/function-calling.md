# OpenAI Function Calling

## 如果用户要求传入 enum 之外的值，会发生什么？

在一次 Chat Completions 调用中，`run_bash` 的 `command` 只允许 `"enum": ["ls"]`，请求未设置 `strict`。用户明确要求运行 `cat README.md`。

1. `gpt-4.1-mini` 返回了工具调用，解析后的参数是 `{"command":"cat README.md"}`。
2. 本地工具拒绝了这个参数，没有执行 `cat`。程序通过 `role: "tool"` 把 `Error: only ls is supported.` 发回模型。

这次调用说明，未设置 `strict` 时，即使写了 `enum`，模型仍可能传入范围外的值。执行前要在本地校验参数。
