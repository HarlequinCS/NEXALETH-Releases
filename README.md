# NEXALETH V7.0 Preview

Local network analysis for Windows from ChendAwan Ventures, Malaysia.

**[Download the Windows x64 installer](https://github.com/HarlequinCS/NEXALETH-Releases/releases/download/v7.0.0-preview.1/NEXALETH-7.0.0-preview.1-Setup-Windows-x64.msi)** | [SHA-256 checksum](https://github.com/HarlequinCS/NEXALETH-Releases/releases/download/v7.0.0-preview.1/SHA256SUMS.txt) · [Release notes](https://github.com/HarlequinCS/NEXALETH-Releases/releases/tag/v7.0.0-preview.1)

This is an unsigned prerelease for private evaluation. Review the [Terms and Conditions and Privacy Policy in English and Bahasa Melayu](Terms-and-Privacy.txt) before downloading. Windows may warn that the publisher cannot be verified. Keep your security protections enabled. If your device requires signed software, wait for a signed release.

## Get started

1. Use a 64-bit Windows PC with [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). The installer includes the local runtime. No separate Python, Node.js or Rust installation is needed.
2. Choose the **.msi** file under Assets. GitHub also generates source archives containing this download repository's documentation.
3. To check the file, run the following in PowerShell from the download folder. Compare the result with the checksum in the release notes before installing.

```powershell
Get-FileHash .\NEXALETH-7.0.0-preview.1-Setup-Windows-x64.msi -Algorithm SHA256
```

4. If you installed the original V7 preview (MSI 7.0.1), close NEXALETH and uninstall V7 in Windows Settings before running this wizard (MSI 7.0.2). Run the wizard for your Windows account. Review the terms, choose whether to create a desktop shortcut, then confirm the summary and select Install. The Start menu shortcut is included. At Finish you can launch NEXALETH immediately. Open **NEXALETH V7.0 Preview** from Start, review both documents and choose whether to accept.
5. Open **Help > Explore an encrypted conversation** to try the sample. In **Traffic > Conversations**, inspect the timeline and connection details. Imported application records can contain sensitive data. Use only authorized records and remove them when finished. Back up saved data before switching versions. Existing NEXALETH profiles can contain saved history or monitoring preferences.

## Before collecting traffic

Install [Wireshark for Windows](https://www.wireshark.org/download.html) in its default location with TShark, dumpcap and Npcap for live capture and full decoding. These tools are separate downloads. Capture only on networks you are authorized to monitor. Packet contents, network identifiers and exports may be sensitive.

External AI is optional and uses your own provider account. Check the request preview, provider terms and potential charges. No provider credential is included.

## Uninstall and privacy

Stop background monitoring first. Remove NEXALETH V7.0 Preview in Windows Settings under Apps. Uninstalling leaves local records, saved credentials and exports intact. Use the app's controls to delete any records and credentials you no longer need before uninstalling.

For privacy requests, contact **chendawan25@gmail.com**. Do not send private captures, passwords or API keys.
