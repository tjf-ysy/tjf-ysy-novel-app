# 《脑机》轻量自研 DRM 方案 v2.0

## 一、目标与边界

### 目标

- 正常读者：能逐章读、查设定、看摘要、写同人；体验不受明显影响。
- 搬运者：无法按编号直接拼密文路径；无法一键导出全书；无法正则批量清水印；批量抓取会留痕、被限流、被降级。
- 作者：307篇、141.66万字有离线恢复能力，换机/重装不把自己锁死。

### 不追求

- 绝对防逆向、绝对防水印清理、绝对防内存 dump。
- 纯离线 CLI 无法可靠定位泄露者；本地水印只能作为取证辅助。

### 定位

不是商业 DRM，是“个人作品防盗搬 + 阅读授权管理 + 取证辅助”。

## 二、仓库与发布划分

### 私有仓库 novel-private

放：

- 原文源文件
- 构建脚本
- 加密工具
- 构建密钥/CI Secrets 配置说明

不存明文 master_key 到 Git。不放公开 release。

### 公开仓库 novel-app

放：

- CLI 程序 release
- 明文 characters.json
- 明文 notes/
- 明文 stats.json
- 明文 README.md、目录、摘要索引、试读章节
- 加密产物：
  - `index.enc`
  - `chapter_map.enc`
  - `chapters/<random_id>.enc`
  - `fragments/<random_id>.enc`
  - `summaries/<random_id>.enc`
  - `keystore.json`：只放分片/校验信息，不放完整主密钥

关键修正：默认公仓不放可读源码。源码放私仓，公仓只放 release + 文档 + 明文设定/摘要/试读。若坚持公仓放源码，必须接受防护目标降级为“防普通复制”。

## 三、数据分层

### 明文层（可公开）

- README.md
- characters.json
- notes/
- stats.json
- 目录、标题、摘要、试读片段

### 密文层（需程序解密）

- `chapter_map.enc`：A001~A307 → 随机 chapter_id
- `index.enc`：倒排索引，关键词哈希→片段/章节 ID
- `chapters/<random_id>.enc`：正文 AES-256-GCM
- `summaries/<random_id>.enc`：章节摘要
- `fragments/<random_id>.enc`：检索/同人用短片段

### 编号与随机 ID

用户命令仍用 A001。内部映射到随机 chapter_id。密文文件名随机，不能通过 A001.enc 直接猜路径。映射表加密，不一次性全量暴露。

## 四、命令设计

```text
/cwz A001              # 默认：章节元信息 + 摘要 + 短片段，不输出全文
/cwz A001 --full       # 输出整章原文，带动态水印
/cwz A001 --page 2     # 分页阅读
/search 关键词         # 返回命中片段ID + 短摘要，不直接给全文
/show <片段ID>         # 查看短片段
/summary A001          # 章节摘要
/character 角色名      # 设定库，明文
/stats                 # 字数统计，明文
/note ...              # 笔记库，明文
/cwz A001 --fanfic     # 写同人，存独立 fanfic/fanfics.json
```

不提供：`/export`、`--all`、`--raw`、`--no-watermark`、整本导出、批量导出、一次解全书接口。

## 五、加密与密钥

### 加密

- 原文按章/片段压缩后 AES-256-GCM
- 每章随机 nonce；AAD 包含 chapter_id、版本号
- 解密后内存及时清零
- `chapter_key = HKDF(master_key, chapter_id, "chapter")`
- `watermark_key = HKDF(master_key, "watermark")`

### 密钥派生

```text
master_key = HKDF(shard_A + shard_B + shard_C + auth_code_hash + machine_fingerprint)
```

- shard_A：配置混淆
- shard_B：程序常量/后续 DLL 常量
- shard_C：授权码 + 机器指纹派生
- master_key 本体：只放你的密码管理器 + 离线备份，不进任何 Git 仓库
- CI 用 GitHub Secrets 注入；日志脱敏
- 本地缓存用 DPAPI
- 授权码绑定机器，防简单共享

### 必须补的恢复机制

- 提供离线恢复码/主密钥备份，保证换电脑、重装后仍能重新授权。
- 恢复码不要和密文放同一公开仓库。
- 文档写明：“307篇主密钥丢失=全库401，作者本人也无法恢复。”

## 六、动态水印

固定水印会被正则秒清，改动态多通道：

```text
payload = HMAC(watermark_key, 授权码 || chapter_id || 时间戳 || nonce)
```

分散到：

- 零宽字符 U+200B/C/D、U+FEFF、变体选择符，位置伪随机；
- 空格变体：U+0020/U+00A0/U+2000 系列；
- 标点等价 Unicode 变体，谨慎使用；
- 换行/空行数量、行尾空格伪随机编码；
- 输出前极短“校验行”，看似格式，实为水印。

