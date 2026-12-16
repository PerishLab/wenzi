# Wenzi

开工与交付或关闭 Issue 前须阅读 [PerishLab 交付治理](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md)。该文件拥有组织级 Issue、pull request、验收、版本与发布政策；本文件仅保留本封域章程与硬约束，不复写组织法源。

## Question

纯 `.sx` 生态在完全不引入宿主 I/O、系统调用或有损隐式转换的前提下，如何确定性地表达定长字节序与结构化字节切片的双向编解码？此前，各应用与封域只能在业务源码内手写分散的移位、掩码与边界切片样板，缺乏统一的零宿主依赖编解码底座。

## Responsibility

Wenzi（正式封域 / Standing Bailiwick，`Project #19 · Simplex · Ecosystem`）拥有面向纯 `.sx` 的零宿主 I/O 字节序与结构化数据编解码 Lemma `perish/wenzi`。根 `simplex.toml`（`simplex.workspace/v1`）声明 `lemmas/wenzi` 成员；公开坐标经 Wharf 受控发布至 `https://simplex.perish.uk/perish/wenzi/<x.y.z>/<channel>/{source.tar, seal.toml}`，发行元数据归档于 `https://releases.wenzi.perish.uk`，外部核验规范通过 `plumb.toml` `[release.specs]` 指向 `https://specs.wenzi.perish.uk`。

