# HohoCode 电脑端

用手机操控电脑上的 AI 工具（Claude Code、OpenCode、Codex、Antigravity、Qwen Code、Kimi 等）。这里存放电脑端的安装包；iPhone App 正在内部试用，尚未上架。

## 安装
### Mac 和 Linux
在电脑的终端中运行：

```sh
curl -fsSL https://github.com/wtl1994913-lang/hohocode-download/releases/latest/download/install.sh | sh
```

- 不需要管理员权限，请不要加 `sudo`。
- 需要 Python 3.9 以上和 tmux。缺少时会先询问，再用系统的包管理器安装；Mac 需要先装好 [Homebrew](https://brew.sh)。
- 安装后在后台运行，开机自动启动。

### Windows
需要 Windows 10 或 11（64 位）。打开“开始”菜单，搜索并打开 PowerShell，运行：

```powershell
irm https://github.com/wtl1994913-lang/hohocode-download/releases/latest/download/install.ps1 | iex
```

- 不需要管理员权限，也不需要另外安装 Python 等组件。
- 安装后在后台运行，登录 Windows 后自动启动。
- 程序目前没有购买微软的代码签名，系统或杀毒软件可能提示来源未知。

## 使用
| 命令 | 作用 |
|---|---|
| `hoho pair` | 配对手机 |
| `hoho open` | 在电脑上打开正在进行的对话 |
| `hoho phones` | 查看已配对的手机 |
| `hoho remove 编号` | 移除手机 |
| `hoho update` | 更新到最新版本 |
| `hoho uninstall` | 卸载 |

## 安全
- 电脑不对外开放端口。手机和电脑之间全程加密；无法直连时经公共中转站转发，中转站看不到内容。
- 只有你在电脑上核对数字并同意的手机才能连接。配对后，该手机拥有与你相同的操作权限，请只配对自己的手机。
- 更新包带签名，`hoho update` 核对不符会拒绝安装。

## 说明
目前是试用版，可能有问题，请先备份重要文件。可免费安装和使用；程序代码保留所有权利。所用开源组件的许可见 [NOTICES](NOTICES)。

HohoCode 是独立产品，与上述 AI 工具的提供方没有关联。

---

**English**: HohoCode lets you run the AI tools on your computer from your phone. This page hosts the computer app for Mac, Linux and Windows. The iPhone app is in private testing. Install with the command above, then run `hoho pair`. Free to use; all rights reserved. Third-party licenses are in [NOTICES](NOTICES).