修正：

- 水印密度控制，别影响正常复制搜索。
- 增加固定版权行 + 输出哈希日志作为兜底。
- 本地水印只能提高清理成本 + 辅助比对，不宣称可靠追踪。
- 真正可靠追踪需要服务端按用户下发，本方案不做。

## 七、行为检测与配额

不看单次调用，看调用模式：

- 正常读者：`/cwz --full` 间隔不规则，会混用 search/summary/character
- 脚本扒手：连续章节递增、间隔固定、无交互、输出重定向、多进程并发

措施：

- 跨进程计数：命名管道/文件锁，防多开绕过（只能提高成本）
- 宽松日配额：建议 15～20 万字，正常读者无感；141 万字全扒至少 7～10 天且全程带水印
- 触发后：冷却、交互确认、降级分页、加强水印密度；不要直接封
- 行为日志 DPAPI 加密存本地：授权码、章节、时间、输出哈希
- stdout 重定向不硬拦，只警告/加强水印/限流

## 八、反逆向（分阶段，不一步到位）

### P0/P1

- CLI 主程序只做参数解析和输出，不碰密钥
- 核心解密逻辑逐步封装
- 完整性校验：EXE/DLL 哈希、manifest 校验
- C# 用 ConfuserEx/SmartAssembly 做重命名、控制流混淆、字符串加密
- Python 用 Nuitka/PyInstaller 打包，别直接发 `.py`

### P2

- 核心逻辑放 C++ DLL：密钥派生、分片解密、水印生成、行为检测、反调试、完整性校验
- VMP 保护：Anti-VM/Anti-Debug
- 反调试组合：NtQueryInformationProcess、IsDebuggerPresent 首字节 patch、RDTSC 时间差；检测到静默降级或延迟退出
- 解密后 SecureZeroMemory

注意：VMP 有授权/维护成本，易杀软误报；反调试过度会伤虚拟机/远程桌面/老电脑；先跑通 P0。

## 九、构建流程

```text
私有仓库原文
 → 本地/受保护 CI + Secrets
 → 分章/分片、压缩、AES-256-GCM、随机 chapter_id
 → 生成 index.enc、chapter_map.enc、stats.json、summaries/fragments
 → 只把密文产物推到公开仓库
```

安全要求：

- 私仓 2FA、只读 deploy key、最小权限、branch protection、secret scanning
- 禁止 fork PR 触发带 Secrets 的 workflow
- 公仓检查 Git 历史，别残留旧明文
- Release 附 SHA-256 清单

## 十、落地优先级

| 优先级 | 措施 | 作用 |
|---|---|---|
| P0 | 分章 AES-GCM + 随机 ID + 加密索引 + 无整本接口 | 数据层拿不到全文/路径 |
| P0 | 公仓只放 release + 明文设定/摘要/试读，源码放私仓 | 防止改两行绕过 |
| P0 | `/cwz --full` 保留，默认不输出原文 | 读者体验不变 |
| P1 | 摘要/片段加密 + 简单零宽水印 + 输出哈希日志 | 提高复制成本 |
| P1 | 行为检测 + 宽松日配额 + 跨进程计数 | 挡脚本批量扒取 |
| P1 | 密钥恢复码/离线备份 | 防作者自锁 |
| P2 | C++ DLL + 混淆 + Anti-VM/Anti-Debug | 对抗 REA/静态分析 |
| P2 | 多通道水印 + DPAPI 行为日志 | 提高清理成本 |
| P3 | VMP + 泄露比对 + 服务端可选追踪 | 最后加固 |

## 十一、必须接受的现实

- 公仓放源码 → 本地防护基本透明；默认源码放私仓。
- 本地能解密全量密文 → 专业逆向最终能解；目标不是绝对防。
- 本地水印可被清理，只能提高成本。
- 本地配额/日志可被删，只能挡脚本小子。
- 授权码绑定机器 → 必须有恢复机制，否则换机=全库401。
- VMP + 反调试易杀软误报，公开分发要谨慎。
- 真正可靠防批量，需要服务端按需下发；本方案是离线威慑级。

## 十二、验收指标

- 公开包中没有明文原文、没有主密钥、没有旧 Git 明文历史；
- 无 export/--all/--raw 等整本导出命令；
- A001 → 随机 chapter_id，不能按编号猜密文路径；
- `/cwz A001 --full` 可用，带动态水印；
- 正则清零宽后仍有版权行/哈希兜底；
- 日配额触发后降级/冷却，不误伤正常读者；
- 换机恢复流程可用，307篇不会集体锁死；
- 误报率可接受。
