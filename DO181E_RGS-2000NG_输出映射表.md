# DO181E-RGS-2000NG 输出映射表

## 填写规则

- 表格前三列（测试项编号、测试分项、记录参数）与记录参数表保持一致；同一测试分项包含多个记录参数时，每个记录参数单独占一行。
- `RGS-2000NG 对应项` 列填写对应的读取界面及字段，格式为 `界面` → `字段`；同一界面下的多个字段用 `、` 分隔；无界面层级的参数直接填写参数名。
- 同一记录参数对应多个读取位置时，按读取顺序用 `；` 分隔。
- 功能映射表中标注为 `跳过` 的测试分项，对应行标注为 `跳过`，不开展测试。
- `RGS 无对应项` 表示该记录参数不由 RGS 读取，括号内注明取值来源：`UUT 侧` 表示从被测设备接口读取；`示波器`、`频谱分析仪` 表示由相应外接仪器测量。
- `-` 表示该列不适用。

| 测试项编号 | 测试分项 | 记录参数 | RGS-2000NG 对应项 |
|---|---|---|---|
| 2.4.2.1 | Step 1 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.1 | Step 1 | 射频输入电平变化量 | `Power` |
| 2.4.2.1 | Step 1 | 最大射频输入电平 | `Power` |
| 2.4.2.1 | Step 2 | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.1 | Step 2 | MTL | `Power` |
| 2.4.2.1 | Step 2 | MTL 变化量 | `Power` |
| 2.4.2.1 | Step 3 | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.1 | Step 4 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.1 | Step 4 | 边界频率 | `Frequency` |
| 2.4.2.1 | Step 5 | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.1 | Step 6 | 应答比 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.1 | Step 6 | MTL | `Power` |
| 2.4.2.1 | Step 7 | 应答比 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.1 | Step 8 | 应答比 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.1 | Step 9 | 杂散 ATCRBS 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.1 | Step 9 | 平均杂散 ATCRBS 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.2.1 | - | 最大发射频率 | `Transponder Measurements Screen` → `Error` |
| 2.4.2.2.1 | - | 最小发射频率 | `Transponder Measurements Screen` → `Error` |
| 2.4.2.2.1 | - | 发射频率偏移 | `Transponder Measurements Screen` → `Error` |
| 2.4.2.2.2 | Step 1 | 最小 RF 峰值输出功率 | `Transponder Measurements Screen` → `Pulse Power` |
| 2.4.2.2.2 | Step 1 | 最大 RF 峰值输出功率 | `Transponder Measurements Screen` → `Pulse Power` |
| 2.4.2.2.2 | Step 2 | 最小 RF 峰值输出功率 | `Transponder Measurements Screen` → `Pulse Power` |
| 2.4.2.2.2 | Step 2 | 最大 RF 峰值输出功率 | `Transponder Measurements Screen` → `Pulse Power` |
| 2.4.2.2.2 | Step 3 | 最小 RF 峰值输出功率 | `Transponder Measurements Screen` → `Pulse Power` |
| 2.4.2.2.2 | Step 3 | 最大 RF 峰值输出功率 | `Transponder Measurements Screen` → `Pulse Power` |
| 2.4.2.2.2 | Step 4 | 最小 RF 峰值输出功率 | 跳过 |
| 2.4.2.2.2 | Step 4 | 最大 RF 峰值输出功率 | 跳过 |
| 2.4.2.2.3 | - | 非发射期间射频输出功率 | RGS 无对应项（频谱分析仪） |
| 2.4.2.2.4 | Step 1 | ATCRBS 应答率 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.4.2.2.4 | Step 1 | Mode S 应答率 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.4.2.2.4 | Step 1 | 输出功率 | `Transponder Measurements Screen` → `Pulse Power` |
| 2.4.2.2.4 | Step 1 | 发射频率 | `Transponder Measurements Screen` → `Error` |
| 2.4.2.2.4 | Step 2 | ATCRBS 应答率 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.4.2.2.4 | Step 2 | Mode S 应答率 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.4.2.2.4 | Step 2 | 输出功率 | `Transponder Measurements Screen` → `Pulse Power` |
| 2.4.2.2.4 | Step 2 | 发射频率 | `Transponder Measurements Screen` → `Error` |
| 2.4.2.2.4 | Step 3 | ATCRBS 应答率 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.4.2.2.4 | Step 3 | Mode S 应答率 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.4.2.2.4 | Step 3 | 输出功率 | `Transponder Measurements Screen` → `Pulse Power` |
| 2.4.2.2.4 | Step 3 | 发射频率 | `Transponder Measurements Screen` → `Error` |
| 2.4.2.2.4 | Step 4 | ATCRBS 应答率 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.4.2.2.4 | Step 4 | Mode S 应答率 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.4.2.2.4 | Step 4 | 输出功率 | `Transponder Measurements Screen` → `Pulse Power` |
| 2.4.2.2.4 | Step 4 | 发射频率 | `Transponder Measurements Screen` → `Error` |
| 2.4.2.2.5 | - | - | - |
| 2.4.2.2.5 | Step 1 | 应答计数 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.4.2.2.5 | Step 1 | 应答率限制 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.4.2.2.5 | Step 2 | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.3.1 | Step 1 | 应答脉冲相对首框架脉冲间隔 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.3.1 | Step 1 | 信息脉冲间隔 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.3.1 | Step 2 | 应答脉冲宽度 | `Transponder Measurements Screen` → `Pulse Width` |
| 2.4.2.3.1 | Step 2 | 应答脉冲上升时间 | `Transponder Measurements Screen` → `Rise time` |
| 2.4.2.3.1 | Step 2 | 应答脉冲下降时间 | `Transponder Measurements Screen` → `Fall Time` |
| 2.4.2.3.1 | Step 2 | 应答脉冲幅度变化量 | `Transponder Measurements Screen` → `Pulse Power` |
| 2.4.2.3.1 | Step 3 | SPI 脉冲相对末框架脉冲间隔 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.3.1 | Step 3 | SPI 持续发送时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.4.2.3.1 | Step 3 | SPI 脉冲宽度 | `Transponder Measurements Screen` → `Pulse Width` |
| 2.4.2.3.1 | Step 3 | SPI 脉冲有无 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.3.2 | Step 1 | 平均应答延迟 | `Reply Info.` → `Reply Delay` |
| 2.4.2.3.2 | Step 2 | 平均应答延迟 | `Reply Info.` → `Reply Delay` |
| 2.4.2.3.2 | Step 2 | 应答延迟抖动 | `Reply Info.` → `Reply Jitter` |
| 2.4.2.3.2 | Step 3 | 平均应答延迟 | `Reply Info.` → `Reply Delay` |
| 2.4.2.3.2 | Step 3 | 模式间应答延迟变化量 | `Reply Info.` → `Reply Delay` |
| 2.4.2.3.3 | Step 1 | 前导脉冲宽度 | `Transponder Measurements Screen` → `Pulse Width` |
| 2.4.2.3.3 | Step 1 | 前导脉冲间隔 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.3.3 | Step 2 | 短数据脉冲宽度 | `Transponder Measurements Screen` → `Pulse Width` |
| 2.4.2.3.3 | Step 2 | 长数据脉冲宽度 | `Transponder Measurements Screen` → `Pulse Width` |
| 2.4.2.3.3 | Step 2 | 数据脉冲组起始间隔 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.3.3 | Step 3 | 应答脉冲间最大功率差 | `Transponder Measurements Screen` → `Pulse Power` |
| 2.4.2.3.3 | Step 4 | 应答脉冲上升时间 | `Transponder Measurements Screen` → `Rise time` |
| 2.4.2.3.3 | Step 5 | 应答脉冲下降时间 | `Transponder Measurements Screen` → `Fall Time` |
| 2.4.2.3.3 | Step 6 | 应答脉冲位置偏差 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.3.3 | Step 7 | 应答延迟 | RGS 无对应项（示波器） |
| 2.4.2.3.3 | Step 7 | 应答延迟抖动（99.9 百分位峰值） | RGS 无对应项（示波器） |
| 2.4.2.3.3 | Step 8 | 应答延迟 | RGS 无对应项（示波器） |
| 2.4.2.3.3 | Step 8 | 应答延迟抖动（99.9 百分位峰值） | RGS 无对应项（示波器） |
| 2.4.2.3.4 | - | 应答频谱相对响应 | RGS 无对应项（频谱分析仪） |
| 2.4.2.4 | Step 1 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.4 | Step 2 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.4 | Step 3 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.4 | Step 4 | 应答比 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.4 | Step 5 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.4 | Step 5 | 抑制持续时间 | `P1 to P1 Spacing`、`Pulse Spacing P1-P2` |
| 2.4.2.4 | Step 6 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.4 | Step 6 | 抑制持续时间 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.4 | Step 7 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.4 | Step 8 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.4 | Step 9 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.4 | Step 9 | 最小应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.5 | Step 1 | ATCRBS 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.5 | Step 1 | Mode S 应答比 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.5 | Step 1 | 应答切换时的 P4 相对 P3 电平 | `Pulse Level (Power Dev) P3`、`Pulse Level (Power Dev) P4` |
| 2.4.2.5 | Step 2 | ATCRBS 应答有无 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.5 | Step 2 | 应答切换时的 P4 相对 P3 电平 | `Pulse Level (Power Dev) P3`、`Pulse Level (Power Dev) P4` |
| 2.4.2.5 | Step 3 | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.5 | Step 3 | 应答有无 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.5 | Step 4 | 应答比 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.5 | Step 5 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.5 | Step 6 | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.5 | Step 7 | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.5 | Step 8 | 应答有无 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.5 | Step 8 | 接收应答的 P2 至同步相位反转间距范围 | `Pulse Spacing P1-P2`、`Pulse Spacing P1-SPR` |
| 2.4.2.5 | Step 9 | 应答有无 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.5 | Step 9 | 接收应答的 P6 至同步相位反转间距范围 | `Pulse Spacing P1-P6`、`Pulse Spacing P1-SPR` |
| 2.4.2.5 | Step 10 | 应答模式 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.6 | Step 1 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.6 | Step 1 | 恢复门限电平 | `Power` |
| 2.4.2.6 | Step 2 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.6 | Step 2 | 恢复延迟 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.6 | Step 3 | 应答比 | 跳过 |
| 2.4.2.6 | Step 3 | 恢复门限电平 | 跳过 |
| 2.4.2.6 | Step 4 | 应答比 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.6 | Step 4 | 恢复门限电平 | `Power` |
| 2.4.2.6 | Step 5 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.6 | Step 5 | 恢复门限电平 | `Power` |
| 2.4.2.6 | Step 6 | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.6 | Step 6 | 死区时间 | `Transponder Measurements Screen` → `Pulse Position`、`Pulse Width` |
| 2.4.2.6 | Step 7 | - | - |
| 2.4.2.6 | Step 7A | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.6 | Step 7A | 恢复延迟 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.6 | Step 7A | 非期望应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.4.2.6 | Step 7A | ATCRBS Mode A 代码 | `Reply Info.` → `Mode A Code` |
| 2.4.2.6 | Step 7A | 高度/Mode C 信息 | `Reply Info.` → `Altitude (ft)` |
| 2.4.2.6 | Step 7B | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.6 | Step 7B | 恢复延迟 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.6 | Step 7B | 从询问应答有无 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.6 | Step 7B | 开始应答时的从询问延迟 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.6 | Step 7B | 非期望应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.4.2.6 | Step 7B | ATCRBS Mode A 代码 | `Reply Info.` → `Mode A Code` |
| 2.4.2.6 | Step 7B | 高度/Mode C 信息 | `Reply Info.` → `Altitude (ft)` |
| 2.4.2.6 | Step 7C | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.6 | Step 7C | 恢复延迟 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.6 | Step 7C | 从询问应答有无 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.6 | Step 7C | 开始应答时的从询问延迟 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.6 | Step 7C | 非期望应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.4.2.6 | Step 7C | ATCRBS Mode A 代码 | `Reply Info.` → `Mode A Code` |
| 2.4.2.6 | Step 7C | 高度/Mode C 信息 | `Reply Info.` → `Altitude (ft)` |
| 2.4.2.6 | Step 7D | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.6 | Step 7D | 恢复延迟 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.6 | Step 7D | 从询问应答有无 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.6 | Step 7D | 开始应答时的从询问延迟 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.6 | Step 7D | 非期望应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.4.2.6 | Step 7D | ATCRBS Mode A 代码 | `Reply Info.` → `Mode A Code` |
| 2.4.2.6 | Step 7D | 高度/Mode C 信息 | `Reply Info.` → `Altitude (ft)` |
| 2.4.2.6 | Step 7E | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.6 | Step 7E | 恢复延迟 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.6 | Step 7E | 从询问应答有无 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.6 | Step 7E | 开始应答时的从询问延迟 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.6 | Step 7E | 非期望应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.4.2.6 | Step 7E | ATCRBS Mode A 代码 | `Reply Info.` → `Mode A Code` |
| 2.4.2.6 | Step 7E | 高度/Mode C 信息 | `Reply Info.` → `Altitude (ft)` |
| 2.4.2.6 | Step 7F | 从询问应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.4.2.6 | Step 7F | 非期望应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.4.2.6 | Step 7F | ATCRBS Mode A 代码 | `Reply Info.` → `Mode A Code` |
| 2.4.2.6 | Step 7F | 高度/Mode C 信息 | `Reply Info.` → `Altitude (ft)` |
| 2.4.2.6 | Step 7G | 从询问应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.4.2.6 | Step 7G | 非期望应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.4.2.6 | Step 7G | ATCRBS Mode A 代码 | `Reply Info.` → `Mode A Code` |
| 2.4.2.6 | Step 7G | 高度/Mode C 信息 | `Reply Info.` → `Altitude (ft)` |
| 2.4.2.6 | Step 7H | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.6 | Step 7H | 恢复延迟 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.6 | Step 7H | 从询问应答有无 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.6 | Step 7H | 开始应答时的从询问延迟 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.6 | Step 7H | 非期望应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.4.2.6 | Step 7H | ATCRBS Mode A 代码 | `Reply Info.` → `Mode A Code` |
| 2.4.2.6 | Step 7H | 高度/Mode C 信息 | `Reply Info.` → `Altitude (ft)` |
| 2.4.2.6 | Step 7I | 应答比 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.6 | Step 7I | 恢复延迟 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.7 | Step 1 | 应答比 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.7 | Step 2 | 应答比 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.7 | Step 3 | 应答比 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.7 | Step 3 | 平均应答比 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.7 | Step 4 | 应答比 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.7 | Step 5 | 应答有无 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.7 | Step 6 | ATCRBS 应答有无 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.7 | Step 7 | Mode S 应答有无 | `Reply Information` → `% Reply (Mode S)` |
| 2.4.2.7 | Step 8 | 应答有无 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.7 | Step 9 | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.7 | Step 10 | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.8 | Step 1 | ATCRBS 应答计数 | RGS 无对应项（示波器） |
| 2.4.2.8 | Step 1 | Mode S 应答计数 | RGS 无对应项（示波器） |
| 2.4.2.8 | Step 1 | 平均 ATCRBS 随机触发率 | RGS 无对应项（示波器） |
| 2.4.2.8 | Step 1 | 非期望 Mode S 应答率 | RGS 无对应项（示波器） |
| 2.4.2.8 | Step 2 | ATCRBS 应答计数 | RGS 无对应项（示波器） |
| 2.4.2.8 | Step 2 | Mode S 应答计数 | RGS 无对应项（示波器） |
| 2.4.2.8 | Step 2 | 平均 ATCRBS 随机触发率 | RGS 无对应项（示波器） |
| 2.4.2.8 | Step 2 | 非期望 Mode S 应答率 | RGS 无对应项（示波器） |
| 2.4.2.9 | Step 1 | 自检应答率 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.4.2.9 | Step 2 | 触发有无 | RGS 无对应项（示波器） |
| 2.4.2.9 | Step 2 | 自检询问信号电平 | `Power` |
| 2.4.2.10 | - | 应答比 | `Reply Information` → `% Reply (ATCRBS)` |
| 2.4.2.10 | - | 抑制结束至询问的最小延迟 | RGS 无对应项（示波器） |
| 2.4.2.11 | Step 1 | 应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.11 | Step 1 | 应答信道 | `Transponder Receiver Screen` → `Antenna` |
| 2.4.2.11 | Step 1 | 应答功率 | `Transponder Measurements Screen` → `Pulse Power` |
| 2.4.2.11 | Step 1 | 应答延迟 | `Reply Info.` → `Reply Delay` |
| 2.4.2.11 | Step 1 | 通道间平均应答延迟差 | `Reply Info.` → `Reply Delay` |
| 2.4.2.11 | Step 2 | 应答信道 | `Transponder Receiver Screen` → `Antenna` |
| 2.4.2.11 | Step 2 | 各信道应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.11 | Step 3 | 应答信道 | `Transponder Receiver Screen` → `Antenna` |
| 2.4.2.11 | Step 3 | 各信道应答比 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.11 | Step 4 | 自发广播发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.4.2.11 | Step 4 | 自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.4.2.12.1 | Step 1 | AA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.1 | Step 2 | 应答 AP 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.1 | Step 2 | 应答有无 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.12.1 | Step 3 | RI 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.1 | Step 4 | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.1 | Step 4 | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.4.2.12.1 | Step 4 | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.1 | Step 4 | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.1 | Step 5 | 错误状态指示 | RGS 无对应项（UUT 侧） |
| 2.4.2.12.1 | Step 5 | 诊断错误消息 | RGS 无对应项（UUT 侧） |
| 2.4.2.12.1 | Step 5 | 应答有无 | `Reply Information` → `% Reply (ATCRBS)`、`% Reply (Mode S)` |
| 2.4.2.12.1 | Step 5 | 应答机使用的航空器地址 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.2 | Step 1 | 高度位位置 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.12.2 | Step 1 | 框架脉冲有无 | `Transponder Measurements Screen` → `Pulse` |
| 2.4.2.12.2 | Step 1 | 信息脉冲有无 | `Transponder Measurements Screen` → `Pulse` |
| 2.4.2.12.2 | Step 2 | 识别位位置 | `Transponder Measurements Screen` → `Pulse Position` |
| 2.4.2.12.2 | Step 3 | AC 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.2 | Step 3 | 报告气压高度 | `Reply Info.` → `Altitude (ft)`；`Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.2 | Step 4 | ID 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.2 | Step 5 | VS 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.2 | Step 5 | FS 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.2 | Step 6 | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.2 | Step 6 | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.4.2.12.2 | Step 6 | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.2 | Step 6 | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.3 | Step 1 | 上行接口数据 | RGS 无对应项（UUT 侧） |
| 2.4.2.12.3 | Step 1 | 广播询问标识 | RGS 无对应项（UUT 侧） |
| 2.4.2.12.3 | Step 2 | 上行接口数据 | RGS 无对应项（UUT 侧） |
| 2.4.2.12.3 | Step 2 | 上行数据出现相对应答开始的时间 | `Transponder Receiver Screen` → `Rcvd Time`；RGS 无对应项（UUT 侧） |
| 2.4.2.12.3 | Step 3 | 上行接口数据 | RGS 无对应项（UUT 侧） |
| 2.4.2.12.3 | Step 4 | 询问接受有无 | RGS 无对应项（UUT 侧） |
| 2.4.2.12.3 | Step 4 | 上行接口数据 | RGS 无对应项（UUT 侧） |
| 2.4.2.12.3 | Step 5 | 下行应答数据 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.3 | Step 5 | 协议字段值 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.3 | Step 6 | 下行应答数据 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.3 | Step 6 | 下行数据插入相对应答发送的时间 | `Transponder Receiver Screen` → `Rcvd Time`；RGS 无对应项（UUT 侧） |
| 2.4.2.12.3 | Step 7 | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.3 | Step 8 | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.4 | Step 1 | 上行 ELM 接口数据 | 跳过 |
| 2.4.2.12.4 | Step 1 | 上行 ELM 数据出现延迟 | 跳过 |
| 2.4.2.12.4 | Step 1 | 接口询问机识别码 | 跳过 |
| 2.4.2.12.4 | Step 2 | 上行 ELM 接口数据 | 跳过 |
| 2.4.2.12.4 | Step 2 | 上行 ELM 数据出现延迟 | 跳过 |
| 2.4.2.12.4 | Step 2 | 接口询问机识别码 | 跳过 |
| 2.4.2.12.4 | Step 3 | 下行 ELM 段内容 | 跳过 |
| 2.4.2.12.4 | Step 3 | 下行 ELM 段发送间隔 | 跳过 |
| 2.4.2.12.6 | Step 1 | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.6 | Step 2 | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.6 | Step 3 | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.6 | Step 3 | UM 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.6 | Step 3 | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.6 | Step 4 | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.6 | Step 4 | 被取消消息有无 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.12.7 | Step 1 | DR 字段 | 跳过 |
| 2.4.2.12.7 | Step 2 | DR 字段 | 跳过 |
| 2.4.2.13 | a | - | - |
| 2.4.2.13 | b | 捕获自发广播平均发送间隔 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.4.2.13 | b | 捕获自发广播发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.4.2.13 | b | 捕获自发广播消息内容 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.13 | c | - | - |
| 2.4.2.13 | d | 捕获自发广播平均发送间隔 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.4.2.13 | d | 捕获自发广播发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.4.2.13 | d | 捕获自发广播消息内容 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.14 | Step 1 | 空中位置消息平均发送间隔 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.4.2.14 | Step 1 | 空中位置消息发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.4.2.14 | Step 1 | ME 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.14 | Step 2 | 空中速度消息平均发送间隔 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.4.2.14 | Step 2 | 空中速度消息发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.4.2.14 | Step 2 | ME 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.14 | Step 3 | 航空器识别消息平均发送间隔 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.4.2.14 | Step 3 | 航空器识别消息发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.4.2.14 | Step 3 | ME 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.4.2.14 | Step 4 | 地面位置消息平均发送间隔 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.4.2.14 | Step 4 | 地面位置消息发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.4.2.14 | Step 4 | ME 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.1 | - | PI 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.1 | - | 询问 AP 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.1 | - | P6 脉冲包络 | RGS 无对应项（示波器） |
| 2.5.4.1.1 | - | 应答 AP 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.2 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.2 | a | - | - |
| 2.5.4.1.2 | b | - | - |
| 2.5.4.1.2 | c | - | - |
| 2.5.4.1.2 | d | - | - |
| 2.5.4.1.2 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.2 | e | 应答 AP 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.2 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.2 | f | 应答 AP 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.2 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.2 | g | DP 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.2 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.2 | h | DP 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.2 | i | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.2 | i | DP 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.2 | j | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.1.2 | j | DP 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.2 | - | 应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.2 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.2 | - | 应答内容 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.3 | a | 应答 CA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.3 | a | 捕获自发广播 CA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.3 | b | 应答 CA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.3 | b | 捕获自发广播 CA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.3 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.3 | c | 应答 CA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.3 | c | 捕获自发广播 CA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.4.1 | - | 非选择性锁定状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.4.1 | - | 非选择性锁定持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.4.1 | - | 锁定终止状态 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.4.2 | a | 非选择性锁定状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.4.2 | a | 应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.4.2 | b | 非选择性锁定状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.4.2 | b | 应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.4.2 | c | 非选择性锁定状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.4.2 | c | 应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.4.2 | d | 选择性锁定状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.4.2 | d | 应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.4.2 | e | 选择性锁定状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.4.2 | e | 应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.5 | - | 选择性锁定状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.5 | - | 非选择性锁定状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.5 | - | 锁定定时器重启状态 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.6.1 | - | - | - |
| 2.5.4.6.1 | Step 1 | 捕获自发广播发送间隔 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.5.4.6.1 | Step 1 | 捕获自发广播发送间隔分布 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.5.4.6.1 | Step 1 | 各时间区间捕获自发广播接收计数 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.5.4.6.1 | Step 1 | 捕获自发广播时间量化 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.5.4.6.1 | Step 2 | CA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.1 | Step 2 | AA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.1 | Step 2 | PI 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.1 | Step 2 | 捕获自发广播发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.5.4.6.1 | Step 2 | 捕获自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.2.1 | a | 扩展自发广播消息速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.2.1 | a | 扩展自发广播超时状态 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.6.2.1 | a | 扩展自发广播终止状态 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.6.2.1 | b | 扩展自发广播消息速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.2.1 | b | 扩展自发广播超时状态 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.6.2.1 | b | 扩展自发广播终止状态 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.6.2.1 | c | CA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.2.1 | c | AA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.2.1 | c | PI 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.2.1 | d | 扩展自发广播发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.5.4.6.2.1 | d | 扩展自发广播消息速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.2.2 | - | CA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.2.2 | - | AA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.2.2 | - | PI 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.2.2 | Step 1 | 捕获自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.2.2 | Step 1 | 扩展自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.2.2 | Step 1 | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.2.2 | Step 2 | 扩展自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.2.2 | Step 2 | ME 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.2.2 | Step 2 | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.2.2 | Step 2 | 捕获自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.2.2 | Step 3 | 扩展自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.2.2 | Step 3 | 扩展自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.2.2 | Step 3 | 扩展自发广播发送间隔 | `Transponder Receiver Screen` → `Name`、`Rcvd Time` |
| 2.5.4.6.2.2 | Step 3 | 扩展自发广播发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.5.4.6.2.2 | Step 3 | ME 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.2.2 | Step 3 | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.2.2 | Step 3 | 捕获自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.2.2 | Step 3 | 捕获自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.2.2 | Step 3 | 捕获自发广播发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.5.4.6.2.2 | Step 11 | 扩展自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.2.2 | Step 11 | 扩展自发广播发送间隔 | `Transponder Receiver Screen` → `Name`、`Rcvd Time` |
| 2.5.4.6.2.2 | Step 11 | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.3 | Step 1 | CA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.3 | Step 1 | 捕获自发广播发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.5.4.6.3 | Step 1 | 地面位置自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.3 | Step 1 | 地面位置自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 1 | 航空器识别自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.3 | Step 1 | 航空器识别自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 1 | 航空器状态自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.3 | Step 1 | 航空器状态自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 1 | 地面航空器运行状态自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.3 | Step 1 | 地面航空器运行状态自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 1 | 空中位置自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.3 | Step 1 | 空中位置自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 1 | 空中速度自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.3 | Step 1 | 空中速度自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 1 | 目标状态与状态自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.3 | Step 1 | 空中航空器运行状态自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.3 | Step 1 | 空中航空器运行状态自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 1 | 扩展自发广播发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.5.4.6.3 | Step 1 | 应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.6.3 | Step 1 | FS 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.6.3 | Step 1 | 地面自发广播控制持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.6.3 | Step 1 | 询问抑制持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.6.3 | Step 2 | 捕获自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 2 | 地面位置自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.3 | Step 2 | 地面位置自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 2 | 航空器识别自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 2 | 航空器状态自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 2 | 地面航空器运行状态自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.3 | Step 2 | 地面航空器运行状态自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 2 | 空中位置自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.3 | Step 2 | 空中位置自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 2 | 空中速度自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.3 | Step 2 | 空中速度自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 2 | 空中航空器运行状态自发广播发送速率 | `Receiver Summary` → `Rate Top`、`Rate Bottom`、`Rate Combined` |
| 2.5.4.6.3 | Step 2 | 应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.6.3 | Step 2 | 地面自发广播控制持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.6.3 | Step 2 | 询问抑制持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.6.3 | Step 3 | 扩展自发广播发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.5.4.6.3 | Step 3 | 捕获自发广播发送天线 | `Transponder Receiver Screen` → `Antenna` |
| 2.5.4.6.3 | Step 3 | 捕获自发广播发送有无 | `Transponder Receiver Screen` → `Type`、`Name`、`Rcvd Data` |
| 2.5.4.6.3 | Step 3 | 天线控制持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.7 | - | FS 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.7 | - | VS 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.7 | - | Tc 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.7 | - | TI 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.7 | - | 临时告警状态 | `Transponder Receiver Screen` → `Rcvd Data`、`Name` |
| 2.5.4.7 | - | 临时告警持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.7 | - | 地面寄存器状态 | RGS 无对应项（UUT 侧） |
| 2.5.4.7 | - | ME 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.7 | - | 永久告警状态 | `Transponder Receiver Screen` → `Rcvd Data`、`Name` |
| 2.5.4.8 | - | PI 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.8 | - | PI 解码的 II 码 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.8 | - | PI 解码的 SI 码 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.9 | - | 询问接受有无 | RGS 无对应项（UUT 侧） |
| 2.5.4.9 | - | AA 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.9 | - | 应答 AP 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.9 | - | 诊断错误消息 | RGS 无对应项（UUT 侧） |
| 2.5.4.10 | Step 1 | 框架脉冲有无 | `Transponder Measurements Screen` → `Pulse` |
| 2.5.4.10 | Step 1 | 信息脉冲有无 | `Transponder Measurements Screen` → `Pulse` |
| 2.5.4.10 | Step 1 | AC 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.10 | Step 1 | ME 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.10 | Step 2 | 报告气压高度 | `Reply Info.` → `Altitude (ft)`；`Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.10 | Step 2 | AC 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.10 | Step 2 | 高度源选择 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.10 | Step 2 | 气压高度报告量化增量 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.10 | Step 3 | 报告气压高度 | `Reply Info.` → `Altitude (ft)`；`Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.10 | Step 3 | AC 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.10 | Step 3 | 高度源选择 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.10 | Step 3 | 气压高度报告量化增量 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.11 | - | ATCRBS Mode A 代码 | `Reply Info.` → `Mode A Code` |
| 2.5.4.11 | - | ID 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.12 | - | RI 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.13 | a | 应答计数 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.5.4.13 | b | 应答计数 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.5.4.15 | - | 应答内容 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.15 | - | 上行接口数据 | RGS 无对应项（UUT 侧） |
| 2.5.4.15 | - | 上行接口输出顺序 | RGS 无对应项（UUT 侧） |
| 2.5.4.15 | - | 上行数据出现相对应答开始的时间 | `Transponder Receiver Screen` → `Rcvd Time`；RGS 无对应项（UUT 侧） |
| 2.5.4.15 | - | 接口输出询问数量 | RGS 无对应项（UUT 侧） |
| 2.5.4.16 | - | 上行接口数据输出有无 | RGS 无对应项（UUT 侧） |
| 2.5.4.17 | - | 应答插入位 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.17 | - | MV 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.18 | - | Comm-B 协议状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.18 | - | Comm-B 预留状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.18 | - | 预留 IIS | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.18 | - | UM 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.18 | - | Comm-B 消息发送有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.18 | - | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.18 | - | B 定时器关闭状态 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.18 | - | B 定时器重启状态 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.18a | - | Comm-B 协议状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.18a | - | Comm-B 消息内容 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.18a | - | Comm-B 消息可用性指示 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.18a | - | UM 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.18a | - | 预留 IIS | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.18a | - | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.18a | - | B 定时器关闭状态 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.18a | - | B 定时器重启状态 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.19 | a | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.19 | a | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.5.4.19 | a | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.19 | a | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.19 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.19 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.19 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.19 | d | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.5.4.19 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.19 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.19 | e | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.19 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.19 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.20 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.20 | - | Comm-B 广播请求有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.21 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.21 | - | Comm-B 预留状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.21 | - | 定向 Comm-B 消息排队状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.21 | - | 定向 Comm-B 消息可用性 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.21a | - | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.21a | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.21a | - | Comm-B 广播消息可用时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.21a | - | Comm-B 广播消息可用性 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.21a | - | 独立中断消息数量 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.21a | - | 后续广播消息通告时机 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.22 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.22 | - | Comm-B 消息送达顺序 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.22 | - | Comm-B 协议状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.22 | - | 应答率 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.5.4.23 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.23 | - | B 位插入接受有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.23 | - | IIS 插入接受有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.23 | - | IDS 插入接受有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.24 | - | Comm-C 协议状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.24 | - | UM 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.24 | - | TAS 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.24 | - | C 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.24 | - | C 定时器关闭状态 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.24 | - | 各 II 上报分段数据 | RGS 无对应项（UUT 侧） |
| 2.5.4.25 | - | 上行 ELM 接口数据 | RGS 无对应项（UUT 侧） |
| 2.5.4.25 | - | 上行 ELM 接口输出分段数量 | RGS 无对应项（UUT 侧） |
| 2.5.4.25 | - | 上行 ELM 接口数据出现时间 | RGS 无对应项（UUT 侧） |
| 2.5.4.26 | - | Comm-D 取消状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.26 | - | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.26 | - | UM 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.26 | - | 下行 ELM 分段数量 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.26 | - | ND 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.26 | - | MD 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.26 | - | D 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.26 | - | D 定时器关闭状态 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.26 | - | Comm-D 协议状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.27 | - | Comm-D 预留状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.28 | - | ND 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.28 | - | MD 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.28 | - | 接口提供新 MD 数据速率 | RGS 无对应项（UUT 侧） |
| 2.5.4.30 | a | RI 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.30 | a | SL 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.30 | b | 接口 IIS 子字段 | RGS 无对应项（UUT 侧） |
| 2.5.4.30 | b | 接口 SLC 子字段 | RGS 无对应项（UUT 侧） |
| 2.5.4.30 | c | 接口 IIS 子字段 | RGS 无对应项（UUT 侧） |
| 2.5.4.30 | c | 接口 SLC 子字段 | RGS 无对应项（UUT 侧） |
| 2.5.4.30 | d | RI 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.30 | d | SL 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.31.2 | a | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.31.2 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.31.2 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.31.2 | b | RA 报告保持时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.31.2 | c | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.31.2 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.31.2 | c | RA 报告保持时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.31.2 | d | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.31.2 | e | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.31.2 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.31.2 | e | RA 报告保持时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.32.3 | a | RI 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.32.3 | a | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.32.3 | b | RI 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.32.3 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.32.3 | c | RI 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.32.3 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.32.3 | d | RI 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.32.3 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.33 | a | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.33 | a | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.33 | a | RA 报告保持时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.33 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.33 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.33 | b | RA 报告保持时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.33 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.33 | c | 数据链能力报告保持时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.5.4.34.2 | a | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.34.2 | a | MV 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.34.2 | a | 接口协调信息 | RGS 无对应项（UUT 侧） |
| 2.5.4.34.2 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.34.2 | b | MV 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.34.2 | b | 接口协调信息 | RGS 无对应项（UUT 侧） |
| 2.5.4.34.2 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.34.2 | c | MV 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.34.2 | c | 接口协调信息 | RGS 无对应项（UUT 侧） |
| 2.5.4.34.2 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.34.2 | d | MV 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.34.2 | d | 接口协调信息 | RGS 无对应项（UUT 侧） |
| 2.5.4.34.2 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.34.2 | e | MV 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.34.2 | e | 接口协调信息 | RGS 无对应项（UUT 侧） |
| 2.5.4.35 | a | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.35 | a | 协调应答消息 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.35 | a | 接口 MU 数据 | RGS 无对应项（UUT 侧） |
| 2.5.4.35 | b | 接口 MU 数据 | RGS 无对应项（UUT 侧） |
| 2.5.4.35 | c | 接口消息输出有无 | RGS 无对应项（UUT 侧） |
| 2.5.4.35 | d | 接口消息输出有无 | RGS 无对应项（UUT 侧） |
| 2.5.4.36 | a | 协调应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.36 | a | 协调应答消息 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.36 | a | 接口协调信息 | RGS 无对应项（UUT 侧） |
| 2.5.4.36 | b | 协调应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.36 | b | 接口消息输出有无 | RGS 无对应项（UUT 侧） |
| 2.5.4.36 | b | 应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.36 | c | 协调应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.36 | c | 接口消息输出有无 | RGS 无对应项（UUT 侧） |
| 2.5.4.36 | c | 应答有无 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.37 | a | 询问接受有无 | RGS 无对应项（UUT 侧） |
| 2.5.4.37 | a | 应答有效性 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.37 | a | 接口输出信息 | RGS 无对应项（UUT 侧） |
| 2.5.4.37 | a | 接口输出顺序 | RGS 无对应项（UUT 侧） |
| 2.5.4.37 | b | 应答率限制触发状态 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.37 | b | 接受询问数量 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.5.4.37 | b | 应答计数 | `Transponder Receiver Screen` → `Type`、`Rcvd Time` |
| 2.5.4.37 | b | 应答有效性 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.37 | b | 接口输出信息 | RGS 无对应项（UUT 侧） |
| 2.5.4.37 | b | 接口输出顺序 | RGS 无对应项（UUT 侧） |
| 2.5.4.37 | c | 应答有效性 | `Transponder Receiver Screen` → `Type`、`Rcvd Data` |
| 2.5.4.37 | c | 接口输出信息 | RGS 无对应项（UUT 侧） |
| 2.5.4.37 | c | 接口输出顺序 | RGS 无对应项（UUT 侧） |
| 2.5.4.38 | a | TCAS 决断消息接口传输时间 | `Transponder Receiver Screen` → `Rcvd Time`；RGS 无对应项（UUT 侧） |
| 2.5.4.39 | a | CC 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.5.4.39 | b | MV 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.3.2 | - | - | - |
| 2.6.3.2.1 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.3.2.1 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.3.2.2 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.3.2.2 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.3.2.3 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.3.2.4 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.3.2.5 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.3.2.6 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.4.2 | - | - | - |
| 2.6.4.2.1 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.4.2.1 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.5.2.1 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.5.3 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.5.4 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.5.5 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.5.5 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.5.6 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.5.6 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | a | - | - |
| 2.6.6.1 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | b | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.1 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | d | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | d | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.6.6.1 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | e | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | e | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.6.6.1 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | g | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.1 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | h | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.1 | h | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | i | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.1 | i | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.1 | i | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.2 | a | - | - |
| 2.6.6.2 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.2 | b | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.2 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.2 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.2 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.2 | c | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.2 | c | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.2 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.2 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.2 | d | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.2 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.2 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.2 | e | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.2 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.3 | a | - | - |
| 2.6.6.3 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.3 | b | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.3 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.3 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.3 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.3 | c | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.3 | c | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.3 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.3 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.3 | d | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.3 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.3 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.3 | e | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.3 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.4 | a | - | - |
| 2.6.6.4 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.4 | b | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.4 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.4 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.4 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.4 | c | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.4 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.4 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.4 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.4 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.4 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.5 | a | - | - |
| 2.6.6.5 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.5 | b | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.5 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.5 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.5 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.6 | a | - | - |
| 2.6.6.6 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.6 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.6 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.6 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.7 | a | - | - |
| 2.6.6.7 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.7 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.7 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.7 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.7 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.7 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.8 | a | - | - |
| 2.6.6.8 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.8 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.8 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.8 | c | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.8 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.8 | d | - | - |
| 2.6.6.8 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.8 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.8 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.6.6.8 | f | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.6.6.8 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.1.2 | - | - | - |
| 2.7.1.2.1 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.1.2.2 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.1.2.2 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.1.2.3 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.1.2.3 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.1.2.4 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.1.2.4 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.1.2.5 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.1.2.5 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.2.2 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.2.2 | a | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.2.2 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.3.2.1 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.3.2.1 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.3.2.7 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.4.1 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.4.1 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.4.2 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.4.2 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.4.3 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.4.3 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.1 | a | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.1 | a | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.1 | b | - | - |
| 2.7.5.1 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.1 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | a | - | - |
| 2.7.5.2 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | g | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.7.5.2 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.2 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.5.3 | a | - | - |
| 2.7.5.3 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.3 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.3 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.3 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.3 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.3 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.3 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.3 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.3 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.4 | a | - | - |
| 2.7.5.4 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.4 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.4 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.4 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.4 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.4 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.4 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.4 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.4 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.4 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.5 | a | - | - |
| 2.7.5.5 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.5 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.5 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.5 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.5 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.5 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.5 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.5 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.5 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.5 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | a | - | - |
| 2.7.5.6 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.6 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.5.7 | a | - | - |
| 2.7.5.7 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.7 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.5.8 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.8 | - | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.8 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.8 | - | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.5.9 | a | - | - |
| 2.7.5.9 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.9 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.5.10 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.10 | - | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.10 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.10 | - | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.5.11 | a | - | - |
| 2.7.5.11 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.11 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.5.12 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.12 | - | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.12 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.12 | - | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.5.13 | a | - | - |
| 2.7.5.13 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.13 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.13 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.13 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.13 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.13 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.13 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.13 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.13 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.13 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.13 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.14 | a | - | - |
| 2.7.5.14 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.14 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | a | - | - |
| 2.7.5.15 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | g | 应答响应时间 | `Transponder Receiver Screen` → `Rcvd Time` |
| 2.7.5.15 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.5.15 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.1 | - | - | - |
| 2.7.6.1 | a | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | a | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | h | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | i | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.1 | i | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | a | - | - |
| 2.7.6.2 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.2 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.2 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.3 | a | - | - |
| 2.7.6.3 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.3 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.3 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.3 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.3 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.3 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.3 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.3 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.3 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.3 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.3 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.3 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.3 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.3 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.4 | a | - | - |
| 2.7.6.4 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.4 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.4 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.5 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.5 | - | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.5 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.5 | - | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.5 | - | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.6 | a | - | - |
| 2.7.6.6 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.6 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.6 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.7 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.7 | - | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.7 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.7 | - | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.7 | - | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.8 | a | - | - |
| 2.7.6.8 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.8 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.8 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.9 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.9 | - | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.9 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.9 | - | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.9 | - | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.10 | a | - | - |
| 2.7.6.10 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.10 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.10 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.10 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.10 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.10 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.10 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.10 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.10 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.10 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.10 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.10 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.10 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.10 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.11 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.11 | - | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.11 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.11 | - | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.11 | - | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.12 | a | - | - |
| 2.7.6.12 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.12 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.12 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.13 | a | - | - |
| 2.7.6.13 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.13 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | a | - | - |
| 2.7.6.14 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.6.14 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.6.14 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.1 | - | - | - |
| 2.7.7.1 | a | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | a | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | f | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | h | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | i | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.1 | i | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.2 | a | - | - |
| 2.7.7.2 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.2 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.2 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.2 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.2 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.2 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.2 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.2 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.2 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.2 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.2 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.2 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.2 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.2 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.3 | a | - | - |
| 2.7.7.3 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.3 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.3 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.3 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.3 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.3 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.3 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.3 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.3 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.3 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.3 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.3 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.3 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.3 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.4 | a | - | - |
| 2.7.7.4 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.4 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.4 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.5 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.5 | - | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.5 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.5 | - | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.5 | - | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.6 | a | - | - |
| 2.7.7.6 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.6 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.6 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.6 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.6 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.6 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.6 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.6 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.6 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.6 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.6 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.6 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.6 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.6 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.7 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.7 | - | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.7 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.7 | - | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.7 | - | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.8 | a | - | - |
| 2.7.7.8 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.8 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.8 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.9 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.9 | - | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.9 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.9 | - | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.9 | - | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.10 | a | - | - |
| 2.7.7.10 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.10 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.10 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.10 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.10 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.10 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.10 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.10 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.10 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.10 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.10 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.10 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.10 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.10 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.11 | - | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.11 | - | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.11 | - | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.11 | - | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.11 | - | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.12 | a | - | - |
| 2.7.7.12 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.12 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.12 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.13 | a | - | - |
| 2.7.7.13 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.13 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | a | - | - |
| 2.7.7.14 | b | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | b | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | b | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | c | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | c | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | d | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | d | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | e | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | e | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | f | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | f | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | f | Comm-B 广播启动时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
| 2.7.7.14 | g | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | g | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | g | MB 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | h | 应答格式 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | h | DR 字段 | `Transponder Receiver Screen` → `Rcvd Data` |
| 2.7.7.14 | h | B 定时器持续时间 | `Transponder Receiver Screen` → `Rcvd Data`、`Rcvd Time` |
