# ATFrame 1.0.0 · User guide

[Download ATFrame 1.0.0 for Mac](https://github.com/Atpark/ATFrame-Releases/releases/download/v1.0.0/ATFrame-1.0.0-macOS.zip) · [Spanish manual (PDF)](https://github.com/Atpark/ATFrame-Releases/releases/download/v1.0.0/ATFrame-1.0.0-Manual-ES.pdf) · [English manual (PDF)](https://github.com/Atpark/ATFrame-Releases/releases/download/v1.0.0/ATFrame-1.0.0-Manual-EN.pdf)

## Connect your console

ATFrame displays video from an HDMI capture device on a Mac with Apple silicon and macOS 26 or later.

### Set up your equipment

ATFrame was tested with a PS5 Pro, Elgato 4K S and MacBook Pro M4 Pro. Connect the console to HDMI IN and plug the capture device directly into the Mac with a suitable USB data cable.

### Choose your display

The capture device’s HDMI OUT carries the original signal. To see the effects on a TV, connect it to your Mac as an extended display and move ATFrame to that screen.

### Set up the signal

Start at 60 Hz. You can leave the console at 4K and choose 1440p60 in ATFrame if the capture device supports it. Session format describes the signal received by the Mac.

### Check the connection

Use an unprotected gameplay signal. If the device is missing, close other capture apps, check the cables and click Refresh devices.

## Install and open ATFrame

The app has a local ad hoc signature and lacks Apple Developer ID signing and notarization. macOS may block it.

### Download the right file

Follow the atpark-dev link to GitHub Releases. Download ATFrame-1.0.0-macOS.zip. GitHub’s automatic source archives contain public documentation.

### Verify the download

In Terminal, type shasum -a 256 followed by a space, drag the ZIP into the window and press Return. Compare all 64 characters with the website checksum. Stop if they differ. The online guide also explains the independent signature.

### Open the app

Unzip the file, move ATFrame to Applications and try opening it. If macOS cannot identify the developer and you trust the verified file, check System Settings → Privacy & Security → Open Anyway. Keep Gatekeeper enabled. Stop if you see a damage or malware warning.

### Language and permissions

Choose Español or English in the sidebar or View menu. Camera access receives HDMI video. Microphone access is requested only when you choose an audio input. System prompts follow the macOS language.

## Your first game

Select your device, 1440p60 and Metal. Choose Elgato HDMI audio or No audio. Click Start.

### 60 FPS games

Choose Competitive for the quickest response. Balanced adds 4K scaling and mild color adjustments. Both leave interpolation off.

### 30 FPS games

Response generates intermediate frames at 720p. Quality uses 1080p and Lanczos. Cinema combines 1080p, MetalFX where supported and EDR. Interpolation smooths motion but adds delay. The game still runs at 30 FPS.

### Switch profiles

You can change profiles during play. Use Save as My profile and Restore My profile to keep a custom setup. The app remembers your settings. Stop capture before changing the device, format or preview.

### Full screen

Click Video only and use the green window button. Double-click the picture to return. The display stays awake while incoming video is visible.

## Subtitles and sharpness

If dialogue text looks soft in motion, compare the same scene at 720p, 720p+ and 1080p.

### Preserve subtitles

At 720p or 720p+, try this option for bright stationary captions in the lower third of an SDR picture of 1080p or higher. It reuses strokes from the originals. Turn it off if you see stray edges or feel added delay.

### Choose the resolution

On supported Macs, 720p+ tries to upscale intermediate frames to 1080p using super resolution. It falls back to 720p when time is short. For finer detail across all intermediate frames, select 1080p and check latency.

### Scaling and brightness

MetalFX and Lanczos upscale to 4K. Native 4K frames keep their resolution. EDR enhances SDR highlights on compatible displays. It cannot restore the console’s HDR signal.

### Color and sharpness

Adjust exposure, saturation, contrast, warmth and adaptive sharpness. Click Bypass to compare and Show adjustments to return. Adaptive sharpness replaces fixed sharpening. These controls are bypassed for PQ and HLG signals.

## Latency and export

Enable “Show latency info in full screen” and enter Video only. Option + Command + L toggles the readout in the margin.

### Read the counter

Milliseconds measure time from receipt of an original frame to Metal presentation. This excludes the controller, console, capture device and physical panel response. A dash means no valid measurement is available.

### Check motion

With 30 FPS motion, look for about 30 original and 30 generated frames. Still images and scene cuts may reduce generation. Keep VSync on to prevent tearing. If motion stutters, try 720p without scaling.

### Save a still or a movie

Use Shift + Command + S for PNG or Shift + Command + R to start and finish a HEVC MOV. Choose a destination and opt into audio if desired. Exports use the original input without controls or effects. If 4K drops frames, try 1440p60.

### Privacy

ATFrame processes video on your Mac without network access or telemetry. Files are saved only on request. For permission issues, review Camera and Microphone under Privacy & Security.

## Independent verification

ZIP SHA-256

```
00a9c616d8ec1aeeae7dcbcbbf57c28418f41376d4e3f0ed94359f88fbd37735
```

To check the signature, save the ZIP, both manuals and the following three files in a new folder. Open Terminal in that folder and run the commands.

[Public key](https://atpark-dev.pages.dev/atframe/ATFrame-public.pem) · [SHA-256 checksums](https://github.com/Atpark/ATFrame-Releases/releases/download/v1.0.0/SHA256SUMS.txt) · [Detached signature](https://github.com/Atpark/ATFrame-Releases/releases/download/v1.0.0/SHA256SUMS.txt.sig)

```sh
/usr/bin/openssl dgst -sha256 -verify ATFrame-public.pem -signature SHA256SUMS.txt.sig SHA256SUMS.txt && shasum -a 256 -c SHA256SUMS.txt
```

Look for Verified OK and an OK result for all three files. Stop if any check fails. This atpark-dev signature does not replace Apple notarization.

[macOS security](https://support.apple.com/en-us/102445)
