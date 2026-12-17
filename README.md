<div align="center">

# Mobile AI

**Private AI that runs on your own devices. Join your phones and PCs into one AI computer.**

[![Latest release](https://img.shields.io/github/v/release/aiprojects2060/mobile-ai-releases?label=release&color=0ea5e9)](https://github.com/aiprojects2060/mobile-ai-releases/releases/latest)
![Android](https://img.shields.io/badge/Android-12%2B%20arm64-3ddc84?logo=android&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-x64-0078d4?logo=windows&logoColor=white)
![Bootable](https://img.shields.io/badge/Bootable%20USB-UEFI%20x64-7c3aed)
![Offline](https://img.shields.io/badge/runs-offline-111827)

[Website](https://mobile-ai-website.vercel.app) · [Download](https://github.com/aiprojects2060/mobile-ai-releases/releases/latest) · [Phone, PC or USB stick](#on-your-phone-your-pc-or-a-usb-stick) · [Watch it work](#watch-it-work) · [What it does](#what-it-does) · [The AI Pool](#the-ai-pool) · [Install](#install) · [Requirements](#requirements)

<br>

<img src="docs/screens/home.png" width="19%" alt="Home screen"> <img src="docs/screens/ai-pool.png" width="19%" alt="The AI Pool page"> <img src="docs/screens/chat-search.png" width="19%" alt="Chat that searches the web"> <img src="docs/screens/answer.png" width="19%" alt="An answer with its sources"> <img src="docs/screens/sources.png" width="19%" alt="The sources of an answer">

<sub>Real screens from a phone. The model in the chat is a 35-billion-parameter model that runs on the AI Pool of a phone, a PC and a second phone.</sub>

</div>

## In one paragraph

Mobile AI runs open AI models on hardware that you own: your phone, your PC, or a PC that starts from a USB stick. No cloud account and no subscription. The models, your chats and your files stay on your devices. When one device is too small for a model, Mobile AI joins several devices into the **AI Pool**. The pool adds the processors, the memory and the storage of every device and runs the model as one computer.

## On your phone, your PC or a USB stick

Mobile AI is not only a phone app. It comes as three apps, and all three join the same AI Pool.

| App | Runs on | What it is |
|---|---|---|
| **Mobile app** | Android phones and tablets | Mobile AI on the phone. |
| **Desktop app** | Windows 10 and 11 PCs | Mobile AI on the PC: chat, models, Voice Studio, Transcribe, Light, the AI Pool and the server, with the PC's own processor and memory. Unzip and start it. No installer. |
| **Bootable app** | Any 64-bit PC, from a USB stick | The same desktop app, with no operating system to install. The stick carries its own small system, so the PC starts from the USB stick straight into Mobile AI. Windows is not needed, and the PC's own disks stay as they are unless you choose one for the pool's drive. |

A PC with the desktop app or the bootable app is a full member of the AI Pool. Its cores, its memory and its storage join the pool, as a phone's do.

### The desktop app

<div align="center">

<img src="docs/desktop/home.png" width="49%" alt="The desktop app's home screen: Light, Chat, Voice Studio, Images, Video, Transcribe, Models, This PC, Server, AI Pool and more"> <img src="docs/desktop/ai-pool.png" width="49%" alt="The AI Pool page on the PC: pick the disk for the pool's drive, then create or join a pool">
<img src="docs/desktop/name-this-pc.png" width="49%" alt="The first start from the USB stick: name this PC for the pool"> <img src="docs/desktop/this-pc-system.png" width="49%" alt="This PC's system page of the bootable app: network, Wi-Fi, disks and power">

<sub>Real screens of the desktop app. These were taken from the bootable app in a virtual PC: home, the AI Pool page, the first start from the USB stick, and the PC's own system page.</sub>

</div>

## Watch it work

<div align="center">

<img src="docs/clips/pool.webp" width="24%" alt="The AI Pool screen: three devices, 44 of 52 GB of pool memory in use, a 35-billion-parameter model loaded"> <img src="docs/clips/search.webp" width="24%" alt="The chat: the model thinks, searches the web and reads the pages it found"> <img src="docs/clips/answer.webp" width="24%" alt="The answer as it is written, with numbered citations"> <img src="docs/clips/sources.webp" width="24%" alt="The sources of the answer, each with how much the answer uses it">

<sub>Recorded on a phone. The AI Pool of a phone, a Windows PC and a second phone runs a 35-billion-parameter model of 23.1 GB. The model thinks, searches the web, answers with citations and lists its sources.</sub>

</div>

## What it does

| Area | What you get |
|---|---|
| **Chat** | Talk with a local model. The model can think, search the web, read the pages it found and give the sources of its answer. Voice in and voice out. |
| **Models** | Find, download and import open models from Hugging Face. The app tells you which models fit the device and how well they run. |
| **AI Pool** | Join phones and PCs into one AI computer. Run models that are too big for any single device. |
| **Voice Studio** | Speech to text, text to speech and your own voices, with a consent recording before a voice is cloned. |
| **Images and video** | Make images from text, and video from text and images, on the device. |
| **Transcribe** | Turn recordings into text. |
| **Server** | Use the device as an AI server on your network. It speaks the OpenAI and Ollama formats, so the tools that you use now connect with the address and the API key. |
| **Device** | See the memory, the battery, the heat and the speed of the device while models run. |

## The AI Pool

The pool is one computer that is made from many devices.

- **One processor.** Each device that joins adds its processor cores to the pool. The model's work goes over all of them.
- **One memory.** Each device gives 80% of its free memory. The pool uses the sum for the model and its context.
- **One drive.** A model in the pool is stored over the devices, so a device does not need room for the whole model.
- **Any device can join or leave.** Nobody owns the pool. Add a phone, a laptop or a PC, and the pool gets bigger.

The screens above show a 23 GB model with 35 billion parameters. It runs on the AI Pool of a phone (Ace 2 Pro), a Windows PC and a second phone (realme 7 Pro), with 52 GB of pool memory. No single one of these devices can hold that model.

## Downloads

Every release has three files. Take the one for your device from the [latest release](https://github.com/aiprojects2060/mobile-ai-releases/releases/latest).

| File | For | What it is |
|---|---|---|
| `Mobile-AI-<version>-android-arm64.apk` | Android phones and tablets | The Mobile AI app. |
| `Mobile-AI-PC-<version>-windows-x64.zip` | Windows PCs | The desktop app. Unzip and start it. No installer. |
| `Mobile-AI-Boot-<version>-x64.img.zip` | Any 64-bit PC | The bootable app: the same desktop app, with its own system on a USB stick. The PC starts from the stick straight into Mobile AI. Windows is not touched. |

Each release also has `SHA256SUMS.txt`, with the SHA-256 hash of each file.

## Install

### Android

1. Download the APK on the phone.
2. Open it. If Android asks, allow installs from your browser or your file app.
3. Open Mobile AI and pick a model.

### Windows PC (desktop app)

1. Download the PC zip and unzip it to a folder.
2. Open the folder `Mobile AI` and start `Mobile AI.exe`.
3. If Windows SmartScreen asks, select **More info**, then **Run anyway**.

### Bootable USB stick (bootable app)

The bootable app is the desktop app with no operating system to install. It turns any 64-bit PC into a part of the AI Pool, also a PC with no Windows on it. All of the PC's memory and processor go to the AI. It does not change the PC's own disks unless you choose a disk for the pool's drive.

1. Download the boot zip and unzip it. You get one `.img` file.
2. Write the `.img` file to a USB stick of 4 GB or more with [balenaEtcher](https://etcher.balena.io/) or [Rufus](https://rufus.ie/). This erases the stick.
3. Start the PC from the stick (the PC's boot menu key is often F12, F11, F8 or Esc).
4. The app asks for a name for the PC and for a network: Wi-Fi or cable. Then it opens.

Secure Boot can stay on. The stick starts with a signed boot loader.

## Requirements

| | Minimum |
|---|---|
| Android | Android 12 or later, 64-bit ARM (arm64-v8a) |
| Windows | Windows 10 or 11, 64-bit (x64) |
| Bootable USB | A 64-bit PC that starts by UEFI, a USB stick of 4 GB or more |
| AI Pool | The devices on the same network |

Bigger models need more memory. With the AI Pool, the memory of all devices counts.

## Privacy

- The models run on your devices. Your chats and files do not go to a cloud AI service.
- No account and no sign-in. A Hugging Face read token is needed only for gated models.
- The app goes online for web search and page reads when the model uses them, and for Hugging Face when you find or download a model.
- Each tool that the model may use has its own switch in the chat settings. Web search is on until you turn it off.
- Each tool run shows a card in the chat with what it asked and what came back. Each web request is also written to `web-log.txt` in the app's folder.
- The server is off until you turn it on. Other devices reach it only when External access is on, and only with the API key. Its request log keeps no prompt text.

## Source code

This repository holds the releases only. The source code of Mobile AI is not public.

## License

Copyright © 2026 Mobile AI. All rights reserved. You may download and use the released files. You may not copy, change, sell or give out the files, or take them apart, without written permission.

The models that you run have their own licenses. Read the license of each model before you use it.
