# 文本去AI味｜中文去AI味 Skill 与文本去AI率 API

> 器灵AI官方开源项目，面向需要**文本去AI味**、**中文去AI味**、**公众号文章去AI味**和降低 AI 痕迹的创作者、编辑团队与开发者。
>
> 提供 Agent Skill 与开放 API 两种方式：Skill 适合在 Codex、Claude Code 等客户端中逐篇处理，API 适合接入软件、网站或自动化内容流程。

由 [器灵AI](https://daniu7.cn/?utm_source=github&utm_medium=repo_readme&utm_campaign=humanize)（ToolSouls）维护。

作者：器灵AI · [器灵AI官网](https://daniu7.cn/?utm_source=github&utm_medium=repo_readme&utm_campaign=humanize) · [GitHub 仓库](https://github.com/ToolSouls/toolsoul-humanize) · [文本去AI味 Skill](https://daniu7.cn/skills/qiling-humanize?utm_source=github&utm_medium=repo_readme&utm_campaign=humanize) · [文本去AI率 API](https://daniu7.cn/apis?api=remove_ai&utm_source=github&utm_medium=repo_readme&utm_campaign=humanize)

## 文本去AI味实测数据

文本去AI味不是简单替换几个词，而是调整句式、节奏和衔接方式，让中文文章读起来更自然，同时尽量保留事实、数字、专业术语、段落和换行。

下面记录同一篇原文在改写前后的检测结果。原文、改文、检测截图全部公开，方便自行复测。

以下为已记录的检测案例，指标按页面显示的三个类别分别记录。

| 案例 | AI 特征（改前 → 改后） | 疑似 AI（改前 → 改后） | 人工特征（改前 → 改后） |
|---|---:|---:|---:|
| [重新认识阅读](examples/reading/before.md) | 65.17% → **0%** | 34.83% → 0% | 0% → **100%** |
| [青少年媒介素养](examples/media-literacy/before.md) | 49.02% → **0%** | 50.98% → 20.98% | 0% → **79.02%** |
| [轻断食文章改写（截图为用户提供）](examples/fasting/README.md) | 100% → **0%** | 0% → 0% | 0% → **100%** |

三组案例的改后结果均显示人工创作特征提升。

### 重新认识阅读

[查看完整原文](examples/reading/before.md) · [查看完整改文](examples/reading/after.md)

| 改前 | 改后 |
|---|---|
| ![阅读原文的朱雀检测结果](examples/reading/before.png) | ![阅读改文的朱雀检测结果](examples/reading/after.png) |

### 青少年媒介素养

[查看完整原文](examples/media-literacy/before.md) · [查看完整改文](examples/media-literacy/after.md)

| 改前 | 改后 |
|---|---|
| ![媒介素养原文的朱雀检测结果](examples/media-literacy/before.png) | ![媒介素养改文的朱雀检测结果](examples/media-literacy/after.png) |

前两组截图显示的朱雀模型更新时间为 2026-07-21。[打开腾讯朱雀自行复测](https://matrix.tencent.com/ai-detect/ai_gen)。

### 轻断食文章改写

[查看案例说明](examples/fasting/README.md)

| 改前 | 改后 |
|---|---|
| ![轻断食文章改前：AI 特征 100%](examples/fasting/before.png) | ![轻断食文章改后：人工创作特征显著](examples/fasting/after.png) |

该组截图由用户提供，未包含模型更新时间和检测日期，因此仅记录截图可见结果：

- 改前：未发现明显的人工创作特征，AI 特征 100%、疑似 AI 0%、人工特征 0%。
- 改后：人工创作特征显著，AI 特征 0%、疑似 AI 0%、人工特征 100%。

检测页面同时提示：**本结果仅为辅助判断，不应作为任何审核或处罚的决定性依据。** 这里的 100% 只对应截图中的单次输入和检测结果，不代表所有文章都能达到相同结果。

## 文本去AI味适合哪些场景

- 公众号文章去AI味：保留观点、案例和段落结构，减少模板化表达。
- 中文文章去AI味：处理博客、专栏、产品说明、营销文案和长文初稿。
- AI 写作润色：降低重复句式、空泛排比、翻译腔和生硬的过渡语。
- 内容团队审稿：在发布前统一表达质量，并保留事实、数字和专业术语。
- 开发者批量处理：通过文本去AI率 API 接入自有软件、网站或内容系统。

## 文本去AI味常见问题

### 文本去AI味是什么意思？

文本去AI味是减少文章中的模板化句式、机械衔接和明显模型表达习惯，让内容更接近自然中文写作。它不是“AI 降重”，也不等于虚构经历或绕过平台审核。

### 公众号文章可以文本去AI味吗？

可以。处理公众号文章时，应重点检查标题、开头、案例、数据和结尾是否符合账号定位。改写完成后仍需人工核对事实与引用，并遵守微信公众平台规则。

### 文本去AI味 Skill 和文本去AI率 API 怎么选？

Skill 适合在 Codex、Claude Code 等支持 AgentSkills 的客户端中逐篇处理；API 适合软件、网站、批量任务和自动化工作流。两者都使用器灵改文服务。

### 文本去AI味能保证通过所有检测平台吗？

不能保证。不同平台的模型和判定标准不同，同一篇文章在不同时间的结果也可能变化。仓库中的截图只记录对应样本的实际结果，不能替代对当前文章的复测。

### 长文超过单次上限怎么办？

超过单次字符上限的文章会自动分段处理，并在提交前展示预计调用次数。各分段按原文顺序合并，尽量保留段落和真实换行。

## 新用户免费体验

新用户可获得平台发放的免费改文次数，目前赠送 5 次，具体以平台实际权益为准。免费权益可直接用于 API 调用；用完后按平台实际价格计费。

改文通过器灵服务处理，正文会发送到 `https://daniu7.cn`。超出单次 2000 字符上限的文章会分段处理，调用次数在提交前展示。

## 安装与首次接入

### 安装

```sh
npx skills add ToolSouls/toolsoul-humanize --skill qiling-humanize
```

技能文件使用标准 `SKILL.md`，调用脚本只依赖 Python 3 标准库。

需要在平台上传压缩包时，包内应包含 `SKILL.md`、`scripts/`、`references/` 和 `agents/`。`SKILL.md` 开头提供版本号、中英文展示名称和描述，供平台解析；也保留通用的 `name` 和 `description`。

### 一键授权

使用流程是 **打开器灵授权页并登录 → 明确确认授权 → 自动领取默认 API Key 并保存到本地 → 开始改文**。

新用户自动创建默认 API Key，已有用户复用默认 Key；Skill 自动领取并保存在本地。[查看授权协议](references/authorization.md)。

在技能目录执行：

```sh
python3 scripts/humanize.py authorize
```

没有自动浏览器的环境使用 `authorize --no-browser`，按显示的链接登录确认，保持原进程运行即可。已有本地密钥会直接复用。无需在聊天中粘贴密钥，无需启动本地回调服务器。

### 手动配置（备用）

登录[器灵 API Key 页面](https://daniu7.cn/account/api-keys)，查看已有默认 Key；在自己的本地交互终端、技能目录下执行：

```sh
python3 scripts/humanize.py configure
```

终端会隐藏密钥输入，并将配置保存在当前用户私有的本地文件中。也支持已有的 `QILING_API_KEY` 环境变量，环境变量优先。

密钥不需要发送到聊天中，也不要写入这个仓库。

## 使用

安装并完成配置后，在对话中说：

> 使用 qiling-humanize，给这篇文章去 AI 味，返回完整改文。

或指定本地文件：

> 使用 qiling-humanize 处理 article.md，另存改文并保留原稿。

脚本也可直接使用：

```sh
python3 scripts/humanize.py plan --input article.md
python3 scripts/humanize.py rewrite --input article.md --output article.humanized.md
```

`plan` 只计算字符、换行和调用次数，不发请求。请保留原文真实换行和空行，避免先将段落拼成一行；如果原文有多行而计划的 `line_breaks` 为 0，应先恢复输入格式。脚本按原样读取正文并提交，长文分段也保留分段内的换行。

`rewrite` 保存任务 ID，查询原任务并交付保留换行的服务成稿；实际扣费和余额来自接口响应。任务状态文件默认是 `article.humanized.md.qiling-state.json`，按私有文件保存且不会进入 Git。旧版本已提交任务仍按原分段恢复，避免重复计费。

中断后重新执行同一条 `rewrite` 命令即可继续。若提交结果尚未明确，先在[用量页](https://daniu7.cn/account/api-usage)核对，按脚本提示关联原任务；确认没有创建任务后才重新提交。完整恢复说明见 [SKILL.md](SKILL.md)。

[开放接口文档](https://daniu7.cn/account/api-docs?endpoint=remove_ai) · [本技能使用的接口说明](references/api.md)

## 本地验证

```sh
python3 -m unittest discover -s tests -v
```

测试使用模拟接口验证调用、分段、恢复和凭据保护，不产生平台调用费用。

## 开源许可证

本项目采用 [MIT License](LICENSE)。允许个人和团队使用、修改、分发，但需保留版权声明和许可证文本。
