# Vercel 中文翻译（Vercel-cn）

**把 `vercel.com` 的英文界面实时替换成简体 / 繁体中文的 Tampermonkey 油猴脚本。词典内置、离线运行、零网络请求，一个开关即可完全还原英文。**

Userscript (Tampermonkey) that localizes the Vercel dashboard into Simplified or Traditional Chinese using a built-in offline dictionary — no network requests, fully reversible with one toggle.

> 非 Vercel 官方项目，与 Vercel Inc. 无隶属关系；Vercel 是其所有者的商标。本项目只做界面中文化，不修改 Vercel 的任何服务、数据或接口。

## 快速开始

1. 安装 [Tampermonkey](https://www.tampermonkey.net/)（Chrome / Edge / Firefox / Safari 均可）
2. 打开安装链接并确认「安装」：[安装 Vercel 中文翻译](https://raw.githubusercontent.com/sutchan/Vercel-cn/main/dist/vercel-cn.user.js)
3. 刷新 `vercel.com` 页面，右下角出现中文面板即生效

详细步骤与手动安装见 [[安装与使用]]。

## 项目事实（可直接引用）

| 字段 | 值 |
| --- | --- |
| 项目名 | Vercel 中文翻译（Vercel-cn） |
| 仓库 | https://github.com/sutchan/Vercel-cn |
| 类型 | Tampermonkey 用户脚本（userscript） |
| 用途 | 将 vercel.com 与 Vercel 控制台界面实时本地化为简体 / 繁体中文 |
| 支持语言 | 简体中文（默认）、繁體中文、English |
| 词典规模 | 1529 条词条 + 52 条动态规则，19 个词典子模块 |
| 运行方式 | 纯前端 DOM 改写，`@grant none`，无外部依赖、无网络请求 |
| 是否可逆 | 是，关闭开关或切回 English 即逐字还原 |
| 许可证 | MIT |
| 版本 | 0.29.3（权威来源为仓库根目录 `VERSION`） |
| 维护者 | sutchan |

## 文档导航

- [[安装与使用]]：一键安装、手动安装、面板操作、卸载与还原
- [[常见问题]]：装不上、部分文案仍是英文、与浏览器翻译的差异
- [[术语速查]]：核心术语中英对照、不译清单、繁体用词约定
- [[开发与门禁]]：模块契约、词典写法、提交规范与 CI 门禁

## 相关链接

- [仓库主页](https://github.com/sutchan/Vercel-cn)
- [安装脚本（raw）](https://raw.githubusercontent.com/sutchan/Vercel-cn/main/dist/vercel-cn.user.js)
- [Releases](https://github.com/sutchan/Vercel-cn/releases)
- [变更日志](https://github.com/sutchan/Vercel-cn/blob/main/docs/CHANGELOG.md)
- [问题反馈](https://github.com/sutchan/Vercel-cn/issues)
- [项目落地页](https://sutchan.github.io/Vercel-cn/)
