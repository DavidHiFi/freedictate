> [!WARNING]
> FreeDictate is old and will not get updates or fixes, since development stopped on 2026-11-04.
> Use [Seamless Dictate](https://github.com/DavidHiFi/seamless-workshop/tree/main/mods/local/seamless-dictate), a Windhawk mod in [Seamless Workshop](https://github.com/DavidHiFi/seamless-workshop), instead. The releases below stay up for people who already have them.

<div align="center">

# FreeDictate

**Unlimited local speech-to-text dictation for Windows.**

<h6>
  <a href="#install">Install</a>
  ·
  <a href="#features">Features</a>
  ·
  <a href="https://discord.gg/PETWgTfS9x">Discord</a>
  ·
  <a href="https://github.com/DavidHiFi/freedictate/releases">Releases</a>
</h6>

<img src="https://raw.githubusercontent.com/DavidHiFi/.github/main/assets/mocha-bar.svg" width="100%" height="6" alt="">

<br><br>

<a href="https://github.com/DavidHiFi/freedictate/stargazers"><img src="https://img.shields.io/github/stars/DavidHiFi/freedictate?style=for-the-badge&label=stars&colorA=313244&colorB=b4befe&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNTYgMjU2Ij48cGF0aCBkPSJNMjM1LjI0LDg0LjM4bC0yOC4wNiwyMy42OCw4LjU2LDM1LjM5YTEzLjM0LDEzLjM0LDAsMCwxLTUuMDksMTMuOTEsMTMuNTQwLDEzLjU0MCwwLDAsMS0xNSwuNjlMMTY0LDEzOWwtMzEuNjUsMTkuMDZhMTMuNTEsMTMuNTEsMCwwLDEtMTUtLjY5LDEzLjMyLDEzLjMyMCwwLDAsMS01LjEtMTMuOTFsOC41Ni0zNS4zOUw5Mi43Niw4NC4zOGExMy4zOSwxMy4zOSwwLDAsMSw3LjY2LTIzLjU4bDM2Ljk0LTIuOTIwLDE0LjIxLTMzLjY2YTEzLjUxLDEzLjUxLDAsMCwxLDI0Ljg2LDBsMTQuMjEsMzMuNjYsMzYuOTQsMi45MmExMy4zOSwxMy4zOSwwLDAsMSw3LjY2LDIzLjU4Wk04OC4xMSwxMTEuODlhOCw4LDAsMCwwLTExLjMyLDBMMTguMzQsMTcwLjM0YTgsOCwwLDAsMCwxMS4zMiwxMS4zMmw1OC40NS01OC40NUE4LDgsMCwwLDAsODguMTEsMTExLjg5Wm0tLjUsNjEuMTlMMzQuMzQsMjI2LjM0YTgsOCwwLDAsMCwxMS4zMiwxMS4zMmw1My4yNi01My4yN2E4LDgsMCwwLDAtMTEuMzEtMTEuMzFabTczLTEtNTQuMjksNTQuMjhhOCw4LDAsMCwwLDExLjMyLDExLjMyMGw1NC4yOC01NC4yOGE4LDgsMCwwLDAtMTEuMzEtMTEuMzJaIiBzdHlsZT0iZmlsbDojQ0RENkY0OyIvPjwvc3ZnPg==" alt="GitHub stars"></a>
<a href="https://github.com/DavidHiFi/freedictate/releases/latest"><img src="https://img.shields.io/github/v/release/DavidHiFi/freedictate?style=for-the-badge&label=release&colorA=313244&colorB=a6e3a1&logo=github&logoColor=cdd6f4" alt="Latest release"></a>
<a href="https://github.com/DavidHiFi/freedictate/releases"><img src="https://img.shields.io/github/downloads/DavidHiFi/freedictate/total?style=for-the-badge&label=downloads&colorA=313244&colorB=89b4fa&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNTYgMjU2Ij48cGF0aCBkPSJNMjI0LDE0NHY2NGE4LDgsMCwwLDEtOCw4SDQwYTgsOCwwLDAsMS04LThWMTQ0YTgsOCwwLDAsMSwxNiwwdjU2SDIwOFYxNDRhOCw4LDAsMCwxLDE2LDBabS0xMDEuNjYsNS42NmE4LDgsMCwwLDAsMTEuMzIsMGw0MC00MGE4LDgsMCwwLDAtMTEuMzItMTEuMzJMMTM2LDEyNC42OVYzMmE4LDgsMCwwLDAtMTYsMHY5Mi42OUw5My42Niw5OC4zNGE4LDgsMCwwLDAtMTEuMzIsMTEuMzJaIiBzdHlsZT0iZmlsbDojQ0RENkY0OyIvPjwvc3ZnPg==" alt="Total downloads"></a>
<br>
<a href="https://discord.gg/PETWgTfS9x"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv10%2Finvites%2FPETWgTfS9x%3Fwith_counts%3Dtrue&query=%24.approximate_presence_count&suffix=%20online&label=chat&style=for-the-badge&colorA=313244&color=cba6f7&logo=discord&logoColor=cdd6f4" alt="People online in the Discord server"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-fab387?style=for-the-badge&colorA=313244&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI0NERDZGNCIgZD0iTTMgM2g4LjV2OC41SDN6TTEyLjUgM0gyMXY4LjVoLTguNXpNMyAxMi41aDguNVYyMUgzek0xMi41IDEyLjVIMjFWMjFoLTguNXoiLz48L3N2Zz4=" alt="Platform: Windows 10 and 11">
<a href="https://github.com/DavidHiFi/freedictate/releases/latest"><img src="https://img.shields.io/badge/scanned-VirusTotal-94e2d5?style=for-the-badge&colorA=313244&logo=virustotal&logoColor=cdd6f4" alt="Every release file is scanned on VirusTotal and listed with its SHA-256 checksum"></a>

<br><br>

<p>Hold a shortcut, speak, and let go: the text lands at your cursor. It runs on your own PC with no account, no cloud and no weekly limit.</p>

<a href="https://github.com/DavidHiFi/freedictate/releases/latest"><img src="https://img.shields.io/badge/download-latest%20release-a6e3a1?style=for-the-badge&colorA=313244&logo=github&logoColor=cdd6f4" alt="Download the latest release" height="40"></a>
<a href="https://discord.gg/PETWgTfS9x"><img src="https://img.shields.io/badge/join%20the%20discord-Davey%20Jones'%20Locker-b4befe?style=for-the-badge&colorA=313244&logo=discord&logoColor=cdd6f4" alt="Join the Discord server" height="40"></a>

<br><br>

<img src="docs/images/dictation.png" alt="FreeDictate settings, Dictation page" width="100%">

</div>

## Install

Every release ships the installer, a portable zip and `SHA256SUMS`:

1. Download `FreeDictate-<version>-Setup.exe` from the latest release, or the portable zip.
2. Run the Setup exe. It installs to your profile by default, so there is no admin prompt.
3. On the first launch, pick a voice model in Settings. It downloads once, then dictation is fully offline.
4. Update later from Settings > General > Check for updates. It checks the new file against `SHA256SUMS` before it installs.

The builds run on 64-bit Windows 10 1809 or later, and the window materials need Windows 11 22H2. On a PC with an NVIDIA card, Settings > Speech model downloads NVIDIA's libraries in one click.

<details>
<summary><b>Portable build</b></summary>

<br>

Extract the zip anywhere, a USB stick works, and run `FreeDictate.exe`. A `portable.txt` marker next to the exe keeps settings, history and models in a `data\` folder beside it, so nothing goes to the registry or AppData. The portable build updates itself the same way.

</details>

## Features

- Hold Ctrl+Win, speak, let go: the text is pasted at your cursor.
- The stop key drops a take, and an overlay shows the level and time.
- Runs on your PC: no account, no cloud, no weekly limit.
- Whisper from Tiny to Large v3, or NVIDIA Parakeet, on CPU or GPU.
- Filler and repeat removal, punctuation, spoken punctuation and your own find and replace.
- An optional AI tidy-up, on your PC, off until you turn it on.
- Searchable history, transcription of audio and video files, and a portable build.
- Ten themes, window materials and a live mic test, all in one settings window.

> [!NOTE]
> If you also use Wispr Flow, quit it or rebind its push-to-talk key first. Both listen for the same hotkey, so running both pastes twice.

<details>
<summary><b>Settings, page by page</b></summary>

<br>

Everything lives in one window with seven pages:

- **Dictation**: hotkey and mode, microphone with a live level test, sounds and volume, auto-stop on silence, vocabulary hints, pause, keeping other apps off the mic, and muting other apps during a take.
- **Speech model**: pick a model, CPU or NVIDIA GPU, delete models you no longer use, verify the files, and keep a fallback model while a new one downloads.
- **Text and pasting**: filler removal, repeated words, capitalization, end punctuation, spoken punctuation and lists, an optional AI tidy-up, find and replace rules, "submit" ending a take with Enter, and the output method.
- **Appearance**: ten themes plus Match Windows, the accent colour, any installed font, and Mica Alt, Mica, Acrylic, Blur or solid, with a tint slider.
- **History**: searchable history in SQLite on your PC, retention in days, clear or export, and file transcription. You can copy what you originally said when the tidy-up changed a take.
- **General**: start at login, update settings, prerelease channel, and export or import settings.
- **About**: version, licences and links.

</details>

<details>
<summary><b>Speech models and accuracy</b></summary>

<br>

| Model | Size | Good for |
| --- | --- | --- |
| Tiny | 75 MB | Short notes, slow PCs |
| Base | 145 MB | Fast and decent |
| Small | 484 MB | The default; good balance |
| Medium | 1.5 GB | More accuracy |
| Distil Large v3.5 | 1.5 GB | English. About as accurate as Large v3, and faster |
| Parakeet v2 | 661 MB | English. The most accurate here, and fast on the CPU alone. Doesn't use vocabulary hints |
| Parakeet v3 | 670 MB | 25 languages, more accurate than v2, and it runs on the processor by design |
| Large v3 Turbo | 1.6 GB | Close to Large v3, much faster; best with a GPU |
| Large v3 | 3.1 GB | The most accurate Whisper model, any language; best with a GPU |
| multilingual variants | varies | 30+ languages via *Detect automatically* |

Accuracy, measured on 30 LibriSpeech clips and 21 accented clips (Scottish, Irish, southern British, Indian English) from EdAcc, as word error rate (lower is better):

| Model | Clean speech | Accented speech |
| --- | --- | --- |
| Parakeet v2 (CPU, int8) | 2.6% | 9.5% |
| Large v3 (GPU) | 4.2% | 10.2% |
| Distil Large v3.5 (GPU) | 5.1% | 10.9% |

</details>

<details>
<summary><b>AI tidy-up (optional)</b></summary>

<br>

Under *Text and pasting*. A small writing model on your PC removes stumbles, false starts and repeats, and punctuates run-on takes, keeping your words and their order. If the answer drops much of what you said, changes a number, or reads like a reply, FreeDictate pastes the plain transcript instead.

It runs with [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT licence). Settings downloads the engine (32 MB, checked against a pinned SHA-256) and a model: *Light* (1.1 GB, for cards under 6 GB) or *Standard* (2.5 GB, about a second per take on a recent card). It needs a graphics card from any maker; on the processor alone a clean-up takes about 11 seconds, so the setting says so and stays off. The model leaves graphics memory after a few minutes without a take.

</details>

## Privacy

Recording, transcription, history and settings stay on your PC, and the tidy-up runs there too. The only network traffic is the model downloads you choose and the optional update check, both switchable in Settings. No telemetry, no accounts.

<details>
<summary><b>Build from source</b></summary>

<br>

```powershell
pwsh -File scripts\build.ps1
```

runs the tests, freezes the app with PyInstaller, self-tests the frozen exe, compiles the Inno Setup installer and zips the portable build into `dist\`. Pass `-SkipInstaller`, `-SkipTests` or `-Python <path>` as needed; see the header of `scripts\build.ps1`. Source layout: `src\freedictate` (core), `src\freedictate\ui` (settings window and overlay), `tests\`, `packaging\`.

</details>

## Contributing

Bug reports with a log from *General > Your data*, feature ideas and pull requests are all welcome.

<a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/how%20to%20contribute-f5c2e7?style=for-the-badge&colorA=313244&logo=github&logoColor=cdd6f4" alt="How to contribute" height="32"></a>

## Star history

Thank you to everyone using FreeDictate, reporting bugs and sending fixes.

<a href="https://www.star-history.com/?repos=DavidHiFi%2Ffreedictate&amp;type=date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=DavidHiFi/freedictate&amp;type=date&amp;theme=dark&amp;legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=DavidHiFi/freedictate&amp;type=date" />
    <img alt="DavidHiFi/freedictate GitHub star history" src="https://api.star-history.com/chart?repos=DavidHiFi/freedictate&amp;type=date" />
  </picture>
</a>

## Credits

- **Author:** Myself, [DavidHiFi](https://github.com/DavidHiFi)

<!-- contributors:start -->
- **AI coding agents:** [Claude Code](https://github.com/anthropics/claude-code) and Halo Sparks

<p>
  <a href="https://github.com/DavidHiFi"><img src="https://github.com/DavidHiFi.png?size=96" width="48" height="48" alt="DavidHiFi" title="DavidHiFi"></a>
  <a href="https://github.com/anthropics/claude-code"><img src="https://github.com/claude.png?size=96" width="48" height="48" alt="Claude Code" title="Claude Code"></a>
</p>

<sub>GitHub's contributor list also shows openhands-agent. Our machines had the wrong git name set from late October to November 26, 2026, so some commits by the agents above carry that name. OpenHands did not work on this project.</sub>
<!-- contributors:end -->

| Who | What |
| --- | --- |
| **OpenAI** ([Whisper](https://github.com/openai/whisper)) | The Whisper speech models, from Tiny to Large v3 |
| **SYSTRAN** ([faster-whisper](https://github.com/SYSTRAN/faster-whisper)) | The Whisper runtime that transcribes the Whisper models, on its [CTranslate2](https://github.com/OpenNMT/CTranslate2) engine |
| **NVIDIA** ([Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)) | The Parakeet v2 and v3 speech models, loaded with [onnx-asr](https://github.com/istupakov/onnx-asr) |
| **VoxType** ([peteonrails/voxtype](https://github.com/peteonrails/voxtype)) | Text-processing details the options mirror: filler removal, punctuation spacing and the "submit" auto-submit |
| **Qwen** ([Qwen3](https://github.com/QwenLM/Qwen3)) | The writing models behind the optional AI tidy-up |
| **ggml-org** ([llama.cpp](https://github.com/ggml-org/llama.cpp)) | Runs the writing models on your PC; FreeDictate downloads its Vulkan build |
| **Qt project** ([Qt for Python](https://pypi.org/project/PySide6/)) | The toolkit behind every window, tray icon and page |
| **sounddevice** ([python-sounddevice](https://github.com/spatialaudio/python-sounddevice)) | Microphone capture, over [PortAudio](http://www.portaudio.com/) |
| **PyAV** ([PyAV](https://github.com/PyAV-Org/PyAV)) | Reads audio and video files so History can transcribe them |
| **pycaw** ([pycaw](https://github.com/AndreMiras/pycaw)) | Windows audio controls that mute or turn down other apps while you dictate, over [comtypes](https://github.com/enthought/comtypes) |
| **dofuuz** ([python-soxr](https://github.com/dofuuz/python-soxr)) | Resamples every capture down to 16 kHz for the models |
| **psutil** ([psutil](https://github.com/giampaolo/psutil)) | Core and thread counts behind the CPU limit slider |

Built on [Python](https://www.python.org/), with [PyInstaller](https://pyinstaller.org/) freezing the builds and [Inno Setup](https://jrsoftware.org/isinfo.php) compiling the installer.

> Missing or wrong credit? [Open an issue](https://github.com/DavidHiFi/freedictate/issues/new) and I'll fix it.

## Disclaimers

Most of the code was written with AI coding agents (Claude Code and Halo Sparks), with me steering and testing every change before it shipped in a release. FreeDictate is open source under the [MIT licence](LICENSE), and the optional AI tidy-up runs on your own PC, off until you turn it on.

<div align="center">

<br>

<img src="https://raw.githubusercontent.com/DavidHiFi/.github/main/assets/mocha-bar.svg" width="100%" height="6" alt="">

<sub>Made by <a href="https://github.com/DavidHiFi">DavidHiFi</a> · <a href="LICENSE">MIT</a> · Not affiliated with OpenAI, NVIDIA or Wispr. Needs 64-bit Windows 10 1809 or later; the window materials need Windows 11 22H2.</sub>

</div>
