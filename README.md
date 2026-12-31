# Phase Compressor

**Seventh May Softworks** · Version 1.2.0 · Mac and Windows

[Listen in mono](https://seventhmaysoftworks.com/audioplugins/phasecompressor/#listen) · [Version history](CHANGELOG.md) · [Release files and checksums](https://github.com/aakash-rajan/phase-compressor-releases/releases/tag/v1.2.0) · [Support](https://seventhmaysoftworks.com/support/)

Phase Compressor listens for phase differences between the left and right channels. When a shared sound moves past the threshold, the plug-in rotates the two channels towards one another in the affected frequencies. It can also learn the phase relationship of a mic pair and work relative to that.

![Phase Compressor 1.2.0](https://seventhmaysoftworks.com/assets/phase-compressor-1.2.0.png)

## Download

| Platform | Plug-ins | Installer |
| --- | --- | --- |
| macOS 14 or later · Apple silicon and Intel | AU and VST3 | [Mac package](https://github.com/aakash-rajan/phase-compressor-releases/releases/download/v1.2.0/Phase-Compressor-1.2.0-macOS.pkg) · Signed and notarized |
| Windows x64 · 64-bit VST3 host | VST3 | [Windows MSI](https://github.com/aakash-rajan/phase-compressor-releases/releases/download/v1.2.0/Phase-Compressor-1.2.0-Windows-x64.msi) · **Unsigned** |

Both installers include Phase Compressor and Phase Compressor Live. Verify the [SHA-256](#verification) before installing, especially on Windows.

## Get a licence

**[Buy for ₹1,899](https://seventhmaysoftworks.com/checkout/?item=phase-compressor)** · Introductory price, normally ₹3,199. One purchase covers **two computers** in any Mac and Windows combination. Both editions and all formats on the same computer share an activation.

Orders are available in India by UPI. We email a private invoice. Scan the Paytm QR, enter ₹1,899 in your UPI app and submit the 12-digit payment reference on your invoice. We check the credit manually, then email your key, both installer links and the paid PDF invoice. [Payment, delivery and refunds](https://seventhmaysoftworks.com/purchases/)

## Install and activate

Have your key and an internet connection ready before upgrading. The installer replaces the earlier plug-ins. Audio passes through unchanged until activation. New keys require 1.2.0 or later.

1. Quit your DAW. If you used the early per-user Mac AU, move `~/Library/Audio/Plug-Ins/Components/PhaseCompressor.component` to a backup folder outside the plug-in folders.
2. Run the installer for your system. It may ask for administrator approval.
3. Reopen your DAW and insert a stereo effect from **Seventh May Softworks**. In Logic, use Audio Units. In Live, rescan the system plug-in folders if needed.
4. Copy the entire key from your email and click **Paste licence key** in either editor. Activate once per computer, then work offline.

Reinstalling on the same recognised computer uses its existing activation. If you replace a computer and reach the limit, [contact licence support](mailto:licenses@seventhmaysoftworks.com) with your invoice number. Keep your key private.

| Effect | Use | Reported latency at 48 kHz |
| --- | --- | --- |
| Phase Compressor | Mixing and mastering, finer frequency resolution | 2,048 samples · 42.7 ms |
| Phase Compressor Live | Tracking, lower latency | 256 samples · 5.3 ms |

Your interface and DAW add their own monitoring latency.

## First session

For two pencil condensers on acoustic guitar, pan one mic left and the other right and insert the plug-in on their stereo bus. Check placement, polarity and timing first. Leave the input on **L/R**. Listen in **Mono** for notes that lose body. Start at 90° and 2:1, then ease the threshold down until those notes hold up. Return to stereo and check the image.

If you like the sound at a particular position, click **Learn reference** and play a representative passage for two seconds. The plug-in temporarily pauses correction, then follows departures from the learned offsets. The reference is stored with your session. Click the × beside Relearn to clear it.

Use **M/S** only for a raw Mid signal on the left and a raw Side signal on the right. The output is decoded L/R. Keep **L/R** for an already decoded pair, stereo mix or master.

## Controls

- **Threshold** sets the phase difference allowed before correction. On Mac you can also drag the point on the curve.
- **Ratio** determines how much of the excess angle remains. For a strong, coherent signal at 150° with a 90° threshold and 2:1 ratio, the maximum target shift is 30°.
- **Attack** and **Release** set how quickly rotation builds and relaxes. **Range** caps the relative rotation across both channels.
- **Band** limits correction to the selected frequencies. On a master, start with a small range and restrict it to the frequencies that need help.
- **Delta** plays the difference from the latency-matched input. **Mono** folds the result down. Switch both off before printing or exporting.
- **Power** bypasses correction while retaining latency and the selected input decoding. Check the correlation meters and trust your ears. Positive correlation alone does not guarantee a good stereo image.

Drag a dial vertically. Hold Shift for fine adjustment. On Mac, click a number to type a value or Option-click a control to reset. On Windows, Ctrl-click to reset.

## Remove

Quit your host. On Windows, uninstall Phase Compressor from **Installed apps**. On Mac, move these two bundles out of the system folders, then rescan.

- `/Library/Audio/Plug-Ins/Components/PhaseCompressor.component`
- `/Library/Audio/Plug-Ins/VST3/Phase Compressor.vst3`

## Verification

The Mac package passed Apple notarization, Gatekeeper, clean installation and upgrade checks on Apple silicon and Intel. Both Audio Units passed auval. Both platforms passed plug-in validation with pluginval at strictness level 5. Windows checks included MSI installation, host tests and uninstall.

Compare the SHA-256 of your installer with the value below. In the folder containing the installer, run `shasum -a 256 Phase-Compressor-1.2.0-macOS.pkg` in Mac Terminal or `Get-FileHash .\Phase-Compressor-1.2.0-Windows-x64.msi -Algorithm SHA256` in Windows PowerShell. If the values differ, stop and download again from this release.

- [Mac SHA-256](https://github.com/aakash-rajan/phase-compressor-releases/releases/download/v1.2.0/Phase-Compressor-1.2.0-macOS.pkg.sha256) · `63595f6d372bba5bda33d29f842189aad02f1c9b8f52debe4df14104dc785d0b`
- [Windows SHA-256](https://github.com/aakash-rajan/phase-compressor-releases/releases/download/v1.2.0/Phase-Compressor-1.2.0-Windows-x64.msi.sha256) · `916ac7c3de78a3b35b800cd7a63060215b7394398df84c1b7c1cf4d22fa8b7e9`

This repository hosts the installers and documentation. Choose the package for your platform from the release assets.
