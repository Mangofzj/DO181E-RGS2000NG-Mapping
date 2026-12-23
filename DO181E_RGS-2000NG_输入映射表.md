# DO181E-RGS-2000NG 输入映射表

## 项目约定值

| 参数 | 约定值 | 适用范围 |
|---|---|---|
| Transponder Address (hex) | 666666 | 各测试模式下适用的同名字段 |
| Power (dBm) | -21 | 单询问模式、连续波模式下的同名字段 |
| Power Level (dBm) | -21 | 双询问模式、询问表模式、块传输模式下的同名字段 |
| PRF (Hz) | 45 | 各测试模式下适用的同名字段 |

- 对于适用参数，若 MOPS 无相关要求（含公共测试条件及引用条款），则填写项目约定值，映射规则栏不重复定义。

## 映射规则约定

- 每个测试项按 `父节公共参数 → 同级引用参数 → 本项增量参数` 三级追溯，仅继承具有明确适用或引用关系的参数。
- 留空 = 无需额外映射规则；`-` = 明确排除配置。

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
| | | | | |

###### 1.1.1.1 Mode A 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |

###### 1.1.1.2 Mode C 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |

###### 1.1.1.3 Mode A Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | |

###### 1.1.1.4 Mode C Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | |

###### 1.1.1.5 Mode A/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | |

###### 1.1.1.6 Mode C/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | |

###### 1.1.1.7 Mode S 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P6 (µs) | Pulse Spacing P1-SPR (µs) | Pulse Spacing P1-P5 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width End P6 (µs) | Pulse Width P5 (µs) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P6 (dB) | Power Dev (dB) | Time (µs) | SLS | Type | Comm-B Register (hex) | Interrogator Identifier (dec) | Interrogation Name | Transponder Address (hex) | Frame Details | Frame (hex) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | | | | | | | |

####### 1.1.1.7.1 Frame Details 子表 UF0

| UF (dec) | Spare (dec) | Reply Length (dec) | Spare (dec) | Acquisition Special (dec) | BD (dec) | Spare (dec) |
|---|---|---|---|---|---|---|
| | | | | | | |

####### 1.1.1.7.2 Frame Details 子表 UF4

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) |
|---|---|---|---|---|---|
| | | | | | |

####### 1.1.1.7.3 Frame Details 子表 UF11

| UF (dec) | Probability of Reply (dec) | Interrogator Code (dec) | Code Label (dec) | Spare (dec) |
|---|---|---|---|---|
| | | | | |

####### 1.1.1.7.4 Frame Details 子表 UF20

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) | MA-DP (dec) | MA-MP (dec) | MA-M/CH (dec) | MA-SLC (dec) |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

###### 1.1.1.8 P1-P2 询问

无需配置专属询问参数。

###### 1.1.1.9 Pulse 询问

| Pulse Width (µs) | Pulse Level (Power Dev) P1 (dB) |
|---|---|
| | |

###### 1.1.1.10 DME 12 µs Spacing 询问

无需配置专属询问参数。

###### 1.1.1.11 DME 30 µs Spacing 询问

无需配置专属询问参数。

###### 1.1.1.12 Alternate Mode A/Mode C 询问

| 询问 | Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mode A | | | | | | | | | | | |
| Mode C | | | | | | | | | | | |

##### 1.1.2 仪器设置

| Cable Loss (dB) | Cable Loss Bottom (dB) | Suppression Out | Suppression (%) | Interference Pulse | Scope Trigger | Interr Trigger Offset (µs) |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

##### 1.1.3 干扰脉冲

| Pulse Spacing Start (µs) | P1-P2 Enable | Pulse Spacing P1-P2 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | P1/P2 Pulse | Pulse Level (Power Dev) (dB) |
|---|---|---|---|---|---|---|
| | | | | | | |

#### 1.2 双询问模式

##### 1.2.1 询问设置

| 询问 | Mode | PRF (Hz) | Power Level (dBm) | Frequency (MHz) | PRF Sync | Sync |
|---|---|---|---|---|---|---|
| 询问1 | | | | | | |
| 询问2 | | | | | | |

###### 1.2.1.1 双询问设置

| P1 to P1 Spacing (µs) | Interlaced Interr | Ratio |
|---|---|---|
| | | |

###### 1.2.1.2 询问脉冲设置

####### 1.2.1.2.1 Mode A 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | SLS |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

####### 1.2.1.2.2 Mode C 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | SLS |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

####### 1.2.1.2.3 Mode A Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | |

####### 1.2.1.2.4 Mode C Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | |

####### 1.2.1.2.5 Mode A/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | |

####### 1.2.1.2.6 Mode C/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | |

####### 1.2.1.2.7 Mode S 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P6 (µs) | Pulse Spacing P1-SPR (µs) | Pulse Spacing P1-P5 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width End P6 (µs) | Pulse Width P5 (µs) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P6 (dB) | SLS | Type | Comm-B Register (hex) | Interrogator Identifier (dec) | Interrogation Name | Transponder Address (hex) | Frame Details | Frame (hex) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | | | | | |

