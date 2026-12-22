# MyLibrary（派生修改版）

MyLibrary 是一款本地优先（Local-first）的 Android 个人文化记录应用，用于记录和管理书籍、电影、游戏、剧集、阅读／观看过程、摘录、标签、人物、自定义字段和个人统计。

本仓库是在上游 [PeanutPersimmon/MyLibrary](https://github.com/PeanutPersimmon/MyLibrary) 基础上整理的独立派生版本；上游版权、许可证与 Required Notice 均按原仓库保留。

## 项目来源

- 上游项目：[PeanutPersimmon/MyLibrary](https://github.com/PeanutPersimmon/MyLibrary)
- 本派生版本的上游基线提交：[`71fb11f`](https://github.com/PeanutPersimmon/MyLibrary/commit/71fb11f)
- 派生分支：`feat/quick-add-network-cover`；最新派生提交以本仓库提交历史为准。

本仓库保留上游 `LICENSE`、`NOTICE`、`THIRD_PARTY_NOTICES.md` 与版权说明。除本派生版本明确列出的修改外，上游项目设计、架构与原始代码的权利仍归上游作者所有；本派生仓库不主张上游作者的署名或商业授权。

## 参考与实现依据

- **上游 MyLibrary**：本地优先资料库架构、Compose／ViewModel／Repository／Room 分层、备份与主题系统、资料卡片与统计导出模型。
- **MookNote**：参考仓库 [dellevin/mooknote](https://github.com/dellevin/mooknote)，审阅基线提交 [`a46f666`](https://github.com/dellevin/mooknote/commit/a46f666843a2916fc7000799a43e3ce62c7d8b8f)。MookNote 是 Flutter 技术栈的观影／阅读／游戏／笔记记录应用，许可证为 AGPL-3.0；本派生版本仅参考其作品分类、人物记录与统一资料管理等产品概念，未复制其 Flutter 代码、资源或设计实现。
- **豆瓣公开页面与移动接口**：链接识别与元数据解析依据豆瓣公开可访问的游戏／书籍／影视页面结构，以及 `m.douban.com/rexxar/api/v2/...` 移动端详情响应；代码不内置豆瓣账号、Cookie 或私有凭据。
- **AndroidX Compose Material Icons**：界面图标来自 Compose Material Icons，Apache License 2.0。
- **fflate**：主题制作器使用 fflate 处理 ZIP，MIT License。

## 主要派生改动

- 摘录从新增／编辑表单迁移到作品详情页。
- 设置／布局支持作品详情页板块顺序与最大展示长度；内容过长时折叠，点击「展开全部」查看完整内容。
- 所有作品类型都显示人物栏；人物默认使用姓名首字作为头像，可自定义、更换或移除头像。
- 修复 Game 因作者／开发者字段匹配遗漏而无法保存的问题。
- Series 开放集数、摘录与人物能力。
- 补充豆瓣游戏链接、桌面与移动页面、doubanapp dispatch 链接的解析兜底。
- 记录支持开始／结束时间到分钟级，章节或集数可从已添加目录中选择。

## 技术栈

- Kotlin
- Jetpack Compose
- Material 3
- Room
- DataStore
- Kotlin Serialization
- Navigation Compose

当前数据版本：Room Schema 15；Backup Schema v6。数据库升级通过显式 Migration 完成，不使用 destructive migration。

## License

MyLibrary 源代码采用 **PolyForm Noncommercial License 1.0.0** 授权。允许个人、教育、研究及其他非商业用途下使用、修改和分发本项目；未经作者另行书面许可，不得用于商业用途。商业授权请联系 PeanutPersimmon。

完整条款见 [`LICENSE`](LICENSE)。

Copyright 2026 PeanutPersimmon.
