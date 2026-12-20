# CC Switch 下载备份

第三方开源软件 **CC Switch** 的备份下载，方便国内网络下取用。非官方分发渠道，版权与维护归原作者 [farion1231/cc-switch](https://github.com/farion1231/cc-switch)。

## 下载

安装包作为 **Release 附件**提供，不占用本仓库历史：

- 打开本仓库的 [Releases](../../releases) 页面，选择 `cc-switch-v4.0.59`
- 或在仓库根目录直接访问：`/releases/tag/cc-switch-v4.0.59`

当前版本：**v4.0.59 Windows 便携版**（22.51 MB）

```
SHA256  DEB1AA9E9E42B728674BD856B9BA6CFE0971847E416CB02322FEC460DDCFB0EF
```

Windows 校验：

```powershell
Get-FileHash .\CC-Switch-v4.0.59-Windows-Portable.zip -Algorithm SHA256
```

官方下载地址（上游有新版时以官方为准）：
https://github.com/farion1231/cc-switch/releases/download/v4.0.59/CC-Switch-v4.0.59-Windows-Portable.zip

## 使用方法

1. 解压 zip，得到 `cc-switch.exe` 与 `portable.ini`（便携模式标记，请勿删除）。
2. 二者放在同一目录，双击 `cc-switch.exe` 运行，无需安装。
3. 程序无数字签名，安全软件可能拦截，按提示放行。

## 约定

- 二进制安装包一律放 **Release 附件**，不提交进 git 历史，避免仓库越滚越大。
- Git 单文件硬上限 100 MiB；网页直接上传只允许 25 MiB，超过请用 Release。
- 仓库建议保持 1 GB 以内。

## 许可

CC Switch 以 MIT 许可证发布，再分发需保留其版权与许可声明，见 [`LICENSE-cc-switch.txt`](LICENSE-cc-switch.txt)。
