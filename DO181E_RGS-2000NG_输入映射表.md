# DO181E-RGS-2000NG 输入映射表

## 项目约定值

| 参数 | 约定值 | 适用范围 |
|---|---|---|
| Transponder Address (hex) | 666666 | 各测试模式下适用的同名字段 |
| Power (dBm) | -21 | 单询问模式、连续波模式下的同名字段 |
| Power Level (dBm) | -21 | 双询问模式、询问表模式、块传输模式下的同名字段 |
| PRF (Hz) | 45 | 各测试模式下适用的同名字段 |

- 对于适用参数，若 MOPS 无相关要求（含公共测试条件及引用条款），则填写项目约定值，映射规则栏不重复定义。

## 被测机能力约定

| 能力项 | 约定值 | 可选值与适用范围 |
|---|---|---|
| 应答机等级 | Class 2 | `Class 1` / `Class 2`（§2.4.2.2.4 Steps 2/3） |
| Mode S 应答等级 | Level 2 | `Level 1` / `Level 2` / `Level 3` / `Level 4`（§2.4.2.2.2 Steps 3/4；§2.4.2.2.4 Steps 1/2/3） |
| 增强数据链协议 | 支持 | `支持` / `不支持`（§2.4.2.2.4 Steps 1/2/3；§2.4.2.12.3 Step 7） |
| Extended Squitter 能力 | 支持 | `支持` / `不支持`（§2.4.2.2.2 Step 3） |
| Uplink Interface 存储设计 | Storage | `Storage` / `No-Storage`（§2.4.2.12.3 Steps 2/3/4） |
| Downlink Interface 存储设计 | Storage | `Storage` / `No-Storage`（§2.4.2.12.3 Steps 6/7/8） |
| SPR 参考设计 | From P6 | `From P2` / `From P6`（§2.4.2.5 Steps 8/9） |
| 支持的 Mode S 上行格式 | UF0、UF4、UF5、UF11、UF16、UF20、UF21 | 按实际支持的 UF 列出，如 `UF0、UF4、UF5、UF11、UF16、UF20、UF21`（§2.4.2.12.3 Steps 1/2/5） |

- 确认具体能力基线后按此裁剪对应测试分支；标注为 `待确认` 的能力项不单独触发待核实阻塞，暂按原 MOPS 条件分支处理。

## 映射规则约定

- 每个测试项按 `父节公共参数 → 同级引用参数 → 本项增量参数` 三级追溯，仅继承具有明确适用或引用关系的参数。
- 综合 MOPS 测试需求、项目约定值及 RGS 默认值判定参数配置必要性。
- `-` = 所有适用测试分项均无需配置或项目明确排除；整表参数均为 `-` 时删除整表。
- `直接提取 + 提取对象` = 无需额外转换；半结构化表达式 = 需要推导或转换；分类待核实标记 = 存在未解决的证据缺口。
- 留空 = 尚未制定规则；历史留空沿用原有语义。

### 历史兼容约定（仅适用于 2.6.x.x.x、2.7.x.x.x）

- 按“适用”条件判定是否启用对应模式，不适用则整节删除。
- `直接抄写` = MOPS 显式给出；`推理生成` = MOPS 线索推导；`-` = MOPS 没有涉及或采用 RGS 默认值无需配置。

---

## 2.4.2.x.x

### Step 1

#### 1.1 单询问模式

##### 1.1.1 询问设置

| Mode | PRF (Hz) | Power (dBm) | Frequency (MHz) | PRF Sync |
|---|---|---|---|---|
| 直接提取询问类型 | 若本项及适用引用未另定询问率 → ATCRBS 为 450±25，All-Call 或 Mode S 为 45±5（依据：DO-181E §2.4.1.h(1)(f)） | 若本项及适用引用未另定信号电平 → -60±3；若要求 MTL+Δ → 对应条件下的实测 MTL+Δ，Δ 为原文相对量；MTL 须匹配询问类别、频率、天线通路及测量参考面；若要求 -80.5 dBm 起始序列或以实测 MTL 为终点的不足 1 dB 末步 →【待核实：RGS】原文已明确电平及步进要求，模板标注 1 dB 步进，缺少分数 dB 的可设定性及精度依据，不得舍入（依据：DO-181E §2.4.1.h(1)(e)、§2.4.2.1 Step 9 e、h；RGS 输入模板 §1.1.1；RGS-OM-S5 §5.11.7） | 直接提取询问频率 | - |

###### 1.1.1.1 Mode A 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|
| 直接提取 P1-P2 脉冲间隔 | 直接提取 P1-P3 脉冲间隔 | 直接提取 P1 脉冲宽度 | 直接提取 P2 脉冲宽度 | 直接提取 P3 脉冲宽度 | - | 若要求 P2 与 P1 等电平或低于 P1 指定差值 →【待核实：RGS】MOPS 已明确等电平及低 9 dB 的测试关系；缺少该字段数值零点、CAL 含义及与 P1 功率基准的联动依据，不能将脉冲间差值直接赋值（依据：DO-181E §2.4.2.4 Steps 1～3、8、9、§2.2.5.1；RGS-OM-S3 §3.4.4.1.1；RGS-OM-S5 §5.11.17.4.5） | - | - | - | - |

###### 1.1.1.2 Mode C 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|
| - | 直接提取 P1-P3 脉冲间隔 | 直接提取 P1 脉冲宽度 | - | 直接提取 P3 脉冲宽度 | - | - | - | - | - | - |

###### 1.1.1.3 Mode A Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | 直接提取 P1-P3 脉冲间隔 | - | - | - | - | - | - | - | - | 若按 P4 相对 P3 的电平扫描 →【待核实：RGS】MOPS 已明确相对 P3 从 -10 至 0 dB 扫描；缺少该字段数值零点、CAL 含义及 P3 参考电平的对应依据，不能将脉冲间差值直接赋值（依据：DO-181E §2.4.2.5 Steps 1、2、§2.2.6.1.1、§2.2.6.1.2；RGS-OM-S3 §3.4.4.1.1；RGS-OM-S5 §5.11.17.4.5） | - | - | - |

###### 1.1.1.4 Mode C Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | 直接提取 P1-P3 脉冲间隔 | - | - | - | - | - | - | - | - | 若按 P4 相对 P3 的电平扫描 →【待核实：RGS】MOPS 已明确相对 P3 从 -10 至 0 dB 扫描；缺少该字段数值零点、CAL 含义及 P3 参考电平的对应依据，不能将脉冲间差值直接赋值（依据：DO-181E §2.4.2.5 Steps 1、2、§2.2.6.1.1、§2.2.6.1.2；RGS-OM-S3 §3.4.4.1.1；RGS-OM-S5 §5.11.17.4.5） | - | - | - |

###### 1.1.1.5 Mode A/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 直接提取 P1-P2 脉冲间隔 | 直接提取 P1-P3 脉冲间隔 | 直接提取 P3-P4 脉冲间隔 | 直接提取 P1 脉冲宽度 | - | 直接提取 P3 脉冲宽度 | - | - | 若执行 SLS 脉冲电平比试验 →【待核实：RGS】本项明确继承 Steps 1～3 的 P2/P1 电平关系；缺少本询问类型下数值零点、CAL 含义及 P1 基准联动依据，不凭名称复用仪器赋值（依据：DO-181E §2.4.2.4 Step 4、§2.2.5.1；RGS-OM-S3 §3.4.4.1.1；RGS-OM-S5 §5.11.17.4.5） | - | 若按 P4 相对 P3 的电平扫描 →【待核实：RGS】MOPS 已明确相对 P3 从 -10 至 0 dB 扫描；缺少该字段数值零点、CAL 含义及 P3 参考电平的对应依据，不能将脉冲间差值直接赋值（依据：DO-181E §2.4.2.5 Steps 1、2、§2.2.6.1.1、§2.2.6.1.2；RGS-OM-S3 §3.4.4.1.1；RGS-OM-S5 §5.11.17.4.5） | - | - | - |

