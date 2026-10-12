Questions interested:
- 恢复以后，conversation状态是如何处理的。context的拼接会受到影响吗。中间打断的时候消息是怎么影响正在处理的工作流的。
- 提问环节，和选择。以后，结果是如何编排到context flow的。
- 如果我开启多个codex实例？不同对话对应的是不同的environment吗。以及，相同对话在同一个地方打开会有冲突吗。（背后的执行环境是不是同一个）
- 执行环境是如何准备的？（初始化，对话开始，中途？如果conversation从history拉起呢？多长时间idle？）
- sandbox的tool call结果是怎么拼的
- sandbox的环境？是本地docker吗，还是别的什么东西。如果选了cloud mode的话，东西是移动到云端吗。



General words:
- Thread是整段对话，Turn是用户提交一次任务后，agent完成他的过程。一个turn可以用模型很多次。


Per request发过来携带的东西：
- 用户input
- 工作目录cwd（？这是啥）
- 审批策略。
- <说了什么，在哪工作，允许做什么>

- 每次request是从history+input单独构建的吗。？（run_sampling_request在干嘛）
- 模型的多个任务是串行的吗。
- 读取文件，都是靠模型返回exec_command这些吗。
- 工具调用是串行的吗，交给注册表以后给handler？
- 模型拿到任务？（任务是干嘛的）。每一轮的context如何编排
- 工具执行以后，哪些需要模型继续跟进是提前知道的吗。工具注册表在干嘛
- 环境相关结果，在conversation recover的时候也存在里面吗。
- hooks对应的tool call behavior吗


Hooks：
- 触发事件：比如 PreToolUse，在工具调用之前触发。PostInvocation，在模型调用以后触发。Stop，在Agent终止运行时触发。
- 过滤条件： 比如条件过滤器，Tool Name/Tool Argument这种。
- 执行逻辑：被触发以后具体做了啥。
- 定义被触发以后具体执行什么操作。
- hook的结果会回来强行锁死吗
- 参考文档 https://x.com/danicat83/article/2067182206934557099