######## 1.2.1.2.7.1 Frame Details 子表 UF0

| UF (dec) | Spare (dec) | Reply Length (dec) | Spare (dec) | Acquisition Special (dec) | BD (dec) | Spare (dec) |
|---|---|---|---|---|---|---|
| | | | | | | |

######## 1.2.1.2.7.2 Frame Details 子表 UF4

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) |
|---|---|---|---|---|---|
| | | | | | |

######## 1.2.1.2.7.3 Frame Details 子表 UF11

| UF (dec) | Probability of Reply (dec) | Interrogator Code (dec) | Code Label (dec) | Spare (dec) |
|---|---|---|---|---|
| | | | | |

######## 1.2.1.2.7.4 Frame Details 子表 UF20

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) | MA-DP (dec) | MA-MP (dec) | MA-M/CH (dec) | MA-SLC (dec) |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

####### 1.2.1.2.8 P1-P2 询问

无需配置专属询问参数。

####### 1.2.1.2.9 Pulse 询问

| Pulse Width (µs) | Pulse Level (Power Dev) P1 (dB) |
|---|---|
| | |

####### 1.2.1.2.10 DME 12 µs Spacing 询问

无需配置专属询问参数。

####### 1.2.1.2.11 DME 30 µs Spacing 询问

无需配置专属询问参数。

####### 1.2.1.2.12 Alternate Mode A/Mode C 询问

| 询问 | Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | SLS |
|---|---|---|---|---|---|---|---|---|---|
| Mode A | | | | | | | | | |
| Mode C | | | | | | | | | |

##### 1.2.2 仪器设置

| Cable Loss (dB) | Cable Loss Bottom (dB) | Suppression Out | Suppression (%) | Interference Pulse | Scope Trigger | Interr Trigger Offset (µs) |
|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - |

##### 1.2.3 干扰脉冲

| Pulse Spacing Start (µs) | P1-P2 Enable | Pulse Spacing P1-P2 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | P1/P2 Pulse | Pulse Level (Power Dev) (dB) |
|---|---|---|---|---|---|---|
| | | | | | | |

#### 1.3 询问表模式

##### 1.3.1 询问设置

| 询问 | Enable | Sync | Message Type | Message Name | Power Level (dBm) |
|---|---|---|---|---|---|
| 询问1 | | | | | |
| 询问2 | | | | | |
| … | | | | | |
| 询问N | | | | | |

###### 1.3.1.1 询问表设置

| PRF (Hz) | Frequency (MHz) |
|---|---|
| | |

###### 1.3.1.2 询问脉冲设置

####### 1.3.1.2.1 Mode A 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |

####### 1.3.1.2.2 Mode C 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |

####### 1.3.1.2.3 Mode A Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | |

####### 1.3.1.2.4 Mode C Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | |

####### 1.3.1.2.5 Mode A/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | |

####### 1.3.1.2.6 Mode C/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | |

####### 1.3.1.2.7 Mode S 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P6 (µs) | Pulse Spacing P1-SPR (µs) | Pulse Spacing P1-P5 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width End P6 (µs) | Pulse Width P5 (µs) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P6 (dB) | Power Dev (dB) | Time (µs) | SLS | Type | Comm-B Register (hex) | Interrogator Identifier (dec) | Interrogation Name | Transponder Address (hex) | Frame Details | Frame (hex) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | | | | | | | |

######## 1.3.1.2.7.1 Frame Details 子表 UF0

| UF (dec) | Spare (dec) | Reply Length (dec) | Spare (dec) | Acquisition Special (dec) | BD (dec) | Spare (dec) |
|---|---|---|---|---|---|---|
| | | | | | | |

######## 1.3.1.2.7.2 Frame Details 子表 UF4

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) |
|---|---|---|---|---|---|
| | | | | | |

######## 1.3.1.2.7.3 Frame Details 子表 UF11

| UF (dec) | Probability of Reply (dec) | Interrogator Code (dec) | Code Label (dec) | Spare (dec) |
|---|---|---|---|---|
| | | | | |

######## 1.3.1.2.7.4 Frame Details 子表 UF20

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) | MA-DP (dec) | MA-MP (dec) | MA-M/CH (dec) | MA-SLC (dec) |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

##### 1.3.2 仪器设置

| Cable Loss (dB) | Cable Loss Bottom (dB) | Suppression Out | Suppression (%) | Interference Pulse | Burst | Scope Trigger | Interr Trigger Offset (µs) |
|---|---|---|---|---|---|---|---|
| - | - | - | - | - | - | - | - |

##### 1.3.3 干扰脉冲

| Pulse Spacing Start (µs) | P1-P2 Enable | Pulse Spacing P1-P2 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | P1/P2 Pulse | Pulse Level (Power Dev) (dB) |
|---|---|---|---|---|---|---|
| | | | | | | |

##### 1.3.4 突发设置

| Interrogations Per Burst | Burst Spacing (sec) |
|---|---|
| | |

#### 1.4 块传输模式

##### 1.4.1 询问设置

