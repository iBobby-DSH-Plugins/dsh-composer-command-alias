# 命令与技能快捷键

简体中文 · [English](https://github.com/iBobby-DSH-Plugins/dsh-composer-command-alias/blob/main/README.en.md)

直接用中文顿号调出命令，或用美元、人民币符号筛选技能。

已验证 DSH 0.4.0-rc.1 的源码、自动化检查及隔离 Web 加载，尚未在该版 Desktop 实测。

## 安装与使用

在 DSH Desktop 的「插件 → 添加插件 → Git 仓库」中粘贴以下地址，安装后完全退出并重新打开 DSH。

```text
https://github.com/iBobby-DSH-Plugins/dsh-composer-command-alias.git
```

在空白输入框试试以下字符。选中候选项才替换触发词，关闭菜单保留原文。

| 输入 | 结果 |
|---|---|
| `、` | 打开与 `/` 相同的命令和技能菜单 |
| `$` 或 `￥` | 只列出技能 |
| `价格$100` | 保留原文 |

![输入顿号打开原生命令菜单](https://raw.githubusercontent.com/iBobby-DSH-Plugins/dsh-composer-command-alias/main/docs/images/commands.webp)

多个会话并排时，只有聚焦的输入框会打开菜单。顿号在句首、空白或标点后触发。含引用或参考卡片的草稿不处理。技能菜单需要 DSH 原生技能界面。[使用边界](https://github.com/iBobby-DSH-Plugins/dsh-composer-command-alias/blob/main/docs/DEVELOPMENT.md)

## 来源与许可

iBobby 的原创代码和文档采用 [MITNC-1.0](LICENSE)。
