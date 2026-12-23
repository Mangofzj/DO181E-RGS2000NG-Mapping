# DO181E-RGS-2000NG 功能映射表

## 填写规则

- 在满足 MOPS 测试要求的前提下，按照单询问模式（单个询问发送或多个询问分别发送）、双询问模式（两个询问按规定的组合及时序关系发送）、询问表模式（多个询问按规定的组合及时序关系发送）、块传输模式、连续波模式的优先顺序选择适用的测试模式。
- 同一测试分项涉及多种测试模式时，按测试模式拆分为多个模式分项，依次使用 `①`、`②` 等编号，每行最多填写一种测试模式。各模式分项均需执行，执行顺序以标准测试步骤为准。
- 使用 `、` 分隔分别发送的询问，相同询问结构仅列出一次。使用 `+` 连接组合发送的询问，使用 `× N` 简写 N 个组合发送的相同询问或询问分组，使用 `[]` 表示询问分组。
- Mode S 询问采用 `Mode S(UFxx)` 的格式填写。
- 干扰脉冲、突发设置仅适用于所在行的测试模式，使用 `开` 表示启用，使用 `关` 表示禁用。
- 特殊功能列填写常规测试模式及附加功能之外所需的设备或功能，标注 `跳过` 的分项不执行，原因见文末[受限项汇总](#单台rgs无法独立完成的测试项汇总)。
- RGS 能力受限的询问或询问组合标注 `（RGS 能力受限）`，原因见文末对应的受限原因说明。
- `-` 表示该列不适用。

---

| 测试项编号 | 测试分项 | 模式分项 | 单询问模式 | 双询问模式 | 询问表模式 | 块传输模式 | 连续波模式 | 干扰脉冲 | 突发设置 | 特殊功能 |
| ----- | ---- | ---- | ----- | ----- | ----- | ----- | ----- | ---- | ---- | ----- |
| 2.4.2.1 | Step 1 | - | Mode A | - | - | - | - | 关 | 关 | - |
| 2.4.2.1 | Step 2 | - | Mode A、Mode A/Mode S All-Call、Mode C/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.1 | Step 3 | - | Mode A、Mode A/Mode S All-Call、Mode C/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.1 | Step 4 | - | Mode A[（RGS 能力受限）](#2421-step-4) | - | - | - | - | 关 | 关 | 加功率放大器 |
| 2.4.2.1 | Step 5 | - | Mode A、Mode A/Mode S All-Call、Mode C/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.1 | Step 6 | - | Mode S(UF11) | - | - | - | - | 关 | 关 | - |
| 2.4.2.1 | Step 7 | - | Mode S(UF11) | - | - | - | - | 关 | 关 | - |
| 2.4.2.1 | Step 8 | - | Mode S(UF11) | - | - | - | - | 关 | 关 | - |
| 2.4.2.1 | Step 9 | - | Mode S(UF4)、Mode S(UF20) | - | - | - | - | 关 | 关 | - |
| 2.4.2.2.1 | — | - | Mode A、Mode A/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.2.2 | Step 1 | - | Mode A | - | - | - | - | 关 | 关 | - |
| 2.4.2.2.2 | Step 2 | - | Mode A/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.2.2 | Step 3 | - | Mode S(UF4) | - | - | - | - | 关 | 关 | - |
| 2.4.2.2.2 | Step 4 | - | - | - | - | Mode S(UF24) × 2 | - | - | 关 | - |
| 2.4.2.2.3 | — | - | - | - | - | - | - | - | 关 | 加频谱分析仪[（RGS 能力受限）](#24223) |
| 2.4.2.2.4 | Step 1 | ① | - | Mode A + Mode S(UF4) | - | - | - | 关 | 关 | RGS 双询问模式开交织询问 |
| 2.4.2.2.4 | Step 1 | ② | - | - | - | Mode A + Mode S(UF4) + Mode S(UF4) | - | - | 关 | - |
| 2.4.2.2.4 | Step 2 | ① | - | - | Mode A + Mode S(UF4) | - | - | 关 | 开 | - |
| 2.4.2.2.4 | Step 2 | ② | - | - | - | Mode A + Mode S(UF4) + Mode S(UF4) | - | - | 关 | - |
| 2.4.2.2.4 | Step 3 | - | - | - | - | Mode A + Mode S(UF4)、Mode A + Mode S(UF4) + Mode S(UF4) | - | - | 关 | - |
| 2.4.2.2.4 | Step 4 | - | - | - | - | Mode A + Mode S(UF4)、Mode A + Mode S(UF4) + Mode S(UF4) | - | - | 关 | - |
| 2.4.2.2.5 | Step 1 | - | Mode A | - | - | - | - | 关 | 关 | - |
| 2.4.2.2.5 | Step 2 | - | - | - | - | - | - | - | 关 | 跳过 |
| 2.4.2.3.1 | Step 1 | - | Mode A | - | - | - | - | 关 | 关 | - |
| 2.4.2.3.1 | Step 2 | - | Mode A | - | - | - | - | 关 | 关 | - |
| 2.4.2.3.1 | Step 3 | - | Mode A、Mode C | - | - | - | - | 关 | 关 | - |
| 2.4.2.3.2 | Step 1 | - | Mode A[（RGS 能力受限）](#24232-step-1) | - | - | - | - | 关 | 关 | - |
| 2.4.2.3.2 | Step 2 | - | Mode A[（RGS 能力受限）](#24232-step-2) | - | - | - | - | 关 | 关 | - |
| 2.4.2.3.2 | Step 3 | - | Alternate Mode A/Mode C[（RGS 能力受限）](#24232-step-3) | - | - | - | - | 关 | 关 | - |
| 2.4.2.3.3 | Step 1 | - | Mode A/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.3.3 | Step 2 | - | Mode A/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.3.3 | Step 3 | - | Mode A/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.3.3 | Step 4 | - | Mode A/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.3.3 | Step 5 | - | Mode A/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.3.3 | Step 6 | - | Mode A/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.3.3 | Step 7 | - | Mode S(UF4)[（RGS 能力受限）](#24233-step-7) | - | - | - | - | 关 | 关 | - |
| 2.4.2.3.3 | Step 8 | - | Mode A/Mode S All-Call[（RGS 能力受限）](#24233-step-8) | - | - | - | - | 关 | 关 | - |
| 2.4.2.3.4 | — | - | Mode S(UF5)[（RGS 能力受限）](#24234) | - | - | - | - | 关 | 关 | 加频谱分析仪 |
| 2.4.2.4 | Step 1 | ① | Mode A | - | - | - | - | 关 | 关 | - |
| 2.4.2.4 | Step 1 | ② | - | Pulse + Mode A | - | - | - | 关 | 关 | - |
| 2.4.2.4 | Step 2 | ① | Mode A | - | - | - | - | 关 | 关 | - |
| 2.4.2.4 | Step 2 | ② | - | Pulse + Mode A | - | - | - | 关 | 关 | - |
| 2.4.2.4 | Step 3 | ① | Mode A | - | - | - | - | 关 | 关 | - |
| 2.4.2.4 | Step 3 | ② | - | Pulse + Mode A | - | - | - | 关 | 关 | - |
| 2.4.2.4 | Step 4 | ① | Mode A/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.4 | Step 4 | ② | - | Pulse + Mode A/Mode S All-Call | - | - | - | 关 | 关 | - |
| 2.4.2.4 | Step 5 | - | - | P1 to P2 + Mode A、P1 to P2 + Mode C | - | - | - | 关 | 关 | - |
| 2.4.2.4 | Step 6 | - | - | P1 to P2 + Mode A、P1 to P2 + Mode C[（RGS 能力受限）](#2424-step-6) | - | - | - | 关 | 关 | 加任意波形发生器 |
| 2.4.2.4 | Step 7 | - | - | P1 to P2 + Mode A、P1 to P2 + Mode C | - | - | - | 关 | 关 | - |
| 2.4.2.4 | Step 8 | - | Mode A | - | - | - | - | 关 | 关 | - |
| 2.4.2.4 | Step 9 | - | Mode A | - | - | - | - | 关 | 关 | - |
| 2.4.2.5 | Step 1 | - | Mode A/Mode S All-Call、Mode C/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.5 | Step 2 | - | Mode A Only All-Call、Mode C Only All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.5 | Step 3 | - | Mode A、Mode C、Mode A/Mode S All-Call、Mode C/Mode S All-Call、Mode A Only All-Call、Mode C Only All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.5 | Step 4 | - | Mode A/Mode S All-Call、Mode C/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.5 | Step 5 | - | Mode A、Mode C | - | - | - | - | 关 | 关 | - |
| 2.4.2.5 | Step 6 | ① | Mode A/Mode S All-Call、Mode C/Mode S All-Call[（RGS 能力受限）](#2425-step-6) | - | - | - | - | 关 | 关 | - |
| 2.4.2.5 | Step 6 | ② | - | Mode A + Pulse、Mode C + Pulse | - | - | - | 关 | 关 | RGS 双询问模式使用 Pulse 模拟 P4 脉冲 |
| 2.4.2.5 | Step 7 | - | Mode A、Mode C、Mode A/Mode S All-Call、Mode C/Mode S All-Call | - | - | - | - | 关 | 关 | - |
| 2.4.2.5 | Step 8 | - | Mode S(UF11) | - | - | - | - | 关 | 关 | - |
| 2.4.2.5 | Step 9 | - | Mode S(UF11) | - | - | - | - | 关 | 关 | - |
| 2.4.2.5 | Step 10 | - | Mode C | - | - | - | - | 开 | 关 | - |
| 2.4.2.6 | Step 1 | - | - | Pulse + Mode A[（RGS 能力受限）](#2426-step-1) | - | - | - | 关 | 关 | 加功率放大器 |
| 2.4.2.6 | Step 2 | - | - | Mode S(UF4) + Mode A | - | - | - | 关 | 关 | - |
| 2.4.2.6 | Step 3 | - | - | Mode S(UF24) + Mode A | - | - | - | 关 | 关 | - |
| 2.4.2.6 | Step 4 | - | - | P1 to P2 + Mode S(UF11)、Mode A Only All-Call + Mode S(UF11)、Mode C Only All-Call + Mode S(UF11)、Mode A/Mode S All-Call + Mode S(UF11)、Mode C/Mode S All-Call + Mode S(UF11) | - | - | - | 关 | 关 | - |
| 2.4.2.6 | Step 5 | - | - | Pulse + Mode A[（RGS 能力受限）](#2426-step-5) | - | - | - | 关 | 关 | 加功率放大器 |
| 2.4.2.6 | Step 6 | - | - | Mode A + Mode S(UF11)、Mode S(UF11) + Mode A[（RGS 能力受限）](#2426-step-6) | - | - | - | 关 | 关 | - |
| 2.4.2.6 | Step 7A | ① | Mode S(UF4)、Mode S(UF5)、Mode A、Mode C | - | - | - | - | 关 | 关 | - |
| 2.4.2.6 | Step 7A | ② | - | Mode S(UF4) + Mode A、Mode S(UF11) + Mode A | - | - | - | 关 | 关 | UUT 切换上、下天线通路 |
| 2.4.2.6 | Step 7B | ① | Mode S(UF4)、Mode S(UF5)、Mode A、Mode C | - | - | - | - | 关 | 关 | - |
| 2.4.2.6 | Step 7B | ② | - | Mode S(UF4) + Mode C | - | - | - | 关 | 关 | UUT 切换上、下天线通路 |
| 2.4.2.6 | Step 7C | ① | Mode S(UF4)、Mode S(UF5)、Mode A、Mode C | - | - | - | - | 关 | 关 | - |
| 2.4.2.6 | Step 7C | ② | - | Mode S(UF4) + Mode S(UF11) | - | - | - | 关 | 关 | UUT 切换上、下天线通路 |
| 2.4.2.6 | Step 7D | ① | Mode S(UF4)、Mode S(UF5)、Mode A、Mode C | - | - | - | - | 关 | 关 | - |
| 2.4.2.6 | Step 7D | ② | - | Mode S(UF4) + Mode A/Mode S All-Call | - | - | - | 关 | 关 | UUT 切换上、下天线通路 |
| 2.4.2.6 | Step 7E | ① | Mode S(UF4)、Mode S(UF5)、Mode A、Mode C | - | - | - | - | 关 | 关 | - |
| 2.4.2.6 | Step 7E | ② | - | Mode S(UF4) + Mode C/Mode S All-Call | - | - | - | 关 | 关 | UUT 切换上、下天线通路 |
| 2.4.2.6 | Step 7F | ① | Mode S(UF4)、Mode S(UF5)、Mode A、Mode C | - | - | - | - | 关 | 关 | - |
| 2.4.2.6 | Step 7F | ② | - | Mode S(UF4) + Mode A Only All-Call | - | - | - | 关 | 关 | UUT 切换上、下天线通路 |
| 2.4.2.6 | Step 7G | ① | Mode S(UF4)、Mode S(UF5)、Mode A、Mode C | - | - | - | - | 关 | 关 | - |
| 2.4.2.6 | Step 7G | ② | - | Mode S(UF4) + Mode C Only All-Call | - | - | - | 关 | 关 | UUT 切换上、下天线通路 |
| 2.4.2.6 | Step 7H | ① | Mode S(UF4)、Mode S(UF5)、Mode A、Mode C | - | - | - | - | 关 | 关 | - |
| 2.4.2.6 | Step 7H | ② | - | Mode S(UF4) + Mode S(UF4) | - | - | - | 关 | 关 | UUT 切换上、下天线通路 |
| 2.4.2.6 | Step 7I | - | - | P1 to P2 + Mode S(UF11)、Mode A Only All-Call + Mode S(UF11)、Mode C Only All-Call + Mode S(UF11)、Mode A/Mode S All-Call + Mode S(UF11)、Mode C/Mode S All-Call + Mode S(UF11) | - | - | - | 关 | 关 | - |
| 2.4.2.7 | Step 1 | - | Mode S(UF11)[（RGS 能力受限）](#2427-step-1) | - | - | - | - | 关 | 关 | 加任意波形发生器 |
| 2.4.2.7 | Step 2 | - | Mode S(UF11)[（RGS 能力受限）](#2427-step-2) | - | - | - | - | 开 | 关 | - |
| 2.4.2.7 | Step 3 | - | Mode S(UF11)[（RGS 能力受限）](#2427-step-3) | - | - | - | - | 关 | 关 | 加任意波形发生器 |
| 2.4.2.7 | Step 4 | - | Mode S(UF11)[（RGS 能力受限）](#2427-step-4) | - | - | - | - | 关 | 关 | 加任意波形发生器 |
| 2.4.2.7 | Step 5 | ① | P1 to P2 | - | - | - | - | 开 | 关 | - |
| 2.4.2.7 | Step 5 | ② | - | Pulse + P1 to P2 | - | - | - | 关 | 关 | - |
| 2.4.2.7 | Step 6 | - | Mode S(UF11)[（RGS 能力受限）](#2427-step-6) | - | - | - | - | 关 | 关 | 加任意波形发生器 |
| 2.4.2.7 | Step 7 | - | Mode S(UF11)[（RGS 能力受限）](#2427-step-7) | - | - | - | - | 关 | 关 | 加任意波形发生器 |
| 2.4.2.7 | Step 8 | - | Mode A Only All-Call | - | - | - | - | 开 | 关 | - |
| 2.4.2.7 | Step 9 | - | Mode A、Mode C、Mode S(UF4)、Mode S(UF5)、Mode S(UF20)、Mode S(UF21)[（RGS 能力受限）](#2427-step-9) | - | - | - | - | 关 | 关 | 加任意波形发生器 |
| 2.4.2.7 | Step 10 | - | Mode A | - | - | - | - | 开 | 关 | - |
| 2.4.2.8 | Step 1 | - | - | - | - | - | - | - | 关 | 加示波器[（RGS 能力受限）](#2428-step-1) |
| 2.4.2.8 | Step 2 | - | - | - | - | - | - | - | 关 | 加任意波形发生器和示波器[（RGS 能力受限）](#2428-step-2) |
| 2.4.2.9 | Step 1 | - | - | - | - | - | - | - | 关 | RGS 仅接收，不发送询问 |
| 2.4.2.9 | Step 2 | - | Mode A[（RGS 能力受限）](#2429-step-2) | - | - | - | - | 关 | 关 | 加可调射频衰减器和辅助应答机 |
| 2.4.2.10 | — | - | Mode A[（RGS 能力受限）](#24210) | - | - | - | - | 关 | 关 | 加任意波形发生器 |
| 2.4.2.11 | Step 1 | - | Mode A、Mode C、Mode A/Mode S All-Call、Mode C Only All-Call、Mode S(UF4)、Mode S(UF11)、Mode S(UF21)[（RGS 能力受限）](#24211-step-1) | - | - | - | - | 关 | 关 | 双通道同步功率测量 |
| 2.4.2.11 | Step 2 | - | - | - | - | - | - | - | 关 | 跳过 |
| 2.4.2.11 | Step 3 | - | - | - | - | - | - | - | 关 | 跳过 |
| 2.4.2.11 | Step 4 | - | - | - | - | - | - | - | 关 | RGS 仅接收，不发送询问 |
| 2.4.2.12.1 | Step 1 | - | Mode S(UF11) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.1 | Step 2 | - | Mode S(UF4) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.1 | Step 3 | - | Mode S(UF0) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.1 | Step 4 | - | Mode S(UF4) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.1 | Step 5 | - | Mode S(UF4) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.2 | Step 1 | - | Mode C | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.2 | Step 2 | - | Mode A | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.2 | Step 3 | - | Mode S(UF4) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.2 | Step 4 | - | Mode S(UF5) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.2 | Step 5 | - | Mode S(UF0)、Mode S(UF16)、Mode S(UF4)、Mode S(UF5)、Mode S(UF20)、Mode S(UF21) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.2 | Step 6 | - | Mode S(UF4) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.3 | Step 1 | - | Mode S(UF0)、Mode S(UF4)、Mode S(UF5)、Mode S(UF11)、Mode S(UF16)、Mode S(UF20)、Mode S(UF21)、Mode S(UF24)[（RGS 能力受限）](#242123-step-1) | - | - | - | - | 关 | 关 | 生成广播和随机有效询问，无法读取上行接口数据时加采集模块 |
| 2.4.2.12.3 | Step 2 | - | Mode S(UF0)、Mode S(UF4)、Mode S(UF5)、Mode S(UF11)、Mode S(UF16)、Mode S(UF20)、Mode S(UF21)、Mode S(UF24)[（RGS 能力受限）](#242123-step-2) | - | - | - | - | 关 | 关 | 无法同步记录上行接口数据和射频应答时加采集模块 |
| 2.4.2.12.3 | Step 3 | ① | Mode S(UF4)、Mode S(UF20)[（RGS 能力受限）](#242123-step-3) | - | - | - | - | 关 | 关 | 无法读取上行接口数据时加采集模块 |
| 2.4.2.12.3 | Step 3 | ② | - | - | Mode S(UF4) + Mode S(UF20)[（RGS 能力受限）](#242123-step-3) | - | - | 关 | 开 | 无法读取上行接口数据时加采集模块 |
| 2.4.2.12.3 | Step 4 | - | Mode S(UF20)[（RGS 能力受限）](#242123-step-4) | - | - | - | - | 关 | 关 | 无法读取上行接口数据时加采集模块 |
| 2.4.2.12.3 | Step 5 | - | - | - | Mode S(UF0) + Mode S(UF4) + Mode S(UF5) + Mode S(UF11) + Mode S(UF16) + Mode S(UF20) + Mode S(UF21) + Mode S(UF24) | - | - | 关 | 开 | - |
| 2.4.2.12.3 | Step 6 | - | Mode S(UF20)[（RGS 能力受限）](#242123-step-6) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.3 | Step 7 | ① | Mode S(UF20) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.3 | Step 7 | ② | - | - | Mode S(UF20) | - | - | 关 | 开 | - |
| 2.4.2.12.3 | Step 8 | - | Mode S(UF20) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.4 | Step 1 | - | - | - | - | [Mode S(UF24) × 16] × 4[（RGS 能力受限）](#242124-step-1) | - | - | 关 | 若无法记录 ELM 接口数据及其到达时刻，加采集模块 |
| 2.4.2.12.4 | Step 2 | - | - | - | - | [Mode S(UF24) × 16] × 4[（RGS 能力受限）](#242124-step-2) | - | - | 关 | 若无法记录 ELM 接口数据及其到达时刻，加采集模块 |
| 2.4.2.12.4 | Step 3 | - | Mode S(UF24)[（RGS 能力受限）](#242124-step-3) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.6 | Step 1 | - | Mode S(UF4)、Mode S(UF5)、Mode S(UF20)、Mode S(UF21) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.6 | Step 2 | - | Mode S(UF4) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.6 | Step 3 | - | Mode S(UF4) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.6 | Step 4 | - | Mode S(UF4) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.7 | Step 1 | - | Mode S(UF4)、Mode S(UF5)、Mode S(UF20)、Mode S(UF21) | - | - | - | - | 关 | 关 | - |
| 2.4.2.12.7 | Step 2 | - | Mode S(UF24)、Mode S(UF4) | - | - | - | - | 关 | 关 | - |
| 2.4.2.13 | — | - | - | - | - | - | - | - | 关 | RGS 仅接收，不发送询问 |
| 2.4.2.14 | Step 1 | - | - | - | - | - | - | - | 关 | RGS 仅接收，不发送询问 |
| 2.4.2.14 | Step 2 | - | - | - | - | - | - | - | 关 | RGS 仅接收，不发送询问 |
| 2.4.2.14 | Step 3 | - | - | - | - | - | - | - | 关 | RGS 仅接收，不发送询问 |
| 2.4.2.14 | Step 4 | - | - | - | - | - | - | - | 关 | RGS 仅接收，不发送询问 |

## 单台RGS无法独立完成的测试项汇总

以下按标准条款列出单台RGS无法完整覆盖或现有资料不足以确认的测试分项。条件限制只在所述工况下生效。正文中的询问模式可用于产生相应激励，能否完成测量还需结合本节判断。

| 受限类型 | 含义 |
| --- | --- |
| 能力不足 | 手册规定的范围或功能无法覆盖所需工况，或标准明确要求另一个独立设备参与。 |
| 资料不足 | 文档未说明关键能力，暂不能确认单台RGS可完成测试。 |
| 资料矛盾 | 手册不同章节给出的能力范围不一致。 |

点击测试分项查看DO-181E原文，点击受限原因中的链接查看对应依据。页码均按PDF文件计。

### 2.4.2.1 Receiver Characteristics（接收机特性）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="2421-step-4"></a>[Step 4](../DO-181E.pdf#page=228) | 能力不足 | 带宽测试要求UUT输入达到MTL +60 dB。目标电平加上链路损耗若超过[普通档上限−20 dBm](../RGS2000NG%20Operation%20Manual.pdf#page=473)，需加功率放大器。[20 dB功放档](../RGS2000NG%20Operation%20Manual.pdf#page=397)的输出范围为−65～+5 dBm。 |

### 2.4.2.2.3 Unwanted Power Output（非期望功率输出）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="24223"></a>[整项](../DO-181E.pdf#page=231) | 资料不足 | 需在不发询问时测量相邻自发报文之间的射频功率。[脉冲测量功能](../RGS2000NG%20Operation%20Manual.pdf#page=153)未说明可测这一空闲时段的功率。[频谱分析仪端口](../RGS2000NG%20Operation%20Manual.pdf#page=480)仅提供信号输出，当前方案外接频谱分析仪。 |

### 2.4.2.2.5 ATCRBS Reply Rate Limiting（ATCRBS应答速率限制）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="24225-step-2"></a>[Step 2](../DO-181E.pdf#page=233) | 能力不足 | 需同时发送彼此异步的Mode C和Mode A询问。[双询问PRF同步开关](../RGS2000NG%20Operation%20Manual.pdf#page=165)和[对应程控指令](../RGS2000NG%20Operation%20Manual.pdf#page=409)仅适用于P1 to P2、Pulse及DME，无法用该开关解除A、C两路同步。正文已跳过。 |

### 2.4.2.3.2 ATCRBS Reply Delay and Jitter（ATCRBS应答延迟及抖动）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="24232-step-1"></a><a id="24232-step-2"></a>[Step 1、2](../DO-181E.pdf#page=234) | 资料不足 | 需按50%幅度点测量P3前沿至应答首脉冲前沿的平均延迟，并在[Step 2](../DO-181E.pdf#page=235)测量极值。手册有[延迟](../RGS2000NG%20Operation%20Manual.pdf#page=418)、[抖动](../RGS2000NG%20Operation%20Manual.pdf#page=419)和[极值查询](../RGS2000NG%20Operation%20Manual.pdf#page=513)，未明确参考沿及幅度基准。 |
| <a id="24232-step-3"></a>[Step 3](../DO-181E.pdf#page=235) | 资料不足 | 需比较交替询问时Mode A与Mode C的应答延迟。RGS支持[交替发送](../RGS2000NG%20Operation%20Manual.pdf#page=415)，但[延迟查询](../RGS2000NG%20Operation%20Manual.pdf#page=418)未说明如何区分两种模式的测量值。 |

### 2.4.2.3.3 Mode S Replies（Mode S应答）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="24233-step-7"></a><a id="24233-step-8"></a>[Step 7、8](../DO-181E.pdf#page=236) | 资料不足 | Step 7以P6同步相位反转点为起点，Step 8以P4前沿为起点。[延迟查询](../RGS2000NG%20Operation%20Manual.pdf#page=418)未说明如何选取这两个参考点，[抖动查询](../RGS2000NG%20Operation%20Manual.pdf#page=419)也未说明是否符合[99.9百分位要求](../DO-181E.pdf#page=57)。 |

### 2.4.2.3.4 Frequency Spectrum of Mode S Replies（Mode S应答频谱）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="24234"></a>[整项](../DO-181E.pdf#page=236) | 资料不足 | 需观察Mode S应答的频谱。[脉冲频率和功率读数](../RGS2000NG%20Operation%20Manual.pdf#page=153)不能给出频谱分布，手册仅列出[外接频谱分析仪的输出端口](../RGS2000NG%20Operation%20Manual.pdf#page=480)，当前方案外接频谱分析仪。 |

### 2.4.2.4 Side Lobe Suppression（旁瓣抑制）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="2424-step-6"></a>[Step 6](../DO-181E.pdf#page=237) | 资料矛盾 | 三组信号中，第二组P1-P2的组内间隔为2 μs。内置干扰脉冲间隔在[程控章节](../RGS2000NG%20Operation%20Manual.pdf#page=399)为6.05～9.95 μs，在[技术规格](../RGS2000NG%20Operation%20Manual.pdf#page=475)为0～400 μs。任意波形发生器与RGS同步，仅生成第二组脉冲对。标准中的S(8) + 2 μs是第一组P2至第二组P1的间隔。 |

### 2.4.2.6 Transponder Desensitization and Recovery（应答机去敏及恢复）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="2426-step-1"></a><a id="2426-step-5"></a>[Step 1、5](../DO-181E.pdf#page=241) | 能力不足 | 两步的主脉冲均要求达到MTL +50 dB。仅当目标电平加上链路损耗超过[普通档上限−20 dBm](../RGS2000NG%20Operation%20Manual.pdf#page=397)时，才需加20 dB功率放大器。 |
| <a id="2426-step-6"></a>[Step 6](../DO-181E.pdf#page=242) | 资料不足 | 需测量首次应答结束至第二次询问开始的间隔。[双询问间隔](../RGS2000NG%20Operation%20Manual.pdf#page=407)以两次询问的P1为基准，[报文时间戳](../RGS2000NG%20Operation%20Manual.pdf#page=297)未说明如何确定应答结束时刻，无法据此直接测得死区时间。 |

### 2.4.2.7 Response to Interference（干扰响应）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="2427-step-1"></a>[Step 1](../DO-181E.pdf#page=247) | 资料不足 | [周期单脉冲](../DO-181E.pdf#page=63)既要与询问异步，又要与Mode S载波非相干。[PRF同步开关](../RGS2000NG%20Operation%20Manual.pdf#page=165)只控制重复频率的同步关系，[两路频率独立设置](../RGS2000NG%20Operation%20Manual.pdf#page=405)也不能证明载波非相干，由任意波形发生器独立生成周期单脉冲。 |
| <a id="2427-step-2"></a>[Step 2](../DO-181E.pdf#page=247) | 资料不足 | 沿P6扫描时，[标准干扰脉冲](../DO-181E.pdf#page=63)须与Mode S载波非相干。[内置干扰脉冲设置](../RGS2000NG%20Operation%20Manual.pdf#page=160)未说明载波关系，正文的“开”不能保证满足该条件。后半段的旁瓣抑制测试可使用[原生P5](../RGS2000NG%20Operation%20Manual.pdf#page=416)。 |
| <a id="2427-step-3"></a>[Step 3](../DO-181E.pdf#page=247) | 资料不足、资料矛盾 | [干扰脉冲对](../DO-181E.pdf#page=63)须与Mode S载波非相干，组内间隔为2 μs。[程控范围](../RGS2000NG%20Operation%20Manual.pdf#page=399)与[规格范围](../RGS2000NG%20Operation%20Manual.pdf#page=475)不一致。[双询问](../RGS2000NG%20Operation%20Manual.pdf#page=406)可生成P1-P2，但载波关系未明确，由任意波形发生器与RGS同步扫描脉冲对的位置，载波保持非相干。 |
| <a id="2427-step-4"></a>[Step 4](../DO-181E.pdf#page=248) | 能力不足、资料不足 | [DME模式](../RGS2000NG%20Operation%20Manual.pdf#page=406)的12、30 μs是对内间隔，手册未说明能否随机安排相邻脉冲对。[Pulse宽度上限](../RGS2000NG%20Operation%20Manual.pdf#page=409)为5 μs，无法生成6.4 μs单脉冲。JTIDS暂按[§2.2.8.4](../DO-181E.pdf#page=64)和[§2.4.1.i(19)](../DO-181E.pdf#page=227)的单脉冲理解，Step 4原文写作脉冲对。任意波形发生器分别生成随机间隔的DME脉冲对和JTIDS单脉冲。 |
| <a id="2427-step-6"></a><a id="2427-step-7"></a>[Step 6、7](../DO-181E.pdf#page=248) | 能力不足、资料不足 | Mode C间隔工况要求在P1前21 μs或[P2前21 μs](../DO-181E.pdf#page=249)插入脉冲，折算为P1前21 μs或19 μs，均超出[内置脉冲程控范围](../RGS2000NG%20Operation%20Manual.pdf#page=398)和[规格范围](../RGS2000NG%20Operation%20Manual.pdf#page=475)。双询问可提前发Pulse，但未明确载波关系。任意波形发生器按非相干条件生成前置脉冲，Step 6以P1为参考，Step 7以P2为参考。 |
| <a id="2427-step-9"></a>[Step 9](../DO-181E.pdf#page=249) | 资料不足 | 需同时发送询问和[非相干连续波](../DO-181E.pdf#page=64)。RGS有[带连续波的询问模式](../RGS2000NG%20Operation%20Manual.pdf#page=188)，手册未明确两者载波非相干，由任意波形发生器生成非相干连续波。 |

### 2.4.2.8 Undesired Replies（非期望应答）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="2428-step-1"></a><a id="2428-step-2"></a>[Step 1、2](../DO-181E.pdf#page=250) | 资料不足 | 零询问时需统计非期望应答，并按[§2.2.9](../DO-181E.pdf#page=65)检查抑制事件。[射频报文日志](../RGS2000NG%20Operation%20Manual.pdf#page=295)不能证明可记录全部抑制脉冲，[抑制输入监视](../RGS2000NG%20Operation%20Manual.pdf#page=394)也未给出事件计数功能，采用示波器。Step 2另由任意波形发生器生成非相干连续波。 |

### 2.4.2.9 Self-Test and Monitors（自检与监视）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="2429-step-2"></a>[Step 2](../DO-181E.pdf#page=251) | 能力不足 | 标准要求用同一台辅助应答机比较UUT自检信号和RGS询问的触发门限，并在切换信号源时保持衰减量不变。需另配辅助应答机和可调射频衰减器，[RGS线损补偿](../RGS2000NG%20Operation%20Manual.pdf#page=159)无法代替这条可调衰减通路。 |

### 2.4.2.10 Interference Suppression Pulse Response（干扰抑制脉冲响应）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="24210"></a>[整项](../DO-181E.pdf#page=252) | 资料不足 | 需调节抑制脉冲后沿与询问前沿的间隔。[SUPP输出设置](../RGS2000NG%20Operation%20Manual.pdf#page=159)提供开关和抑制比例，[示波触发偏移](../RGS2000NG%20Operation%20Manual.pdf#page=401)只改变触发位置。未查到抑制尾沿延迟设置，由任意波形发生器同步生成抑制脉冲，关闭RGS的SUPP输出。 |

### 2.4.2.11 Diversity Operation（分集工作）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="24211-step-1"></a>[Step 1](../DO-181E.pdf#page=252) | 资料不足 | 需同时测量两个天线端口的应答功率。[测量通道设置](../RGS2000NG%20Operation%20Manual.pdf#page=290)选择顶部或底部天线，未说明能否同步测得两端功率，需补充双通道同步功率测量。 |
| <a id="24211-step-2"></a>[Step 2](../DO-181E.pdf#page=253) | 能力不足、资料不足 | 两通道需轮流高出对方3 dB。固定接线下，[底部相对顶部的功率偏差](../RGS2000NG%20Operation%20Manual.pdf#page=414)只能设为−20～0 dB。两路还需相差85～125 ns，手册只给出±1 μs设置范围，未给出步进。正文已跳过。 |
| <a id="24211-step-3"></a>[Step 3](../DO-181E.pdf#page=253) | 能力不足、资料不足 | 两通道需交换MTL +3 dB和−50 dBm。固定接线下无法反转功率高低，且MTL低于−73 dBm时所需功率差超过[20 dB上限](../RGS2000NG%20Operation%20Manual.pdf#page=414)。手册也未给出时间偏差步进，无法确认能否设在375～415 ns内。正文已跳过。 |

### 2.4.2.12.3 Standard Transaction Interfaces（标准事务接口）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="242123-step-1"></a><a id="242123-step-3"></a><a id="242123-step-4"></a>[Step 1、3、4](../DO-181E.pdf#page=257) | 资料不足 | 需读取UUT上行接口实际输出，确认数据内容及接收情况。[RGS射频日志](../RGS2000NG%20Operation%20Manual.pdf#page=295)记录的是空中报文，不能证明数据已送达接口。若现有接口无法直接读取，需加采集模块。 |
| <a id="242123-step-2"></a>[Step 2](../DO-181E.pdf#page=257) | 资料不足 | 需确认上行接口数据在射频应答开始前已输出。[接收时间戳](../RGS2000NG%20Operation%20Manual.pdf#page=297)未覆盖UUT接口事件。若现有接口不能同步记录两者，需加采集模块。 |
| <a id="242123-step-6"></a>[Step 6](../DO-181E.pdf#page=257) | 资料不足 | 需核对数据写入UUT下行接口的时刻。[射频日志](../RGS2000NG%20Operation%20Manual.pdf#page=295)只反映报文内容及接收情况，需由接口侧记录写入时刻。 |

### 2.4.2.12.4 ELM Service Interfaces（ELM服务接口）

| 测试分项 | 受限类型 | 受限原因 |
| --- | --- | --- |
| <a id="242124-step-1"></a><a id="242124-step-2"></a>[Step 1、2](../DO-181E.pdf#page=258) | 资料不足 | 需核对ELM接口收到的数据、到达时刻和询问机标识，[射频日志](../RGS2000NG%20Operation%20Manual.pdf#page=295)无法替代接口记录。若现有接口无法记录，需加采集模块。另需确认[块传输](../RGS2000NG%20Operation%20Manual.pdf#page=404)能否按50 μs间隔发段，手册所列130 μs是默认间隔。 |
| <a id="242124-step-3"></a>[Step 3](../DO-181E.pdf#page=259) | 资料不足 | 相邻Comm-D分段间隔应为136±1 μs。[报文时间戳](../RGS2000NG%20Operation%20Manual.pdf#page=297)分辨率为25 ns，未给出间隔测量准确度。[脉冲间隔准确度](../RGS2000NG%20Operation%20Manual.pdf#page=479)未说明适用于跨报文时间戳之差。 |

### 单台RGS可通过调整配置处理的限制

以下两项仅涉及特定模式或接线限制，不列为整步无法完成。

<a id="2425-step-6"></a>**[2.4.2.5 Step 6](../DO-181E.pdf#page=239) · P4脉宽**

[标准](../DO-181E.pdf#page=60)要求覆盖P4宽度大于2.5 μs的工况。[单询问指令](../RGS2000NG%20Operation%20Manual.pdf#page=416)上限为1.95 μs，[技术规格](../RGS2000NG%20Operation%20Manual.pdf#page=476)上限为2.5 μs。超出原生设置范围时，按②用不带P4的Mode A或Mode C后接[独立Pulse](../RGS2000NG%20Operation%20Manual.pdf#page=409)模拟P4。

**[2.4.2.6 Step 7A～7H](../DO-181E.pdf#page=242) · 上、下天线通路**

[双询问](../RGS2000NG%20Operation%20Manual.pdf#page=405)的两路信号均从顶部天线端口发出。标准要求两条通路分别复测，可切换UUT上、下天线通路，无需同时从两个端口发送。

[返回填写规则](#填写规则)