| 询问 | Message Type | Message Name | Frame (hex) | Transponder Address (hex) | Phase (deg) | Power Level (dBm) | Time (µs) |
|---|---|---|---|---|---|---|---|
| 询问1 | | | | | | | |
| 询问2 | | | | | | | |
| … | | | | | | | |
| 询问N | | | | | | | |

###### 1.4.1.1 块传输设置

| Block Period (ms) | Mode | Hit | Miss | No Limit Transmissions | Number of Transmissions |
|---|---|---|---|---|---|
| | | | | | |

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
| |

######## 1.4.1.2.7.1 Frame Details 子表 UF0

| UF (dec) | Spare (dec) | Reply Length (dec) | Spare (dec) | Acquisition Special (dec) | BD (dec) | Spare (dec) |
|---|---|---|---|---|---|---|
| | | | | | | |

######## 1.4.1.2.7.2 Frame Details 子表 UF4

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) |
|---|---|---|---|---|---|
| | | | | | |

######## 1.4.1.2.7.3 Frame Details 子表 UF11

| UF (dec) | Probability of Reply (dec) | Interrogator Code (dec) | Code Label (dec) | Spare (dec) |
|---|---|---|---|---|
| | | | | |

######## 1.4.1.2.7.4 Frame Details 子表 UF20

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) | MA-DP (dec) | MA-MP (dec) | MA-M/CH (dec) | MA-SLC (dec) |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

##### 1.4.2 仪器设置

| Cable Loss (dB) | Cable Loss Bottom (dB) | Interference Pulse | Scope Trigger | Interr Trigger Offset (µs) |
|---|---|---|---|---|
| - | - | - | - | - |

##### 1.4.3 干扰脉冲

| Pulse Spacing Start (µs) | P1-P2 Enable | Pulse Spacing P1-P2 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | P1/P2 Pulse | Pulse Level (Power Dev) (dB) |
|---|---|---|---|---|---|---|
| | | | | | | |

#### 1.5 连续波模式

##### 1.5.1 询问设置

| Mode | PRF (Hz) | Power (dBm) | Frequency (MHz) | PRF Sync |
|---|---|---|---|---|
| | | | | |

###### 1.5.1.1 Mode A 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |

###### 1.5.1.2 Mode C 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |

###### 1.5.1.3 Mode A Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | |

###### 1.5.1.4 Mode C Only All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | |

###### 1.5.1.5 Mode A/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | |

###### 1.5.1.6 Mode C/Mode S All-Call 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Spacing P3-P4 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Width P4 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Pulse Level (Power Dev) P4 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | |

###### 1.5.1.7 Mode S 询问

| Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P6 (µs) | Pulse Spacing P1-SPR (µs) | Pulse Spacing P1-P5 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width End P6 (µs) | Pulse Width P5 (µs) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P6 (dB) | Power Dev (dB) | Time (µs) | SLS | Type | Comm-B Register (hex) | Interrogator Identifier (dec) | Interrogation Name | Transponder Address (hex) | Frame Details | Frame (hex) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | | | | | | | |

####### 1.5.1.7.1 Frame Details 子表 UF0

| UF (dec) | Spare (dec) | Reply Length (dec) | Spare (dec) | Acquisition Special (dec) | BD (dec) | Spare (dec) |
|---|---|---|---|---|---|---|
| | | | | | | |

####### 1.5.1.7.2 Frame Details 子表 UF4

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) |
|---|---|---|---|---|---|
| | | | | | |

####### 1.5.1.7.3 Frame Details 子表 UF11

| UF (dec) | Probability of Reply (dec) | Interrogator Code (dec) | Code Label (dec) | Spare (dec) |
|---|---|---|---|---|
| | | | | |

####### 1.5.1.7.4 Frame Details 子表 UF20

| UF (dec) | PC (dec) | RR (dec) | DI (dec) | SD-IIS (dec) | SD-LAS (dec) | MA-DP (dec) | MA-MP (dec) | MA-M/CH (dec) | MA-SLC (dec) |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

###### 1.5.1.8 P1-P2 询问

无需配置专属询问参数。

###### 1.5.1.9 Pulse 询问

| Pulse Width (µs) | Pulse Level (Power Dev) P1 (dB) |
|---|---|
| | |

###### 1.5.1.10 DME 12 µs Spacing 询问

无需配置专属询问参数。

###### 1.5.1.11 DME 30 µs Spacing 询问

无需配置专属询问参数。

###### 1.5.1.12 Alternate Mode A/Mode C 询问

| 询问 | Pulse Spacing P1-P2 (µs) | Pulse Spacing P1-P3 (µs) | Pulse Width P1 (µs) | Pulse Width P2 (µs) | Pulse Width P3 (µs) | Pulse Level (Power Dev) P1 (dB) | Pulse Level (Power Dev) P2 (dB) | Pulse Level (Power Dev) P3 (dB) | Power Dev (dB) | Time (µs) | SLS |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mode A | | | | | | | | | | | |
| Mode C | | | | | | | | | | | |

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