###### 1.1.1.6 Mode C/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | 直接提取 P1-P3 脉冲间隔 | 直接提取 P3-P4 脉冲间隔 | 直接提取 P1 脉冲宽度 | - | 直接提取 P3 脉冲宽度 | - | - | - | - | 若按 P4 相对 P3 的电平扫描 →【待核实：RGS】MOPS 已明确相对 P3 从 -10 至 0 dB 扫描；缺少该字段数值零点、CAL 含义及 P3 参考电平的对应依据，不能将脉冲间差值直接赋值（依据：DO-181E §2.4.2.5 Steps 1、2、§2.2.6.1.1、§2.2.6.1.2；RGS-OM-S3 §3.4.4.1.1；RGS-OM-S5 §5.11.17.4.5） | - | - | - |

###### 1.1.1.7 Mode S 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P6 (µs) | Pulse Spacing P1-SPR (µs) | Pulse Spacing P1-P5 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width End P6 (µs) | Pulse Width P5 (µs) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P6 (dB) | Power Dev (dB) | Time (µs) | SLS | Type | Comm-B Register (hex) | Interrogator Identifier (dec) | Interrogation Name | Transponder Address (hex) | Frame Details | Frame (hex) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | 若以 P2 为参考 → t(P1,P2)+t(P2,SPR)；若以 P6 为参考 → t(P1,P6)+t(P6,SPR)；t 为对应前沿或 SPR 间隔，变化范围沿用本项（依据：DO-181E §2.4.2.5 Steps 8、9、§2.2.6.4；RGS 输入模板 §1.1.1.7） | - | - | - | 若采用标准 P6 波形 → 0.5，为末数据 chip 后至 P6 尾沿的保护间隔（依据：DO-181E §2.4.1.h(3)、§2.1.11.4 注及图 2-2；RGS 输入模板 §1.1.1.7；RGS-OM-S5 §5.11.17.4.5） | - | - | - | - | - | - | 若用 UF20 承载本项规定的 MA 内容 →【待核实：RGS】本批 MA、RR 及 DI/SD 需求已由具体分项和标准 Comm-A 定义确定；缺少 Elementary/Enhanced 对手工报文内容、字段可编辑性及联动的定义，不能按名称推选（依据：DO-181E §2.4.1.h(3)(d)、§2.4.2.1 Step 9、§2.4.2.12.3 Steps 7、8；RGS 输入模板 §1.1.1.7；RGS-OM-S3 §3.4.4.1.1） | 若配置本批 UF20 →【待核实：RGS】MOPS 已明确 RR 及适用 DI/RRS 对请求数据源的编码；缺少本界面字段是否自动改写 RR/SD、与 Type 的联动及本批可编辑范围的依据，不以寄存器名称替代协议字段（依据：DO-181E §2.2.14.4.35、§2.2.19.2.1.1、§2.4.2.12.3 Steps 7、8；RGS 输入模板 §1.1.1.7；RGS-OM-S3 §3.4.4.1.1） | 若配置本批 UF20 →【待核实：RGS】MOPS 已区分 DI=0、1、7 的 IIS 与 DI=3 的 SIS/SI；缺少此界面字段对应 IIS 或 SI、与 Type 及手工 SD 的联动依据，不能代替 SD-IIS 或填入 UUT 地址（依据：DO-181E §2.2.14.4.36、§2.2.14.4.37、§2.2.19.2.1.1；RGS 输入模板 §1.1.1.7；RGS-OM-S3 §3.4.4.1.1） | 直接提取 UF 消息名称 | 若 UF=11 → FFFFFF，用于按全 1 地址生成 AP，不随被测机 AA 扫描；其余 UF 若本项及适用引用未另定地址 → AAAAAA；本项规定的正确寻址须使用 UUT 实际生效地址（依据：DO-181E §2.4.1.h(1)(g)、h(3)(a)、§2.4.2.12.1；RGS-OM-S5 §5.11.17.4.4） | - | - |

####### 1.1.1.7.1 Frame Details 子表 UF0

| UF (dec) | Spare (dec) | Reply Length (dec) | Spare (dec) | Acquisition Special (dec) | BD (dec) | Spare (dec) |
|---|---|---|---|---|---|---|
| 直接提取 UF | - | - | - | 直接提取 AQ | - | - |

####### 1.1.1.7.2 Frame Details 子表 UF4

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) |
|---|---|---|---|---|---|
| 直接提取 UF | 若需按非选择性 Comm-B 协议关闭已传输事务并推进队列 → 4；不以该命令替代接口取消，也不替代多站协议的 MBS=2 结束命令（依据：DO-181E §2.2.19.1.12.4、§2.4.2.12.6 Steps 2～4） | 若仅要求长应答且未指定 RR 或消息内容 → 16；若按机载发起 Comm-B 协议提取消息且未另定 RR → 16，并满足 DI≠7 或 DI=7 且 RRS=0（依据：DO-181E §2.4.2.2.2 Step 3、§2.2.14.4.35、§2.2.19.1.12.4） | 直接提取 DI | 若需将整体 SD 或 DI 对应子字段写入 →【待核实：RGS】MOPS 已明确 SD 位 17～32 及各 DI 布局；缺少该仪器字段对应原始位号和位序的依据，不能凭 4 位范围推定其始终表示协议 IIS；DI=3 使用 SIS，多站 IIS 须非零并满足站点一致性（依据：DO-181E §2.2.14.4.36、§2.2.19.2.1.1、§2.4.2.12.6 Step 3；RGS 输入模板对应 UF 子表；RGS-OM-S3 §3.4.4.1.1） | 若需将整体 SD 或 DI 对应子字段写入 →【待核实：RGS】MOPS 已明确 DI=0、1、3、7 的 SD 子字段布局；缺少本仪器字段是否直接承载原始位 21～32、位序及编辑联动的依据，不能仅凭 12 位范围拆写或统一置零（依据：DO-181E §2.2.14.4.36、§2.2.19.2.1.1；RGS 输入模板对应 UF 子表；RGS-OM-S3 §3.4.4.1.1） |

####### 1.1.1.7.3 Frame Details 子表 UF5

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) |
|---|---|---|---|---|---|
| 直接提取 UF | - | - | - | - | - |

####### 1.1.1.7.4 Frame Details 子表 UF11

| UF (dec) | Probability of Reply (dec) | Interrogator Code (dec) | Code Label (dec) | Spare (dec) |
|---|---|---|---|---|
| 直接提取 UF | 若仅规定标准 Mode S-Only All-Call 且本项及适用引用未另定 PR → 8（依据：DO-181E §2.4.1.h(3)(a)、§2.2.14.4.31） | - | - | - |

####### 1.1.1.7.5 Frame Details 子表 UF16

| UF (dec) | SPARE (dec) | RL (dec) | SPARE (dec) | AQ (dec) | SPARE (dec) | MU-UDS (dec) | SPARE (dec) | MU-MTB (dec) | MU-CVC (dec) | MU-VRC (dec) | MU-CHC (dec) | MU-HRC (dec) | SPARE (dec) | MU-HSB (dec) | MU-VSB (dec) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 直接提取 UF | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |

