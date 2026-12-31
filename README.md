<div align="center">

# Prince Sahani

**Student developer building open-source Android, Linux & AI tools.**  
Kotlin · Rust · TypeScript · Python · C++

[Website](https://princesahani.site) · [Email](mailto:princesahanigamer99@gmail.com) · [Packages](https://github.com/Prince-Sahani137?tab=packages) · [npm](https://www.npmjs.com/package/veyra-music) · [APT repository](https://prince-sahani137.github.io/Veyra/)

</div>

---

## About

I'm a student developer from Mau, India. I like building tools that run locally, respect privacy, and work well on real hardware — from Android phones and microcontrollers to Linux desktops and self-hosted servers.

- Currently building **PalmForge** (Android AI workspace) and **Kelmis** (native Linux developer workspace).
- Maintaining **Veyra**, **TailDeck**, **M5StickChat** and **Volt**.
- Open to open-source collaboration on developer tooling, Android, Linux and local AI.

## Featured projects

| Project | What it does | Stack |
| --- | --- | --- |
| [PalmForge](https://github.com/Prince-Sahani137/PalmForge) | Android AI workspace with local/cloud models, OpenCode via Termux, projects, Git, MCP tools and memory | Kotlin, Jetpack Compose, Android |
| [Kelmis](https://github.com/Prince-Sahani137/Kelmis) | Native Linux developer workspace with multi-model chat, coding agents, Git review, editor + live preview and an MCP marketplace | Rust, Tauri 2, React, TypeScript |
| [Veyra](https://github.com/Prince-Sahani137/Veyra) | Cross-platform music player for local libraries, YouTube Music and Jamendo | Rust, Tauri 2, React, TypeScript |
| [TailDeck](https://github.com/Prince-Sahani137/taildeck) | Self-hosted Linux control panel over Tailscale: browser desktop, terminal, files, metrics and logs | Python, vanilla JS |
| [M5StickChat](https://github.com/Prince-Sahani137/M5StickChat) | Pocket AI chatbot for the M5StickC Plus2 using local or cloud Ollama models | C++, PlatformIO, ESP32 |
| [Volt](https://github.com/Prince-Sahani137/volt-learning) | Interactive CBSE Class 12 Physics learning PWA with simulations and practice | TypeScript, React, Vite, Cloudflare |

## Packages & installs

### npm

[`veyra-music`](https://www.npmjs.com/package/veyra-music) — CLI installer and launcher for the Veyra desktop music player.

```bash
npm install --global veyra-music
veyra-music install
```

GitHub Packages mirror: [`@prince-sahani137/veyra-music`](https://github.com/Prince-Sahani137/Veyra/pkgs/npm/veyra-music) (also shown in the **Packages** tab of this profile).

### APT (Debian / Ubuntu, amd64)

Veyra ships a signed APT repository hosted on GitHub Pages. GitHub Packages does not host APT repositories, so the repository lives at [prince-sahani137.github.io/Veyra](https://prince-sahani137.github.io/Veyra/).

```bash
sudo install -d -m 0755 /etc/apt/keyrings

curl -fsSL https://prince-sahani137.github.io/Veyra/veyra-archive-keyring.gpg \
  | sudo tee /etc/apt/keyrings/veyra-archive-keyring.gpg >/dev/null
sudo chmod 0644 /etc/apt/keyrings/veyra-archive-keyring.gpg

echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/veyra-archive-keyring.gpg] https://prince-sahani137.github.io/Veyra stable main" \
  | sudo tee /etc/apt/sources.list.d/veyra.list >/dev/null

sudo apt update && sudo apt install veyra
```

### Releases

[PalmForge APK](https://github.com/Prince-Sahani137/PalmForge/releases/latest) · [Veyra desktop builds](https://github.com/Prince-Sahani137/Veyra/releases/latest) · [M5StickChat](https://github.com/Prince-Sahani137/M5StickChat/releases/latest) · [TailDeck](https://github.com/Prince-Sahani137/taildeck/releases/latest)

## Tech stack

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tauri](https://img.shields.io/badge/Tauri%202-24C8DB?style=flat-square&logo=tauri&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-FF7F00?style=flat-square&logo=platformio&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Contact

- Website — [princesahani.site](https://princesahani.site)
- Email — [princesahanigamer99@gmail.com](mailto:princesahanigamer99@gmail.com)
- GitHub — [@Prince-Sahani137](https://github.com/Prince-Sahani137)
