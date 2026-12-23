# RGS2000NG Transponder 测试输入模板

## 目录

- [1.1 单询问模式](#11-单询问模式)
  - [1.1.1 询问设置](#111-询问设置)
    - [1.1.1.1 Mode A 询问](#1111-mode-a-询问)
    - [1.1.1.2 Mode C 询问](#1112-mode-c-询问)
    - [1.1.1.3 Mode A Only All-Call 询问](#1113-mode-a-only-all-call-询问)
    - [1.1.1.4 Mode C Only All-Call 询问](#1114-mode-c-only-all-call-询问)
    - [1.1.1.5 Mode A/Mode S All-Call 询问](#1115-mode-amode-s-all-call-询问)
    - [1.1.1.6 Mode C/Mode S All-Call 询问](#1116-mode-cmode-s-all-call-询问)
    - [1.1.1.7 Mode S 询问](#1117-mode-s-询问)
      - [1.1.1.7.1 Frame Details 子表 UF0](#11171-frame-details-子表-uf0)
      - [1.1.1.7.2 Frame Details 子表 UF4](#11172-frame-details-子表-uf4)
      - [1.1.1.7.3 Frame Details 子表 UF5](#11173-frame-details-子表-uf5)
      - [1.1.1.7.4 Frame Details 子表 UF11](#11174-frame-details-子表-uf11)
      - [1.1.1.7.5 Frame Details 子表 UF16](#11175-frame-details-子表-uf16)
      - [1.1.1.7.6 Frame Details 子表 UF20](#11176-frame-details-子表-uf20)
      - [1.1.1.7.7 Frame Details 子表 UF21](#11177-frame-details-子表-uf21)
    - [1.1.1.8 P1-P2 询问](#1118-p1-p2-询问)
    - [1.1.1.9 Pulse 询问](#1119-pulse-询问)
    - [1.1.1.10 DME 12 µs Spacing 询问](#11110-dme-12-µs-spacing-询问)
    - [1.1.1.11 DME 30 µs Spacing 询问](#11111-dme-30-µs-spacing-询问)
    - [1.1.1.12 Alternate Mode A/Mode C 询问](#11112-alternate-mode-amode-c-询问)
  - [1.1.2 仪器设置](#112-仪器设置)
  - [1.1.3 干扰脉冲](#113-干扰脉冲)
- [1.2 双询问模式](#12-双询问模式)
  - [1.2.1 询问设置](#121-询问设置)
    - [1.2.1.1 双询问设置](#1211-双询问设置)
    - [1.2.1.2 询问脉冲设置](#1212-询问脉冲设置)
      - [1.2.1.2.1 Mode A 询问](#12121-mode-a-询问)
      - [1.2.1.2.2 Mode C 询问](#12122-mode-c-询问)
      - [1.2.1.2.3 Mode A Only All-Call 询问](#12123-mode-a-only-all-call-询问)
      - [1.2.1.2.4 Mode C Only All-Call 询问](#12124-mode-c-only-all-call-询问)
      - [1.2.1.2.5 Mode A/Mode S All-Call 询问](#12125-mode-amode-s-all-call-询问)
      - [1.2.1.2.6 Mode C/Mode S All-Call 询问](#12126-mode-cmode-s-all-call-询问)
      - [1.2.1.2.7 Mode S 询问](#12127-mode-s-询问)
        - [1.2.1.2.7.1 Frame Details 子表 UF0](#121271-frame-details-子表-uf0)
        - [1.2.1.2.7.2 Frame Details 子表 UF4](#121272-frame-details-子表-uf4)
        - [1.2.1.2.7.3 Frame Details 子表 UF5](#121273-frame-details-子表-uf5)
        - [1.2.1.2.7.4 Frame Details 子表 UF11](#121274-frame-details-子表-uf11)
        - [1.2.1.2.7.5 Frame Details 子表 UF16](#121275-frame-details-子表-uf16)
        - [1.2.1.2.7.6 Frame Details 子表 UF20](#121276-frame-details-子表-uf20)
        - [1.2.1.2.7.7 Frame Details 子表 UF21](#121277-frame-details-子表-uf21)
      - [1.2.1.2.8 P1-P2 询问](#12128-p1-p2-询问)
      - [1.2.1.2.9 Pulse 询问](#12129-pulse-询问)
      - [1.2.1.2.10 DME 12 µs Spacing 询问](#121210-dme-12-µs-spacing-询问)
      - [1.2.1.2.11 DME 30 µs Spacing 询问](#121211-dme-30-µs-spacing-询问)
      - [1.2.1.2.12 Alternate Mode A/Mode C 询问](#121212-alternate-mode-amode-c-询问)
  - [1.2.2 仪器设置](#122-仪器设置)
  - [1.2.3 干扰脉冲](#123-干扰脉冲)
- [1.3 询问表模式](#13-询问表模式)
  - [1.3.1 询问设置](#131-询问设置)
    - [1.3.1.1 询问表设置](#1311-询问表设置)
    - [1.3.1.2 询问脉冲设置](#1312-询问脉冲设置)
      - [1.3.1.2.1 Mode A 询问](#13121-mode-a-询问)
      - [1.3.1.2.2 Mode C 询问](#13122-mode-c-询问)
      - [1.3.1.2.3 Mode A Only All-Call 询问](#13123-mode-a-only-all-call-询问)
      - [1.3.1.2.4 Mode C Only All-Call 询问](#13124-mode-c-only-all-call-询问)
      - [1.3.1.2.5 Mode A/Mode S All-Call 询问](#13125-mode-amode-s-all-call-询问)
      - [1.3.1.2.6 Mode C/Mode S All-Call 询问](#13126-mode-cmode-s-all-call-询问)
      - [1.3.1.2.7 Mode S 询问](#13127-mode-s-询问)
        - [1.3.1.2.7.1 Frame Details 子表 UF0](#131271-frame-details-子表-uf0)
        - [1.3.1.2.7.2 Frame Details 子表 UF4](#131272-frame-details-子表-uf4)
        - [1.3.1.2.7.3 Frame Details 子表 UF5](#131273-frame-details-子表-uf5)
        - [1.3.1.2.7.4 Frame Details 子表 UF11](#131274-frame-details-子表-uf11)
        - [1.3.1.2.7.5 Frame Details 子表 UF16](#131275-frame-details-子表-uf16)
        - [1.3.1.2.7.6 Frame Details 子表 UF20](#131276-frame-details-子表-uf20)
        - [1.3.1.2.7.7 Frame Details 子表 UF21](#131277-frame-details-子表-uf21)
  - [1.3.2 仪器设置](#132-仪器设置)
  - [1.3.3 干扰脉冲](#133-干扰脉冲)
  - [1.3.4 突发设置](#134-突发设置)
- [1.4 块传输模式](#14-块传输模式)
  - [1.4.1 询问设置](#141-询问设置)
    - [1.4.1.1 块传输设置](#1411-块传输设置)
    - [1.4.1.2 询问消息设置](#1412-询问消息设置)
      - [1.4.1.2.1 Mode A 询问](#14121-mode-a-询问)
      - [1.4.1.2.2 Mode C 询问](#14122-mode-c-询问)
      - [1.4.1.2.3 Mode A Only All-Call 询问](#14123-mode-a-only-all-call-询问)
      - [1.4.1.2.4 Mode C Only All-Call 询问](#14124-mode-c-only-all-call-询问)
      - [1.4.1.2.5 Mode A/Mode S All-Call 询问](#14125-mode-amode-s-all-call-询问)
      - [1.4.1.2.6 Mode C/Mode S All-Call 询问](#14126-mode-cmode-s-all-call-询问)
      - [1.4.1.2.7 Mode S 询问](#14127-mode-s-询问)
        - [1.4.1.2.7.1 Frame Details 子表 UF0](#141271-frame-details-子表-uf0)
        - [1.4.1.2.7.2 Frame Details 子表 UF4](#141272-frame-details-子表-uf4)
        - [1.4.1.2.7.3 Frame Details 子表 UF5](#141273-frame-details-子表-uf5)
        - [1.4.1.2.7.4 Frame Details 子表 UF11](#141274-frame-details-子表-uf11)
        - [1.4.1.2.7.5 Frame Details 子表 UF16](#141275-frame-details-子表-uf16)
        - [1.4.1.2.7.6 Frame Details 子表 UF20](#141276-frame-details-子表-uf20)
        - [1.4.1.2.7.7 Frame Details 子表 UF21](#141277-frame-details-子表-uf21)
  - [1.4.2 仪器设置](#142-仪器设置)
  - [1.4.3 干扰脉冲](#143-干扰脉冲)
- [1.5 连续波模式](#15-连续波模式)
  - [1.5.1 询问设置](#151-询问设置)
    - [1.5.1.1 Mode A 询问](#1511-mode-a-询问)
    - [1.5.1.2 Mode C 询问](#1512-mode-c-询问)
    - [1.5.1.3 Mode A Only All-Call 询问](#1513-mode-a-only-all-call-询问)
    - [1.5.1.4 Mode C Only All-Call 询问](#1514-mode-c-only-all-call-询问)
    - [1.5.1.5 Mode A/Mode S All-Call 询问](#1515-mode-amode-s-all-call-询问)
    - [1.5.1.6 Mode C/Mode S All-Call 询问](#1516-mode-cmode-s-all-call-询问)
    - [1.5.1.7 Mode S 询问](#1517-mode-s-询问)
      - [1.5.1.7.1 Frame Details 子表 UF0](#15171-frame-details-子表-uf0)
      - [1.5.1.7.2 Frame Details 子表 UF4](#15172-frame-details-子表-uf4)
      - [1.5.1.7.3 Frame Details 子表 UF5](#15173-frame-details-子表-uf5)
      - [1.5.1.7.4 Frame Details 子表 UF11](#15174-frame-details-子表-uf11)
      - [1.5.1.7.5 Frame Details 子表 UF16](#15175-frame-details-子表-uf16)
      - [1.5.1.7.6 Frame Details 子表 UF20](#15176-frame-details-子表-uf20)
      - [1.5.1.7.7 Frame Details 子表 UF21](#15177-frame-details-子表-uf21)
    - [1.5.1.8 P1-P2 询问](#1518-p1-p2-询问)
    - [1.5.1.9 Pulse 询问](#1519-pulse-询问)
    - [1.5.1.10 DME 12 µs Spacing 询问](#15110-dme-12-µs-spacing-询问)
    - [1.5.1.11 DME 30 µs Spacing 询问](#15111-dme-30-µs-spacing-询问)
    - [1.5.1.12 Alternate Mode A/Mode C 询问](#15112-alternate-mode-amode-c-询问)
  - [1.5.2 仪器设置](#152-仪器设置)

---

## 1.1 单询问模式

### 1.1.1 询问设置

| 参数 | 值 | 备注 |
|------|-----|------|
| Mode | | 菜单：选择要执行的询问类型。 |
| PRF (Hz) | | 填空：定义脉冲重复频率。默认值：100 Hz；步进：1 Hz。 |
| Power (dBm) | | 填空：定义功率。默认值：-20 dBm；步进：1 dB。 |
| Frequency (MHz) | | 填空：定义频率。默认值：1030 MHz；步进：0.1 MHz。 |
| PRF Sync | | 开关：启用或禁用 PRF 同步，仅适用于 P1-P2、Pulse 或 DME 询问。默认值：OFF。 |

#### 1.1.1.1 Mode A 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

#### 1.1.1.2 Mode C 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：21 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

#### 1.1.1.3 Mode A Only All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

#### 1.1.1.4 Mode C Only All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：21 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

#### 1.1.1.5 Mode A/Mode S All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：1.6 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

#### 1.1.1.6 Mode C/Mode S All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：21 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：1.6 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

#### 1.1.1.7 Mode S 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P6 (µs) | | 填空：定义 P1 与 P6 的脉冲间隔。默认值：3.5 µs；步进：0.025 µs。 |
| Pulse Spacing P1-SPR (µs) | | 填空：定义 P1 与同步相位反转点的间隔。默认值：4.75 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P5 (µs) | | 填空：定义 P1 与 P5 的脉冲间隔。默认值：4.35 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width End P6 (µs) | | 填空：定义 P6 末端的脉冲宽度。步进：0.025 µs。 |
| Pulse Width P5 (µs) | | 填空：定义 P5 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。 |
| Pulse Level (Power Dev) P6 (dB) | | 选择 P6 的脉冲功率偏差，可填 CAL、OFF 或数值。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |
| Type | | 开关：选择 Elementary 或 Enhanced，仅适用于 UF20。 |
| Comm-B Register (hex) | | 填空：定义 Comm-B 寄存器，仅适用于 UF20。 |
| Interrogator Identifier (dec) | | 填空：定义询问机标识，仅适用于 UF20。 |
| Interrogation Name | | 菜单：选择询问消息名称。 |
| Transponder Address (hex) | | 填空：定义应答机的十六进制地址。默认值：000001。 |
| Frame Details | | 子菜单：按所选询问消息的 UF 选择下方对应子表并填写报文字段。 |
| Frame (hex) | | 显示：询问消息的十六进制帧数据。默认值：00000000000001。 |

##### 1.1.1.7.1 Frame Details 子表 UF0

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 0 | |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |
| Reply Length (dec) | | 默认值：0；界面范围：0～1。 |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |
| Acquisition Special (dec) | | 默认值：0；界面范围：0～1。 |
| BD (dec) | | 默认值：00；界面范围：00～255。 |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |

##### 1.1.1.7.2 Frame Details 子表 UF4

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 4 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |

##### 1.1.1.7.3 Frame Details 子表 UF5

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 5 | |
| PC (dec) | | 默认值：0；界面范围：0～8。 |
| RR (dec) | | 默认值：0；界面范围：0～32。 |
| DI (dec) | | 默认值：0；界面范围：0～8。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |

##### 1.1.1.7.4 Frame Details 子表 UF11

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 11 | |
| Probability of Reply (dec) | | 默认值：0；界面范围：0～15。 |
| Interrogator Code (dec) | | 默认值：0；界面范围：0～15。 |
| Code Label (dec) | | 默认值：0；界面范围：0～7。 |
| Spare (dec) | | 默认值：0；界面范围：0～15。 |

##### 1.1.1.7.5 Frame Details 子表 UF16

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 16 | |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| RL (dec) | | 默认值：0；界面范围：0～1。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| AQ (dec) | | 默认值：0；界面范围：0～1。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-UDS (dec) | | 固定值：48；界面范围：48～48。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-MTB (dec) | | 默认值：0；界面范围：0～1。 |
| MU-CVC (dec) | | 默认值：0；界面范围：0～3。 |
| MU-VRC (dec) | | 默认值：0；界面范围：0～3。 |
| MU-CHC (dec) | | 默认值：0；界面范围：0～7。 |
| MU-HRC (dec) | | 默认值：0；界面范围：0～7。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-HSB (dec) | | 默认值：0；界面范围：0～31。 |
| MU-VSB (dec) | | 默认值：0；界面范围：0～15。 |

##### 1.1.1.7.6 Frame Details 子表 UF20

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 20 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |
| MA-DP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-MP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-M/CH (dec) | | 默认值：0；界面范围：0～63。 |
| MA-SLC (dec) | | 默认值：0；界面范围：0～15。 |

##### 1.1.1.7.7 Frame Details 子表 UF21

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 21 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |
| MA-DP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-MP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-M/CH (dec) | | 默认值：0；界面范围：0～63。 |
| MA-SLC (dec) | | 默认值：0；界面范围：0～15。 |

#### 1.1.1.8 P1-P2 询问

无需配置专属询问参数。

#### 1.1.1.9 Pulse 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Width (µs) | | 填空：定义单个脉冲的宽度。默认值：0 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。 |

#### 1.1.1.10 DME 12 µs Spacing 询问

无需配置专属询问参数。

#### 1.1.1.11 DME 30 µs Spacing 询问

无需配置专属询问参数。

#### 1.1.1.12 Alternate Mode A/Mode C 询问

| 参数 | Mode A | Mode C | 备注 |
|------|--------|--------|------|
| Pulse Spacing P1-P2 (µs) | | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：Mode A 为 8 µs，Mode C 为 21 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

### 1.1.2 仪器设置

| 参数 | 值 | 备注 |
|------|-----|------|
| Cable Loss (dB) | | 填空：选择顶部天线的电缆损耗。默认值：0 dB；步进：0.1 dB。 |
| Cable Loss Bottom (dB) | | 填空：选择底部天线的电缆损耗。默认值：0 dB；步进：0.1 dB。 |
| Suppression Out | | 开关：启用或禁用抑制输出。默认值：OFF。 |
| Suppression (%) | | 填空：定义抑制百分比。抑制输出接通时该字段可用。默认值：0%。 |
| Interference Pulse | | 开关：启用或禁用干扰脉冲，仅支持顶部天线端口。默认值：OFF。 |
| Scope Trigger | | 开关：将示波器触发设置为询问或应答。默认值：Interrogation。 |
| Interr Trigger Offset (µs) | | 填空：定义相对于询问 P1 的示波器触发偏移值。示波器触发设为询问模式时该字段启用。默认值：-1 µs。 |

### 1.1.3 干扰脉冲

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing Start (µs) | | 填空：定义第一个干扰脉冲相对于顶部天线询问 P1 的时间偏移。默认值：2 µs；步进：0.025 µs。 |
| P1-P2 Enable | | 开关：启用或禁用第二干扰脉冲 P2。默认值：OFF。 |
| Pulse Spacing P1-P2 (µs) | | 填空：定义第一与第二干扰脉冲的间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义干扰脉冲 P1 的宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义干扰脉冲 P2 的宽度。默认值：0.8 µs；步进：0.025 µs。 |
| P1/P2 Pulse | | 菜单：选择 P1 和 P2 的干扰脉冲模式，可选 CAL、OFF 或 VAR。默认值：CAL。 |
| Pulse Level (Power Dev) (dB) | | 填空：定义 P1 和 P2 的干扰脉冲功率偏差，仅在 P1/P2 Pulse 选择 VAR 时可用。步进：1 dB。 |

## 1.2 双询问模式

### 1.2.1 询问设置

| 参数 | 询问1 | 询问2 | 备注 |
|------|-----|-----|------|
| Mode | | | 菜单：选择要执行的询问类型。默认值：Mode A。 |
| PRF (Hz) | | | 填空：定义脉冲重复频率。默认值：100 Hz；步进：1 Hz。 |
| Power Level (dBm) | | | 填空：定义所选询问顶部天线的功率。默认值：-20 dBm；步进：1 dB。 |
| Frequency (MHz) | | | 填空：定义频率。默认值：1030 MHz；步进：0.1 MHz。 |
| PRF Sync | | | 开关：启用或禁用 PRF 同步，仅适用于 P1-P2、Pulse 或 DME 询问。默认值：OFF。 |
| Sync | | | 开关：选择用于同步的询问，两个询问中仅可选择一个。被测设备的测量值取自所选询问对应的应答。默认值：询问1。 |

#### 1.2.1.1 双询问设置

| 参数 | 值 | 备注 |
|------|-----|------|
| P1 to P1 Spacing (µs) | | 填空：定义两次询问的 P1 脉冲之间的时间间隔。默认值：0 µs；步进：0.025 µs。 |
| Interlaced Interr | | 开关：启用或禁用交织询问模式。默认值：OFF。 |
| Ratio | | 填空：定义询问1与询问2之间的交织比。默认值：1；步进：1。 |

#### 1.2.1.2 询问脉冲设置

##### 1.2.1.2.1 Mode A 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

##### 1.2.1.2.2 Mode C 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：21 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

##### 1.2.1.2.3 Mode A Only All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

##### 1.2.1.2.4 Mode C Only All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：21 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

##### 1.2.1.2.5 Mode A/Mode S All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：1.6 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

##### 1.2.1.2.6 Mode C/Mode S All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：21 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：1.6 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

##### 1.2.1.2.7 Mode S 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P6 (µs) | | 填空：定义 P1 与 P6 的脉冲间隔。默认值：3.5 µs；步进：0.025 µs。 |
| Pulse Spacing P1-SPR (µs) | | 填空：定义 P1 与同步相位反转点的间隔。默认值：4.75 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P5 (µs) | | 填空：定义 P1 与 P5 的脉冲间隔。默认值：4.35 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width End P6 (µs) | | 填空：定义 P6 末端的脉冲宽度。步进：0.025 µs。 |
| Pulse Width P5 (µs) | | 填空：定义 P5 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。 |
| Pulse Level (Power Dev) P6 (dB) | | 选择 P6 的脉冲功率偏差，可填 CAL、OFF 或数值。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |
| Type | | 开关：选择 Elementary 或 Enhanced，仅适用于 UF20。 |
| Comm-B Register (hex) | | 填空：定义 Comm-B 寄存器，仅适用于 UF20。 |
| Interrogator Identifier (dec) | | 填空：定义询问机标识，仅适用于 UF20。 |
| Interrogation Name | | 菜单：选择询问消息名称。 |
| Transponder Address (hex) | | 填空：定义应答机的十六进制地址。默认值：000001。 |
| Frame Details | | 子菜单：按所选询问消息的 UF 选择下方对应子表并填写报文字段。 |
| Frame (hex) | | 显示：询问消息的十六进制帧数据。默认值：00000000000001。 |

###### 1.2.1.2.7.1 Frame Details 子表 UF0

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 0 | |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |
| Reply Length (dec) | | 默认值：0；界面范围：0～1。 |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |
| Acquisition Special (dec) | | 默认值：0；界面范围：0～1。 |
| BD (dec) | | 默认值：00；界面范围：00～255。 |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |

###### 1.2.1.2.7.2 Frame Details 子表 UF4

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 4 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |

###### 1.2.1.2.7.3 Frame Details 子表 UF5

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 5 | |
| PC (dec) | | 默认值：0；界面范围：0～8。 |
| RR (dec) | | 默认值：0；界面范围：0～32。 |
| DI (dec) | | 默认值：0；界面范围：0～8。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |

###### 1.2.1.2.7.4 Frame Details 子表 UF11

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 11 | |
| Probability of Reply (dec) | | 默认值：0；界面范围：0～15。 |
| Interrogator Code (dec) | | 默认值：0；界面范围：0～15。 |
| Code Label (dec) | | 默认值：0；界面范围：0～7。 |
| Spare (dec) | | 默认值：0；界面范围：0～15。 |

###### 1.2.1.2.7.5 Frame Details 子表 UF16

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 16 | |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| RL (dec) | | 默认值：0；界面范围：0～1。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| AQ (dec) | | 默认值：0；界面范围：0～1。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-UDS (dec) | | 固定值：48；界面范围：48～48。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-MTB (dec) | | 默认值：0；界面范围：0～1。 |
| MU-CVC (dec) | | 默认值：0；界面范围：0～3。 |
| MU-VRC (dec) | | 默认值：0；界面范围：0～3。 |
| MU-CHC (dec) | | 默认值：0；界面范围：0～7。 |
| MU-HRC (dec) | | 默认值：0；界面范围：0～7。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-HSB (dec) | | 默认值：0；界面范围：0～31。 |
| MU-VSB (dec) | | 默认值：0；界面范围：0～15。 |

###### 1.2.1.2.7.6 Frame Details 子表 UF20

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 20 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |
| MA-DP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-MP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-M/CH (dec) | | 默认值：0；界面范围：0～63。 |
| MA-SLC (dec) | | 默认值：0；界面范围：0～15。 |

###### 1.2.1.2.7.7 Frame Details 子表 UF21

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 21 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |
| MA-DP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-MP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-M/CH (dec) | | 默认值：0；界面范围：0～63。 |
| MA-SLC (dec) | | 默认值：0；界面范围：0～15。 |

##### 1.2.1.2.8 P1-P2 询问

无需配置专属询问参数。

##### 1.2.1.2.9 Pulse 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Width (µs) | | 填空：定义单个脉冲的宽度。默认值：0 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。 |

##### 1.2.1.2.10 DME 12 µs Spacing 询问

无需配置专属询问参数。

##### 1.2.1.2.11 DME 30 µs Spacing 询问

无需配置专属询问参数。

##### 1.2.1.2.12 Alternate Mode A/Mode C 询问

| 参数 | Mode A | Mode C | 备注 |
|------|--------|--------|------|
| Pulse Spacing P1-P2 (µs) | | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：Mode A 为 8 µs，Mode C 为 21 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| SLS | | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

### 1.2.2 仪器设置

| 参数 | 值 | 备注 |
|------|-----|------|
| Cable Loss (dB) | | 填空：选择顶部天线的电缆损耗。默认值：0 dB；步进：0.1 dB。 |
| Cable Loss Bottom (dB) | | 填空：选择底部天线的电缆损耗。默认值：0 dB；步进：0.1 dB。 |
| Suppression Out | | 开关：启用或禁用抑制输出。默认值：OFF。 |
| Suppression (%) | | 填空：定义抑制百分比。抑制输出接通时该字段可用。默认值：0%。 |
| Interference Pulse | | 开关：启用或禁用干扰脉冲，仅支持顶部天线端口。默认值：OFF。 |
| Scope Trigger | | 开关：将示波器触发设置为询问或应答。默认值：Interrogation。 |
| Interr Trigger Offset (µs) | | 填空：定义相对于询问 P1 的示波器触发偏移值。示波器触发设为询问模式时该字段启用。默认值：-1 µs。 |

### 1.2.3 干扰脉冲

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing Start (µs) | | 填空：定义第一个干扰脉冲相对于第一次询问 P1 的时间偏移。默认值：2 µs；步进：0.025 µs。 |
| P1-P2 Enable | | 开关：启用或禁用第二干扰脉冲 P2。默认值：OFF。 |
| Pulse Spacing P1-P2 (µs) | | 填空：定义第一与第二干扰脉冲的间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义干扰脉冲 P1 的宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义干扰脉冲 P2 的宽度。默认值：0.8 µs；步进：0.025 µs。 |
| P1/P2 Pulse | | 菜单：选择 P1 和 P2 的干扰脉冲模式，可选 CAL、OFF 或 VAR。默认值：CAL。 |
| Pulse Level (Power Dev) (dB) | | 填空：定义 P1 和 P2 的干扰脉冲功率偏差，仅在 P1/P2 Pulse 选择 VAR 时可用。步进：1 dB。 |

## 1.3 询问表模式

### 1.3.1 询问设置

| 参数 | 询问1 | 询问2 | … | 询问N | 备注 |
|------|-----|-----|---|-----|------|
| Enable | | | | | 开关：启用或禁用所选表项的询问。默认值：ON。 |
| Sync | | | | | 开关：选择用于同步的表项，全表仅可选择一个。被测设备的测量值取自所选表项对应询问的应答。默认值：询问1。 |
| Message Type | | | | | 菜单：选择询问消息类型，可选 ATCRBS Interrogation 或 Mode S Interrogation。 |
| Message Name | | | | | 菜单：选择询问消息名称。ATCRBS 询问可选 Mode A、Mode C、Mode A Only All Call、Mode C Only All Call、Mode A/Mode S All Call 或 Mode C/Mode S All Call，默认值：Mode A；Mode S 询问选择相应的 UF 消息。 |
| Power Level (dBm) | | | | | 填空：定义所选表项顶部天线的功率。功率范围取决于所选的功率模式。默认值：-20 dBm；步进：1 dB。 |

#### 1.3.1.1 询问表设置

| 参数 | 值 | 备注 |
|------|-----|------|
| PRF (Hz) | | 填空：定义全表共用的脉冲重复频率。默认值：100 Hz；步进：1 Hz。 |
| Frequency (MHz) | | 填空：定义频率。默认值：1030 MHz；步进：0.1 MHz。 |

#### 1.3.1.2 询问脉冲设置

##### 1.3.1.2.1 Mode A 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

##### 1.3.1.2.2 Mode C 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：21 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

##### 1.3.1.2.3 Mode A Only All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

##### 1.3.1.2.4 Mode C Only All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：21 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

##### 1.3.1.2.5 Mode A/Mode S All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：1.6 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

##### 1.3.1.2.6 Mode C/Mode S All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：21 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：1.6 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

##### 1.3.1.2.7 Mode S 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P6 (µs) | | 填空：定义 P1 与 P6 的脉冲间隔。默认值：3.5 µs；步进：0.025 µs。 |
| Pulse Spacing P1-SPR (µs) | | 填空：定义 P1 与同步相位反转点的间隔。默认值：4.75 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P5 (µs) | | 填空：定义 P1 与 P5 的脉冲间隔。默认值：4.35 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width End P6 (µs) | | 填空：定义 P6 末端的脉冲宽度。步进：0.025 µs。 |
| Pulse Width P5 (µs) | | 填空：定义 P5 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。 |
| Pulse Level (Power Dev) P6 (dB) | | 选择 P6 的脉冲功率偏差，可填 CAL、OFF 或数值。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |
| Type | | 开关：选择 Elementary 或 Enhanced，仅适用于 UF20。 |
| Comm-B Register (hex) | | 填空：定义 Comm-B 寄存器，仅适用于 UF20。 |
| Interrogator Identifier (dec) | | 填空：定义询问机标识，仅适用于 UF20。 |
| Interrogation Name | | 菜单：选择询问消息名称。 |
| Transponder Address (hex) | | 填空：定义应答机的十六进制地址。默认值：000001。 |
| Frame Details | | 子菜单：按所选询问消息的 UF 选择下方对应子表并填写报文字段。 |
| Frame (hex) | | 显示：询问消息的十六进制帧数据。默认值：00000000000001。 |

###### 1.3.1.2.7.1 Frame Details 子表 UF0

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 0 | |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |
| Reply Length (dec) | | 默认值：0；界面范围：0～1。 |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |
| Acquisition Special (dec) | | 默认值：0；界面范围：0～1。 |
| BD (dec) | | 默认值：00；界面范围：00～255。 |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |

###### 1.3.1.2.7.2 Frame Details 子表 UF4

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 4 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |

###### 1.3.1.2.7.3 Frame Details 子表 UF5

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 5 | |
| PC (dec) | | 默认值：0；界面范围：0～8。 |
| RR (dec) | | 默认值：0；界面范围：0～32。 |
| DI (dec) | | 默认值：0；界面范围：0～8。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |

###### 1.3.1.2.7.4 Frame Details 子表 UF11

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 11 | |
| Probability of Reply (dec) | | 默认值：0；界面范围：0～15。 |
| Interrogator Code (dec) | | 默认值：0；界面范围：0～15。 |
| Code Label (dec) | | 默认值：0；界面范围：0～7。 |
| Spare (dec) | | 默认值：0；界面范围：0～15。 |

###### 1.3.1.2.7.5 Frame Details 子表 UF16

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 16 | |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| RL (dec) | | 默认值：0；界面范围：0～1。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| AQ (dec) | | 默认值：0；界面范围：0～1。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-UDS (dec) | | 固定值：48；界面范围：48～48。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-MTB (dec) | | 默认值：0；界面范围：0～1。 |
| MU-CVC (dec) | | 默认值：0；界面范围：0～3。 |
| MU-VRC (dec) | | 默认值：0；界面范围：0～3。 |
| MU-CHC (dec) | | 默认值：0；界面范围：0～7。 |
| MU-HRC (dec) | | 默认值：0；界面范围：0～7。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-HSB (dec) | | 默认值：0；界面范围：0～31。 |
| MU-VSB (dec) | | 默认值：0；界面范围：0～15。 |

###### 1.3.1.2.7.6 Frame Details 子表 UF20

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 20 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |
| MA-DP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-MP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-M/CH (dec) | | 默认值：0；界面范围：0～63。 |
| MA-SLC (dec) | | 默认值：0；界面范围：0～15。 |

###### 1.3.1.2.7.7 Frame Details 子表 UF21

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 21 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |
| MA-DP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-MP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-M/CH (dec) | | 默认值：0；界面范围：0～63。 |
| MA-SLC (dec) | | 默认值：0；界面范围：0～15。 |

### 1.3.2 仪器设置

| 参数 | 值 | 备注 |
|------|-----|------|
| Cable Loss (dB) | | 填空：选择顶部天线的电缆损耗。默认值：0 dB；步进：0.1 dB。 |
| Cable Loss Bottom (dB) | | 填空：选择底部天线的电缆损耗。默认值：0 dB；步进：0.1 dB。 |
| Suppression Out | | 开关：启用或禁用抑制输出。默认值：OFF。 |
| Suppression (%) | | 填空：定义抑制百分比。抑制输出接通时该字段可用。默认值：0%。 |
| Interference Pulse | | 开关：启用或禁用干扰脉冲，仅支持顶部天线端口。默认值：OFF。 |
| Burst | | 开关：启用或禁用突发模式。默认值：OFF。 |
| Scope Trigger | | 开关：将示波器触发设置为询问或应答。默认值：Interrogation。 |
| Interr Trigger Offset (µs) | | 填空：定义相对于询问 P1 的示波器触发偏移值。示波器触发设为询问模式时该字段启用。默认值：-1 µs。 |

### 1.3.3 干扰脉冲

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing Start (µs) | | 填空：定义第一个干扰脉冲的起始时间偏移。默认值：2 µs；步进：0.025 µs。 |
| P1-P2 Enable | | 开关：启用或禁用第二干扰脉冲 P2。默认值：OFF。 |
| Pulse Spacing P1-P2 (µs) | | 填空：定义第一与第二干扰脉冲的间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义干扰脉冲 P1 的宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义干扰脉冲 P2 的宽度。默认值：0.8 µs；步进：0.025 µs。 |
| P1/P2 Pulse | | 菜单：选择 P1 和 P2 的干扰脉冲模式，可选 CAL、OFF 或 VAR。默认值：CAL。 |
| Pulse Level (Power Dev) (dB) | | 填空：定义 P1 和 P2 的干扰脉冲功率偏差，仅在 P1/P2 Pulse 选择 VAR 时可用。步进：1 dB。 |

### 1.3.4 突发设置

| 参数 | 值 | 备注 |
|------|-----|------|
| Interrogations Per Burst | | 填空：定义每次突发发射的询问次数。默认值：200；步进：1。 |
| Burst Spacing (sec) | | 填空：定义一次突发结束至下一次突发开始的时间间隔；为 0 时仅执行一次突发。默认值：0 s；步进：0.1 s。 |

## 1.4 块传输模式

### 1.4.1 询问设置

| 参数 | 询问1 | 询问2 | … | 询问N | 备注 |
|------|-----|-----|---|-----|------|
| Message Type | | | | | 菜单：选择询问消息类型，可选 ATCRBS Interrogation 或 Mode S Interrogation。 |
| Message Name | | | | | 菜单：选择询问消息名称。ATCRBS 询问可选 Mode A、Mode C、Mode A Only All Call、Mode C Only All Call、Mode A/Mode S All Call 或 Mode C/Mode S All Call，默认值：Mode A；Mode S 询问选择相应的 UF 消息。 |
| Frame (hex) | | | | | 显示：所选消息的十六进制帧数据。默认值：00000000000001。 |
| Transponder Address (hex) | | | | | 填空：定义所选消息的应答机十六进制地址。默认值：000001。 |
| Phase (deg) | | | | | 填空：定义消息的相位。 |
| Power Level (dBm) | | | | | 填空：定义功率。默认值：-20 dBm；步进：1 dB。 |
| Time (µs) | | | | | 填空：定义消息在块内的发射起始时间。默认值：首条消息为 0 µs，后续每条消息比上一条晚 130 µs。 |

#### 1.4.1.1 块传输设置

| 参数 | 值 | 备注 |
|------|-----|------|
| Block Period (ms) | | 填空：定义块传输周期。默认值：100 ms；步进：1 ms。 |
| Mode | | 开关：选择 Continuous（连续）或 Interrupt（间断）块传输模式。默认值：Continuous。 |
| Hit | | 填空：定义连续发射的块数，仅在 Interrupt 模式下可用。默认值：1；步进：1。 |
| Miss | | 填空：定义连续不发射的块数，仅在 Interrupt 模式下可用。默认值：0；步进：1。 |
| No Limit Transmissions | | 开关：启用或禁用无限次块传输，仅在 Continuous 模式下可用。默认值：ON。 |
| Number of Transmissions | | 填空：定义块传输总次数，仅在 Continuous 模式且 No Limit Transmissions 禁用时可用。步进：1。 |

#### 1.4.1.2 询问消息设置

##### 1.4.1.2.1 Mode A 询问

无需配置专属询问参数。

##### 1.4.1.2.2 Mode C 询问

无需配置专属询问参数。

##### 1.4.1.2.3 Mode A Only All-Call 询问

无需配置专属询问参数。

##### 1.4.1.2.4 Mode C Only All-Call 询问

无需配置专属询问参数。

##### 1.4.1.2.5 Mode A/Mode S All-Call 询问

无需配置专属询问参数。

##### 1.4.1.2.6 Mode C/Mode S All-Call 询问

无需配置专属询问参数。

##### 1.4.1.2.7 Mode S 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Frame Details | | 子菜单：按所选询问消息的 UF 选择下方对应子表并填写报文字段。 |

###### 1.4.1.2.7.1 Frame Details 子表 UF0

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 0 | |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |
| Reply Length (dec) | | 默认值：0；界面范围：0～1。 |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |
| Acquisition Special (dec) | | 默认值：0；界面范围：0～1。 |
| BD (dec) | | 默认值：00；界面范围：00～255。 |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |

###### 1.4.1.2.7.2 Frame Details 子表 UF4

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 4 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |

###### 1.4.1.2.7.3 Frame Details 子表 UF5

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 5 | |
| PC (dec) | | 默认值：0；界面范围：0～8。 |
| RR (dec) | | 默认值：0；界面范围：0～32。 |
| DI (dec) | | 默认值：0；界面范围：0～8。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |

###### 1.4.1.2.7.4 Frame Details 子表 UF11

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 11 | |
| Probability of Reply (dec) | | 默认值：0；界面范围：0～15。 |
| Interrogator Code (dec) | | 默认值：0；界面范围：0～15。 |
| Code Label (dec) | | 默认值：0；界面范围：0～7。 |
| Spare (dec) | | 默认值：0；界面范围：0～15。 |

###### 1.4.1.2.7.5 Frame Details 子表 UF16

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 16 | |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| RL (dec) | | 默认值：0；界面范围：0～1。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| AQ (dec) | | 默认值：0；界面范围：0～1。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-UDS (dec) | | 固定值：48；界面范围：48～48。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-MTB (dec) | | 默认值：0；界面范围：0～1。 |
| MU-CVC (dec) | | 默认值：0；界面范围：0～3。 |
| MU-VRC (dec) | | 默认值：0；界面范围：0～3。 |
| MU-CHC (dec) | | 默认值：0；界面范围：0～7。 |
| MU-HRC (dec) | | 默认值：0；界面范围：0～7。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-HSB (dec) | | 默认值：0；界面范围：0～31。 |
| MU-VSB (dec) | | 默认值：0；界面范围：0～15。 |

###### 1.4.1.2.7.6 Frame Details 子表 UF20

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 20 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |
| MA-DP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-MP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-M/CH (dec) | | 默认值：0；界面范围：0～63。 |
| MA-SLC (dec) | | 默认值：0；界面范围：0～15。 |

###### 1.4.1.2.7.7 Frame Details 子表 UF21

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 21 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |
| MA-DP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-MP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-M/CH (dec) | | 默认值：0；界面范围：0～63。 |
| MA-SLC (dec) | | 默认值：0；界面范围：0～15。 |

### 1.4.2 仪器设置

| 参数 | 值 | 备注 |
|------|-----|------|
| Cable Loss (dB) | | 填空：选择顶部天线的电缆损耗。默认值：0 dB；步进：0.1 dB。 |
| Cable Loss Bottom (dB) | | 填空：选择底部天线的电缆损耗。默认值：0 dB；步进：0.1 dB。 |
| Interference Pulse | | 开关：启用或禁用干扰脉冲。 |
| Scope Trigger | | 开关：将示波器触发设置为询问或应答。默认值：Interrogation。 |
| Interr Trigger Offset (µs) | | 填空：定义相对于询问 P1 的示波器触发偏移值。示波器触发设为询问模式时该字段启用。默认值：-1 µs。 |

### 1.4.3 干扰脉冲

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing Start (µs) | | 填空：定义第一个干扰脉冲的起始时间偏移。默认值：2 µs；步进：0.025 µs。 |
| P1-P2 Enable | | 开关：启用或禁用第二干扰脉冲 P2。默认值：OFF。 |
| Pulse Spacing P1-P2 (µs) | | 填空：定义第一与第二干扰脉冲的间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义干扰脉冲 P1 的宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义干扰脉冲 P2 的宽度。默认值：0.8 µs；步进：0.025 µs。 |
| P1/P2 Pulse | | 菜单：选择 P1 和 P2 的干扰脉冲模式，可选 CAL、OFF 或 VAR。默认值：CAL。 |
| Pulse Level (Power Dev) (dB) | | 填空：定义 P1 和 P2 的干扰脉冲功率偏差，仅在 P1/P2 Pulse 选择 VAR 时可用。步进：1 dB。 |

## 1.5 连续波模式

### 1.5.1 询问设置

| 参数 | 值 | 备注 |
|------|-----|------|
| Mode | | 菜单：选择要执行的询问类型。 |
| PRF (Hz) | | 填空：定义脉冲重复频率。默认值：100 Hz；步进：1 Hz。 |
| Power (dBm) | | 填空：定义功率。默认值：-20 dBm；步进：1 dB。 |
| Frequency (MHz) | | 填空：定义频率。默认值：1030 MHz；步进：0.1 MHz。 |
| PRF Sync | | 开关：启用或禁用 PRF 同步，仅适用于 P1-P2、Pulse 或 DME 询问。默认值：OFF。 |

#### 1.5.1.1 Mode A 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

#### 1.5.1.2 Mode C 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：21 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

#### 1.5.1.3 Mode A Only All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

#### 1.5.1.4 Mode C Only All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：21 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

#### 1.5.1.5 Mode A/Mode S All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：8 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：1.6 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

#### 1.5.1.6 Mode C/Mode S All-Call 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：21 µs；步进：0.025 µs。 |
| Pulse Spacing P3-P4 (µs) | | 填空：定义 P3 与 P4 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P4 (µs) | | 填空：定义 P4 的脉冲宽度。默认值：1.6 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P4 (dB) | | 选择 P4 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

#### 1.5.1.7 Mode S 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Spacing P1-P2 (µs) | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P6 (µs) | | 填空：定义 P1 与 P6 的脉冲间隔。默认值：3.5 µs；步进：0.025 µs。 |
| Pulse Spacing P1-SPR (µs) | | 填空：定义 P1 与同步相位反转点的间隔。默认值：4.75 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P5 (µs) | | 填空：定义 P1 与 P5 的脉冲间隔。默认值：4.35 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width End P6 (µs) | | 填空：定义 P6 末端的脉冲宽度。步进：0.025 µs。 |
| Pulse Width P5 (µs) | | 填空：定义 P5 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P2 (dB) | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。 |
| Pulse Level (Power Dev) P6 (dB) | | 选择 P6 的脉冲功率偏差，可填 CAL、OFF 或数值。 |
| Power Dev (dB) | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |
| Type | | 开关：选择 Elementary 或 Enhanced，仅适用于 UF20。 |
| Comm-B Register (hex) | | 填空：定义 Comm-B 寄存器，仅适用于 UF20。 |
| Interrogator Identifier (dec) | | 填空：定义询问机标识，仅适用于 UF20。 |
| Interrogation Name | | 菜单：选择询问消息名称。 |
| Transponder Address (hex) | | 填空：定义应答机的十六进制地址。默认值：000001。 |
| Frame Details | | 子菜单：按所选询问消息的 UF 选择下方对应子表并填写报文字段。 |
| Frame (hex) | | 显示：询问消息的十六进制帧数据。默认值：00000000000001。 |

##### 1.5.1.7.1 Frame Details 子表 UF0

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 0 | |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |
| Reply Length (dec) | | 默认值：0；界面范围：0～1。 |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |
| Acquisition Special (dec) | | 默认值：0；界面范围：0～1。 |
| BD (dec) | | 默认值：00；界面范围：00～255。 |
| Spare (dec) | | 默认值：0；界面范围：0～0。 |

##### 1.5.1.7.2 Frame Details 子表 UF4

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 4 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |

##### 1.5.1.7.3 Frame Details 子表 UF5

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 5 | |
| PC (dec) | | 默认值：0；界面范围：0～8。 |
| RR (dec) | | 默认值：0；界面范围：0～32。 |
| DI (dec) | | 默认值：0；界面范围：0～8。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |

##### 1.5.1.7.4 Frame Details 子表 UF11

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 11 | |
| Probability of Reply (dec) | | 默认值：0；界面范围：0～15。 |
| Interrogator Code (dec) | | 默认值：0；界面范围：0～15。 |
| Code Label (dec) | | 默认值：0；界面范围：0～7。 |
| Spare (dec) | | 默认值：0；界面范围：0～15。 |

##### 1.5.1.7.5 Frame Details 子表 UF16

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 16 | |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| RL (dec) | | 默认值：0；界面范围：0～1。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| AQ (dec) | | 默认值：0；界面范围：0～1。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-UDS (dec) | | 固定值：48；界面范围：48～48。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-MTB (dec) | | 默认值：0；界面范围：0～1。 |
| MU-CVC (dec) | | 默认值：0；界面范围：0～3。 |
| MU-VRC (dec) | | 默认值：0；界面范围：0～3。 |
| MU-CHC (dec) | | 默认值：0；界面范围：0～7。 |
| MU-HRC (dec) | | 默认值：0；界面范围：0～7。 |
| SPARE (dec) | | 固定值：0；界面范围：0～0。 |
| MU-HSB (dec) | | 默认值：0；界面范围：0～31。 |
| MU-VSB (dec) | | 默认值：0；界面范围：0～15。 |

##### 1.5.1.7.6 Frame Details 子表 UF20

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 20 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |
| MA-DP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-MP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-M/CH (dec) | | 默认值：0；界面范围：0～63。 |
| MA-SLC (dec) | | 默认值：0；界面范围：0～15。 |

##### 1.5.1.7.7 Frame Details 子表 UF21

| 参数 | 值 | 备注 |
|---|---|---|
| UF (dec) | 21 | |
| PC (dec) | | 默认值：0；界面范围：0～7。 |
| RR (dec) | | 默认值：0；界面范围：0～31。 |
| DI (dec) | | 默认值：0；界面范围：0～7。 |
| SD-IIS (dec) | | 默认值：0；界面范围：0～15。 |
| SD-LAS (dec) | | 默认值：0；界面范围：0～4095。 |
| MA-DP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-MP (dec) | | 默认值：0；界面范围：0～1。 |
| MA-M/CH (dec) | | 默认值：0；界面范围：0～63。 |
| MA-SLC (dec) | | 默认值：0；界面范围：0～15。 |

#### 1.5.1.8 P1-P2 询问

无需配置专属询问参数。

#### 1.5.1.9 Pulse 询问

| 参数 | 值 | 备注 |
|------|-----|------|
| Pulse Width (µs) | | 填空：定义单个脉冲的宽度。默认值：0 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。 |

#### 1.5.1.10 DME 12 µs Spacing 询问

无需配置专属询问参数。

#### 1.5.1.11 DME 30 µs Spacing 询问

无需配置专属询问参数。

#### 1.5.1.12 Alternate Mode A/Mode C 询问

| 参数 | Mode A | Mode C | 备注 |
|------|--------|--------|------|
| Pulse Spacing P1-P2 (µs) | | | 填空：定义 P1 与 P2 的脉冲间隔。默认值：2 µs；步进：0.025 µs。 |
| Pulse Spacing P1-P3 (µs) | | | 填空：定义 P1 与 P3 的脉冲间隔。默认值：Mode A 为 8 µs，Mode C 为 21 µs；步进：0.025 µs。 |
| Pulse Width P1 (µs) | | | 填空：定义 P1 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P2 (µs) | | | 填空：定义 P2 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Width P3 (µs) | | | 填空：定义 P3 的脉冲宽度。默认值：0.8 µs；步进：0.025 µs。 |
| Pulse Level (Power Dev) P1 (dB) | | | 选择 P1 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P2 (dB) | | | 选择 P2 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Pulse Level (Power Dev) P3 (dB) | | | 选择 P3 的脉冲功率偏差，可填 CAL、OFF 或数值。步进：1 dB。 |
| Power Dev (dB) | | | 填空：定义顶部与底部天线之间的天线功率偏差。默认值：0 dB；步进：0.1 dB。 |
| Time (µs) | | | 填空：定义顶部与底部天线之间的天线时间偏差。默认值：0 µs；步进：0.025 µs。 |
| SLS | | | 开关：启用或禁用 SUPP 连接器上的旁瓣抑制脉冲。默认值：OFF。 |

### 1.5.2 仪器设置

| 参数 | 值 | 备注 |
|------|-----|------|
| Cable Loss (dB) | | 填空：选择顶部天线的电缆损耗。默认值：0 dB；步进：0.1 dB。 |
| Cable Loss Bottom (dB) | | 填空：选择底部天线的电缆损耗。默认值：0 dB；步进：0.1 dB。 |
| Suppression Out | | 开关：启用或禁用抑制输出。默认值：OFF。 |
| Suppression (%) | | 填空：定义抑制百分比。抑制输出接通时该字段可用。默认值：0%。 |
| Scope Trigger | | 开关：将示波器触发设置为询问或应答。默认值：Interrogation。 |
| Interr Trigger Offset (µs) | | 填空：定义相对于询问 P1 的示波器触发偏移值。示波器触发设为询问模式时该字段启用。默认值：-1 µs。 |

---
