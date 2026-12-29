# Command Shortcuts

[简体中文](README.md) · English

Open commands with Chinese punctuation or filter skills with a dollar or yuan sign.

DSH 0.4.0-rc.1 verified by source review, automated checks and isolated Web loading. Desktop testing on this version is pending.

## Install and use

In DSH Desktop, open Plugins → Add plugin → Git repository and paste this URL. Quit and reopen DSH after installation.

```text
https://github.com/iBobby-DSH-Plugins/dsh-composer-command-alias.git
```

Try these characters in an empty composer. Selecting an item replaces the trigger. Dismissing the menu preserves the draft.

| Type | Result |
|---|---|
| `、` | Open the same menu as `/` |
| `$` or `￥` | List skills only |
| `价格$100` | Keep the text unchanged |

![Native commands opened by typing 、](https://raw.githubusercontent.com/iBobby-DSH-Plugins/dsh-composer-command-alias/main/docs/images/commands.webp)

Only the focused composer opens a menu when conversations are side by side. The comma works at the start or after whitespace or punctuation. Drafts with quotes or reference chips are skipped. Skill shortcuts require the native skill UI. [Details](https://github.com/iBobby-DSH-Plugins/dsh-composer-command-alias/blob/main/docs/DEVELOPMENT.md)

## Sources and licensing

Original code and documentation by iBobby use [MITNC-1.0](LICENSE).
