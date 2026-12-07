# Wenzi

开工与交付或关闭 Issue 前须阅读 [PerishLab 交付治理](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md)。该文件拥有组织级 Issue、pull request、验收、版本与发布政策；本文件仅保留本封域章程与硬约束，不复写组织法源。

## Question

纯 `.sx` 生态在完全不引入宿主 I/O、系统调用或有损隐式转换的前提下，如何确定性地表达定长字节序与结构化字节切片的双向编解码？此前，各应用与封域只能在业务源码内手写分散的移位、掩码与边界切片样板，缺乏统一的零宿主依赖编解码底座。

## Responsibility

Wenzi（正式封域 / Standing Bailiwick，`Project #19 · Simplex · Ecosystem`）拥有面向纯 `.sx` 的零宿主 I/O 字节序与结构化数据编解码 Lemma `perish/wenzi`。根 `simplex.toml`（`simplex.workspace/v1`）声明 `lemmas/wenzi` 成员与仓内私有核验工具 `tools/guard.sx`；公开坐标经 Wharf 受控发布至 `https://simplex.perish.uk/perish/wenzi/<x.y.z>/<channel>/{source.tar, seal.toml}`，发行元数据归档于 `https://releases.wenzi.perish.uk`。

- **Order**：位于 `lemmas/wenzi/order.sx`，基于只读切片游标 `Cursor` 与可变切片槽位 `Slot` 提供显式宽度（`1`、`2`、`4`、`8` 字节）的小端（`little` / `store`）与大端网络序（`big` / `network`）有界无溢出整数读写，越界或非法宽度显式返回 `Option.none` 或 `false`。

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

- [plumb.toml](plumb.toml) 与 `simplex.toml`：仓库骨架席位声明、封域身份（`ns = "wenzi"`）、Wharf 纯 Lemma 发布配置（`https://releases.wenzi.perish.uk`）及 `simplex.workspace/v1` 成员清单。
- `lemmas/wenzi/simplex.toml`：`perish/wenzi` 四元组 Lemma 清单（`simplex.lemma/v1`）。
- 生态规划归于 [Project #19 (`Simplex · Ecosystem`)](https://github.com/orgs/PerishLab/projects/19)；边界变更、编解码扩展与验收统一记录于 `PerishLab/wenzi` GitHub Issues 与 pull requests。

## Verification

日常验证通过已安装的 `simplex` 驱动、`ectropy` 与 `plumb` 执行：
```sh
simplex build --verify
simplex guard
simplex seal lemmas/wenzi
ectropy .
plumb doctor .
```
提交与推送前须跑通 `simplex guard`、`simplex seal lemmas/wenzi`、`ectropy .` 及 `plumb guard`。

## Exit

- **退役（Retire）**：若 `Simplex` 语言标准层直接内建等价的定长字节序与结构化编解码原语且全生态完成迁移，则按治理程序冻结并退役本封域。
- **拆分（Split）**：若高阶媒体容器或专用大体积文档格式在零宿主编解码底座之外形成独立演进节奏与异构消费群，则拆分为独立下游封域并移交对应核验集。
