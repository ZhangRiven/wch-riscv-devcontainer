---
name: install-wslc
description: 在 Windows 上安装、更新或修复微软随 WSL 提供的容器命令 wslc.exe。用于首次安装、找不到 wslc，或容器会话因虚拟化配置无法启动时。
---

# 在 Windows 安装 wslc

在 Windows PowerShell 中操作。`wslc.exe` 随 WSL 分发，微软列出的最低 WSL 软件包版本为 **2.9.3**。仅使用容器功能时可以跳过 Ubuntu 等用户发行版的安装。[微软 WSL 容器文档](https://learn.microsoft.com/en-us/windows/wsl/wsl-container)

## 先判断是否已可用

运行 `wsl.exe --version` 查看软件包版本。旧版系统即使尚未安装完整运行时，也可能有一个只显示安装提示的 `wsl.exe`。用下面的代码定位容器 CLI，兼容刚装完 MSI、当前终端尚未刷新 PATH 的情况。

```powershell
$cli = (Get-Command wslc.exe -CommandType Application -ErrorAction SilentlyContinue | Select-Object -First 1).Source
if (-not $cli) {
    $candidate = Join-Path $env:ProgramFiles 'WSL\wslc.exe'
    if (Test-Path -LiteralPath $candidate -PathType Leaf) { $cli = $candidate }
}
```

若已找到 CLI，直接执行下文的运行验证。验证成功即可结束安装任务。如果只在绝对路径下找到它，检查新开的 PowerShell 能否解析 `wslc`。

## 根据现状安装或更新

- **首次安装**：在管理员 PowerShell 中执行 `wsl.exe --install --no-distribution`。如果系统自带的旧启动器无法识别该选项，改用下述微软软件包。
- **已有 WSL，但缺少容器 CLI 或版本太旧**：运行 `wsl.exe --update`。Microsoft Store 不可用时可用 `wsl.exe --update --web-download`。[WSL 基本命令](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)
- **上述入口不可用时**：可用 WinGet 安装 `winget install --exact --id Microsoft.WSL --source winget`。如果返回 `0x80073D28`，用管理员权限重试。如果需要离线安装或 WinGet 路径失败，从微软 WSL Releases 选择与 Windows 系统架构匹配、含容器 CLI 的稳定版 MSI，校验 Authenticode 状态为 `Valid` 且签发给 Microsoft Corporation，以管理员身份使用 `msiexec.exe /i "<MSI完整路径>" /qn /norestart` 安装。等待安装程序结束并检查退出码，`3010` 表示安装成功、需要重启。[微软安装指南](https://learn.microsoft.com/en-us/windows/wsl/install#offline-install) · [官方安装包](https://github.com/microsoft/WSL/releases)

安装后重新定位 `$cli`。若运行时报虚拟化错误，按下面的分支处理。

## 处理 WSL 2 虚拟机启动失败

若 `image ls` 或 `run` 返回 `HCS_E_HYPERV_NOT_INSTALLED` 或 `0x80370102`，在管理员 PowerShell 中检查：

```powershell
Get-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
Get-CimInstance Win32_ComputerSystem | Select-Object HypervisorPresent
Get-CimInstance Win32_Processor | Select-Object VirtualizationFirmwareEnabled
bcdedit.exe /enum '{current}'
```

- 若 `VirtualMachinePlatform` 为 `Disabled`，执行 `Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -All -NoRestart`。
- 若当前引导项明确显示 `hypervisorlaunchtype Off`，说明此项阻止了监控程序启动。说明影响，并在部署范围允许时，从管理员 PowerShell 执行 `bcdedit.exe /set '{current}' hypervisorlaunchtype Auto`。若宿主本身是虚拟机，检查外层宿主的嵌套虚拟化；若物理机固件关闭了虚拟化，请用户在 UEFI 中启用。
- 涉及系统重启时，告知用户需保存工作。已有明确重启授权即可执行，否则等待用户选择重启时间。恢复后从运行验证继续。[微软虚拟化故障排查](https://learn.microsoft.com/en-us/windows/wsl/troubleshooting)

## 验证容器确实能启动

在用户日常使用的 Windows 账户下执行 `& $cli --version` 和 `& $cli image ls`。空镜像列表且退出码为 0 表示会话可用。`system info` 即使在虚拟机无法启动时也可能成功。

优先使用本地已知有 `/bin/sh` 的 Linux 镜像执行 `& $cli run --rm --pull never <本地镜像标签> /bin/sh -c 'uname -s'`，期望输出 `Linux` 且退出码为 0。若用户指定 Docker/OCI 镜像 tar，可先用 `& $cli image load --input <tar完整路径>`，再从 `image ls` 读取真实标签。没有合适本地镜像且允许联网时，运行 `& $cli run --rm hello-world`。[微软容器入门教程](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-containers)

向用户报告 WSL 和 wslc 版本、实际执行的验证及结果，以及改动过的 Windows 功能或启动项。如果受重启、固件设置或网络阻塞，明确已完成哪一步及下一条验证命令。