####### 1.1.1.7.6 Frame Details 子表 UF20

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) | MA-DP (dec) | MA-MP (dec) | MA-M/CH (dec) | MA-SLC (dec) |
|---|---|---|---|---|---|---|---|---|---|
| 直接提取 UF | 直接提取 PC | 若要求标准 Comm-A 高度询问且本项及适用引用未另定 RR → 20；本项明确给出的 RR 序列仍逐项提取（依据：DO-181E §2.4.1.h(3)(d)、§2.4.2.12.3 Steps 7、8） | 直接提取 DI | 若需将整体 SD 或 DI 对应子字段写入 →【待核实：RGS】MOPS 已明确 SD 位 17～32 及各 DI 布局；缺少该仪器字段对应原始位号和位序的依据，不能凭 4 位范围推定其始终表示协议 IIS；DI=3 使用 SIS，多站 IIS 须非零并满足站点一致性（依据：DO-181E §2.2.14.4.36、§2.2.19.2.1.1、§2.4.2.12.6 Step 3；RGS 输入模板对应 UF 子表；RGS-OM-S3 §3.4.4.1.1） | 若需将整体 SD 或 DI 对应子字段写入 →【待核实：RGS】MOPS 已明确 DI=0、1、3、7 的 SD 子字段布局；缺少本仪器字段是否直接承载原始位 21～32、位序及编辑联动的依据，不能仅凭 12 位范围拆写或统一置零（依据：DO-181E §2.2.14.4.36、§2.2.19.2.1.1；RGS 输入模板对应 UF 子表；RGS-OM-S3 §3.4.4.1.1） | 若需配置规定的完整 MA →【待核实：RGS】MOPS 已明确 MA 为位 33～88 的 56 位字段及本批规定内容；现有四子字段不足以覆盖完整 MA，缺少本字段原始位号、与 Type 的联动及完整 MA 配置路径的仪器依据，不能凭名称及位宽拆写（依据：DO-181E §2.2.14.4.20、§2.4.1.h(3)(d)、§2.4.2.1 Step 9；RGS 输入模板 §1.1.1.7 及 UF20 子表；RGS-OM-S3 §3.4.4.1.1、RGS-OM-S5 §5.11.17.4.4） | 若需配置规定的完整 MA →【待核实：RGS】MOPS 已明确 MA 为位 33～88 的 56 位字段及本批规定内容；现有四子字段不足以覆盖完整 MA，缺少本字段原始位号、与 Type 的联动及完整 MA 配置路径的仪器依据，不能凭名称及位宽拆写（依据：DO-181E §2.2.14.4.20、§2.4.1.h(3)(d)、§2.4.2.1 Step 9；RGS 输入模板 §1.1.1.7 及 UF20 子表；RGS-OM-S3 §3.4.4.1.1、RGS-OM-S5 §5.11.17.4.4） | 若需配置规定的完整 MA →【待核实：RGS】MOPS 已明确 MA 为位 33～88 的 56 位字段及本批规定内容；现有四子字段不足以覆盖完整 MA，缺少本字段原始位号、与 Type 的联动及完整 MA 配置路径的仪器依据，不能凭名称及位宽拆写（依据：DO-181E §2.2.14.4.20、§2.4.1.h(3)(d)、§2.4.2.1 Step 9；RGS 输入模板 §1.1.1.7 及 UF20 子表；RGS-OM-S3 §3.4.4.1.1、RGS-OM-S5 §5.11.17.4.4） | 若需配置规定的完整 MA →【待核实：RGS】MOPS 已明确 MA 为位 33～88 的 56 位字段及本批规定内容；现有四子字段不足以覆盖完整 MA，缺少本字段原始位号、与 Type 的联动及完整 MA 配置路径的仪器依据，不能凭名称及位宽拆写（依据：DO-181E §2.2.14.4.20、§2.4.1.h(3)(d)、§2.4.2.1 Step 9；RGS 输入模板 §1.1.1.7 及 UF20 子表；RGS-OM-S3 §3.4.4.1.1、RGS-OM-S5 §5.11.17.4.4） |

####### 1.1.1.7.7 Frame Details 子表 UF21

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) | MA-DP (dec) | MA-MP (dec) | MA-M/CH (dec) | MA-SLC (dec) |
|---|---|---|---|---|---|---|---|---|---|
| 直接提取 UF | - | - | - | - | - | - | - | - | - |

###### 1.1.1.8 P1-P2 询问

无需配置专属询问参数。

###### 1.1.1.9 Pulse 询问

| Pulse Width (µs) | Pulse Level (Power Dev) P1 (dB) |
|---|---|
| - | - |

###### 1.1.1.10 DME 12 µs Spacing 询问

无需配置专属询问参数。

###### 1.1.1.11 DME 30 µs Spacing 询问

无需配置专属询问参数。

###### 1.1.1.12 Alternate Mode A/Mode C 询问

| 询问 | Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mode A | - | - | - | - | - | - | - | - | - | - | - |
| Mode C | - | - | - | - | - | - | - | - | - | - | - |

##### 1.1.2 仪器设置

| Cable Loss (dB) | Cable Loss Bottom (dB) | Suppression Out | Suppression (%) | Interference Pulse | Scope Trigger | Interr Trigger Offset (µs) |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

##### 1.1.3 干扰脉冲

| Pulse Spacing Start (µs) | P1-P2 Enable | Pulse Spacing P1-P2 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | P1/P2 Pulse | Pulse Level (Power Dev) (dB) |
|---|---|---|---|---|---|---|
| 以主询问 P1 为零点：若干扰在 P2 前 d → t(P1,P2)-d；若在 P3 前 d → t(P1,P3)-d；若在 P4 前 d → t(P1,P3)+t(P3,P4)-d；若为 S1 → -2；t 为主询问相应脉冲前沿间隔；若结果超出 -14.975～393 →【待核实：RGS】规定时序已明确，但超过本模式干扰位置范围；缺少在该模式下保持规定时序的实现依据，须核实与功能映射模式分项的对应，不平移或截断时序（依据：DO-181E §2.4.2.5 Step 10、§2.4.2.7 Steps 5、8、10、§2.2.8.7；RGS-OM-S3 §3.4.4.1.3、RGS-OM-S5 §5.11.3.2） | - | - | 若干扰脉冲为 S1 → 取主询问 P1 的脉宽（依据：DO-181E §2.2.8.7） | - | 若需以数值控制干扰脉冲功率偏差 → VAR，与功率偏差字段联动（依据：RGS-OM-S3 §3.4.4.1.3） | 若要求干扰脉冲相对主询问脉冲等电平或具有指定差值 →【待核实：RGS】MOPS 已明确 Step 5 相对 P2、Step 8 相对 P4 等电平，以及 Step 10 的 S1 相对 P1 为 -6、-3、0 dB；缺少 VAR 数值零点及其与顶部 Power 和各主脉冲基准的对应依据，不能将脉冲间差值直接赋值或把 CAL 当作零偏差（依据：DO-181E §2.4.2.7 Steps 5、8、10、§2.2.8.7；RGS-OM-S3 §3.4.4.1.3、RGS-OM-S5 §5.11.3.3） |

#### 1.2 双询问模式

##### 1.2.1 询问设置

| 询问 | Mode | PRF (Hz) | Power Level (dBm) | Frequency (MHz) | PRF Sync | Sync |
|---|---|---|---|---|---|---|
| 询问1 | 直接提取询问1类型 | 配对发送 → 两路采用同一重复时基；本项及适用引用明定的配对询问率优先；未另定时，§2.4.2.6 Step 2 两路为 45±5，Steps 4、7I 两路沿用主机的 450±25；其余以受测基准询问取标准率，ATCRBS 或抑制对为 450±25，All-Call 为 45±5，不逐路套用不同标准率破坏配对（依据：DO-181E §2.4.1.h(1)(f)、§2.4.2.4、§2.4.2.6、§2.4.2.7 Step 5；RGS-OM-S3 §3.4.4.2.1） | 若前置 Pulse 继承 §2.4.2.4 Step 3 或 Step 4 中的 Step 3 →【待核实：MOPS/RGS】原文继承前置脉冲等于 P1、P2，而 P2 又比 P1 低 9 dB，缺少等幅对象的条文解释及两路仪器基准依据；若其余前置 Pulse 需与询问2的 P1/P2 等电平 →【待核实：RGS】缺少两路顶部功率与目标 RF 脉冲实际电平的联动基准，不能将脉冲偏差直接当作逐路功率；若非上述前置 Pulse 且需 MTL+Δ → 对应询问类别、频率、通路及参考面下的实测 MTL+Δ；其他显式电平及调整过程按本项提取；若本项及适用引用未另定电平且不属于上述待核实条件 → -60±3（依据：DO-181E §2.4.1.h(1)(e)、§2.4.2.4 Steps 1～4、§2.4.2.7 Step 5；试跑报告 §4.2；RGS-OM-S3 §3.4.4.2.1） | - | 若询问1为 Pulse 或 P1-P2 且需按规定间隔与询问2配对 → ON；Mode S、ATCRBS 及 All-Call 不适用此开关；不以该开关保证载波相干性（依据：RGS-OM-S3 §3.4.4.2.1；RGS-OM-S5 §5.11.17.2.10） | OFF，与本批受测询问2的 Sync=ON 互斥；只选择测量应答，不控制发送时序（依据：DO-181E §2.4.2.4、§2.4.2.6、§2.4.2.7 Step 5；RGS-OM-S3 §3.4.4.2.1） |
| 询问2 | 直接提取询问2类型 | 配对发送 → 两路采用同一重复时基；本项及适用引用明定的配对询问率优先；未另定时，§2.4.2.6 Step 2 两路为 45±5，Steps 4、7I 两路沿用主机的 450±25；其余以受测基准询问取标准率，ATCRBS 或抑制对为 450±25，All-Call 为 45±5，不逐路套用不同标准率破坏配对（依据：DO-181E §2.4.1.h(1)(f)、§2.4.2.4、§2.4.2.6、§2.4.2.7 Step 5；RGS-OM-S3 §3.4.4.2.1） | 若需 MTL+Δ → 对应询问类别、频率、通路及参考面下的实测 MTL+Δ；显式电平、序列和寻找规定应答效率的电平调整过程按本项提取，不以固定电平替代；若本项及适用引用未另定电平 → -60±3；只配置本路顶部功率，不以天线 Power Dev 表示脉冲间差值（依据：DO-181E §2.4.1.h(1)(e)、§2.4.2.4、§2.4.2.6；RGS-OM-S3 §3.4.4.2.1；RGS-OM-S5 §5.11.17.2.6） | - | - | ON，本批测量取询问2的应答或无应答结果，与询问1的 Sync=OFF 互斥（依据：DO-181E §2.4.2.4、§2.4.2.6、§2.4.2.7 Step 5；RGS-OM-S3 §3.4.4.2.1） |

