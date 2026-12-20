# 《脑机》（Brain-Machine）项目简介

《脑机》是一部中文原创近未来长篇小说，作者唐靖非（GitHub：tjf-ysy）。故事围绕GTI干员唐石榴、神经外科医生任婉若与哈夫克集团在阿萨拉地区的对抗展开，涉及脑机接口、意识上传、非法实验、战术行动与家庭日常。截至2026年12月，项目已整理为307篇、约141.66万字，并建立结构化设定库、章节索引、摘要、笔记与统计文件。

本项目不仅包含小说正文，也提供本地命令行阅读与检索工具。读者可通过 `/cwz` 查看章节信息、摘要或分页阅读，通过 `/search`、`/summary`、`/character`、`/stats` 检索内容与设定，并可通过同人接口撰写非商业同人内容。为保护作品并降低批量搬运风险，正文以分章加密形式发布，配套随机章节ID映射、索引保护、动态水印和访问限流等措施；程序不提供整本导出接口。

公开仓库主要展示项目说明、人物与世界观设定、目录、摘要、统计数据、试读内容及程序发布物。小说主体为中文；项目简介提供中英对照，不提供全文英文翻译。本小说为虚构创作，相关医学、技术、战术与法律内容均为剧情需要，不构成现实建议。版权与使用规则详见 `LEGAL_NOTICE.md`。

## 短版 / GitHub About

《脑机》是一部中文原创近未来长篇小说及配套设定数据库与本地检索程序。故事围绕GTI干员唐石榴、神经外科医生任婉若与哈夫克集团在阿萨拉地区的对抗展开，涉及脑机接口、意识上传、非法实验、战术行动与家庭日常。当前整理为307篇、约141.66万字，包含设定库、章节索引、摘要、检索、统计和非商业同人接口。正文以分章加密形式发布；公开仓库展示项目说明、设定、目录、摘要、试读和程序发布物。

English:

Brain-Machine is an original Chinese-language near-future novel with a companion setting database and local retrieval tool. It follows GTI operative Tang Shiliu and neurosurgeon Ren Wanruo in their conflict with the Haavk Group in the Arasala region, involving brain-computer interfaces, consciousness upload, illegal experiments, tactical operations, and family life. It currently contains 307 chapters and approximately 1,416,600 Chinese characters, including setting files, chapter indexes, summaries, search, statistics, and a non-commercial fan-work interface. The main text is released in encrypted chapter files; the public repository presents documentation, settings, contents, summaries, sample reading, and program releases.

---

# Brain-Machine Project Introduction

Brain-Machine is an original Chinese-language near-future novel by Tang Jingfei (GitHub: tjf-ysy). It follows GTI operative Tang Shiliu and neurosurgeon Ren Wanruo in their conflict with the Haavk Group in the Arasala region, involving brain-computer interfaces, consciousness upload, illegal experiments, tactical operations, and family life. As of December 2026, the project comprises 307 chapters and approximately 1,416,600 Chinese characters, together with structured setting files, chapter indexes, summaries, notes, and statistics.

The project includes both the novel and a local command-line reading and retrieval tool. Readers can use `/cwz` to view chapter metadata, summaries, or read by page; use `/search`, `/summary`, `/character`, and `/stats` to search content and settings; and use the fan-work interface to write non-commercial fan content. To protect the work and reduce bulk extraction, the main text is released in encrypted chapter files, with randomized chapter-ID mapping, protected indexes, dynamic watermarks, and access rate limits. The program does not provide a whole-book export interface.

The public repository mainly presents project documentation, character and worldbuilding settings, tables of contents, summaries, statistics, sample reading, and program releases. The novel itself is in Chinese; the project introduction is provided in Chinese and English, while a full English translation of the novel is not provided. This is a work of fiction; medical, technical, tactical, and legal details are for narrative purposes and do not constitute real-world advice. Copyright and usage rules are set out in `LEGAL_NOTICE.md`.

## Commands

```text
/len                         统计全库字数
/len A215                    统计单篇字数
/cwz                         列出章节索引
/cwz A215                    查看章节元信息 + 摘要 + 短片段
/cwz A215 --full             输出全文（带动态水印）
/cwz A215 --page 2           分页阅读
/search 关键词               检索关键词，返回片段ID
/show 片段ID                 查看检索片段
/summary A215                查看章节摘要
/character 唐石榴            查看人物设定
/stats                       查看全库统计
/note 关键词                 查看笔记
/cwz A215 --fanfic "内容"     写入非商业同人
```

本程序不提供 `/export`、`--all`、`--raw`、`--no-watermark` 等整本导出接口。