- **Order**：位于 `lemmas/wenzi/order.sx`，基于只读切片游标 `Cursor` 与可变切片槽位 `Slot` 提供显式宽度（`1`、`2`、`4`、`8` 字节）的小端（`little` / `store`）与大端网络序（`big` / `network`）有界无溢出整数读写，越界或非法宽度显式返回 `Option.none` 或 `false`。
- **Compact**：位于 `lemmas/wenzi/compact.sx`，基于 `Reader` 与 `Writer` 视图提供无符号 `LEB128`（`u64`，上限 10 字节并拒绝截断、超 10 字节序列及第 10 字节 `> 0x01` 溢出）、有符号 ZigZag（`fold` / `expand`）与有符号 `LEB128`（`i64`）以及 QUIC 变长整数（RFC 9000 Section 16，1/2/4/8 字节大端前缀，最大 62 位）的纯内存编解码。
- **Hex**：位于 `lemmas/wenzi/hex.sx`，提供无查表纯算术小写十六进制编码（`encode`）与大小写不敏感解码（`decode`），显式拒绝奇数长度、目标切片容量不足及非十六进制字节。
- **Base**：位于 `lemmas/wenzi/base.sx`，基于 `Format`（`standard`、`web`、`padded`）提供标准 Base64（RFC 4648 Section 4）与 URL 安全 Base64URL（RFC 4648 Section 5，无填充与规范填充）编解码，严格拒绝非法长度、流中填充符、越界字符、目标容量不足及尾部未用填充位非零的非规范编码。
- **JSON** 提供 RFC 8259 的纯内存扫描、结构化查询和确定性序列化，位于 `lemmas/wenzi/json/`。`scan.Scanner.next` 按输入字节区间逐个返回词法记号，以 `Kind.end` 标记输入结束。`tree.parse` 使用调用方的节点与解码缓冲区，结果由 `Document.valid` 判定，根节点编号为 `1`。`node`、`item` 和 `find` 查询结构，`raw` 借用原始数字字节，`text` 借用原始或解码后的字符串字节。`number.Source` 的 `signed` 和 `whole` 提取可精确表示的 `i64` 与 `u64`。解析校验 UTF-8 与 UTF-16 代理对，拒绝同一对象中解码后重复的键，并限制容器嵌套为 64 层。`render.render` 写入调用方的 `order.Slot`，逐层按键的 UTF-8 字节排序，使用最短字符串转义并保留数字原始拼写。
- **TOML**：位于 `lemmas/wenzi/toml/`，提供面向 `simplex.toml` / `seal.toml` / `plumb.toml` 配置子集的纯内存解析、结构化查询与规范渲染。`tree.parse` 使用调用方的节点与解码缓冲区，接受注释、LF/CRLF 换行、根键与 `[table]`/`[table.subtable]` 表头、裸键与引号键、布尔值、`i64` 十进制整数（支持 `_` 分隔并拒绝前导零与悬挂下划线）、基本字符串（支持 `\"`、`\\`、`\b`、`\f`、`\n`、`\r`、`\t`、`\uXXXX`、`\UXXXXXXXX` 并拒绝非法 UTF-8/代理码位与未转义控制字符）、字面字符串以及多行同质字符串数组，严格拒绝同表重键、重复表头、未闭合结构、缺失 `=` 与行尾尾随杂项。`render.render` 写入调用方的 `order.Slot`，先按 UTF-8 字典序输出根键，再按规范表路径与表内键排序输出 LF 规范文本并保证解析往返一致。
- **Archive**：位于 `lemmas/wenzi/archive/`，提供零宿主 I/O 的确定性 POSIX `ustar`（`tar`）打包与严格解包。`pack.pack` 校验所有相对 POSIX 路径（拒绝空路径、前导/尾随 `/`、`\`、NUL、`.`/`..` 路径段、重复路径及超出 `prefix` 155B + `/` + `name` 100B 拆分上限），按 UTF-8 路径字典序确定性排列条目并输出 `mtime = 0`（`"00000000000\0"`）、规范 `mode`（`0000644`/`0000755`）、零化 `uid`/`gid` 与精确 512 字节 `ustar` 校验和头部及双零块终止符。`unpack.Reader` 与 `unpack.unpack` 逐块核验 `ustar\000` 魔数、无符号字节校验和、常规文件类型位（拒绝硬链接/符号链接/设备节点等）、路径安全、负载与补齐边界以及双零块结尾。
- **Deflate** 位于 `lemmas/wenzi/deflate/`，提供纯内存原始 DEFLATE（RFC 1951）、zlib（RFC 1950，`frame`）与 gzip（RFC 1952，`gzip`）编解码。压缩采用 8K LZ77 哈希、64 位匹配扩展、有界延迟匹配及存储/固定/动态 Huffman 块选择；解压采用 64 位位缓冲、双级表与 `u8x16` 回拷，支持 32 KiB 窗口、配额校验及多成员 gzip。`check.adler` 与 `check.crc` 提供 SIMD 加速校验。

## Invariants

- **零宿主能力导入**：`lemmas/wenzi` 严禁导入 `fs`、`net`、`process`、`clock`、`entropy`、`env` 或 `host` 等任何宿主运行时命名空间，全部例程保持纯内存确定性计算。
- **显式边界与宽度核验**：所有切片读写必须在访问字节前核验 `width`（仅接纳 `1`、`2`、`4`、`8`）与剩余切片长度，绝不依赖未检查下标截断或静默丢弃高位。
- **纯 `.sx` 结构与词法铁律**：全部源码遵守无注释、单字词表、`file <= 300`、`fanout <= 10`、`field <= 6`、`param <= 4`、无 `{ ... }` 骨架桩及零 SSA 克隆门禁。
- **无锁文件四元组封印**：`lemmas/wenzi/simplex.toml` 严守 `simplex.lemma/v1` 四元组坐标契约，禁止引入 `simplex.lock`，由 `simplex seal` 与 Wharf Create-Only S3 流程门控版本演进。

## Non-goals

- 不触碰文件描述符、网络套接字、环境变量、时钟或进程等任何宿主 I/O。
- 不实现密码学哈希、消息认证码、AEAD 或公钥签名原语（归属 `enigma`）。
- 不实现传输层连接、HTTP 状态机或在线网络协议客户端（归属 `wangluo`）。
- 不替代编译器内建字节切片、正则匹配或通用容器原语（归属 `simplex`）。

## Authorities

- [plumb.toml](plumb.toml) 与 `simplex.toml`：仓库骨架席位声明、封域身份（`ns = "wenzi"`）、Wharf 纯 Lemma 发布配置（`https://releases.wenzi.perish.uk`）、外部规范来源 `[release.specs]`（`https://specs.wenzi.perish.uk`）及 `simplex.workspace/v1` 成员清单。
- `lemmas/wenzi/simplex.toml`：`perish/wenzi` 四元组 Lemma 清单（`simplex.lemma/v1`）。
- 生态规划归于 [Project #19 (`Simplex · Ecosystem`)](https://github.com/orgs/PerishLab/projects/19)；边界变更、编解码扩展与验收统一记录于 `PerishLab/wenzi` GitHub Issues 与 pull requests。

## Verification

日常验证通过已安装的 `simplex` 驱动、`ectropy` 与 `plumb` 执行：
```sh
simplex format --check
simplex build --verify
simplex seal lemmas/wenzi
simplex specs <specs-dir>
ectropy .
plumb doctor .
```
提交与推送前须跑通 `simplex format --check`、`simplex build --verify`、`simplex seal lemmas/wenzi`、`simplex specs <specs-dir>`、`ectropy .` 及 `plumb doctor .`。

## Exit

- **退役（Retire）**：若 `Simplex` 语言标准层直接内建等价的定长字节序与结构化编解码原语且全生态完成迁移，则按治理程序冻结并退役本封域。
- **拆分（Split）**：若高阶媒体容器或专用大体积文档格式在零宿主编解码底座之外形成独立演进节奏与异构消费群，则拆分为独立下游封域并移交对应核验集。