###### 1.2.1.1 双询问设置

| P1 to P1 Spacing (µs) | Interlaced Interr | Ratio |
|---|---|---|
| 令询问1的 P1 为零点、询问2的 P1 为 Δ：若前置 Pulse 在询问2的 P2 前 d → Δ=d-t2(P1,P2)；若 d 从询问1的参考脉冲前沿或 SPR 至询问2的 P1 计 → Δ=t1(P1,参考点)+d，尾沿参考还须加该脉冲宽度；抑制时长 S 从询问1的 P2 前沿计 → Δ=t1(P1,P2)+S；保留本项扫描及停止条件，Δ 须在 0～400 内；若 §2.4.2.4 Steps 5、7 沿用初始“followed after 50 µs” →【待核实：MOPS】该 50 µs 未明确以前一脉冲对的哪个边沿为基准，不擅定初始 Δ；t1、t2 为各路实际间隔（依据：DO-181E §2.4.2.4、§2.4.2.6 Steps 2、4、7I、§2.4.2.7 Step 5、§2.2.7.2.1；试跑报告 §4.2；RGS-OM-S5 §5.11.17.2.5；S3 §3.4.4.2.1.1 的 P1-P2 说明不作跨询问间隔定义） | - | - |

###### 1.2.1.2 询问脉冲设置

####### 1.2.1.2.1 Mode A 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | SLS |
|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | 若要求 P2 与 P1 等电平或低 9 dB →【待核实：RGS】缺少数值零点、CAL 及与本路顶部功率/P1 的联动依据；若要求只发 P1-P3 脉冲对而不含 P2 →【待核实：RGS】需明确主 RF P2 的关闭路径及与 Pulse Level 的联动，模板和 S3 将 SLS 定义为 SUPP 输出，S5 却称其控制 RF P2，不能用 SUPP 开关替代（依据：DO-181E §2.4.2.4 Steps 1～3、5、7；RGS 输入模板 §1.2.1.2.1；RGS-OM-S3 §3.4.4.2.1.2；RGS-OM-S5 §5.11.17.2.7、§5.11.17.2.11） | - | - |

####### 1.2.1.2.2 Mode C 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | SLS |
|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | 若要求只发 P1-P3 脉冲对而不含 P2 →【待核实：RGS】需明确主 RF P2 的关闭路径、OFF/CAL 与本路配置的联动；模板和 S3 的 SLS 为 SUPP 输出，而 S5 称其控制 RF P2，不能按字段名称或默认开关状态推定关闭方式（依据：DO-181E §2.4.2.4 Steps 5、7；RGS 输入模板 §1.2.1.2.2；RGS-OM-S3 §3.4.4.2.1.2；RGS-OM-S5 §5.11.17.2.7、§5.11.17.2.11） | - | - |

####### 1.2.1.2.3 Mode A Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - | - |

####### 1.2.1.2.4 Mode C Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - | - |

####### 1.2.1.2.5 Mode A/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | 若继承 SLS 试验的 P2/P1 等电平或低 9 dB 关系 →【待核实：RGS】缺少本询问类型下数值零点、CAL、P1 基准及主 RF P2 控制的联动依据，不凭名称复用单询问赋值，也不用 SUPP 输出替代 RF P2（依据：DO-181E §2.4.2.4 Step 4；RGS 输入模板 §1.2.1.2.5；RGS-OM-S3 §3.4.4.2.1.2；RGS-OM-S5 §5.11.17.2.7、§5.11.17.2.11） | - | - | - |

####### 1.2.1.2.6 Mode C/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - | - |

####### 1.2.1.2.7 Mode S 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P6 (µs) | Pulse Spacing P1-SPR (µs) | Pulse Spacing P1-P5 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width End P6 (µs) | Pulse Width P5 (µs) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P6 (dB) | SLS | Type | Comm-B Register (hex) | Interrogator Identifier (dec) | Interrogation Name | Transponder Address (hex) | Frame Details | Frame (hex) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | 若采用标准 P6 波形 → 0.5，为末数据 chip 后至 P6 尾沿的保护间隔（依据：DO-181E §2.4.1.h(3)、§2.1.11.4 注；RGS 输入模板 §1.2.1.2.7；RGS-OM-S5 §5.11.17.2.7） | - | - | - | - | - | - | - | 直接提取 UF 消息名称 | 若 UF4 为本项广播询问或 UF=11 → FFFFFF；分别用于广播寻址或 Mode S-Only All-Call 的 AP 生成，不填被测机离散地址（依据：DO-181E §2.4.2.6 Step 2、§2.4.1.h(3)(a)；RGS-OM-S5 §5.11.17.2.4） | - | - |

######## 1.2.1.2.7.1 Frame Details 子表 UF0

| UF (dec) | Spare (dec) | Reply Length (dec) | Spare (dec) | Acquisition Special (dec) | BD (dec) | Spare (dec) |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

######## 1.2.1.2.7.2 Frame Details 子表 UF4

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) |
|---|---|---|---|---|---|
| 直接提取 UF | - | - | - | - | - |

######## 1.2.1.2.7.4 Frame Details 子表 UF11

| UF (dec) | Probability of Reply (dec) | Interrogator Code (dec) | Code Label (dec) | Spare (dec) |
|---|---|---|---|---|
| 直接提取 UF | 若本项及适用引用未另定 PR → 8，沿用标准 Mode S-Only All-Call（依据：DO-181E §2.4.1.h(3)(a)、§2.4.2.6 Steps 4、7I） | 若本项要求 II≠0 → 取 1～15 的有效 II 代码，与 CL=0 配对；不擅定唯一站号（依据：DO-181E §2.4.2.6 Step 4、§2.2.14.4.9、§2.2.14.4.18） | - | - |

######## 1.2.1.2.7.6 Frame Details 子表 UF20

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) | MA-DP (dec) | MA-MP (dec) | MA-M/CH (dec) | MA-SLC (dec) |
|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - |

####### 1.2.1.2.8 P1-P2 询问

无需配置专属询问参数。

####### 1.2.1.2.9 Pulse 询问

| Pulse Width (µs) | Pulse Level (Power Dev) P1 (dB) |
|---|---|
| 直接提取前置脉冲宽度 | - |

####### 1.2.1.2.10 DME 12 µs Spacing 询问

无需配置专属询问参数。

####### 1.2.1.2.11 DME 30 µs Spacing 询问

无需配置专属询问参数。

####### 1.2.1.2.12 Alternate Mode A/Mode C 询问

| 询问 | Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | SLS |
|---|---|---|---|---|---|---|---|---|---|
| Mode A | - | - | - | - | - | - | - | - | - |
| Mode C | - | - | - | - | - | - | - | - | - |

##### 1.2.2 仪器设置

| Cable Loss (dB) | Cable Loss Bottom (dB) | Suppression Out | Suppression (%) | Interference Pulse | Scope Trigger | Interr Trigger Offset (µs) |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

##### 1.2.3 干扰脉冲

| Pulse Spacing Start (µs) | P1-P2 Enable | Pulse Spacing P1-P2 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | P1/P2 Pulse | Pulse Level (Power Dev) (dB) |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

#### 1.3 询问表模式

##### 1.3.1 询问设置

