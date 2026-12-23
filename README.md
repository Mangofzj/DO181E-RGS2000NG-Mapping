# DO181E-RGS2000NG-Mapping

DO-181E（Mode S 应答机）测试项与 RGS-2000NG 应答机测试仪的映射文档仓库。

## 仓库内容

| 文件 | 说明 |
| --- | --- |
| [DO181E_RGS-2000NG_功能映射表.md](DO181E_RGS-2000NG_功能映射表.md) | DO-181E 测试项到 RGS-2000NG 测试模式与功能的映射 |
| [DO181E_RGS-2000NG_输入映射表.md](DO181E_RGS-2000NG_输入映射表.md) | 各测试项激励参数到 RGS-2000NG 输入界面的映射 |
| [DO181E_RGS-2000NG_输出映射表.md](DO181E_RGS-2000NG_输出映射表.md) | 各测试项记录参数到 RGS-2000NG 输出读数的映射 |
| [RGS2000NG_Transponder测试输入模板.md](RGS2000NG_Transponder测试输入模板.md) | RGS-2000NG Transponder 模式的输入配置模板 |

## 协作规范

- 仅跟踪上述四份映射文档与本仓库配置文件，`.gitignore` 采用白名单机制。
- 仪器手册、数据手册及其他参考资料不纳入版本管理。
- 提交前确认仅包含白名单文件（`git status` 检查）。
- 提交信息使用 Conventional Commits 风格，如 `feat:`、`fix:`、`docs:`、`chore:`。
- 使用 `main` 分支协作，禁止强制推送（force push）。
