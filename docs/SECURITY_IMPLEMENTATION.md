# 《脑机》安全实现状态

版本：v2.0-p1-hardening  
日期：2026-12-20

## 已完成

### P0
- 分章 AES-256-GCM 加密
- 随机 chapter_id 映射
- `chapter_map.enc` 加密
- `index.enc` 加密
- 无 `/export`、`--all`、`--raw`、`--no-watermark`
- `/cwz --full` 保留，默认不输出全文

### P1
- 摘要加密：`summaries/<random_id>.enc`
- 片段加密：`fragments/<random_id>.enc`
- 笔记加密：`notes.enc`
- 动态可见水印
- 零宽隐藏水印
- 输出哈希日志：`reader_log.jsonl`
- 宽松日配额：默认 180,000 字/日
- 跨进程文件锁：`reader.lock`
- 连续章节行为检测
- 3-of-3 离线主密钥恢复分片
- 发布构建脚本：`tools/build_release.py`

### P2 可落地部分
- 完整性清单：`publish/manifest.json`
- 启动时完整性校验失败则降级
- Windows 基础调试器检测：检测到则降级
- PyInstaller 打包脚本：`tools/build_exe.ps1`
- native 边界源码：`native/brainmachine_guard.cpp`

## 未完成 / 不应假装完成

- VMP 商业加壳：需要授权工具，不在仓库内完成。
- 商业级混淆器：需要 ConfuserEx / SmartAssembly / 对应授权环境。
- Anti-VM / RDTSC 强反调试：不默认启用，避免误伤虚拟机、远程桌面和老电脑。
- 服务端按用户下发密钥与追踪：本方案是离线威慑级，不是服务端 DRM。
- 纯离线水印不能被宣称“可靠定位泄露者”，只能辅助取证。

## 密钥规则

- master_key 不进仓库。
- shard_A/B/C 不进仓库。
- 恢复码不进仓库。
- 公开包只放 `publish/` 加密产物、目录、设定、摘要、试读、程序发布物。
- 私仓仅放源码、构建脚本、明文源数据和配置说明。
- 307篇主密钥丢失 = 全库401，作者本人也无法恢复。

## 验收建议

1. 公仓不得出现 `articles.json` 明文全文。
2. 公仓不得出现 `master_key`、`shard_*.json`、`reader_log.jsonl`。
3. `/cwz A215 --full` 有可见水印、零宽水印、输出哈希日志。
4. 配额触发后降级分页，不硬封。
5. 完整性失败后降级全文输出。
6. 恢复流程：`tools/key_recovery.py --shard-dir <离线目录> --out <离线主密钥文件>`。
