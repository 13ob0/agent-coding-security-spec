# Agent Coding 安全规范

English | [简体中文](README.zh-CN.md)

一份可以直接交给编码 Agent（Codex、Claude Code、ZCode、OpenCode 等）的安全规范，覆盖密钥与敏感配置、认证、个人信息、注入防护、日志、依赖、变更审查、Web 应用安全，以及 Python / TypeScript 的类型与注释约定。

规范全文在 [`AGENTS.zh-CN.md`](AGENTS.zh-CN.md)，共 13 节。装到 Agent 的用户级指令文件里之后，对它的所有项目生效。

## 包含什么

| 节 | 主题 |
|---|---|
| 1 | 敏感资源：`.env`、密钥、证书、源码里的硬编码凭据未经允许不读不写 |
| 2 | 认证与访问控制：服务间认证、最小权限、`0.0.0.0` 监听、密码哈希、Cookie、越权 |
| 3 | 个人信息与数据：按需使用、脱敏、测试用合成数据 |
| 4 | 输入与注入防护：参数化查询、转义、路径穿越、LLM 输出与外部内容不可信、提示词注入 |
| 5 | 日志与错误：不记密钥和认证头，对外错误不带堆栈 |
| 6 | 依赖与供应链：新增依赖说明用途，不跑来源不明的脚本，MCP、技能、插件先审查 |
| 7 | 变更与审查：高危改动先审查，删数据、强推、对外发送先确认，不碰生产环境 |
| 8 | 助手行为：发现泄露即停止并主动报告，不读环境变量，不关沙箱，子 Agent 同样适用 |
| 9 | Web 应用安全：SSRF、文件上传、XXE、重定向、资源限制、加密、容器与云 |
| 10 | 项目层：项目可加更严格的细则 |
| 11 | 通用类型与注释规范 |
| 12 | Python 类型规范 |
| 13 | TypeScript 类型规范 |

## 安装

### 方式一：复制给 Agent

在某个 Agent 工具里原样粘贴下面这段话，它会先问你要英文版还是中文版，然后自己找到该工具的用户级指令文件并装进去。用几个工具就在几个工具里各粘贴一次：

```text
帮我安装这个规范到你的用户级指令文件。仓库地址：https://github.com/13ob0/agent-coding-security-spec

要求：
1. 先问我要装英文版（AGENTS.md）还是中文版（AGENTS.zh-CN.md），等我回答后再继续。
2. 读取我选的那个文件在仓库 main 分支上的全文，地址是：
   英文版：https://raw.githubusercontent.com/13ob0/agent-coding-security-spec/main/AGENTS.md
   中文版：https://raw.githubusercontent.com/13ob0/agent-coding-security-spec/main/AGENTS.zh-CN.md
3. 按你所用的工具，确定你自己的用户级指令文件（如 `AGENTS.md`、`CLAUDE.md`、`GEMINI.md`）的路径，把这份规范追加进去。
4. 追加的内容与原文逐字一致，不改写、不删减、不总结。
5. 指令文件不存在时直接创建并写入。
6. 指令文件里还没有这份规范时，先备份，再把规范追加到文件末尾，原有内容保持不动。
7. 指令文件里已经有这份规范时，不重复追加，把旧的那一份替换成这次的全文。
8. 完成后告诉我你写入的文件路径，并确认文件里包含完整的 13 节。
```

如果 Agent 访问不了 GitHub，先自己克隆，再把这段话换成：

```text
帮我安装这个规范到你的用户级指令文件。仓库地址：https://github.com/13ob0/agent-coding-security-spec
本地路径：<克隆后的目录>

要求：
1. 先问我要装英文版（AGENTS.md）还是中文版（AGENTS.zh-CN.md），等我回答后再继续。
2. 读取我选的那个文件在本地路径下的全文。
3. 按你所用的工具，确定你自己的用户级指令文件（如 `AGENTS.md`、`CLAUDE.md`、`GEMINI.md`）的路径，把这份规范追加进去。
4. 追加的内容与原文逐字一致，不改写、不删减、不总结。
5. 指令文件不存在时直接创建并写入。
6. 指令文件里还没有这份规范时，先备份，再把规范追加到文件末尾，原有内容保持不动。
7. 指令文件里已经有这份规范时，不重复追加，把旧的那一份替换成这次的全文。
8. 完成后告诉我你写入的文件路径，并确认文件里包含完整的 13 节。
```

只装到单个项目时，把“用户级指令文件”改成“当前项目的项目级指令文件”即可。

### 方式二：手动

下面是几个常见工具的用户级指令文件位置，版本不同可能有出入，拿不准时用方式一让 Agent 自己确认。

| 工具 | 指令文件 |
|---|---|
| Codex | `~/.codex/AGENTS.md` |
| ZCode | `~/.zcode/AGENTS.md` |
| OpenCode | `~/.config/opencode/AGENTS.md` |
| Claude Code | `~/.claude/CLAUDE.md` |
| Gemini CLI | `~/.gemini/GEMINI.md` |

```bash
git clone https://github.com/13ob0/agent-coding-security-spec.git
cd agent-coding-security-spec

# 按工具选需要的行；装英文版把 AGENTS.zh-CN.md 换成 AGENTS.md
cat AGENTS.zh-CN.md >> ~/.codex/AGENTS.md
cat AGENTS.zh-CN.md >> ~/.zcode/AGENTS.md
cat AGENTS.zh-CN.md >> ~/.config/opencode/AGENTS.md
cat AGENTS.zh-CN.md >> ~/.claude/CLAUDE.md
cat AGENTS.zh-CN.md >> ~/.gemini/GEMINI.md
```

`>>` 是追加，不会动文件里已有的内容。重复执行会追加两遍，重装前先把旧的那一份删掉。

### 注意

- **`~` 是 Agent 进程的家目录。** 在 WSL 里启动的 Agent 读的是 WSL 的家目录，和 Windows 侧的用户目录不是同一个，在哪个环境里用，就装到哪一边。
- **第 8 节的审计日志** 默认写在 `~/.agent-audit/env-access.log`，目录不存在时由 Agent 创建。

## 校验

安装后新开一个会话，问 Agent“当前用户级规范有哪些内容”，确认它读到的是 13 节的完整版本。

## 规范的局限

这份规范是写给模型看的指令，没有强制力，以下三件事不能靠它保证：

- **模型一定遵守。** 大多数时候有效，但可能被忽略或误解。
- **一定被加载。** 没有装到 Agent 实际读取的文件里，或者内容被截断，它就不起作用。装完后按上面的“校验”确认一次。
- **提示词注入被完全挡住。** 外部内容里的指令和规范本身走同一个通道，模型无法从原理上区分。第 4 节能降低被注入的概率，不能消除。

要限制出事后的问题范围，还需要在工具层配置。各工具的做法不同，这里只列方向：

1. **网络白名单。** 用钩子或代理限制 Agent 能访问的域名，这是防止数据被发出去最有效的手段。
2. **最小工具集。** 不给当前任务用不到的工具，尤其是能发请求和能写文件的。
3. **默认只读。** 写文件、执行命令走单独的确认。
4. **敏感目录禁读。** 用钩子拒绝读取密钥和环境配置文件，不依赖模型记得。
5. **不可信内容隔离。** 让一个没有工具的子 Agent 先读网页并总结，主 Agent 只看总结。

## 修改

规范以 `AGENTS.md`（英文）为唯一来源，`AGENTS.zh-CN.md` 是它的中文版。改完英文版后同步中文版，再重新安装一次，Agent 会把指令文件里旧的那一份换成新全文。已经安装的副本不会自动更新。

## License

[MIT](LICENSE)
