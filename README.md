# 折棒《三国杀up锐评新三国》双轨字幕

这里保存视频中实际出现的字幕，为梗库和理论库提供可定位的原文。

## 诸侯会盟 · 如何参与

欢迎逐处校对漏字、错字、分轨和时间戳。同步核对对应 SRT、context.tsv 和勘误记录。

保留“苟卡”“开无双”等游戏用语。原片说错话也按原片记录。区分识别错误和作者笔误，存疑时先贴时间点，勿凭语感批量替换。

先搜索已有 Issue 和 PR。同一问题的修订请更新原 PR。小改可直接提，批量工作、改格式或扩展项目范围请先开 Issue，贴一个样例，等维护者确认方向再展开。详见[贡献指南](CONTRIBUTING.md)和[代理协作规则](AGENTS.md)。

**许可**　本库有权授权的原创部分采用 [MIT + NO ANTHROPIC（MITNA-1.0）](LICENSE)，排除 Anthropic 等协议列明的主体。剧集、折棒解说及其他第三方材料的权利归原权利人，本许可不授予这些材料的使用权。

## 双轨字幕与校对

[分期目录](index.tsv) · [主题检索](topics.tsv) · [画面校对](corrections.tsv) · [蓝字笔误](typos.tsv)

每期一个目录，含 290 期正篇和 8 期重制版。以第 44 期为例，[蓝字](044/blue.srt)是折棒解说，[白字](044/white.srt)是原片对白与画面说明。[对照稿](044/context.tsv)按时间合并两轨，附 B 站视频定位。

[主仓库](https://github.com/new3-research/zhebang)通过 `data/` 子模块引用本库。[梗库](https://github.com/new3-research/zhebang-memes)的台词和点评也来自这里。校对时请在递归克隆的主仓库根目录运行 `python3 scripts/check.py`，再运行 `python3 scripts/memes.py --check` 核对引语。

字幕由画面识别与人工校对整理，可能有漏字、错字或分轨错误。解说与剧集内容的权利归各自权利人所有，引用前请核对原视频。
