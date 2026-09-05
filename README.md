# Windows 效率与开发工具

> 整理 Windows 上最值得安装的官方工具、终端、包管理、搜索、截图、剪贴板和磁盘分析工具。

<p align="left">
  <a href="https://github.com/StaryMoon/cn-windows-productivity"><img alt="stars" src="https://img.shields.io/github/stars/StaryMoon/cn-windows-productivity?style=flat&label=stars"></a>
  <img alt="category" src="https://img.shields.io/badge/Windows%20%20%2F%20%20%E6%95%88%E7%8E%87-curated-blue">
  <img alt="language" src="https://img.shields.io/badge/language-中文-brightgreen">
</p>

![preview](assets/preview.png)

<sub>图片来源：公开入口预览图，[https://github.com/microsoft/PowerToys](https://github.com/microsoft/PowerToys)，截取/整理日期：2026-07-02。</sub>

## 定位

本仓库是一份面向中文用户的主题索引，重点整理常用、稳定、值得优先了解的工具入口，并补充适用场景、选型建议和风险边界。目标不是追求数量，而是降低第一次检索和筛选的成本。

- **主题**：Windows / 效率
- **适合人群**：Windows 用户、学生、开发者
- **首批重点**：Microsoft PowerToys / Windows Terminal / winget / WSL / AutoHotkey
- **为什么值得整理**：Windows 用户体量巨大，工具清单只要靠谱就很容易被收藏。

## 使用方式

1. 先看 [精选资源](#精选资源)，按自己的场景挑 2-3 个入口试用。
2. 再看 [选型建议](#选型建议)，避免一上来把同类工具全装一遍。
3. 如果用于课程、论文、开源项目或生产环境，务必看 [风险提醒](#风险提醒)。

## 收录口径

优先 Windows 官方/开源工具和高频效率场景，少收小众美化软件。

优先收录：

- 官方文档、官网、活跃 GitHub 仓库；
- 免费可试用或开源项目；
- 中文用户高频搜索、收藏、复用的工具；
- 入口稳定、说明清楚、维护状态可判断的资源。

暂不收录：

- 破解软件、灰色下载、账号代认证、返利推广；
- 长期不可访问或入口频繁变化的镜像；
- 只有营销话术、没有清晰文档的产品；
- 与本主题关系很弱的泛泛工具。

## 精选资源

| 名称 | 适合场景 | 入口 |
| --- | --- | --- |
| Microsoft PowerToys | 微软官方效率工具合集。 | [访问](https://learn.microsoft.com/en-us/windows/powertoys/) |
| Windows Terminal | 现代 Windows 终端。 | [访问](https://github.com/microsoft/terminal) |
| winget | Windows 官方包管理器。 | [访问](https://learn.microsoft.com/en-us/windows/package-manager/winget/) |
| WSL | Windows Subsystem for Linux。 | [访问](https://learn.microsoft.com/en-us/windows/wsl/) |
| AutoHotkey | 自动化热键脚本。 | [访问](https://www.autohotkey.com/) |
| Everything | 极速文件搜索。 | [访问](https://www.voidtools.com/) |
| ShareX | 截图录屏和上传工具。 | [访问](https://getsharex.com/) |
| WizTree | 磁盘空间分析工具。 | [访问](https://diskanalyzer.com/) |
| Scoop | 命令行包管理器。 | [访问](https://scoop.sh/) |
| Chocolatey | Windows 软件包管理。 | [访问](https://chocolatey.org/) |
| Flow Launcher | 开源启动器。 | [访问](https://www.flowlauncher.com/) |
| Ditto | 剪贴板管理。 | [访问](https://ditto-cp.sourceforge.io/) |
| Files | 现代文件管理器。 | [访问](https://files.community/) |
| EarTrumpet | 应用级音量控制。 | [访问](https://eartrumpet.app/) |
| Codex Quota Overlay | 在 Windows 上查看 Codex Desktop 剩余额度与重置时间；MIT 开源的独立辅助工具，需已有 Codex 登录。 | [访问](https://github.com/cpys/codex-quota-overlay) |

## 选型建议

- 先装 PowerToys、Windows Terminal、winget。
- 开发者再配置 WSL。
- 文件搜索和截图工具能立刻提升效率。

## 风险提醒

- 运行第三方 AHK 脚本前需检查源码和权限。
- 清理磁盘前先确认目标不是项目数据、索引或长期缓存。

## 维护说明

- 本仓库会优先更新失效链接、官方入口变更和明显过时的描述。
- 新增资源请尽量给出官网、GitHub 仓库、文档页或可验证的公开说明。
- 推荐新资源时，请说明具体场景和选择理由，避免只写泛泛评价。

## 数据文件

结构化数据见 [`data/links.json`](data/links.json)，可用于脚本生成网页、表格或个人导航页。

## Contributing

欢迎提交 PR 修正链接、补充官方文档、更新截图或改进中文说明。请保持描述短、准、可验证。

## License

MIT。第三方商标、截图、网页内容和产品名称归各自权利方所有，本仓库只做索引和学习整理。
