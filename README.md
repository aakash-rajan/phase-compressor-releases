# Phase Compressor

**Seventh May Softworks** · Version 1.1.0 · macOS 14 or later · Apple silicon and Intel

[Buy Phase Compressor](https://seventhmaysoftworks.com/audioplugins/phasecompressor/) · [Version history](CHANGELOG.md) · [Installer for licence holders](https://github.com/aakash-rajan/phase-compressor-releases/releases/download/v1.1.0/Phase-Compressor-1.1.0-macOS.pkg) · [All releases](https://github.com/aakash-rajan/phase-compressor-releases/releases) · [SHA-256](https://github.com/aakash-rajan/phase-compressor-releases/releases/download/v1.1.0/Phase-Compressor-1.1.0-macOS.pkg.sha256)

Phase Compressor listens for phase differences between the left and right channels. When a shared sound moves past the threshold, the plug-in rotates the two channels towards one another in the affected frequencies. It can also learn the phase relationship of a mic pair and work relative to that.

![Phase Compressor 1.1.0 with the threshold at 90 degrees and 30 degrees of correction](https://seventhmaysoftworks.com/assets/phase-compressor-1.1.0.png)

## Install and activate

**[Buy a licence for ₹1,899](https://seventhmaysoftworks.com/checkout/?item=phase-compressor)** · Introductory price, normally ₹3,199. One purchase covers Phase Compressor and Phase Compressor Live in AU and VST3.

Orders are available in India by UPI. We email a private invoice and check your payment manually. Your installer, key and receipt arrive by email after verification. [Delivery and refunds](https://seventhmaysoftworks.com/purchases/)

You need a licence to use 1.1.0. If you use 1.0.0, wait until you have your key before upgrading. The new installer replaces both effects and correction stays off until activation.

1. Quit your DAW. If you used the early per-user AU, move `~/Library/Audio/Plug-Ins/Components/PhaseCompressor.component` to a backup folder outside the plug-in folders. Finder’s **Go to Folder** accepts the path beginning with `~/Library`.
2. Open **Phase-Compressor-1.1.0-macOS.pkg**. The signed and notarized installer adds both AU and VST3 for all users. macOS may ask for administrator approval.
3. Reopen your DAW and insert a stereo effect from **Seventh May Softworks**. In Logic, use Audio Units. In Live, rescan the system plug-in folders if needed.
4. Copy your key and click **Paste licence key** in the editor. Keep it for reinstalls. The plug-ins work offline.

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

- **Threshold** sets the phase difference allowed before correction. Drag the point on the curve to adjust it.
- **Ratio** determines how much of the excess angle remains. For a strong, coherent signal at 150° with a 90° threshold and 2:1 ratio, the maximum target shift is 30°.
- **Attack** and **Release** set how quickly rotation builds and relaxes. **Range** caps the relative rotation across both channels.
- **Band** limits correction to the selected frequencies. On a master, start with a small range and restrict it to the frequencies that need help.
- **Delta** plays the difference from the latency-matched input. **Mono** folds the result down. Switch both off before printing or exporting.
- **Power** bypasses correction while retaining latency and the selected input decoding. Check the correlation meters and trust your ears. Positive correlation alone does not guarantee a good stereo image.

Drag a dial vertically, hold Shift for fine adjustment or click a number to type. Option-click or double-click a dial to reset. Use Tab, arrow keys and Return for keyboard entry.

## Remove

Quit your host and move the following two bundles out of the system folders, then rescan.

- `/Library/Audio/Plug-Ins/Components/PhaseCompressor.component`
- `/Library/Audio/Plug-Ins/VST3/Phase Compressor.vst3`

## Verification

Apple notarization, Gatekeeper assessment, clean install and reinstall passed on Apple silicon and Intel macOS runners. Both Audio Units passed auval. The AU and VST3 bundles passed pluginval at strictness level 5. The installer includes the third-party SDK notices.

SHA-256 for the installer

```
1e6bd2004793fb6384872345503454e0cd5bda6b6cb129ebf695d926abfbdf6d
```

This repository contains downloads and documentation. Choose the .pkg asset from the release page to install the plug-ins. [Product support](https://seventhmaysoftworks.com/support/)
