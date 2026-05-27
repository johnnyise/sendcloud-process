# SendCloud Process

基于 Aurora SendCloud 的开发者邮件触达流程。这个仓库用于记录从 GitHub 相关仓库 Star 用户中整理公开邮箱、导入 Aurora SendCloud、创建邮件模板、发送项目进展邮件并复盘数据的完整操作方法。

目标是把对某类开源项目已经表现出兴趣的潜在开发者，引导到另一个相关项目中继续关注、试用、Star 或参与贡献。

> 这个流程只适合低频、相关、可解释来源的开发者触达。GitHub Star 不等于订阅同意，因此必须保留邮箱来源、控制频率，并提供清晰退订方式。

## 参考文档

- Aurora SendCloud Docs: https://www.aurorasendcloud.com/docs/
- Dashboard: https://www.aurorasendcloud.com/web/#/dashborad
- Address List: https://docs.aurorasendcloud.com/docs/address
- Email Template: https://docs.aurorasendcloud.com/docs/email-template
- Campaigns: https://docs.aurorasendcloud.com/docs/campaigns
- Tracking: https://docs.aurorasendcloud.com/docs/tracking
- Unsubscribe: https://docs.aurorasendcloud.com/docs/unsubscribe
- Statistics: https://docs.aurorasendcloud.com/docs/statistics

## 使用场景

当一个新项目需要第一批开发者用户时，可以选择主题相近的 GitHub 仓库，获取这些仓库的 Star 用户，从公开资料中整理可联系邮箱，再通过 Aurora SendCloud 发送项目进展邮件。

适合发送的内容：

- 项目新版本发布
- 开源项目冷启动邀请
- 技术预览、Demo 或文档更新
- 面向相关开发者的试用邀请
- 邀请用户 Star、反馈 issue 或参与贡献

不适合发送的内容：

- 泛广告
- 高频促销邮件
- 与收件人 GitHub 兴趣无关的项目
- 没有退订方式的邮件
- 使用购买、泄露或无法解释来源的邮箱名单

## 前置条件

开始前需要准备：

- Aurora SendCloud 账号
- 已验证的发送域名
- Batch 类型的 `API_USER`
- 对应的 `API_KEY`
- 已配置的发件人名称和发件地址
- 已启用的 Tracking 和 Unsubscribe 设置
- 清洗后的收件人邮箱列表
- 邮件模板和目标项目链接

根据 Aurora SendCloud 文档，营销类、公告类、Newsletter 类邮件应使用 Batch 类型的 `API_USER`。`API_USER` 需要绑定已认证的发送域名，域名应完成 SPF、DKIM，建议配置 DMARC。

## 整体流程

```text
选择相关 GitHub 仓库
        |
获取 Star 用户
        |
提取公开邮箱
        |
清洗、去重、打标签
        |
创建 Batch API_USER
        |
开启 Tracking 和 Unsubscribe
        |
导入 Address List
        |
创建 Batch Email Template
        |
创建 Campaign
        |
发送测试邮件
        |
小批量发送或预约发送
        |
查看 Statistics / Campaign Report / Data
        |
处理退订、回复和无效邮箱
        |
优化来源仓库、文案和发送节奏
```

## 1. 选择相关 GitHub 仓库

先确定目标项目面向的开发者画像，再选择主题相近的 GitHub 仓库。

筛选仓库时可以参考：

- 技术栈相同或相近
- 解决的问题相似
- Star 用户可能有明确使用场景
- 仓库近期仍有活跃度
- 不是过于泛化的技术仓库

示例：

如果目标项目是一个 AI Agent 开发工具，可以优先选择 Agent 框架、LLM 应用模板、开发者工具、自动化工作流相关仓库的 Star 用户。

## 2. 获取 Star 用户和公开邮箱

通过 GitHub API 或内部脚本获取相关仓库的 Star 用户列表，然后只从公开资料中提取邮箱。

建议保存字段：

| 字段 | 说明 |
| --- | --- |
| repo | 来源仓库 |
| github_login | GitHub 用户名 |
| profile_url | GitHub 主页 |
| email | 公开邮箱 |
| source_url | 邮箱来源页面 |
| collected_at | 获取时间 |
| tags | 技术栈或人群标签 |

`source_url` 必须保留。它用于说明为什么联系对方，也用于后续处理退订、投诉或误触达问题。

邮箱来源建议限定为：

- GitHub Profile 中公开展示的邮箱
- 用户个人网站中公开展示的邮箱
- 公开 README 或项目页面中的邮箱
- 用户主动公开用于联系的邮箱

不要使用非公开邮箱、泄露数据、购买名单或与目标项目无关的人群。

## 3. 清洗邮箱列表

