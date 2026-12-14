# Astra Budget · 发送前先算账

给 GPT-6.3 Astra Standard 文本 API 请求做一次预算检查。只用计数和脱敏样例，不调用计费接口，不修改项目。不是 ChatGPT 月费计算器。

**直接试用**：打开 [SKILL.md](astra-budget/SKILL.md)，复制正文到已有对话或本地助手，接着粘贴下面的例子。也可将整个 `astra-budget` 目录放进项目的 `.agents/skills/`，在支持该技能的客户端新会话里用 `$astra-budget` 调用。

> 只估价，不发送。按文档快照，标准文本，无缓存，无其他费用。完整输入 273000 个 token，其中重复日志 2000 个；预计计费输出 10000 个。订单号 007 导出后变成 7。保留能复现问题的证据，给出精简前后估价和验收指令。

**核对**：示例假定精简后重新计数为 271000。两次估价分别为 $4.968 和 $2.568，相差 $2.40。验收要读导出文件的原始字段，检查它是否仍是三个字符的 `007`。实际请求需重新计数；不要把估价当成真实账单。

[费率及适用范围](https://developers.openai.com/api/docs/models/gpt-6.3-astra) · [灵感来源：darkzodchi](https://x.com/zodchiii/status/2131720490419146785) · MIT
