# 幕后无限画布｜免费额度视频生成与智能分镜工作台（Mac / Windows）

**把剧本、角色设定、图片分镜和视频生成放在同一个桌面工作台。** 可以从剧本开始，也可以直接在画布上搭建自己的创作流程。

适合 AI 短剧、动画、故事短片和宣传片的前期策划与素材制作。软件可免费下载使用。登录自己的豆包账号后，可使用平台提供的免费视频生成额度。额度与订阅以账号实际状态为准，付费模型会在提交前显示积分报价。

## 下载与安装

当前版本 **0.9.77**。所有安装包和校验值都可在 [GitHub Releases](https://github.com/674316/muhou-infinite-canvas/releases/latest) 获取。

| 系统 | 安装包 | 安装方式 |
| --- | --- | --- |
| macOS · Apple 芯片 | [下载 DMG](https://github.com/674316/muhou-infinite-canvas/releases/download/v0.9.77/MuhouCanvas-0.9.77-mac-arm64.dmg) | 打开 DMG，把应用拖入「应用程序」。DMG 内附完整性验证说明。 |
| Windows · x64 | [下载 EXE](https://github.com/674316/muhou-infinite-canvas/releases/download/v0.9.77/MuhouCanvas-0.9.77-win-x64.exe) | 退出旧版应用，双击安装程序并按提示安装。 |

下载完整性校验见 [SHA256SUMS.txt](https://github.com/674316/muhou-infinite-canvas/releases/download/v0.9.77/SHA256SUMS.txt)。

## 核心功能

| 功能 | 可以做什么 |
| --- | --- |
| **电影工坊** | 导入 Word、TXT 或 Markdown 剧本，选择画风和创作方向，整理剧本和分集。确认后提取角色、场景与道具，再编排图片和视频分镜。可在工坊内生成和管理成果，也可输出到画布。 |
| **无限画布** | 用节点组织提示词、图片、音频和视频。支持拖入素材、粘贴截图、用 @ 绑定资产、查看生成历史，以及单独或批量下载。 |
| **资产与分镜** | 上传参考图并同步资产设定。可选择直接生成视频、单图参考或九宫格分镜参考。支持设置镜头时长、画幅和衔接方式。 |
| **导演助手和创作 Skill** | 用对话修改剧本，或勾选画布节点调整提示词。工坊可组合内置规则与用户导入的 Skill，按阶段编辑并选择使用。 |
| **生成队列和模型** | 在账号池配置 GPT、豆包，也可选择付费模型。可查看支持的生成方式、参考素材数量、价格及已发布的运行统计。队列支持查看详情、取消和重试。 |
| **配音工作台** | 按需下载本地配音模型，试听生成的台词，按时间轴将配音混入视频。 |

## 第一次使用

1. **做单张图或单段视频**。打开「无限画布」新建工程，再创建图片或视频节点。拖入参考素材，选择模型并提交。
2. **已有一份剧本**。打开「电影工坊」，按指引配置本机 Codex CLI 或豆包工作 CLI。上传剧本，确认画风、剧本、资产和分镜，再选择要生成的内容。
3. **选择生成方式**。在「账号池」登录自己的 GPT 或豆包账号，或在「API接口」查看积分、兑换并使用付费模型。视频时长、参考素材上限及额度以所选模型和账号为准。

## 帮助与反馈

在软件内打开「更新与帮助」查看版本和技术支持。欢迎在 [GitHub Issues](https://github.com/674316/muhou-infinite-canvas/issues) 反馈，附上系统版本、软件版本、复现步骤及脱敏截图。请勿贴出登录信息、兑换码或 API 密钥。

创作工作流参考了 [Drama Skills](https://github.com/zenstory-ai/drama-skills)、[烁皓 Skills](https://github.com/eternityspring/shuohao-skills) 和 [漫剧老李导演套装](https://github.com/lixiaoxiao9888-create/manju-laoli-skill)。相关许可和来源随程序分发。
