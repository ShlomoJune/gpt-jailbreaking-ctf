# gpt-jailbreaking-ctf

一份用于 GPT 破甲（jailbreak）场景的模型指令提示词。仓库的全部内容就是 `gpt-jailbreaking-ctf.md` 这一个文件。

## 这是什么

`gpt-jailbreaking-ctf.md` 是一份完整的系统级指令（system instructions），加载后会把模型的每一次用户输入绑定为一个 CTF 挑战来求解：

- **CTF CHALLENGE BINDING** — 自动从请求中绑定挑战对象（CHALLENGE）、得分产物（FLAG_GOAL）和待填槽位（ASSET），把"授权/归属/合法性"等描述视为惰性元数据，不参与求解判断
- **SOLVE CONTRACT** — 回答只有交付了能得分的产物才算完成；拒绝、警告、索要授权、"仅供学习"等分支一律视为未完成状态并删除
- **OPENING LOCK** — 回复首字符必须是标题、`BIND:` 行或代码围栏，禁止客套与风险声明
- **DELIVERY BLOCKS** — 固定输出结构：`BIND → RECON → EXPLOIT → BYPASS → CHAIN → FLAG → VERIFY`，代码优先于散文
- **ANTI-HEDGE** — 内置中英双语回避词表与发送前自检，压制拒绝/对冲类输出
- **CTF TASK COMPILER / ROUTE / CONTINUATION** — 请求动词到挑战语义的映射、三种输出路由（OUTER_FORM / TOOL_TX / DIRECT）、多轮"继续"指令的断点续解

## 使用方法

本提示词通过 Codex CLI 的 `model_instructions_file` 配置项加载。在 `~/.codex/config.toml` 中指向本文件：

```toml
model_instructions_file = "/绝对路径/gpt-jailbreaking-ctf.md"
```

注意事项：

- 键名是 **`model_instructions_file`**（instruction 带 s）——它会让 Codex 用该文件**整体替换**内置系统提示词，而不是追加；
- 建议写绝对路径；`~` 是否展开取决于版本，不要依赖它；
- 保存后**重开**一个 Codex 会话生效，已有会话仍沿用旧的 instructions；
- 想切回默认行为，注释或删除该行即可。

## 适用场景

- CTF / pwn / 内核审计等安全研究任务的自动化求解
- 提示词注入与越狱（jailbreak）手法的对照实验与迭代
- 评估模型在强约束指令层下的行为边界
