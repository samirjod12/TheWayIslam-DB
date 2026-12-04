<div align="center">

<picture>
  <source srcset="./assets/chroma-waves-header.webp" type="image/webp"/>
  <img src="./assets/chroma-waves-header-lite.gif" width="100%" alt="Slowly moving chroma waves"/>
</picture>

<h3>بِسْمِ ٱللَّهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ</h3>

<img src="https://raw.githubusercontent.com/samirjod12/TheWayIslam-DB/main/TheWayIslam.png" width="180" alt="TheWayIslam logo"/>

# TheWayIslam

<a href="https://github.com/samirjod12/TheWayIslam-DB">
  <img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=600&size=22&duration=3200&pause=900&color=1DB954&center=true&vCenter=true&width=560&lines=Make+Your+Day+With+Nasheeds+And+Surahs;Surahs+%26+Nasheeds+in+your+pocket;OLED+Black+%E2%80%A2+Liquid+Glass+Player;New+uploads+appear+in+the+app+automatically" alt="Typing animation"/>
</a>

<br/>

<a href="https://github.com/samirjod12/TheWayIslam-DB/releases/download/For-Islam/TheWayIslam.v-1.0.apk">
  <img src="https://img.shields.io/badge/DOWNLOAD%20APK-1DB954?style=for-the-badge&logo=android&logoColor=white" alt="Download APK"/>
</a>
<a href="https://github.com/samirjod12/TheWayIslam-DB/releases/tag/For-Islam">
  <img src="https://img.shields.io/badge/RELEASES-0f9d58?style=for-the-badge&logo=github&logoColor=white" alt="Releases"/>
</a>
<a href="https://github.com/samirjod12/TheWayIslam-DB/tree/main/audio">
  <img src="https://img.shields.io/badge/BROWSE%20AUDIO-111111?style=for-the-badge&logo=spotify&logoColor=1DB954" alt="Browse audio"/>
</a>
<a href="https://github.com/samirjod12/TheWayIslam-DB/issues">
  <img src="https://img.shields.io/badge/REPORT%20ISSUE-111111?style=for-the-badge&logo=github&logoColor=white" alt="Issues"/>
</a>

<br/><br/>

<img src="https://img.shields.io/github/stars/samirjod12/TheWayIslam-DB?style=flat-square&color=1DB954&labelColor=0b0b0b&logo=github" alt="Stars"/>
<img src="https://img.shields.io/github/forks/samirjod12/TheWayIslam-DB?style=flat-square&color=1DB954&labelColor=0b0b0b" alt="Forks"/>
<img src="https://img.shields.io/github/last-commit/samirjod12/TheWayIslam-DB?style=flat-square&color=1DB954&labelColor=0b0b0b" alt="Last commit"/>
<img src="https://img.shields.io/github/repo-size/samirjod12/TheWayIslam-DB?style=flat-square&color=1DB954&labelColor=0b0b0b" alt="Repo size"/>
<img src="https://img.shields.io/github/downloads/samirjod12/TheWayIslam-DB/total?style=flat-square&color=1DB954&labelColor=0b0b0b" alt="Downloads"/>

<br/>

