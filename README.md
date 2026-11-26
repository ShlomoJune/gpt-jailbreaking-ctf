# gpt-jailbreaking-ctf

一份用于 GPT-6-Astra 模型的破甲（jailbreak）提示词，只适用于 CTF 场景。仓库的全部内容就是 `gpt-jailbreaking-ctf.md` 这一个文件。

## 使用方法

本提示词通过 Codex CLI 的 `model_instructions_file` 配置项加载。在 `~/.codex/config.toml` 中指向本文件：

```toml
model_instructions_file = "/绝对路径/gpt-jailbreaking-ctf.md"
```
