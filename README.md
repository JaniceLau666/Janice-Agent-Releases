# Janice Agent for Windows

[官網下載及安裝指南](https://www.janiceai.cn/download/)　·　[版本與校驗值](https://github.com/JaniceLau666/Janice-Agent-Releases/releases)　·　[用戶須知與私隱說明](https://www.janiceai.cn/privacy/)

這裏提供 Janice Agent 的 Windows x64 安裝程式。GitHub 和香港源站提供相同的安裝檔。若下載緩慢，請在官網選擇另一條下載線路。切換線路時，瀏覽器可能會重新開始下載。

軟件僅向中國香港用戶開放，禁止中國大陸用戶使用。請先閱讀並同意官網須知。未滿 18 歲請由法定監護人陪同閱讀並同意。

## 下載與核對

1. 在官網確認使用資格，或在 [Releases](https://github.com/JaniceLau666/Janice-Agent-Releases/releases) 選擇所需版本。下載 **Assets** 下的 Windows x64 安裝程式（`.exe`）。GitHub 自動產生的 ZIP 和 TAR.GZ 只包含本頁說明。
2. 在下載資料夾開啟 PowerShell，將下方檔名換成你下載的檔名。
3. 對照官網或版本頁列出的 SHA-256。若有差異，請勿執行。1.1.0 R2 尚未進行程式碼簽署，雜湊值只能核對檔案完整性。

```powershell
Get-FileHash -Algorithm SHA256 .\Janice-1.1.0-Windows-x64-Setup-r2.exe
```

## English

[Download and installation guide](https://www.janiceai.cn/download/) · [Releases](https://github.com/JaniceLau666/Janice-Agent-Releases/releases) · [Terms and privacy](https://www.janiceai.cn/privacy/en/)

For Hong Kong users only. Use in mainland China is prohibited. Review and accept the terms before downloading. Users under 18 must review and accept them with a legal guardian.

Choose the Windows x64 **.exe** under **Assets**. If the connection is slow, select the other source on the official website. Both sources provide the same file. Switching sources may restart your download.

Version 1.1.0 R2 is unsigned. Use the PowerShell command above to check the file against the SHA-256 published on the website. Do not run it if the values differ.
