# TaroKit Scoop bucket

[Scoop](https://scoop.sh) bucket for [TaroDisk](https://github.com/usetarokit/tarodisk), a free and open-source tool that shows what fills a Windows drive and cleans it safely.

## Install

```powershell
scoop bucket add tarokit https://github.com/usetarokit/scoop-bucket
scoop install tarokit/tarodisk
```

Start it from the Start menu (**Scoop Apps > TaroDisk**) or run `tarodisk`. It needs 64-bit Windows 10 or 11.

## Update

```powershell
scoop update
scoop update tarodisk
```

Close TaroDisk first, and any AI program connected to its MCP server: Scoop does not update a running app. Settings and scan results stay in `%LOCALAPPDATA%\TaroKit\DiskInspector`.

The manifest installs the portable ZIP from the official GitHub release and checks its SHA-256. A new release is picked up automatically, usually within a few hours.

## 正體中文

這是 [TaroDisk](https://github.com/usetarokit/tarodisk) 的 [Scoop](https://scoop.sh) bucket。TaroDisk 免費開源，能找出 Windows 磁碟空間用在哪裡，並安全清理。

安裝：

```powershell
scoop bucket add tarokit https://github.com/usetarokit/scoop-bucket
scoop install tarokit/tarodisk
```

更新：

```powershell
scoop update
scoop update tarodisk
```

更新前請先關閉 TaroDisk，以及連接其 MCP 伺服器的 AI 程式，Scoop 不會更新執行中的程式。設定與掃描結果保留在 `%LOCALAPPDATA%\TaroKit\DiskInspector`。

安裝內容是 GitHub 官方發行的可攜版 ZIP，並會核對 SHA-256。新版發行後通常幾小時內會自動更新到這裡。
