<a href="https://github.com/vitroyfix">
  <img src="./assets/header.svg" width="100%" alt="Peter Wangimwa — Full-Stack, Security, Media and Streams" />
</a>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Peter_Wangimwa-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/peterwangimwa)
[![GitHub](https://img.shields.io/badge/GitHub-All_Repos-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vitroyfix?tab=repositories)
[![Profile views](https://komarev.com/ghpvc/?username=vitroyfix&style=for-the-badge&color=58A6FF&label=PROFILE+VIEWS)](https://github.com/vitroyfix)

</div>

<br/>

## `$ whoami`

<table>
<tr>
<td width="55%" valign="top">

I'm **Peter**, a full-stack engineer and cybersecurity analyst from **Nairobi, Kenya** 🇰🇪.

I build systems **end-to-end**: Django and GraphQL APIs, Next.js frontends, browser extensions, M-Pesa payment flows, Android apps, and byte-level video tooling. Then I **attack them** to see what breaks.

- 🔭 &nbsp;Shipping **[Streamcraft](https://github.com/vitroyfix/streamcraft)**, **[SafeScan](https://github.com/vitroyfix/safescan)** and **[Media Bridge](https://github.com/vitroyfix/video-extension)**
- 🌱 &nbsp;Going deeper on Rust, video containers, and cloud security
- 🤝 &nbsp;Open to freelance, contract, internships, and OSS collaboration

> *Architecture first. Security always. Ship when it's right.*

</td>
<td width="45%" valign="top">

```yaml
name:  Peter Wangimwa Mwangi
alias: vitroyfix
base:  Nairobi, KE

focus:
  - full-stack web
  - offensive security
  - video & streaming
  - health tech
  - payments / fintech

status: open_to_work
```

</td>
</tr>
</table>

<br/>

## `$ ls ./projects --featured`

<table>
<tr>
<td colspan="2">

### 🎬 [Media Bridge](https://github.com/vitroyfix/video-extension)

**Manifest V3 extension that downloads video from almost any website.** It uses three detection layers: a network sniffer, a DOM observer, and a MediaSource stream-capture hook. Together they catch HLS, MPEG-DASH, direct files, live streams, and `blob:` players that expose no source at all. It decrypts AES-128 HLS and muxes everything **locally with FFmpeg.wasm**. No servers, no accounts, no telemetry.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Chrome](https://img.shields.io/badge/Manifest_V3-4285F4?style=flat-square&logo=googlechrome&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg.wasm-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![HLS · DASH](https://img.shields.io/badge/HLS_·_DASH-30363d?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧬 [Streamcraft](https://github.com/vitroyfix/streamcraft) &nbsp;<sub>`new`</sub>

**Inspect, repair, and pack MPEG-TS and MP4 streams at the byte level.** It finds the PTS/DTS jumps that freeze a remuxed video, removes them, and remuxes with no re-encoding. Python is the reference; the TypeScript and Rust ports must match it byte for byte, and CI checks that they do.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![MPEG-TS](https://img.shields.io/badge/MPEG--TS_·_MP4-30363d?style=flat-square)

</td>
<td width="50%" valign="top">

### 🏥 [SafeScan](https://github.com/vitroyfix/safescan) &nbsp;<sub>`hackathon`</sub>

**Right patient, right record.** Patient identification for a Nairobi hospital. QR receipts and NFC wristbands carry a random token, never patient data. Staff scan, the patient reads back their name and birth date, and only then can records be added. Every scan and override is audited.

![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![NFC · QR](https://img.shields.io/badge/NFC_·_QR-30363d?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 💳 [Pasagate](https://github.com/vitroyfix/pasagate)

**Multi-merchant M-Pesa payment gateway** on Safaricom's Daraja API. It handles STK Push checkout with direct-to-till or custodial B2C settlement. Merchant secrets are kept in an encrypted vault, and each merchant gets API keys locked to an allowed domain.

![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![M-Pesa](https://img.shields.io/badge/M--Pesa-4CAF50?style=flat-square)

</td>
<td width="50%" valign="top">

### 🛒 Utamu Wetu

**Organic grocery e-commerce platform.** It has JWT auth, a product catalog with search, a cart, and checkout. A Dockerized Django GraphQL backend on Supabase Postgres and Cloudinary serves a Next.js frontend.

[**backend →**](https://github.com/vitroyfix/utamu_wetu-back) &nbsp; [**frontend →**](https://github.com/vitroyfix/Utamu_Wetu-Front)

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎭 [Jua Stage](https://github.com/vitroyfix/jua-stage)

**React 19 + Vite web app** with a Supabase backend, interactive Leaflet maps, and Tailwind CSS 4 styling.

[**live demo →**](https://jua-stage.vercel.app)

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)

</td>
<td width="50%" valign="top">

### 📡 IoT Sensor Network

**Real-time environmental telemetry** on ESP32 microcontrollers. Custom MicroPython firmware polls the sensors, broadcasts over Wi-Fi, and sends compact, memory-efficient payloads over MQTT.

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![MicroPython](https://img.shields.io/badge/MicroPython-2B2728?style=flat-square&logo=micropython&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)

</td>
</tr>
</table>

<br/>

## `$ cat stack.txt`

<div align="center">

<table>
<tr>
<td align="center" width="140"><b>Languages</b></td>
<td><img src="https://skillicons.dev/icons?i=py,ts,js,rust,kotlin,bash&perline=8" alt="Python, TypeScript, JavaScript, Rust, Kotlin, Bash" /></td>
</tr>
<tr>
<td align="center"><b>Backend</b></td>
<td><img src="https://skillicons.dev/icons?i=django,graphql,postgres,supabase,redis&perline=8" alt="Django, GraphQL, PostgreSQL, Supabase, Redis" /></td>
</tr>
<tr>
<td align="center"><b>Frontend</b></td>
<td><img src="https://skillicons.dev/icons?i=nextjs,react,tailwind,vite,electron,androidstudio&perline=8" alt="Next.js, React, Tailwind CSS, Vite, Electron, Android Studio" /></td>
</tr>
<tr>
<td align="center"><b>Infra</b></td>
<td><img src="https://skillicons.dev/icons?i=docker,kubernetes,githubactions,vercel,linux&perline=8" alt="Docker, Kubernetes, GitHub Actions, Vercel, Linux" /></td>
</tr>
<tr>
<td align="center"><b>Security & HW</b></td>
<td><img src="https://skillicons.dev/icons?i=kali,arduino,raspberrypi&perline=8" alt="Kali Linux, Arduino, Raspberry Pi" />&nbsp;
<img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white" height="24" alt="Burp Suite" />
<img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white" height="24" alt="Wireshark" />
<img src="https://img.shields.io/badge/Nmap-0E83CD?style=flat-square" height="24" alt="Nmap" />
<img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" height="24" alt="ESP32" /></td>
</tr>
</table>

</div>

<br/>

## `$ ./methodology.sh`

```console
┌──(vitroyfix㉿kali)-[~/engagements]
└─$ ./methodology.sh --verbose

[01] OSINT     ▸ map the digital footprint
[02] RECON     ▸ enumerate ports, services, endpoints
[03] ASSESS    ▸ probe for CVEs, logic flaws, misconfigs, injection
[04] EXPLOIT   ▸ controlled, documented, proof-of-concept only
[05] REPORT    ▸ severity, reproduction steps, remediation
[06] HARDEN    ▸ verify the fix, retest, close the loop

[+] Security is not a feature — it's a discipline.
```

<br/>

## `$ git log --stats`

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=vitroyfix&show_icons=true&count_private=true&include_all_commits=true&rank_icon=percentile&hide_border=true&bg_color=0d1117&title_color=58A6FF&icon_color=58A6FF&text_color=c9d1d9" />
  <img height="170" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=vitroyfix&show_icons=true&count_private=true&include_all_commits=true&rank_icon=percentile&hide_border=true&title_color=1f6feb&icon_color=1f6feb" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=vitroyfix&layout=compact&langs_count=8&hide_border=true&bg_color=0d1117&title_color=58A6FF&text_color=c9d1d9" />
  <img height="170" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vitroyfix&layout=compact&langs_count=8&hide_border=true&title_color=1f6feb" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=vitroyfix&theme=github-dark-blue&hide_border=true&background=0d1117" />
  <img width="70%" alt="Contribution streak" src="https://streak-stats.demolab.com?user=vitroyfix&theme=default&hide_border=true" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vitroyfix/vitroyfix/output/github-snake-dark.svg" />
  <img width="100%" alt="Contribution snake" src="https://raw.githubusercontent.com/vitroyfix/vitroyfix/output/github-snake.svg" />
</picture>

</div>

<br/>

<div align="center">

<sub>Built in Nairobi · Shipping globally · <a href="https://github.com/vitroyfix?tab=repositories">see all repositories →</a></sub>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1f6feb,100:a371f7&height=110&section=footer" width="100%" alt="" />
