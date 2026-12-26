# 贡献指南

这里保存视频中实际出现的字幕，为梗库和理论库提供可定位的原文。

欢迎逐处校对漏字、错字、分轨和时间戳。同步核对对应 SRT、context.tsv 和勘误记录。

保留“苟卡”“开无双”等游戏用语。原片说错话也按原片记录。区分识别错误和作者笔误，存疑时先贴时间点，勿凭语感批量替换。

## 开工前

1. 按关键词、期号或问题描述搜索已有 Issue 和 PR。有相同工作就补证据或协作，避免重复开单。
2. 有依据的局部校对、文档修订、可复现的小修复可从 fork 直接提 PR。不会 Git 也可只开 Issue，附上期号、视频时间、蓝字或白字、修改前后文字和画面依据。
3. 批量导入、全库重排、收录标准或数据结构变更、新依赖和跨库功能，先在 Issue 给出动机、样例、影响范围和验证办法。等维护者认可方向后再动工。普通子模块同步可附上游提交直接送审。

## 送审前

- 一个 PR 解决一个可独立审阅的问题。相关生成文件随源文件一起交，避免拆成大量逐行 PR 或混入无关格式化。
- 在 zhebang 根目录用本次字幕替换 data 工作副本中的对应内容，运行 `python3 scripts/check.py`、`python3 scripts/check_evidence.py` 和 `python3 scripts/memes.py --check`。若引用失效，列出受影响的条目。
- 说明实际验证结果和未验证项。使用 AI 辅助时由投稿人逐条核实引文、代码和出处。仅提交有权贡献的内容，原创贡献按[本库许可](LICENSE)提供。
- 维护者可直接关闭重复、偏题、未经讨论的大批量改写及缺乏依据的投稿。补充材料优先更新原讨论。检查通过或没有合并冲突均不代表已获采纳。

[各库分工](https://github.com/new3-research) · [字幕](https://github.com/new3-research/zhebang-subtitles) · [梗](https://github.com/new3-research/zhebang-memes) · [理论与观测](https://github.com/new3-research/zhebang) · [问答](https://github.com/new3-research/new3-qa)

## 合并前检查

所有面向 `main` 的 PR 必须通过 [CI](.github/workflows/ci.yml) 中的 `Subtitles` 检查，管理员同样适用。该任务会核对双轨字幕、时间顺序、理论引文和梗库引用。若目标分支已更新，先同步最新的 `main` 并等待重新检查。遇到失败请在 PR 的 Checks 中查看日志，修正后推送到原分支。
