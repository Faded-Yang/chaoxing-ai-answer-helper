# 超星学习通 · 知到智慧树 网课小助手（DeepSeek AI 答题版）

<div align="center">
  <img alt="Tests: verify workflow" src="https://github.com/Faded-Yang/chaoxing-ai-answer-helper/actions/workflows/verify.yml/badge.svg">
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-green">
  <img alt="Version: 9.9.9 (ai.1)" src="https://img.shields.io/badge/Version-9.9.9%20(ai.1)-blue">
  <img alt="Language: JavaScript" src="https://img.shields.io/badge/Language-JavaScript-f7df1e">
  <img alt="Upstream: isMobile (MIT)" src="https://img.shields.io/badge/Upstream-isMobile%20(MIT)-8a2be2">
</div>

> **这是基于上游项目的衍生改造版，不是原创。** 上游是 [isMobile](https://scriptcat.org/zh-CN/script-show-page/711) 的「超星学习通｜知到智慧树--网课小助手」（MIT）。视频播放、任务点跳转、各平台适配都来自上游；本仓库做的是「**用大模型替代付费题库**」和「**让模型按这门课的口径答题**」。

> [!CAUTION]
> **仅供学习与研究，请在 24 小时内删除；使用后果由使用者自负。** 自动答题可能违反学校学术规范与平台条款；如果你是本课程的教师、助教或考评人员，请不要使用。AI 会答错，脚本不保证答案正确、服务可用或不被平台检测。完整声明见[免责声明](#免责声明)。

**一键安装**（改完别忘在脚本管理器里关闭该脚本的「检查更新」）：

```text
https://raw.githubusercontent.com/Faded-Yang/chaoxing-ai-answer-helper/main/chaoxing-zhihuishu-ai.user.js
```

- 脚本版本：`9.9.9`（`@version` 故意固定，且不声明 `@updateURL` / `@downloadURL`，避免被上游版本覆盖）；发布说明标题为 `v9.9.9-ai.1`。
- 上游基线：`reference/upstream-0.2.3.user.js`（0.2.3，MIT，仅用于对照 diff）。
- 许可证：[MIT](LICENSE)（同时保留 Faded-Yang 与上游作者 isMobile 的版权声明）。

## 目录

- [项目简介](#项目简介)
- [功能特性](#功能特性)
- [安装](#安装)
- [配置与接口参考](#配置与接口参考)
- [联网搜索配置](#联网搜索配置)
- [使用流程](#使用流程)
- [答题策略与实测归因](#答题策略与实测归因)
- [隐私与数据发送](#隐私与数据发送)
- [自测与 CI](#自测与-ci)
- [仓库结构](#仓库结构)
- [已知限制与待办](#已知限制与待办)
- [变更记录](#变更记录)
- [贡献指南](#贡献指南)
- [许可证与致谢](#许可证与致谢)
- [免责声明](#免责声明)

---

## 项目简介

本仓库是一个**用户脚本（userscript）**：在超星学习通 / 知到智慧树的章节、作业、考试等页面注入一个面板。脚本保留上游的自动播放、任务点跳转、取题与填答骨架，把「查题库」替换为**调用你自己的大模型 API**（默认 DeepSeek 官方接口，也支持任意 OpenAI 兼容接口），并可选接入联网搜索作为参考资料。

| 项 | 值 |
|---|---|
| 需要安装的文件 | [`chaoxing-zhihuishu-ai.user.js`](chaoxing-zhihuishu-ai.user.js)（8,370 行、331,993 字节，含打包后的上游与 UI 代码） |
| 脚本管理器 | ScriptCat（脚本猫）或 Tampermonkey |
| 上游基线 | isMobile 0.2.3（MIT） |
| 支持平台 | 超星学习通（功能基本完成）；知到智慧树（只支持答题，与上游一致） |
| 版本 | `@version 9.9.9`；发布说明 `v9.9.9-ai.1` |
| 许可证 | MIT |
| 测试 | GitHub Actions `verify` workflow（语法 + 30 项 AI 补丁断言 + 归因夹具 + 敏感扫描） |
| 构建系统 | 无 `package.json` / 无构建脚本；`.user.js` 是直接分发与修改的单文件产物 |

> [!IMPORTANT]
> **关于「Fork」**：本仓库代码与许可证明确来源于上游 isMobile 的 MIT 项目，属于衍生改造版（通常称 Fork）。GitHub 仓库元数据没有把它标记为 fork 网络关系（`fork: false`），但这不改变其衍生属性，也不代表原创；上游署名与 MIT 许可必须保留。详见[许可证与致谢](#许可证与致谢)。

---

## 功能特性

| 能力 | 来自 | 说明 |
|---|---|---|
| 视频自动播放 / 任务点跳转 / 自动下一章 | 上游 | 原版功能 |
| 章节测试、作业、考试自动作答 | 上游 | 原版骨架（取题、填答案、提交） |
| **DeepSeek AI 答题** | 本改造 | 在「答题」标签页填自己的 API Key；题库变可选兜底，不再必须买卡密；也支持任意 OpenAI 兼容接口 |
| **模型列表按接口拉取 + 旧模型名迁移** | 本改造 | 预置 `deepseek-flash` / `deepseek-v4-pro`；「拉取模型」从你的接口 `/models` 取真实列表；`deepseek-chat` 等旧名自动迁移到默认模型 |
| **课程 / 章节上下文** | 本改造 | 从 `.mark_title`、章节目录、父窗口标题尽量取「课程 / 章节 / 作业」标题，拼成一行发给模型，按本讲口径作答；取不到不乱加 |
| **多选保守策略** | 本改造 | 漏选按比例给分、错选整题 0 分 → 只交有把握的项、禁止全选 |
| **可选联网搜索** | 本改造 | Tavily / Bing / SearXNG / 自定义，三档触发；结果作为「参考资料」附在提示词后 |
| **一键开始** | 本改造 | 进页面不自动跑，点面板顶部「开始」才执行；可设 `autoStart: true` 恢复旧行为 |
| 思考链控制 / 自动思考 / 综合大题拆分 / 答案缓存 / 用量统计 / 图片题 / 题库兜底 | 本改造 | 见[配置与接口参考](#配置与接口参考) |

---

## 安装

1. 安装一个用户脚本管理器：[ScriptCat（脚本猫）](https://scriptcat.org/) 或 [Tampermonkey](https://www.tampermonkey.net/)
2. 安装脚本，任选其一：
   - 用上面的**一键安装**链接（raw 地址）；
   - 到 [Releases](https://github.com/Faded-Yang/chaoxing-ai-answer-helper/releases) 下载 `.user.js` 附件手动导入（若该版本已发布附件）；
   - 直接下载仓库根目录的 [`chaoxing-zhihuishu-ai.user.js`](chaoxing-zhihuishu-ai.user.js) 导入。
3. **在该脚本的设置里关闭「检查更新」**（`@version` 固定 `9.9.9` 且未声明更新地址，但关掉更保险，避免被上游版本覆盖）。
4. 打开超星 / 智慧树的答题页面 → 面板的「答题」标签页 → 填入你自己的 API Key（占位符：`<YOUR_API_KEY>`）→ 点「拉取模型」选一个可用模型 → 点面板顶部的「开始」。

> [!NOTE]
> 脚本通过 `@require` / `@resource` 从 CDN（`lib.baomitu.com` 等）加载 Vue、Element Plus、Pinia、RxJS、md5 等前端库与字体表，**首次使用需要这些地址可达**；它们是上游脚手架的一部分。如果页面不出现面板，先检查网络与脚本管理器是否拦截了这些资源。

> [!WARNING]
> 不要使用他人的 API Key，也不要把自己的 Key 写入脚本源码、截图或 issue。Key 只保存在你的脚本管理器本地存储中，由脚本直接发送到你填写的接口地址。

---

## 配置与接口参考

### AI 答题配置

配置保存在脚本管理器的本地存储中；旧配置会自动补齐新增字段（`migrateAiConfig`）。下表默认值均来自脚本内 `aiConfig` 默认对象与迁移函数。

| 配置项（内部键） | 默认值 | 说明 |
|---|---|---|
| AI 答题开关 `enabled` | `true` | 关闭后只走题库（上游逻辑） |
| API Key `apiKey` | 空 | 填 `<YOUR_API_KEY>`（DeepSeek 或任意 OpenAI 兼容接口的 Key）；只存本机 |
| 接口地址 `baseUrl` | `https://api.deepseek.com` | 用中转就填中转地址；脚本会拼接 `/chat/completions` 与 `/models` |
| 模型 `model` | `deepseek-flash` | 预置 `deepseek-flash`、`deepseek-v4-pro`；可点「拉取模型」从你的接口取真实列表 |
| 模型列表 `models` / `modelsFrom` / `modelsVersion` | `["deepseek-flash","deepseek-v4-pro"]` / 空 / `2` | 上次拉取的模型列表、来源与结构版本；旧配置会自动刷新 |
| 思考链 `thinking` | `off` | `off` / `low` / `high`；思考模式按输出 token 计费 |
| 自动思考 `autoThinking` | `true` | 计算类选择题 + 填空 / 简答 / 综合题自动加低档思考链（更准、稍贵） |
| 综合大题拆分 `splitBigFill` | `true` | 按小问分别提问，准确率更高，但请求数增加 |
| 图片题发给 AI `vision` | `false` | 只有 `deepseek-flash` 支持图片；每张图最多约 1024 token、最多 2 张 |
| 图片低清 `visionLowDetail` | `false` | 低清模式 512×512，约省 6 倍图片 token；字小的图可能看不清 |
| 题库兜底 `fallbackToBank` | `true` | AI 失败且配置了题库 token 时才查题库；题库 Key 留空时自动跳过 |
| 联网搜索 `searchProvider` | `off` | `off` / `tavily` / `bing` / `searxng` / `custom` |
| 搜索时机 `searchTrigger` | `choice` | `choice`（选择 / 判断先搜，默认）/ `miss`（AI 没答出来才搜）/ `always`（所有题都先搜） |
| 搜索 Key `searchKey` | 空 | Tavily 的 `tvly-` 开头 Key，或 Bing v7 订阅密钥（占位符 `<YOUR_SEARCH_KEY>`） |
| 搜索端点 `searchEndpoint` | 空 | SearXNG 实例根地址（如 `https://searx.be`）或自定义完整 URL 模板（`{q}` 表示关键词） |
| 搜索条数 `searchMaxResults` | `3` | 实际限制在 1–5 之间 |
| 一键开始 `autoStart` | `false` | `false` = 进页面需自己点「开始」；`true` 恢复「进页面自动跑」 |
| 题库 Key（上游 `queryApis[0].token`） | 空 | 上游题库兜底配置；留空即不查题库 |

**旧模型名迁移**：`AI_RETIRED_MODELS` 包含 `deepseek-chat`、`deepseek-reasoner`、`deepseek-v3`、`deepseek-v4-flash`、`deepseek-v4-flash-vision-exp`，读到这些旧配置名时会迁移到 `deepseek-flash`。因此不要依赖旧模型名；以「拉取模型」返回的真实列表为准。

### AI 接口约定

脚本按 **OpenAI 兼容**的 Chat Completions 协议调用你填写的接口（默认 DeepSeek）：

| 用途 | 请求 | 说明 |
|---|---|---|
| 答题 | `POST {baseUrl}/chat/completions` | Header `Authorization: Bearer <YOUR_API_KEY>`；JSON 请求体；超时 60 秒；模型需返回可解析的 JSON 答案（如 `{"answer":["A","C"]}`） |
| 拉取模型 | `GET {baseUrl}/models` | 同样带 Bearer；用于「拉取模型」；超时 20 秒 |
| 搜索结果 | 见[联网搜索配置](#联网搜索配置) | 仅在开启联网搜索时由脚本请求所选服务 |

**失败与降级**（来自 `getAnswerFromAi` 等实现）：

- 4xx 且疑似模型名不被支持 → 拉一次真实模型列表，换成可用模型重试一次。
- 4xx（中转不认识 `thinking` / `response_format` / 图片）→ 去掉这些可选参数再试一次；图片会被退回纯文字作答并提示。
- 思考模式把输出 token 烧完、只返回思考过程 → 自动关掉思考重答一次。
- 答案里出现「第 N 空 / 无法确定」等占位符 → 用更严格的要求重问一次（仅一次）。
- AI 仍失败 → 若配置了题库 token 且 `fallbackToBank` 开启，则题库兜底；否则返回失败。联网搜索无 Key、网络失败或无结果一律静默跳过，不阻塞答题。

> [!NOTE]
> 脚本用法与请求体按 DeepSeek 官方文档及 OpenAI 兼容接口编写，但不同中转服务对 `thinking`、`response_format`、图片与 JSON 输出的支持不同；不支持的接口会触发上述降级，极端情况下会失败。仓库不含真实 API Key，也不代管任何中转服务。

---

## 联网搜索配置

联网搜索**默认关闭**。在「答题」标签页的联网搜索控件中选择服务并填写对应凭据；搜索到的资料只作为「参考资料」附在提示词后，并明确声明**与课程口径冲突时以课程为准**。

| 服务（`searchProvider`） | 需要填 | 请求方式 / 说明 |
|---|---|---|
| **Tavily**（`tavily`） | Key（`tvly-` 开头） | `POST https://api.tavily.com/search`，`api_key` 放在 JSON body，`search_depth: "basic"`、`include_answer: false`、`max_results=limit`；AI 专用搜索，结果较干净，官网有免费额度 |
| **Bing**（`bing`） | Azure Bing Search v7 订阅密钥 | `GET https://api.bing.microsoft.com/v7.0/search?count=<limit>&mkt=zh-CN&q=...`，密钥放 `Ocp-Apim-Subscription-Key` 请求头；质量稳定 |
| **SearXNG**（`searxng`） | 实例根地址（如 `https://searx.be`） | 请求 `{endpoint}/search?format=json&language=zh-CN&q=...`；**该实例须允许 JSON 输出**；免费 / 可自建 |
| **自定义**（`custom`） | 完整 URL 模板，`{q}` 表示关键词 | 无 `{q}` 时直接把关键词拼到末尾；返回 JSON 含 `results` / `items` / `data` / `webPages.value` / `organic` 任一数组即可 |

**触发时机**（`searchTrigger`）：

| 取值 | 行为 |
|---|---|
| `choice`（默认） | 仅单选题 / 多选题 / 判断题先搜；填空 / 简答 / 综合题不搜（`getAnswer` 中第二段 `miss` 回退只在 `searchTrigger === 'miss'` 时生效） |
| `miss` | 先不搜；AI 没答出来才搜 |
| `always` | 所有题都先搜 |

**搜索实现细节**（来自源码）：

- 搜索词 = 本讲口径关键词（课程上下文，≤40 字）+ 题干（≤100 字，**不含选项**）。
- 结果摘要截断到 220 字以内，条数取 `searchMaxResults`（1–5，默认 3）。
- 参考资料以「以下是联网搜索到的参考资料（来自网络，可能不准；与课程/教材口径冲突时以课程口径为准…）」的格式追加到**最后一条 user 消息**。
- 结果缓存与答案缓存纳入课程上下文；同一页只计算一次上下文。
- 任何失败（无 Key / 网络错误 / 非 2xx / 无结果 / 解析失败）均静默返回空，不抛错、不卡住答题。

> [!WARNING]
> 脚本 header 声明了 `@connect *`（上游已有），自定义端点依赖它；脚本管理器会因此允许脚本向任意域名发请求。不放心自定义搜索 / 中转时，请只用官方域名或自行收紧脚本 header 后重新导入。

---

## 使用流程

```text
进入章节 / 作业 / 考试页
  → 面板出现，顶部显示「开始」按钮（默认不自动执行）
  → 点「开始」
  → 「答题」标签页实时显示每题：题目 / 状态 / 答案 / 用量
  → 作业按正确率阈值决定提交还是暂存；考试按设置自动切换下一题
```

- 默认 **`autoStart: false`**：`executeLogicByUrl()` 已改为 `prepareLogic()` + 「开始」按钮（`startNow`）；想恢复旧行为可在配置里把 `autoStart` 设为 `true`。
- 作业的「正确率达到多少自动提交」（默认 85）与考试的「是否自动切换」（默认开）等属于上游原有设置，位于面板设置中。
- 脚本面板会显示本次会话的 AI 用量：题数、输入 / 输出 token、缓存命中率与按官方价格表的费用估算（仅保存在内存中，刷新 / 关闭后清零；未收录价格的模型显示「未估算」）。
- 题目被页面锁定后需点「修改 / 重做」才能重写（与上游一致）。
- 智慧树只支持答题（与上游一致）。
- **视频播放中弹出的题目目前不会自动作答**：本改造版尚未同步上游后续版本的视频弹题能力，遇到视频卡在弹题时需手动作答（见[已知限制与待办](#已知限制与待办)）。

---

## 答题策略与实测归因

一份文科小测（28 题 / 满分 100）实得 **73.5**。作者逐题抽取后归因如下（该数据是仓库记录的一次实测，仓库不含该套题目的原始内容，无法在仓库内复现该分数）：

| 题型 | 题数 / 分值 | 得分 | 失分原因 |
|---|---|---|---|
| 单选 | 15 / 45 | 36 | 3 题错在「通识上更顺口、但不是本讲口径」的干扰项 |
| 多选 | 8 / 40 | 22.5 | 2 题全选判 0 分、3 题漏选只拿半分（**丢 17.5 分，最大失分源**） |
| 判断 | 5 / 15 | 15 | 全对（通道正常） |

三条结论直接变成改动：

1. **多选题不是「会不会」，是策略错。** 漏选按比例给分、错选整题 0 分，而原提示词写的是「请给出全部正确选项」—— 正好把人往最亏的方向推。
2. **文科干扰项来自讲义口径。** 题干和选项基本照抄课件，模型得先知道「这一讲讲什么」。
3. **判断 / 填空通道没问题**，不用动。

对应实现（可在源码中搜索以下符号核对）：

| 改动 | 源码位置 / 关键行为 |
|---|---|
| 多选题保守策略 | `AI_KIND_RULES.multi.extra` 改为逐项判断 +「宁可少选」+ 错选整题 0 分 + 禁止全选；system 提示补充多选题评分规则与人文社科「讲义口径优先」 |
| 课程 / 章节上下文 | `collectCourseContext()` 取 `.mark_title`、章节目录、父窗口标题（按文档缓存）；`withCourseContext()` 顶到 user 消息最前；注入点在 `buildAiMessages()`，覆盖作业、考试、章节测试、智慧树答题 |
| 可选联网搜索 | `AI_SEARCH_PROVIDERS` / `webSearch()` / `collectSearchHint()`；触发逻辑在 `getAnswer()` 的 `preSearch` 与 `miss` 分支 |
| 一键开始 | `prepareLogic` + `startNow` + `.start-bar`；不再存在 `executeLogicByUrl(url2);` 调用 |

> [!NOTE]
> 仓库不含任何真实题目、答案或课程内容；[`tools/analyze-work-result.cjs`](tools/analyze-work-result.cjs) 是为此写的归因工具，**只读你本地的保存副本**，不上传任何内容；[`tools/fixtures/sample-work-result.html`](tools/fixtures/sample-work-result.html) 是虚构夹具（6 题 / 满分 30 / 得 16）。你可以用它分析自己的作业结果页副本。

---

## 隐私与数据发送

**AI 改造部分**

- **API Key 只存本机**（脚本管理器本地存储），只由脚本自己发往你填写的 `baseUrl`；搜索 Key 只发往你所选搜索服务的端点。
- 发往 AI 接口的内容：题干、选项、题型、本页的作业 / 章节标题（作为口径上下文）；开启联网搜索时再加搜索到的公开资料摘要；开启图片题时再加题目图片（最多 2 张）。
- 本改造不设置代理中转、不做统计上报；用量统计只保存在当前页面内存中。
- 发往搜索服务的内容：搜索词（课程主题 + 题干，不含选项）。

**上游保留的行为（非本改造新增，使用者应知悉）**

- 脚本通过 `@require` / `@resource` 从 `lib.baomitu.com` 等 CDN 加载前端库与样式，并从 `www.forestpolice.org` 加载字体映射资源（`@resource ttf`）。
- 面板加载时会请求上游公告接口 `https://api.tikuhai.com/def/notice?<脚本作者与版本参数>`，请求头带上当前页面 `referer`、页面里取得的 `uid`（`window.uid` 或 UID / _uid cookie）与时间戳 `t`（见 `getNotice` / `createApiHeaders` / `withScriptInfoParams`）。
- 上游保留可选题库能力：默认 `queryApis[0]` 指向 `http://api.tikuhai.com`，题库 Key 为空时跳过；配置后会把题目发往该题库服务。
- 脚本 header 保留上游的 `@connect *` 以及 `api.tikuhai.com`、`cx.icodef.com`、`62.234.36.191` 等域名，并带有上游的 `@antifeature ads` / `@antifeature payment` 标注（历史遗留，不代表本改造收费或投放广告）。
- 如果介意这些上游请求，请自行审计脚本或移除公告 / 题库相关代码后再使用；本仓库不对上游服务的可用性与隐私实践负责。

---

## 自测与 CI

### 本地自测（四步）

```bash
node --check chaoxing-zhihuishu-ai.user.js        # ① 语法
node tools/verify-ai-patch.cjs                     # ② 30 项断言：从真实源码切片验证 AI 补丁
node tools/analyze-work-result.cjs tools/fixtures/sample-work-result.html   # ③ 归因工具（夹具应为 6 题 / 30 分 / 得 16）
node tools/publish-scan.cjs                        # ④ 发布前敏感信息扫描
```

**本次在仓库快照上的实跑结果（2027-01-02，Node.js v24.21.0）**：

| 步骤 | 结果 |
|---|---|
| ① `node --check` | ✅ 退出码 0 |
| ② `verify-ai-patch.cjs` | ✅ **30 / 30 通过**（A 提示词 5 项；B 课程上下文 7 项；C 联网搜索 10 项；D 一键开始 / 配置默认值 8 项） |
| ③ 归因工具 | ✅ 输出「解析：6 题，满分 30，累计得分 16」；失分题明细与结论建议正常生成 |
| ④ `publish-scan.cjs` | ✅ 默认扫描的 7 个文件全部「无敏感模式命中」，退出码 0 |

> `verify-ai-patch.cjs` 从 `.user.js` 中切出真实源码片段（课程上下文、联网搜索、配置默认值等），用 stub 在 Node 中执行断言，用于防止「改了没生效」和「改回去」。它**不替代**浏览器 / 真实平台端到端测试。`publish-scan.cjs` 是基于正则的模式扫描（Key 前缀、私钥块、疑似密钥赋值、手机号、长数字串、邮箱、身份证等），命中时退出码 2；「全部干净」不等于绝对没有泄露，发布前仍需人工检查。

### GitHub Actions

| 工作流 | 触发 | 内容 |
|---|---|---|
| [`verify.yml`](.github/workflows/verify.yml) | push 到 `main`、Pull Request、手动 `workflow_dispatch` | `ubuntu-latest` + Node 20；依次运行语法检查、30 项 AI 补丁断言、归因夹具（grep 校验「解析：6 题，满分 30，累计得分 16」）、发布前敏感扫描 |
| [`release.yml`](.github/workflows/release.yml) | 推送 `v*` 标签、手动 `workflow_dispatch` | 创建或更新对应 GitHub Release，上传 `chaoxing-zhihuishu-ai.user.js` 附件（说明来自 `docs/RELEASE-NOTES.md`）；并尝试同步仓库 topics（`continue-on-error`，失败不影响发布） |

- 徽章指向 `verify.yml`；若 Actions 被禁用或网络不可达，徽章可能不刷新，请以实际运行结果为准。
- 归因工具支持 `--json out.json` 输出机器可读结果；详细用法见脚本头部注释。

---

## 仓库结构

```text
chaoxing-zhihuishu-ai.user.js    # 改好的脚本本体（唯一需要安装的文件；含打包后的上游与 UI 代码）
reference/
  README.md                      # 上游基线快照说明与版权
  upstream-0.2.3.user.js         # 上游基线快照（0.2.3，MIT，仅用于对照 diff，不要安装）
tools/
  verify-ai-patch.cjs            # AI 补丁回归断言（30 项，切真实源码片段跑）
  analyze-work-result.cjs        # 作业结果归因（题型得分 / 失分明细 / 结论建议）
  publish-scan.cjs               # 发布前敏感信息扫描
  push-via-api.cjs               # github.com 不通时用 api.github.com 上传（需 token 环境变量）
  publish-release.cjs            # 设 topics + 建 Release + 传附件（需 token 环境变量）
  fixtures/sample-work-result.html   # 合成夹具（虚构题目，6 题 / 30 分 / 得 16）
docs/
  RELEASE-NOTES.md               # Release 说明（v9.9.9-ai.1）
.github/
  workflows/verify.yml           # CI：语法 + 30 项断言 + 归因夹具 + 敏感扫描
  workflows/release.yml          # tag 发布 workflow
  ISSUE_TEMPLATE/                # 问题反馈模板
CHANGELOG.md                     # 2026-10-29 AI 答题效果专项变更记录
LICENSE                          # MIT（Faded-Yang + isMobile）
README.md
```

> `tools/push-via-api.cjs` 与 `tools/publish-release.cjs` 需要 GitHub token 环境变量，仅用于维护者发布；日常使用与自测不需要，也不要在 issue 中粘贴 token。

---

## 已知限制与待办

- **AI 会答错**，尤其细节题与「哪个表述最贴合本讲」；课程上下文能改善但治不了根。脚本**不保证**答案正确、作业 / 考试分数、服务持续可用或不被平台检测。
- **尚未同步上游后续版本的能力**（据仓库 `README.md` / `CHANGELOG.md` 记录为「上游 0.2.8 的 4 项」；本仓库只有上游 0.2.3 快照，未联网核对 0.2.8 源码，但以下符号在当前脚本与 0.2.3 快照中均不存在）：

  | 上游符号 | 作用 | 影响 |
  |---|---|---|
  | `watchVideoQuiz` / `parseVideoQuiz` / `matchVideoQuizAnswers` / `applyVideoQuizAnswers` + `VIDEO_QUIZ_SETTING` | 视频播放中弹题自动作答并续播 | **缺这个时视频会卡在弹题上**（最该优先补） |
  | `extractJudgementToken` | 判断题选项写法归一（对 / 错 / √ / × / true / false） | 判断题匹配鲁棒性降低 |
  | `stripOptionLabel` / `stripQuestionTypeLabel` | 去掉「A.」「【单选题】」前缀 | 选项文本匹配精度降低 |

  其余上游能力（`decrypt` 字体解密、`inferQuestionTypeByStructure`、`clickNextStepButton`、`hookWebpack`、`XMLHttpRequestInterceptor`、`processPpt` / `processBook`、配置迁移）本改造版均已具备（据仓库旧 README 与现有源码记录）。
- **智慧树只支持答题**（与上游一致）；**题目被页面锁定**后需点「修改 / 重做」才能重写。
- **视频弹题**不会自动作答，需手动处理。
- **没有浏览器 / 真实平台端到端自动化测试**：仓库只有离线语法检查、源码切片断言、合成夹具与敏感扫描；跨平台页面结构变化、脚本管理器差异、CDN 可达性都可能导致实际不生效，需要人工在真实页面验证。
- **接口兼容性有限**：只支持 OpenAI 兼容的 Chat Completions / Models 接口；`thinking`、`response_format`、图片、JSON 输出能否使用取决于你的服务或中转，失败时会降级重试，仍可能失败。
- **费用估算仅供参考**：脚本内置价格表为 2026-09 核对的官方价格（元 / 百万 token），官方调价后需自行修改 `AI_PRICE_TABLE`；非官方价格的模型只显示 token，不估算费用；用量只保留在本次页面内存中。
- **上游残留请求**：公告接口 `api.tikuhai.com`（带 referer / uid / 脚本版本）、CDN 资源、可选题库接口等仍会随上游代码运行；header 中 `@connect *` 权限较宽（见[隐私与数据发送](#隐私与数据发送)）。
- **版本号 9.9.9 是固定占位**：故意高于上游以避免被自动更新覆盖；不代表真实语义化版本，发布说明另标 `ai.1`。

### 路线图

- [x] AI 答题接入 + 模型列表拉取 + 旧模型名迁移
- [x] 课程 / 章节上下文 + 多选保守策略 + 可选联网搜索 + 一键开始
- [x] 30 项离线回归断言 + 归因工具 + 合成夹具 + 发布前敏感扫描
- [x] GitHub Actions `verify` 工作流 + `release` 工作流
- [ ] 合并上游视频弹题自动作答（`watchVideoQuiz` 系列）与判断题 / 选项归一工具（需先核对上游新版本源码与 MIT 署名）
- [ ] 评估补充真实浏览器 / 平台页面端到端测试（当前仅有离线断言）
- [ ] 评估移除或文档化上游公告 / 题库请求，收紧 `@connect *` 权限
- [ ] 官方调价后更新脚本内估算价格表；为更多模型补充价格或明确标为未估算

---

## 变更记录

完整变更见 [`CHANGELOG.md`](CHANGELOG.md) 与 [`docs/RELEASE-NOTES.md`](docs/RELEASE-NOTES.md)（`v9.9.9-ai.1`）。

<details>
<summary><b>2026-10-29 · AI 答题效果专项（基于上游 0.2.3 + 本次 4 项改造）</b></summary>

- **新增：模型知道「这一讲讲什么」** —— `collectCourseContext()` 从 `.mark_title`、章节页目录、父窗口标题取「课程 / 章节 / 作业」标题；`withCourseContext()` 顶到 user 消息最前，取不到就不加、绝不编造；注入点在 `buildAiMessages()`，覆盖作业、考试、章节测试、智慧树答题；按文档缓存并纳入答案缓存 key。
- **新增：多选题保守策略** —— `AI_KIND_RULES.multi.extra` 改为逐项判断 + 漏选按比例给分、多选 / 错选整题 0 分 + 只交有把握的项 + 禁止全选；system 提示补充多选题评分规则、人文社科「讲义口径优先」、禁止按选项长短 / 字母顺序猜。
- **新增：可选联网搜索** —— 支持 Tavily、Bing（v7）、SearXNG（需允许 JSON）、自定义 URL 模板（`{q}`）；三档触发：`choice`（选择 / 判断先搜，默认）、`miss`（AI 答不出才搜）、`always`（所有题先搜）；搜索词 = 本讲口径关键词 + 题干（不含选项）；参考资料追加到最后一条 user 消息并声明以课程口径为准；任何失败都静默跳过。
- **新增：一键开始** —— 移除「进页面即执行」：`executeLogicByUrl()` → `prepareLogic()` + 「开始」按钮；面板顶部新增 `.start-bar` 提示条；点「开始」才执行；`aiConfig.autoStart = true` 可恢复旧行为。
- **其他** —— 配置新增字段（旧配置自动补齐）：`searchProvider` / `searchTrigger` / `searchKey` / `searchEndpoint` / `searchMaxResults` / `autoStart`；启动日志增加「联网」状态显示；新增 `tools/verify-ai-patch.cjs` 回归脚本（30 项断言，切真实源码片段跑）。

</details>

---

## 贡献指南

本仓库是个人维护的上游衍生改造版；欢迎通过 [Issues](https://github.com/Faded-Yang/chaoxing-ai-answer-helper/issues) 反馈问题或提交 PR。**上游原版的问题请直接反馈给上游 isMobile 的发布页**，不要混到本仓库。

提交前请遵守：

1. **保留上游署名与许可证**：保留 `LICENSE` 中 Faded-Yang 与 isMobile 的版权声明、脚本 header 的 `@author isMobile` / `@license MIT`，以及 `reference/` 中的上游快照许可说明；不要移除 `@antifeature` 等上游元数据而不说明原因。
2. **不要把真实密钥、学号、手机号、邮箱或真实题目 / 答案 / 课程内容提交进仓库**；配置示例一律用 `<YOUR_API_KEY>` 等占位符；发布前运行 `node tools/publish-scan.cjs`（若新增了文本文件，请一并传入路径或更新扫描默认列表）。
3. **修改 `.user.js` 时保持切片标记有效**：`verify-ai-patch.cjs` 依赖 `COURSE_CTX_CACHE`、`buildAiQuestionText`、`AI_SEARCH_PROVIDERS`、`requestAiAnswer` 等源码标记切片段；改动这些边界时同步更新断言。仓库没有构建脚本，`.user.js` 即源码与产物，请直接小步修改并回归。
4. **行为变更同步文档**：更新 `CHANGELOG.md`，必要时更新 `docs/RELEASE-NOTES.md` 与本 README 的配置 / 限制说明。
5. **本地跑完四步自测**：语法、`verify-ai-patch.cjs`、归因夹具、敏感扫描（见[自测与 CI](#自测与-ci)）。
6. **不要把问题归咎于脚本能保证正确率**：涉及答题效果的改动，请附上可复现的题型与归因依据，而不是只贴分数。

---

## 许可证与致谢

### 许可证

本项目采用 **MIT License**，见 [`LICENSE`](LICENSE)。版权声明同时保留：

```text
MIT License

Copyright (c) 2026 Faded-Yang
Copyright (c) isMobile
```

- 上游项目：[isMobile「超星学习通｜知到智慧树--网课小助手」](https://scriptcat.org/zh-CN/script-show-page/711)（MIT）。
- [`reference/upstream-0.2.3.user.js`](reference/upstream-0.2.3.user.js) 是上游 0.2.3 的原始快照，仅用于对照本仓库改了什么 / 还缺什么；版权归 isMobile，MIT 许可，请勿把它当作本仓库产物安装。
- `chaoxing-zhihuishu-ai.user.js` header 保留 `@author isMobile` 与 `@license MIT`，`@name` 标明「DeepSeek AI 答题版」。

> [!NOTE]
> GitHub 仓库元数据没有将本仓库标记为 fork 网络关系（`fork: false`），因此 GitHub 界面不会显示「forked from …」；但它的代码来源、许可证与署名均明确指向上游 isMobile 的 MIT 项目，属于衍生改造作品。本 README 以「衍生改造版（通常称 Fork）」描述，不主张原创。

### 致谢

- 上游作者 **isMobile**：整套脚手架、字体加密解密、题型推断、平台适配与题库 / 配置骨架。
- [DeepSeek 开放平台](https://api-docs.deepseek.com/)：模型、接口、JSON 输出与思考模式文档。
- [ScriptCat](https://scriptcat.org/) / [Tampermonkey](https://www.tampermonkey.net/)：用户脚本运行环境。
- 脚本内打包的前端开源项目：Vue、Element Plus、Pinia、RxJS、blueimp-md5 等（经 `lib.baomitu.com` 等 CDN 引入）。
- 回归脚本与归因工具为本仓库自写，思路是「把真实源码切片拿出来跑断言」以及「逐题归因」，避免改了没生效或改回去。

---

## 免责声明

- 本仓库**不是原创**，是上游 isMobile（MIT）项目的衍生改造版 / Fork；版权归各自作者，见 [LICENSE](LICENSE)。
- 仅供**学习与研究**，请在 24 小时内删除；使用导致的任何后果由使用者自负。**不保证**答题正确、分数提升、服务可用或不被平台检测。
- 自动答题可能违反学校学术规范与平台条款。**如果你是本课程的教师、助教或考评人员，请不要使用。**
- 公开本仓库会让你的 GitHub 账号与「作业 / 考试辅助工具」产生公开关联，**下发给本校域名时风险更高**，请自行判断。
- 使用第三方 AI 接口、搜索服务或自定义中转产生的费用、数据发送与合规责任由使用者自行承担；请遵守对应服务条款与所在学校规定。
- 使用本脚本前请自行评估并承担账号、学业与法律风险；作者与贡献者不对因使用或滥用本脚本造成的直接或间接损失负责。
