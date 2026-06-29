# 中文 Windows 效率与开发工具清单

![preview](assets/preview.png)

Windows 现在已经不是只能凑合写代码的系统了。PowerToys、Terminal、winget、WSL 配好之后，很多开发场景已经足够舒服。

先把微软官方工具链用顺，再装第三方工具。系统层面的热键脚本和清理工具要谨慎。

## 先看这几个

Microsoft PowerToys / Windows Terminal / winget / WSL

PowerToys、Windows Terminal、winget、Everything 是最值得先装的一组。

## 入口

| 名称 | 我为什么留它 |
| --- | --- |
| [Microsoft PowerToys](https://learn.microsoft.com/en-us/windows/powertoys/) | 微软官方效率工具合集。 |
| [Windows Terminal](https://github.com/microsoft/terminal) | 现代 Windows 终端。 |
| [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/) | Windows 官方包管理器。 |
| [WSL](https://learn.microsoft.com/en-us/windows/wsl/) | Windows Subsystem for Linux。 |
| [AutoHotkey](https://www.autohotkey.com/) | 自动化热键脚本。 |
| [Everything](https://www.voidtools.com/) | 极速文件搜索。 |
| [ShareX](https://getsharex.com/) | 截图录屏和上传工具。 |
| [WizTree](https://diskanalyzer.com/) | 磁盘空间分析工具。 |

## 我的使用顺序

- 先装 PowerToys、Windows Terminal、winget。
- 开发者再配置 WSL。
- 文件搜索和截图工具能立刻提升效率。

## 别踩坑

- 不要随便运行网上下载的 AHK 脚本。
- 清理磁盘前先确认不是项目数据或缓存索引。

## 截图来源

这张图来自公开页面：[https://github.com/microsoft/PowerToys](https://github.com/microsoft/PowerToys)。如果页面改版，截图可能会和当前官网略有出入。

## 维护方式

链接数据放在 [`data/links.json`](data/links.json)。我倾向于少而准：入口失效就换，说明过时就改，不把这里做成什么都往里塞的大杂烩。

## License

MIT. 第三方商标、页面截图和网站内容归原权利方所有；本仓库只做中文导航和使用笔记。
