# paper-humanize

本科毕业论文去 AI 痕迹工具 —— Claude Code 技能。

消除机器生成的译制腔、套话和 AI 痕迹，使文本读起来像真实的母语中文工科生所写。仅处理中文自然语言文本，代码/公式/命令原样保留。

## 安装

```bash
claude plugins install github.com/l-code07/paper-humanize
```

或手动安装：

```bash
git clone https://github.com/l-code07/paper-humanize ~/.claude/plugins/paper-humanize
ln -s ~/.claude/plugins/paper-humanize/skills/paper-humanize ~/.claude/skills/paper-humanize
```

## 使用

发送论文文本，技能自动触发。也可手动调用：

```
/paper-humanize
[粘贴需要处理的文本]
```

触发关键词：去AI痕迹、降重、论文润色、humanization、去机器味、学术文本改写

## 规则

- 仅修改文风，不改技术内容
- 代码块、公式、命令原样保留
- 格式、引用标记、图表编号原样保留
- 不添加原文没有的技术细节

## 许可

MIT
