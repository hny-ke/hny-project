# CC Switch v4.0.59（Windows 便携版）备份

本目录只是第三方开源软件 **CC Switch** 的下载备份，方便在国内网络下随时取用。**非官方分发渠道**，版权与维护均归原作者。

## 文件

| 文件 | 说明 |
| --- | --- |
| `CC-Switch-v4.0.59-Windows-Portable.zip` | 官方发布的 Windows 便携版压缩包，22.51 MB |
| `LICENSE-cc-switch.txt` | 上游 MIT 许可证原文 |
| `README.md` | 本说明 |

## 来源

- 项目主页：https://github.com/farion1231/cc-switch
- 官方下载地址：https://github.com/farion1231/cc-switch/releases/download/v4.0.59/CC-Switch-v4.0.59-Windows-Portable.zip
- 备份日期：2026-12-20

## 校验值

```
SHA256  DEB1AA9E9E42B728674BD856B9BA6CFE0971847E416CB02322FEC460DDCFB0EF
```

Windows 下校验命令：

```powershell
Get-FileHash .\CC-Switch-v4.0.59-Windows-Portable.zip -Algorithm SHA256
```

## 使用方法

1. 解压 zip，得到 `cc-switch.exe` 和 `portable.ini`（便携模式标记，**勿删**）。
2. 两者放在同一目录，双击 `cc-switch.exe` 即可运行，无需安装。
3. 该程序没有数字签名，安全软件可能拦截，按提示放行。

## 注意

- 便携版的配置与数据保存在程序旁边及用户目录下，整个解压后的文件夹建议保留，不要只单独拷走 exe。
- 需要更新版本时，直接到上游 releases 页面下载新版覆盖。
- 本仓库中的副本仅为个人备份，如上游有更新请以上游发布为准。

## 许可

CC Switch 以 MIT 许可证发布，原始许可证见 `LICENSE-cc-switch.txt`。再分发时保留该许可证与版权声明即可。