导入 Aurora SendCloud 前，先生成一份干净的联系人表。

清洗规则：

- 去重
- 移除无效邮箱格式
- 移除明显的 noreply 地址
- 移除 `support@`、`admin@`、`sales@` 等角色邮箱
- 移除和目标项目主题不相关的人群
- 给不同来源仓库和技术方向打标签
- 保留原始来源和清洗后结果

推荐文件：

```text
data/raw/github_stargazers.csv
data/processed/sendcloud_contacts.csv
```

导入文件示例：

```csv
email,name,github_login,source_repo,source_url,tags
dev@example.com,Developer,johnny,owner/repo,https://github.com/johnny,"ai-agent,developer-tool"
```

Aurora SendCloud Address List 支持将额外列作为变量使用，因此 `name`、`source_repo`、`github_login` 等字段可以用于模板个性化。

## 4. 配置 API_USER

在 Aurora SendCloud 中创建或确认一个 Batch 类型的 `API_USER`。

操作路径参考：

```text
Email API Setting -> API_USER
```

配置要点：

- Email Type 选择 Batch
- 绑定已验证的发送域名
- 使用独立的 `API_USER` 处理开发者触达，避免和交易邮件混用
- 妥善保存 `API_KEY`
- 不要把 `API_KEY` 提交到仓库

注意：

- `API_USER` 的 Email Type 创建后不能随意混用
- Batch 类型适合项目进展、Newsletter、公告、营销活动
- Trigger 类型适合验证码、订单通知、系统通知等交易邮件

## 5. 配置发件人

在发送前配置可信的发件人身份。

操作路径参考：

```text
Marketing -> Senders
```

建议：

- 使用真实项目名或真实成员名
- 发件地址使用已验证域名，例如 `hello@yourdomain.com`
- Reply-To 使用有人查看的邮箱
- 发件人名称保持稳定，不要频繁更换
- 不使用容易被误解的 `admin@`、`webmaster@` 等地址

示例：

```text
From Name: Johnny from ProjectName
From Address: hello@project-domain.com
Reply-To: founder@project-domain.com
```

## 6. 开启 Tracking 和 Unsubscribe

为了复盘效果并降低投诉风险，发送前需要开启追踪和退订。

Tracking 操作路径参考：

```text
Settings -> Tracking -> 选择目标 API_USER -> Tracking Switch
```

建议开启：

- Open Tracking
- Click Tracking
- Unsubscribe Tracking

Unsubscribe 操作路径参考：

```text
Settings -> Unsubscribe
```

退订范围建议：

- 如果只做一个项目触达，可以选择影响当前 `API_USER`
- 如果多个 `API_USER` 都属于同一个品牌，建议使用统一退订规则
- 如需自定义退订入口，可在模板中加入 `%%user_defined_unsubscribe_link%%`

自定义退订示例：

```html
<p>
  If you do not want to receive future project updates, please
  <a href="%%user_defined_unsubscribe_link%%">unsubscribe here</a>.
</p>
```

## 7. 导入 Address List

Aurora SendCloud 的 Address List 用于批量邮件发送场景，并支持变量替换。

操作路径参考：

```text
Email API Setting -> Address
```

导入建议：

- 文件首列为 `email`
- 额外列用于变量替换
- 使用 UTF-8 编码
- 优先使用 CSV
- 每个来源或人群单独建列表
- 给列表设置清晰 alias

官方文档提到 Address List 支持 CSV、TXT、XLS、XLSX 等格式，并会进行去重、格式校验和数据清洗。单次上传文件上限为 100MB，单个地址列表最多 100 万个联系人。

推荐列表命名：

```text
github-stars-ai-agent
github-stars-devtools
github-stars-open-source-maintainers
```

推荐 alias：

```text
github_stars_ai_agent_2026_05
github_stars_devtools_2026_05
```

## 8. 创建邮件模板

操作路径参考：

```text
Content -> Email Template
```

模板配置建议：

- Email Type 选择 Batch Email
- Subject 控制在 256 字符以内
- Invoke Name 使用稳定英文标识
- 变量使用 `%name%`、`%source_repo%` 这类格式
- 内容保持简短、清晰、移动端可读
- 不使用 JavaScript
- 预览桌面端和移动端
- 保存后先测试再发送

模板示例：

```text
Subject: 一个和 %source_repo% 相关的新开源项目进展

Hi %name%,

我注意到你 Star 过 %source_repo%，所以想分享一个相关项目的进展。

我们正在做 %project_name%，它主要解决 %problem%。最近新增了 %update%，现在比较适合对 %topic% 感兴趣的开发者试用。

项目地址：
%project_url%

如果你愿意，也欢迎给我们一个 Star、试用一下，或者直接提 issue 反馈。

如果不想再收到这类项目更新，可以点击下方退订链接。

Thanks,
%sender_name%
```