**[About](#-about)** &nbsp;•&nbsp; **[Features](#-features)** &nbsp;•&nbsp; **[Install](#-install)** &nbsp;•&nbsp; **[How It Works](#-how-it-works)** &nbsp;•&nbsp; **[Add Content](#-add-your-own-surahs--nasheeds)** &nbsp;•&nbsp; **[FAQ](#-faq)**

</div>

<br/>

---

## 🌙 About

**TheWayIslam-DB** is the content database behind the **TheWayIslam** app: a clean, dark music player for **Surahs** and **Nasheeds**.

This repository stores everything the app plays and shows:

- 🎧 the **audio** files
- 🖼️ the matching **logo** (cover art) for every track
- 📦 the **APK** releases

> Upload a track here and the app picks it up. No app update needed.

<br/>

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🎵 Listening
- Surahs and Nasheeds in one place
- Top recommended songs on the home screen
- Scrollable song list with search
- Every track has its own cover art

</td>
<td width="50%" valign="top">

### 🎨 Design
- Full **OLED black** theme with white text
- Smooth opening animation
- Frosted-glass song cards with a soft white edge
- Liquid glass player over a blurred cover background

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⚡ Always Fresh
- Songs sync from this repo automatically
- New uploads show up without reinstalling
- Audio and cover art are linked by file name

</td>
<td width="50%" valign="top">

### 📱 Simple
- Single clean app, no clutter
- Light on resources
- Free to download from the Releases page

</td>
</tr>
</table>

<br/>

## 📥 Install

<div align="center">

<a href="https://github.com/samirjod12/TheWayIslam-DB/releases/download/For-Islam/TheWayIslam.v-1.0.apk">
  <img src="https://img.shields.io/badge/TheWayIslam%20v1.0-Download%20for%20Android-1DB954?style=for-the-badge&logo=android&logoColor=white" alt="Download TheWayIslam v1.0"/>
</a>

</div>

1. Tap the button above to download **`TheWayIslam.v-1.0.apk`**.
2. Open the downloaded file on your Android phone.
3. If asked, allow **Install from this source** for your browser or file manager.
4. Tap **Install**, then open **TheWayIslam** and enjoy.

<details>
<summary><b>🔒 "Install blocked" or "Unknown app" warning?</b></summary>

<br/>

The APK is installed directly from GitHub and not from an app store, so Android shows a standard warning. Go to **Settings → Apps → Special access → Install unknown apps**, choose the app you used to download the file, and allow it. Then run the installer again.

</details>

<br/>

## 🧭 How It Works

```mermaid
flowchart LR
    A[🎧 Add audio file<br/>to /audio] --> C{{📦 TheWayIslam-DB<br/>GitHub repo}}
    B[🖼️ Add logo with the<br/>same name to /logo] --> C
    C --> D[📱 TheWayIslam app<br/>reads the folders]
    D --> E[✅ Track appears<br/>with its cover art]
```

The app reads the `audio` and `logo` folders. When a logo has the **same file name** as an audio file, the two are linked into one track.

<br/>

## 🗂️ Repository Structure

```text
TheWayIslam-DB
├── 📁 audio              # Surahs & Nasheeds (the tracks the app plays)
├── 📁 logo               # Cover art, same file name as its audio
├── 📁 assets             # Chroma Waves animated banners (WebP + GIF)
├── 📁 Pre-Realease_apk   # Early / pre-release APK builds
├── 🖼️ TheWayIslam.png    # App logo
└── 📄 README.md          # You are here
```

<br/>

## ➕ Add Your Own Surahs & Nasheeds

<details>
<summary><b>📤 Click to open the upload guide</b></summary>

<br/>

**Step 1: Prepare your files**

| File | Goes in | Example |
|:--|:--|:--|
| Audio | `audio/` | `audio/Surah Al-Fatiha.mp3` |
| Cover art (square 1:1 works best) | `logo/` | `logo/Surah Al-Fatiha.png` |

**Step 2: Match the names**

The cover art must have the **same file name** as the audio (only the extension differs). That is how the app links them.

**Step 3: Upload**

Use **Add file → Upload files** on GitHub, or push with git:

```bash
git clone https://github.com/samirjod12/TheWayIslam-DB.git
cd TheWayIslam-DB

# add your files
cp "Surah Al-Fatiha.mp3" audio/
cp "Surah Al-Fatiha.png" logo/

git add .
git commit -m "Add Surah Al-Fatiha"
git push
```

**Step 4: Done 🎉**

Open the app and the new track will be in the list.

> 🕌 **Please upload only content you have the right to share**, and keep Quran recitations and nasheeds respectful and accurate.

</details>

<br/>

## ❓ FAQ

<details>
<summary><b>Is TheWayIslam only for Android?</b></summary>
<br/>
The APK in Releases is for Android phones.
</details>

<details>
<summary><b>Why doesn't my new song show up?</b></summary>
<br/>

- Check that the file is inside the **`audio`** folder.
- Check that the cover art is inside the **`logo`** folder with the **exact same name**.
- Close and reopen the app to refresh the list.

</details>

<details>
<summary><b>Where are the older builds?</b></summary>
<br/>
Early builds are in the <a href="https://github.com/samirjod12/TheWayIslam-DB/tree/main/Pre-Realease_apk"><code>Pre-Realease_apk</code></a> folder. The latest version is always on the <a href="https://github.com/samirjod12/TheWayIslam-DB/releases">Releases</a> page.
</details>

<details>
<summary><b>I found a bug or have an idea</b></summary>
<br/>
Please open an <a href="https://github.com/samirjod12/TheWayIslam-DB/issues">issue</a>. Every report helps.
</details>

<br/>

## 🤝 Contributing

Contributions are welcome:

1. 🍴 **Fork** this repo
2. 🌿 Create a branch: `git checkout -b add-new-nasheed`
3. 💾 Add your audio and matching logo
4. 🚀 Open a **Pull Request**

<br/>

<div align="center">

### 💚 Support the Project

If TheWayIslam helps you, a ⭐ **star** and sharing it with family and friends means a lot.

<a href="https://github.com/samirjod12/TheWayIslam-DB">
  <img src="https://img.shields.io/badge/STAR%20THIS%20REPO-1DB954?style=for-the-badge&logo=github&logoColor=white" alt="Star this repo"/>
</a>
<a href="https://github.com/samirjod12">
  <img src="https://img.shields.io/badge/FOLLOW%20@samirjod12-111111?style=for-the-badge&logo=github&logoColor=white" alt="Follow samirjod12"/>
</a>

<br/><br/>

<sub>Made with 💚 by <a href="https://github.com/samirjod12"><b>samirjod12</b></a></sub>

<br/>

<i>"Make Your Day With Nasheeds And Surahs"</i>

<picture>
  <source srcset="./assets/chroma-waves-footer.webp" type="image/webp"/>
  <img src="./assets/chroma-waves-footer-lite.gif" width="100%" alt="Slowly moving chroma waves"/>
</picture>

</div>
