<div align="center">

# ✦ PlayGTAV launcher analysis

A behavioral reconstruction of the Windows launcher distributed with Canek77’s GTA V Enhanced portable build.

[![Issues](https://img.shields.io/github/issues/SkrudjReal/playgtav-launcher-analysis?style=for-the-badge&labelColor=19152e&color=c4b5fd)](https://github.com/SkrudjReal/playgtav-launcher-analysis/issues)
[![Pull requests](https://img.shields.io/github/issues-pr/SkrudjReal/playgtav-launcher-analysis?style=for-the-badge&labelColor=19152e&color=a5b4fc)](https://github.com/SkrudjReal/playgtav-launcher-analysis/pulls)
[![Stars](https://img.shields.io/github/stars/SkrudjReal/playgtav-launcher-analysis?style=for-the-badge&labelColor=19152e&color=f0abfc)](https://github.com/SkrudjReal/playgtav-launcher-analysis/stargazers)
[![Forks](https://img.shields.io/github/forks/SkrudjReal/playgtav-launcher-analysis?style=for-the-badge&labelColor=19152e&color=c4b5fd)](https://github.com/SkrudjReal/playgtav-launcher-analysis/forks)

[Behavior report](REPORT.md) · [Evidence files](evidence/) · [Sample release](../../releases/tag/sample-3a3c712a) · [Report an issue](../../issues/new)

</div>

## Findings

In an isolated CPU emulator, the launcher unpacked its own code, read the Social Club language setting, requested an offline launch of GTA V Enhanced and served a local named pipe. The observed path contained no network connection, persistence attempt or write to another process. The child executable, game DLLs and unvisited branches remain outside that conclusion.

## Sample identification

| Field | Value |
|---|---|
| Release asset | [PlayGTAV.exe](https://github.com/SkrudjReal/playgtav-launcher-analysis/releases/download/sample-3a3c712a/PlayGTAV.exe) |
| Size | 1,214,464 bytes |
| SHA-256 | `3a3c712a350a06e83fd1380cf79d9d909f7ac23b8f5df61ed2b8ceb3b86364c6` |
| Authenticode signature | Unsigned |
| Distribution identified by the sample provider | [GTA V Enhanced 1.0.1158.16 / 1.73, Portable by Canek77](https://tracker.rutor.info/torrent/1066581/grand-theft-auto-v-enhanced-v-1.0.1158.16/1.73-2025-pc-portable-ot-canek77) |

The release contains the executable examined in this report. Treat it as an untrusted research sample. To compare a local copy without executing it, use PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\PlayGTAV.exe
```