| 询问 | Enable | Sync | Message Type | Message Name | Power Level (dBm) |
|---|---|---|---|---|---|
| 询问1 | - | 当前表项为本次测量对象 → ON；其余 → OFF；全表仅一个 ON，需测不同询问时依次切换，不改变发射速率或表项顺序（依据：DO-181E §2.4.2.2.4 Step 2、§2.4.2.12.3 Steps 5、7；RGS-OM-S3 §3.4.4.3.1；RGS-OM-S5 §5.11.17.3.12） | 若为 ATCRBS 或 ATCRBS 型 All-Call → ATCRBS Interrogation；若为 UF 消息 → Mode S Interrogation（依据：RGS 输入模板 §1.3.1；RGS-OM-S3 §3.4.4.3.1） | 直接提取询问消息名称 | 若本项及适用引用未另定本表项电平 → -60±3；本项明定的电平直接提取，仅作用于当前表项顶部天线，不以全表或天线偏差替代（依据：DO-181E §2.4.1.h(1)(e)；RGS-OM-S3 §3.4.4.3.1；RGS-OM-S5 §5.11.17.3.9） |
| 询问2 | - | 当前表项为本次测量对象 → ON；其余 → OFF；全表仅一个 ON，需测不同询问时依次切换，不改变发射速率或表项顺序（依据：DO-181E §2.4.2.2.4 Step 2、§2.4.2.12.3 Steps 5、7；RGS-OM-S3 §3.4.4.3.1；RGS-OM-S5 §5.11.17.3.12） | 若为 ATCRBS 或 ATCRBS 型 All-Call → ATCRBS Interrogation；若为 UF 消息 → Mode S Interrogation（依据：RGS 输入模板 §1.3.1；RGS-OM-S3 §3.4.4.3.1） | 直接提取询问消息名称 | 若本项及适用引用未另定本表项电平 → -60±3；本项明定的电平直接提取，仅作用于当前表项顶部天线，不以全表或天线偏差替代（依据：DO-181E §2.4.1.h(1)(e)；RGS-OM-S3 §3.4.4.3.1；RGS-OM-S5 §5.11.17.3.9） |
| … | - | 当前表项为本次测量对象 → ON；其余 → OFF；全表仅一个 ON，需测不同询问时依次切换，不改变发射速率或表项顺序（依据：DO-181E §2.4.2.2.4 Step 2、§2.4.2.12.3 Steps 5、7；RGS-OM-S3 §3.4.4.3.1；RGS-OM-S5 §5.11.17.3.12） | 若为 ATCRBS 或 ATCRBS 型 All-Call → ATCRBS Interrogation；若为 UF 消息 → Mode S Interrogation（依据：RGS 输入模板 §1.3.1；RGS-OM-S3 §3.4.4.3.1） | 直接提取询问消息名称 | 若本项及适用引用未另定本表项电平 → -60±3；本项明定的电平直接提取，仅作用于当前表项顶部天线，不以全表或天线偏差替代（依据：DO-181E §2.4.1.h(1)(e)；RGS-OM-S3 §3.4.4.3.1；RGS-OM-S5 §5.11.17.3.9） |
| 询问N | - | 当前表项为本次测量对象 → ON；其余 → OFF；全表仅一个 ON，需测不同询问时依次切换，不改变发射速率或表项顺序（依据：DO-181E §2.4.2.2.4 Step 2、§2.4.2.12.3 Steps 5、7；RGS-OM-S3 §3.4.4.3.1；RGS-OM-S5 §5.11.17.3.12） | 若为 ATCRBS 或 ATCRBS 型 All-Call → ATCRBS Interrogation；若为 UF 消息 → Mode S Interrogation（依据：RGS 输入模板 §1.3.1；RGS-OM-S3 §3.4.4.3.1） | 直接提取询问消息名称 | 若本项及适用引用未另定本表项电平 → -60±3；本项明定的电平直接提取，仅作用于当前表项顶部天线，不以全表或天线偏差替代（依据：DO-181E §2.4.1.h(1)(e)；RGS-OM-S3 §3.4.4.3.1；RGS-OM-S5 §5.11.17.3.9） |

###### 1.3.1.1 询问表设置

| PRF (Hz) | Frequency (MHz) |
|---|---|
| 【待核实：RGS】本字段全表共用；本批须满足混合突发的各类数量及近似均匀分布，或长询问在 1 s、100 ms、25 ms、1.6 ms 窗口内的规定速率；现有手册未明确 PRF 周期对应单个启用表项还是完整一轮表及突发首末边沿计时，缺少各类有效发送率和循环/截断组织的可靠换算依据，不逐表项套用 450/45，也不把总次数除以窗口的候选值直接下发（依据：DO-181E §2.4.2.2.4 Step 2、§2.4.2.12.3 Steps 5、7、§2.2.3.4；RGS-OM-S3 §3.4.4.3.1.1、§3.4.4.3.4；RGS-OM-S5 §5.11.17.3.1～.3；试跑报告 §3.1） | - |

###### 1.3.1.2 询问脉冲设置

####### 1.3.1.2.1 Mode A 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - |

####### 1.3.1.2.2 Mode C 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - |

####### 1.3.1.2.3 Mode A Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |

####### 1.3.1.2.4 Mode C Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |

####### 1.3.1.2.5 Mode A/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |

####### 1.3.1.2.6 Mode C/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |

####### 1.3.1.2.7 Mode S 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P6 (µs) | Pulse Spacing P1-SPR (µs) | Pulse Spacing P1-P5 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width End P6 (µs) | Pulse Width P5 (µs) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P6 (dB) | Power Dev (dB) | Time (µs) | SLS | Type | Comm-B Register (hex) | Interrogator Identifier (dec) | Interrogation Name | Transponder Address (hex) | Frame Details | Frame (hex) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | 若采用标准 P6 波形 → 0.5，为末数据 chip 后至 P6 尾沿的保护间隔（依据：DO-181E §2.4.1.h(3)、§2.1.11.4 注；RGS 输入模板 §1.3.1.2.7；RGS-OM-S5 §5.11.17.3.10） | - | - | - | - | - | - | 若 UF20 承载本项标准 Comm-A 的 MA 内容 →【待核实：RGS】缺少询问表模式下 Elementary/Enhanced 对报文内容、可编辑性及联动的定义，不能按名称选择（依据：DO-181E §2.4.1.h(3)(d)、§2.4.2.12.3 Step 7；RGS 输入模板 §1.3.1.2.7；RGS-OM-S3 §3.4.4.3.1.2.1） | 若配置本批 UF20 的 RR 请求 →【待核实：RGS】MOPS 已给出 RR 及数据源编码；缺少询问表界面 Comm-B Register 是否自动改写 RR/SD、与 Type 的联动及手工编辑范围的依据，不能以寄存器名称替代协议字段（依据：DO-181E §2.4.2.12.3 Steps 5、7、§2.2.14.4.35；RGS 输入模板 §1.3.1.2.7；RGS-OM-S3 §3.4.4.3.1.2.1） | 若配置本批 UF20 的 SD →【待核实：RGS】缺少此界面标识字段与协议 IIS/SI、Type 及手工 SD 的联动定义，不能代替 SD-IIS 或填入 UUT 地址（依据：DO-181E §2.4.1.h(3)(d)、§2.2.14.4.36～.37；RGS 输入模板 §1.3.1.2.7；RGS-OM-S3 §3.4.4.3.1.2.1） | 直接提取 UF 消息名称 | 若 UF=11 → FFFFFF，用于生成 All-Call 的 AP；其余 UF 若本项及适用引用未另定地址 → AAAAAA；需正确寻址时须与 UUT 当前有效地址一致（依据：DO-181E §2.4.1.h(1)(g)、h(3)(a)；RGS-OM-S5 §5.11.17.3.8） | - | - |

######## 1.3.1.2.7.1 Frame Details 子表 UF0

| UF (dec) | Spare (dec) | Reply Length (dec) | Spare (dec) | Acquisition Special (dec) | BD (dec) | Spare (dec) |
|---|---|---|---|---|---|---|
| 直接提取 UF | - | - | - | - | - | - |

######## 1.3.1.2.7.2 Frame Details 子表 UF4

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) |
|---|---|---|---|---|---|
| 直接提取 UF | - | - | - | - | - |

