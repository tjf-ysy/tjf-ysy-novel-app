# Win7 兼容说明

## 问题

旧版 exe 用 Python 3.14 + PyInstaller 6.19 打包，在 Win7 上报"缺少 DLL"。

根因：CPython 3.14 官方最低支持 Windows 10，内嵌 `python314.dll`、`libcrypto-3.dll`、`VCRUNTIME140_1.dll`，调用了 Win7 不存在的系统 API，因此无法在 Win7 加载。

## 解决

改用 **Python 3.7.9（最后一个官方支持 Win7 SP1 的版本）+ PyInstaller 5.13.2 + cryptography 42.0.8** 重新打包。

3.7 版 exe 内嵌以下运行库，全部随 exe 自带，无需目标机安装：

- `python37.dll`、`libcrypto-1_1.dll`、`libssl-1_1.dll`
- `VCRUNTIME140.dll`、`ucrtbase.dll`
- 全套 `api-ms-win-crt-*.dll`、`api-ms-win-core-*.dll`

PE 导入表只依赖 `KERNEL32.dll`、`ADVAPI32.dll`（Win7 自带）。

## 目标机要求

- Windows 7 **SP1**（32/64 位对应 exe 位数，本包为 64 位）
- 建议已安装 Universal CRT 更新 `KB2999226` 与 VC++ 2015–2019 运行库；若 exe 仍提示缺 DLL，装这两个即可
- 作者版 exe 需放在与 `novel/` 同目录；读者版 exe 需放在与 `contents.json` / `publish/` 同目录

## 复现构建

```powershell
# 环境：C:\Python37\python.exe，PyInstaller 5.13.2，cryptography 42.0.8
.\tools\build_exe.ps1        # 读者版 -> BrainMachineCLI.exe
.\tools\build_author_exe.ps1 # 作者版 -> BrainMachineAuthor.exe
```

打包后读者版需同步更新 `publish/manifest.json` 中 `BrainMachineCLI.exe` 的 SHA-256。
