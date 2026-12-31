# HohoCode 电脑端

用手机操控电脑上的 AI 工具（Claude Code、OpenCode、Codex、Antigravity、Qwen Code、Kimi 等）。这里存放电脑端的安装包；iPhone App 正在内部试用，尚未上架。

## 安装
安装完成后，窗口会自动显示二维码。打开手机上的 HohoCode 扫码，确认两边数字一致，然后在电脑上同意（Mac 点击“同意”，Windows 和 Linux 输入 `y` 并按回车键），即可使用。

### Windows
1. 下载 **[HohoCode-Windows.cmd](https://github.com/wtl1994913-lang/hohocode-download/releases/latest/download/HohoCode-Windows.cmd)**。如果浏览器提示文件不常见，请选择“保留”。
2. 双击打开。如果出现“Windows 已保护你的电脑”，请点击“更多信息”，再点击“仍要运行”。

需要 Windows 10 或 11（64 位），不需要管理员权限，也不需要另外安装 Python 等组件。程序目前没有购买微软的代码签名，所以会出现上面的提示。也可以打开 PowerShell 运行：

```powershell
irm https://github.com/wtl1994913-lang/hohocode-download/releases/latest/download/install.ps1 | iex
```

### Mac
1. 下载 **[HohoCode-Mac.zip](https://github.com/wtl1994913-lang/hohocode-download/releases/latest/download/HohoCode-Mac.zip)**。
2. 在“下载”文件夹中双击 HohoCode（如果只看到 zip 文件，请先双击它）。系统询问是否打开时，点击“打开”。

需要 macOS 13 或更高版本，不需要密码，也不需要另外安装软件。习惯用终端的，也可以运行：

```sh
curl -fsSL https://github.com/wtl1994913-lang/hohocode-download/releases/latest/download/install.sh | sh
```

### Linux
打开终端（多数系统可以按 Ctrl + Alt + T），运行：

```sh
curl -fsSL https://github.com/wtl1994913-lang/hohocode-download/releases/latest/download/install.sh | sh
```

多数系统不需要另外安装软件；缺少 Python 3.9 以上版本时会先询问，再用系统的包管理器安装。请不要在命令前加 `sudo`。

安装后在后台运行，开机或登录后自动启动。

## 使用
| 命令 | 作用 |
|---|---|
| `hoho pair` | 配对其他手机 |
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

**English**: HohoCode lets you run the AI tools on your computer from your phone. This page hosts the computer app for Mac, Linux and Windows. The iPhone app is in private testing. On Mac, download HohoCode-Mac.zip and open HohoCode. On Windows, download and double-click HohoCode-Windows.cmd. On Linux, paste the command above into a terminal. A pairing code appears when setup is done. Free to use; all rights reserved. Third-party licenses are in [NOTICES](NOTICES).