######## 1.3.1.2.7.3 Frame Details 子表 UF5

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) |
|---|---|---|---|---|---|
| 直接提取 UF | - | - | - | - | - |

######## 1.3.1.2.7.4 Frame Details 子表 UF11

| UF (dec) | Probability of Reply (dec) | Interrogator Code (dec) | Code Label (dec) | Spare (dec) |
|---|---|---|---|---|
| 直接提取 UF | 若本项及适用引用未另定 PR → 8，沿用标准 Mode S-Only All-Call（依据：DO-181E §2.4.1.h(3)(a)、§2.4.2.12.3 Step 5） | - | - | - |

######## 1.3.1.2.7.5 Frame Details 子表 UF16

| UF (dec) | SPARE (dec) | RL (dec) | SPARE (dec) | AQ (dec) | SPARE (dec) | MU-UDS (dec) | SPARE (dec) | MU-MTB (dec) | MU-CVC (dec) | MU-VRC (dec) | MU-CHC (dec) | MU-HRC (dec) | SPARE (dec) | MU-HSB (dec) | MU-VSB (dec) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 直接提取 UF | - | 若本项要求长特殊监视应答 DF16 → 1；RL 是 UF16 的应答长度控制位，不向无 RR 的 UF16 写入 RR=16（依据：DO-181E §2.4.2.12.3 Step 5、§2.2.14.4.34～.35） | - | - | - | - | - | - | - | - | - | - | - | - | - |

######## 1.3.1.2.7.6 Frame Details 子表 UF20

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) | MA-DP (dec) | MA-MP (dec) | MA-M/CH (dec) | MA-SLC (dec) |
|---|---|---|---|---|---|---|---|---|---|
| 直接提取 UF | - | 若采用标准 Comm-A 高度询问且本项及适用引用未另定 RR → 20；本项明确的 RR=16 及 16～18 序列仍逐项提取（依据：DO-181E §2.4.1.h(3)(d)、§2.4.2.12.3 Steps 5、7） | - | 若需将规定的完整 SD 写入 UF20 →【待核实：RGS】标准 Comm-A 的 SD 为全 1；缺少询问表模式下本字段对应原始位号、位序及编辑联动的依据，不能仅凭 4 位范围推定拆写（依据：DO-181E §2.4.1.h(3)(d)、§2.4.2.12.3 Step 7、§2.2.14.4.36；RGS 输入模板 UF20 子表；RGS-OM-S3 §3.4.4.3.1.2.2～.3） | 若需将规定的完整 SD 写入 UF20 →【待核实：RGS】缺少询问表模式下本字段是否直接承载原始位 21～32、位序及编辑联动的依据，不能凭 12 位范围拆写或统一置零（依据：DO-181E §2.4.1.h(3)(d)、§2.4.2.12.3 Step 7、§2.2.14.4.36；RGS 输入模板 UF20 子表；RGS-OM-S3 §3.4.4.3.1.2.2～.3） | 若需配置标准 Comm-A 的完整 MA →【待核实：RGS】MOPS 已规定 56 位 MA；现有四子字段不足以覆盖完整 MA，缺少本字段原始位号、与 Type 的联动及询问表完整 MA 配置路径的依据，不能按名称或位宽拆写（依据：DO-181E §2.4.1.h(3)(d)、§2.4.2.12.3 Step 7、§2.2.14.4.20；RGS 输入模板 UF20 子表；RGS-OM-S3 §3.4.4.3.1.2.2～.3；RGS-OM-S5 §5.11.17.3.8） | 若需配置标准 Comm-A 的完整 MA →【待核实：RGS】MOPS 已规定 56 位 MA；现有四子字段不足以覆盖完整 MA，缺少本字段原始位号、与 Type 的联动及询问表完整 MA 配置路径的依据，不能按名称或位宽拆写（依据：DO-181E §2.4.1.h(3)(d)、§2.4.2.12.3 Step 7、§2.2.14.4.20；RGS 输入模板 UF20 子表；RGS-OM-S3 §3.4.4.3.1.2.2～.3；RGS-OM-S5 §5.11.17.3.8） | 若需配置标准 Comm-A 的完整 MA →【待核实：RGS】MOPS 已规定 56 位 MA；现有四子字段不足以覆盖完整 MA，缺少本字段原始位号、与 Type 的联动及询问表完整 MA 配置路径的依据，不能按名称或位宽拆写（依据：DO-181E §2.4.1.h(3)(d)、§2.4.2.12.3 Step 7、§2.2.14.4.20；RGS 输入模板 UF20 子表；RGS-OM-S3 §3.4.4.3.1.2.2～.3；RGS-OM-S5 §5.11.17.3.8） | 若需配置标准 Comm-A 的完整 MA →【待核实：RGS】MOPS 已规定 56 位 MA；现有四子字段不足以覆盖完整 MA，缺少本字段原始位号、与 Type 的联动及询问表完整 MA 配置路径的依据，不能按名称或位宽拆写（依据：DO-181E §2.4.1.h(3)(d)、§2.4.2.12.3 Step 7、§2.2.14.4.20；RGS 输入模板 UF20 子表；RGS-OM-S3 §3.4.4.3.1.2.2～.3；RGS-OM-S5 §5.11.17.3.8） |

######## 1.3.1.2.7.7 Frame Details 子表 UF21

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) | MA-DP (dec) | MA-MP (dec) | MA-M/CH (dec) | MA-SLC (dec) |
|---|---|---|---|---|---|---|---|---|---|
| 直接提取 UF | - | 直接提取 RR | - | - | - | - | - | - | - |

##### 1.3.2 仪器设置

| Cable Loss (dB) | Cable Loss Bottom (dB) | Suppression Out | Suppression (%) | Interference Pulse | Burst | Scope Trigger | Interr Trigger Offset (µs) |
|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - |

##### 1.3.3 干扰脉冲

| Pulse Spacing Start (µs) | P1-P2 Enable | Pulse Spacing P1-P2 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | P1/P2 Pulse | Pulse Level (Power Dev) (dB) |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

##### 1.3.4 突发设置

| Interrogations Per Burst | Burst Spacing (sec) |
|---|---|
| 若同一突发含多类询问 → Σ各类规定次数；单一类型 → 当前时间窗规定的询问次数；不以表项数或循环轮数代替发送总次数（依据：DO-181E §2.4.2.2.4 Step 2、§2.4.2.12.3 Step 7、§2.2.3.4；RGS-OM-S3 §3.4.4.3.4；RGS-OM-S5 §5.11.17.3.1.2） | 【待核实：RGS】本字段从一次突发结束至下次开始计时，0 表示单次，步进 0.1 s；所选混合突发要求 0.1 s 有效窗口后静默 0.9 s，需核实仪器突发结束时刻与该窗口终点、PRF 周期及首末发射边沿的关系；长询问各峰值窗口也须据实际调度核算重复关系及间隔可表示性，不能把窗口长度直接当作本字段或用 0 代替周期发射（依据：DO-181E §2.4.2.2.4 Step 2、§2.4.2.12.3 Step 7、§2.2.3.4；RGS 输入模板 §1.3.4；RGS-OM-S5 §5.11.17.3.1.3） |

#### 1.4 块传输模式

##### 1.4.1 询问设置