建议在底部加入来源说明：

```text
You received this email because your public GitHub profile or related public project activity suggests you may be interested in this developer project.
```

## 9. 创建 Campaign

操作路径参考：

```text
Marketing -> Campaign -> Create Campaign
```

Campaign 创建步骤：

1. Define Audience：选择 Address List、Tag 或 Segment
2. Configure Sender：选择发件人名称、发件地址和 Reply-To
3. Select Content：选择前面创建的 Batch Email Template
4. Advanced Configuration：按需开启 Google Analytics UTM、Warm-up Sending
5. Schedule & Send：选择立即发送或预约发送

建议：

- 首次发送不要选择全部联系人
- 先按来源仓库或标签切出小 Segment
- 新域名或新发件人使用 Warm-up Sending
- 预约发送时确认目标人群时区
- 为每个 Campaign 使用清晰名称

Campaign 命名示例：

```text
github-stars-ai-agent-project-update-2026-05
```

## 10. 发送测试邮件

正式发送前，先发给内部测试邮箱。

检查内容：

- 发件人名称是否可信
- 标题是否清楚
- 变量是否正确替换
- GitHub、文档、Demo 链接是否可打开
- UTM 参数是否正确
- 退订链接是否出现且可点击
- 移动端排版是否正常
- Reply-To 是否能收到回复

不要在未测试变量、链接和退订入口的情况下直接群发。

## 11. 小批量发送

第一次发送建议从 50 到 200 封开始，根据数据逐步扩大。

推荐节奏：

```text
第 1 批：50 - 200 封
观察 24 小时
第 2 批：200 - 500 封
观察送达率、点击率、退订率、投诉率
稳定后再扩大
```

暂停条件：

- 投诉率明显偏高
- 退订率明显偏高
- 无效邮箱比例偏高
- 某个来源仓库点击率极低
- 收到明确负面回复

## 12. 查看数据和复盘

发送后查看：

```text
Analysis -> Statistics
Analysis -> Data
Marketing -> Campaign -> Reports
```

重点指标：

| 指标 | 含义 | 用途 |
| --- | --- | --- |
| Requested | 请求发送数 | 判断发送规模 |
| Delivered | 成功送达数 | 判断基础送达能力 |
| Invalid Email | 无效邮箱 | 清洗名单 |
| Soft Bounce | 临时退信 | 判断邮箱服务商或域名问题 |
| Opens | 打开次数 | 判断标题和人群匹配 |
| Unique Opens | 独立打开人数 | 判断真实触达 |
| Clicks | 点击次数 | 判断项目吸引力 |
| Unique Clicks | 独立点击人数 | 判断真实兴趣 |
| Spam Reports | 垃圾邮件投诉 | 判断是否应立即停止 |
| Unsubscribes | 退订人数 | 判断触达是否打扰 |

注意：

- Open、Click、Unsubscribe 数据需要先开启 Tracking 才能统计
- 建议按来源仓库、标签、收件邮箱域名分别分析
- 对无效邮箱和退订邮箱建立 suppressions，后续不再发送

## 推荐目录结构

```text
.
├── README.md
├── data
│   ├── raw
│   │   └── github_stargazers.csv
│   └── processed
│       └── sendcloud_contacts.csv
├── templates
│   └── project_update.md
├── campaigns
│   └── github-stars-ai-agent-project-update-2026-05.md
└── reports
    └── campaign_result.csv
```

## 合规和发送原则

请遵守以下原则：

- 只联系公开邮箱
- 只联系和项目主题相关的人
- 邮件里说明联系原因
- 保留邮箱来源记录
- 提供清晰退订方式
- 收到退订后立即移除
- 不重复骚扰同一个收件人
- 不使用购买、泄露或无来源名单
- 控制发送频率和批次规模
- 及时处理投诉、退订、负面回复和无效邮箱

## 简短执行清单

- [ ] 确定目标项目和开发者画像
- [ ] 选择相关 GitHub 仓库
- [ ] 获取 Star 用户
- [ ] 提取公开邮箱并保留来源
- [ ] 清洗、去重、打标签
- [ ] 创建 Batch 类型 `API_USER`
- [ ] 配置发送域名、发件人和 Reply-To
- [ ] 开启 Tracking 和 Unsubscribe
- [ ] 导入 Address List
- [ ] 创建 Batch Email Template
- [ ] 创建 Campaign
- [ ] 发送测试邮件
- [ ] 小批量发送
- [ ] 查看 Statistics、Data 和 Campaign Report
- [ ] 处理退订、回复和无效邮箱
- [ ] 根据来源仓库、标签和点击数据优化下一批