| 询问 | Message Type | Message Name | Frame (hex) | Transponder Address (hex) | Phase (deg) | Power Level (dBm) | Time (µs) |
|---|---|---|---|---|---|---|---|
| 询问1 | 若本条为 Mode A → ATCRBS Interrogation；若本条为 UF4 → Mode S Interrogation（依据：RGS 输入模板 §1.4.1；RGS-OM-S5 §5.11.17.1.2.5） | 直接提取逐消息询问名称 | - | 若本条为 UF4 且本项及适用引用未另定地址 → AAAAAA，并与 UUT 当前有效地址一致；不作用于 Mode A（依据：DO-181E §2.4.1.h(1)(g)；RGS-OM-S5 §5.11.17.1.2.1） | - | 若本项及适用引用未另定本条电平 → -60±3；逐消息配置，不以天线偏差或整块总功率替代（依据：DO-181E §2.4.1.h(1)(e)；RGS-OM-S5 §5.11.17.1.2.3） | 以块起点为零，NA、NS、W 取块传输设置中当前分项值，k=0～NA-1、j=0～NS-1；Steps 1～3：Mode A → round(k×W/NA)，UF4 → round((floor((j+0.5)×NA/NS)+0.5)×W/NA)；Step 4：Mode A → 300+800k，UF4 → 400j；round 为取最近整数微秒；逐条展开并按起始时刻排序，保持每类近似均匀、询问及相应应答不重叠且在有效窗口内完成，不采用新增消息的 130 µs 间隔（依据：DO-181E §2.4.2.2.4、§2.2.4.1.6、§2.2.4.2.5；RGS 输入模板 §1.4.1；RGS-OM-S5 §5.11.17.1.2.4） |
| 询问2 | 若本条为 Mode A → ATCRBS Interrogation；若本条为 UF4 → Mode S Interrogation（依据：RGS 输入模板 §1.4.1；RGS-OM-S5 §5.11.17.1.2.5） | 直接提取逐消息询问名称 | - | 若本条为 UF4 且本项及适用引用未另定地址 → AAAAAA，并与 UUT 当前有效地址一致；不作用于 Mode A（依据：DO-181E §2.4.1.h(1)(g)；RGS-OM-S5 §5.11.17.1.2.1） | - | 若本项及适用引用未另定本条电平 → -60±3；逐消息配置，不以天线偏差或整块总功率替代（依据：DO-181E §2.4.1.h(1)(e)；RGS-OM-S5 §5.11.17.1.2.3） | 以块起点为零，NA、NS、W 取块传输设置中当前分项值，k=0～NA-1、j=0～NS-1；Steps 1～3：Mode A → round(k×W/NA)，UF4 → round((floor((j+0.5)×NA/NS)+0.5)×W/NA)；Step 4：Mode A → 300+800k，UF4 → 400j；round 为取最近整数微秒；逐条展开并按起始时刻排序，保持每类近似均匀、询问及相应应答不重叠且在有效窗口内完成，不采用新增消息的 130 µs 间隔（依据：DO-181E §2.4.2.2.4、§2.2.4.1.6、§2.2.4.2.5；RGS 输入模板 §1.4.1；RGS-OM-S5 §5.11.17.1.2.4） |
| … | 若本条为 Mode A → ATCRBS Interrogation；若本条为 UF4 → Mode S Interrogation（依据：RGS 输入模板 §1.4.1；RGS-OM-S5 §5.11.17.1.2.5） | 直接提取逐消息询问名称 | - | 若本条为 UF4 且本项及适用引用未另定地址 → AAAAAA，并与 UUT 当前有效地址一致；不作用于 Mode A（依据：DO-181E §2.4.1.h(1)(g)；RGS-OM-S5 §5.11.17.1.2.1） | - | 若本项及适用引用未另定本条电平 → -60±3；逐消息配置，不以天线偏差或整块总功率替代（依据：DO-181E §2.4.1.h(1)(e)；RGS-OM-S5 §5.11.17.1.2.3） | 以块起点为零，NA、NS、W 取块传输设置中当前分项值，k=0～NA-1、j=0～NS-1；Steps 1～3：Mode A → round(k×W/NA)，UF4 → round((floor((j+0.5)×NA/NS)+0.5)×W/NA)；Step 4：Mode A → 300+800k，UF4 → 400j；round 为取最近整数微秒；逐条展开并按起始时刻排序，保持每类近似均匀、询问及相应应答不重叠且在有效窗口内完成，不采用新增消息的 130 µs 间隔（依据：DO-181E §2.4.2.2.4、§2.2.4.1.6、§2.2.4.2.5；RGS 输入模板 §1.4.1；RGS-OM-S5 §5.11.17.1.2.4） |
| 询问N | 若本条为 Mode A → ATCRBS Interrogation；若本条为 UF4 → Mode S Interrogation（依据：RGS 输入模板 §1.4.1；RGS-OM-S5 §5.11.17.1.2.5） | 直接提取逐消息询问名称 | - | 若本条为 UF4 且本项及适用引用未另定地址 → AAAAAA，并与 UUT 当前有效地址一致；不作用于 Mode A（依据：DO-181E §2.4.1.h(1)(g)；RGS-OM-S5 §5.11.17.1.2.1） | - | 若本项及适用引用未另定本条电平 → -60±3；逐消息配置，不以天线偏差或整块总功率替代（依据：DO-181E §2.4.1.h(1)(e)；RGS-OM-S5 §5.11.17.1.2.3） | 以块起点为零，NA、NS、W 取块传输设置中当前分项值，k=0～NA-1、j=0～NS-1；Steps 1～3：Mode A → round(k×W/NA)，UF4 → round((floor((j+0.5)×NA/NS)+0.5)×W/NA)；Step 4：Mode A → 300+800k，UF4 → 400j；round 为取最近整数微秒；逐条展开并按起始时刻排序，保持每类近似均匀、询问及相应应答不重叠且在有效窗口内完成，不采用新增消息的 130 µs 间隔（依据：DO-181E §2.4.2.2.4、§2.2.4.1.6、§2.2.4.2.5；RGS 输入模板 §1.4.1；RGS-OM-S5 §5.11.17.1.2.4） |

###### 1.4.1.1 块传输设置

| Block Period (ms) | Mode | Hit | Miss | No Limit Transmissions | Number of Transmissions |
|---|---|---|---|---|---|
| 本批 → 1000；每块按当前分项展开 (NA,NS,W)：Step 1 为 (500,50,1000000)，Step 2 为 (120,18,100000)，Class 2 改为 (100,18,100000)，Step 3 为 (30,8,25000)，Class 2 改为 (25,8,25000)，Step 4 为 (2,4,1600)；NA、NS 分别为 Mode A、UF4 次数，W 为有效窗口；沿用功能映射既定配置，仅短应答组合 L=0，短/长混合组合的 L 依 Steps 1～4 为 16、6、4、2，增强数据链分别为 24、9、6、2；L 为 NS 中要求长应答的次数；每块 NA+NS 条消息按 Time 排序，窗口后至下一块不再发询问（依据：DO-181E §2.4.2.2.4、§2.2.3.4；RGS-OM-S5 §5.11.17.1.1.1、§5.11.17.1.2.2） | - | - | - | - | - |

###### 1.4.1.2 询问消息设置

####### 1.4.1.2.1 Mode A 询问

无需配置专属询问参数。

####### 1.4.1.2.2 Mode C 询问

无需配置专属询问参数。

####### 1.4.1.2.3 Mode A Only All-Call 询问

无需配置专属询问参数。

####### 1.4.1.2.4 Mode C Only All-Call 询问

无需配置专属询问参数。

####### 1.4.1.2.5 Mode A/Mode S All-Call 询问

无需配置专属询问参数。

####### 1.4.1.2.6 Mode C/Mode S All-Call 询问

无需配置专属询问参数。

####### 1.4.1.2.7 Mode S 询问

| Frame Details |
|---|
| - |

######## 1.4.1.2.7.1 Frame Details 子表 UF0

| UF (dec) | Spare (dec) | Reply Length (dec) | Spare (dec) | Acquisition Special (dec) | BD (dec) | Spare (dec) |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

######## 1.4.1.2.7.2 Frame Details 子表 UF4

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) |
|---|---|---|---|---|---|
| 直接提取 UF | - | 若当前 UF4 为长应答测试中第 j 条 Mode S 消息，且 floor((j+1)×L/NS)>floor(j×L/NS) → 16；j 从 0 起计，NS、L 取块传输设置的当前值，在同一块内逐消息关联，保持规定长应答数量并分散至各 Mode S 消息，同名 UF4 按短/长应答分组关联，不合并两组；不以 UF20 替换本批 UF4（依据：DO-181E §2.4.2.2.4、§2.2.14.4.35） | - | - | - |

######## 1.4.1.2.7.4 Frame Details 子表 UF11

| UF (dec) | Probability of Reply (dec) | Interrogator Code (dec) | Code Label (dec) | Spare (dec) |
|---|---|---|---|---|
| - | - | - | - | - |

######## 1.4.1.2.7.6 Frame Details 子表 UF20

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) | MA-DP (dec) | MA-MP (dec) | MA-M/CH (dec) | MA-SLC (dec) |
|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - |

##### 1.4.2 仪器设置

| Cable Loss (dB) | Cable Loss Bottom (dB) | Interference Pulse | Scope Trigger | Interr Trigger Offset (µs) |
|---|---|---|---|---|
| - | - | - | - | - |

##### 1.4.3 干扰脉冲

| Pulse Spacing Start (µs) | P1-P2 Enable | Pulse Spacing P1-P2 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | P1/P2 Pulse | Pulse Level (Power Dev) (dB) |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

#### 1.5 连续波模式

##### 1.5.1 询问设置

| Mode | PRF (Hz) | Power (dBm) | Frequency (MHz) | PRF Sync |
|---|---|---|---|---|
| - | - | - | - | - |

###### 1.5.1.1 Mode A 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - |

###### 1.5.1.2 Mode C 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - |

###### 1.5.1.3 Mode A Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |

###### 1.5.1.4 Mode C Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |

###### 1.5.1.5 Mode A/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |

###### 1.5.1.6 Mode C/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |

###### 1.5.1.7 Mode S 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P6 (µs) | Pulse Spacing P1-SPR (µs) | Pulse Spacing P1-P5 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width End P6 (µs) | Pulse Width P5 (µs) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P6 (dB) | Power Dev (dB) | Time (µs) | SLS | Type | Comm-B Register (hex) | Interrogator Identifier (dec) | Interrogation Name | Transponder Address (hex) | Frame Details | Frame (hex) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |

####### 1.5.1.7.1 Frame Details 子表 UF0

| UF (dec) | Spare (dec) | Reply Length (dec) | Spare (dec) | Acquisition Special (dec) | BD (dec) | Spare (dec) |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

####### 1.5.1.7.2 Frame Details 子表 UF4

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) |
|---|---|---|---|---|---|
| - | - | - | - | - | - |

####### 1.5.1.7.3 Frame Details 子表 UF11

| UF (dec) | Probability of Reply (dec) | Interrogator Code (dec) | Code Label (dec) | Spare (dec) |
|---|---|---|---|---|
| - | - | - | - | - |

####### 1.5.1.7.4 Frame Details 子表 UF20

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) | MA-DP (dec) | MA-MP (dec) | MA-M/CH (dec) | MA-SLC (dec) |
|---|---|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - | - | - |

###### 1.5.1.8 P1-P2 询问

无需配置专属询问参数。

###### 1.5.1.9 Pulse 询问

| Pulse Width (µs) | Pulse Level (Power Dev) P1 (dB) |
|---|---|
| - | - |

###### 1.5.1.10 DME 12 µs Spacing 询问

无需配置专属询问参数。

###### 1.5.1.11 DME 30 µs Spacing 询问

无需配置专属询问参数。

###### 1.5.1.12 Alternate Mode A/Mode C 询问

| 询问 | Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mode A | - | - | - | - | - | - | - | - | - | - | - |
| Mode C | - | - | - | - | - | - | - | - | - | - | - |

##### 1.5.2 仪器设置

| Cable Loss (dB) | Cable Loss Bottom (dB) | Suppression Out | Suppression (%) | Scope Trigger | Interr Trigger Offset (µs) |
|---|---|---|---|---|---|
| - | - | - | - | - | - |

### Step 2

### ...

---

## 2.5.4.x.x

---

## 2.6.x.x.x

### a

#### 1.1 单询问模式

**适用**：有 GICB Extraction interrogation，或 Comm-B Extraction interrogation，或 Comm-B Broadcast Extraction interrogation，或 Continue to interrogate the transponder as required in §2.6.3.2.1（不适用则整节删除）

##### 1.1.1 询问设置

###### 1.1.1.7 Mode S 询问

| Mode | PRF (Hz) | Power (dBm) | Frequency (MHz) | Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P6 (µs) | Pulse Spacing P1-SPR (µs) | Pulse Spacing P1-P5 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width End P6 (µs) | Pulse Width P5 (µs) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P6 (dB) | Power Dev (dB) | Time (µs) | SLS | Interrogation Name | Transponder Address (hex) | Frame Details | Frame (hex) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Mode S | 推理生成：45 → PRF (Hz) | 推理生成：-21 → Power (dBm) | - | - | - | - | - | - | - | - | - | - | - | - | - | - | 推理生成：UF4，若 Interrogation Setup.UF=4 → Interrogation Name | 推理生成：666666 → Transponder Address (hex) | - | - |

####### 1.1.1.7.2 Frame Details 子表 UF4

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) |
|---|---|---|---|---|---|
| 4 | 推理生成：Interrogation Setup.PC → PC (dec) | 推理生成：DEC(Interrogation Setup.RR) → RR (dec) | 推理生成：Interrogation Setup.DI → DI (dec) | 推理生成：Interrogation Setup.IIS，若 Interrogation Setup.DI=0 或 7；Interrogation Setup.SIS >> 2，若 Interrogation Setup.DI=3 → SD-IIS (dec) | 推理生成：0，若 Interrogation Setup.DI=0；Interrogation Setup.RRS × 256 + Interrogation Setup.X × 128 + Interrogation Setup.LOS × 64 + Interrogation Setup.XX × 16 + Interrogation Setup.TMS，若 Interrogation Setup.DI=7；(Interrogation Setup.SIS & 0x03) × 1024 + Interrogation Setup.LSS × 512 + Interrogation Setup.RRS × 32 + Interrogation Setup.XX，若 Interrogation Setup.DI=3 → SD-LAS (dec) |

##### 1.1.2 仪器设置

| Cable Loss (dB) | Cable Loss Bottom (dB) | Suppression Out | Suppression (%) | Interference Pulse | Scope Trigger | Interr Trigger Offset (µs) |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

##### 1.1.3 干扰脉冲

| Pulse Spacing Start (µs) | P1-P2 Enable | Pulse Spacing P1-P2 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | P1/P2 Pulse | Pulse Level (Power Dev) (dB) |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

### b

### ...

---

## 2.7.x.x.x

### a

#### 1.1 单询问模式

**适用**：有 GICB Extraction interrogation，或 Comm-B Extraction interrogation（不适用则整节删除）

##### 1.1.1 询问设置

###### 1.1.1.7 Mode S 询问

| Mode | PRF (Hz) | Power (dBm) | Frequency (MHz) | Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P6 (µs) | Pulse Spacing P1-SPR (µs) | Pulse Spacing P1-P5 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width End P6 (µs) | Pulse Width P5 (µs) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P6 (dB) | Power Dev (dB) | Time (µs) | SLS | Interrogation Name | Transponder Address (hex) | Frame Details | Frame (hex) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Mode S | 推理生成：45 → PRF (Hz) | 推理生成：-21 → Power (dBm) | - | - | - | - | - | - | - | - | - | - | - | - | - | - | 推理生成：UF4，若 Interrogation Setup.UF=4 → Interrogation Name | 推理生成：666666 → Transponder Address (hex) | - | - |

####### 1.1.1.7.2 Frame Details 子表 UF4

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) |
|---|---|---|---|---|---|
| 4 | 推理生成：Interrogation Setup.PC → PC (dec) | 推理生成：DEC(Interrogation Setup.RR) → RR (dec) | 推理生成：Interrogation Setup.DI → DI (dec) | 推理生成：Interrogation Setup.IIS，若 Interrogation Setup.DI=0 或 7；Interrogation Setup.SIS >> 2，若 Interrogation Setup.DI=3 → SD-IIS (dec) | 推理生成：0，若 Interrogation Setup.DI=0；Interrogation Setup.RRS × 256 + Interrogation Setup.X × 128 + Interrogation Setup.LOS × 64 + Interrogation Setup.XX × 16 + Interrogation Setup.TMS，若 Interrogation Setup.DI=7；(Interrogation Setup.SIS & 0x03) × 1024 + Interrogation Setup.LSS × 512 + Interrogation Setup.RRS × 32 + Interrogation Setup.XX，若 Interrogation Setup.DI=3 → SD-LAS (dec) |

##### 1.1.2 仪器设置

| Cable Loss (dB) | Cable Loss Bottom (dB) | Suppression Out | Suppression (%) | Interference Pulse | Scope Trigger | Interr Trigger Offset (µs) |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

##### 1.1.3 干扰脉冲

| Pulse Spacing Start (µs) | P1-P2 Enable | Pulse Spacing P1-P2 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | P1/P2 Pulse | Pulse Level (Power Dev) (dB) |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

### b

### ...
