# internet-speed-meter-Brooks-project
Internet Speed Meter is a lightweight, single-file web app that tests your connection right in your browser. It measures latency, jitter, download speed, upload speed and peak bandwidth using Cloudflare's public speed endpoints, shows live results on an animated gauge, and keeps a session history of every test. No installs or dependencies required.
from pathlib import Path

readme = r'''<div align="center">

# 🟢 NET//PULSE

### `NETWORK PERFORMANCE SYSTEM`

**A sleek, neon-inspired internet speed tester built with HTML, CSS and JavaScript.**

<br>

![NET PULSE](https://img.shields.io/badge/NET%2F%2FPULSE-v2.0-39ff78?style=for-the-badge&labelColor=050706)
![HTML](https://img.shields.io/badge/HTML5-050706?style=for-the-badge&logo=html5&logoColor=39ff78)
![CSS](https://img.shields.io/badge/CSS3-050706?style=for-the-badge&logo=css3&logoColor=39ff78)
![JavaScript](https://img.shields.io/badge/JavaScript-050706?style=for-the-badge&logo=javascript&logoColor=ff334f)

<br>

**Black UI · Neon Green · Red Accents · Live Speed Gauge**

</div>

---

## ⚡ Overview

**NET//PULSE** is a browser-based internet speed testing tool that measures your connection performance using Cloudflare's public speed test endpoints.

It features a dark cyber-inspired interface, a live animated speed gauge, clear network metrics, and a session history table — all inside a single HTML file.

## 🖥️ Interface

| Feature | Description |
|:--|:--|
| 🟢 Live Speed Gauge | Displays the current measured speed in Mbps |
| ⚡ Download Test | Measures download throughput |
| 🔴 Upload Test | Measures upload throughput |
| ◉ Latency | Measures response time in milliseconds |
| 📡 Jitter | Estimates variation in latency |
| 📊 Peak Bandwidth | Displays peak download bandwidth in MB/s |
| 💾 Data Consumed | Shows approximate data transferred during the test |
| 🕘 Session History | Keeps completed test results during the current page session |

## 🎨 Design Language

<div align="center">

| `#050706` | `#39FF78` | `#FF334F` | `#82938A` |
|:---:|:---:|:---:|:---:|
| **Black** | **Neon Green** | **Signal Red** | **Muted Gray** |

*Dark cyber aesthetic with glowing green and red performance indicators.*

</div>

## 🚀 Getting Started

No installation, framework, or build process required.

1. Download or clone this project.
2. Open `net-pulse-speed-test.html` in Chrome, Edge, or another modern browser.
3. Make sure you have an active internet connection.
4. Click **START TEST**.
5. Wait for the latency, download, and upload tests to finish.

## 🧰 Built With

- **HTML5** — page structure
- **CSS3** — responsive dark interface, effects and gauge styling
- **Vanilla JavaScript** — speed test logic and live updates
- **Cloudflare Speed Test API** — public test endpoints

## 📁 Project Structure

```text
NET-PULSE/
│
├── net-pulse-speed-test.html
└── README.md
```

## 📡 How It Works

1. **Latency:** Sends small requests to estimate response time. The first request is used to warm up the connection.
2. **Download:** Fetches data through multiple concurrent streams and calculates the average throughput.
3. **Upload:** Sends test data and estimates upload throughput from the transferred bytes.
4. **Results:** Displays the measurements and adds the completed test to the session history.

## ⚠️ Notes

- Results can vary depending on your ISP, Wi-Fi signal, device, browser, VPN, and network congestion.
- Tests use Cloudflare's public endpoints, so results represent the connection path to the selected Cloudflare server — not necessarily the maximum speed your ISP advertises.
- A speed test transfers real data and may consume several megabytes or more.
- Session history is temporary and is cleared when the page is reloaded.
- This project is a lightweight browser-based tool, not an official Cloudflare product.

## 🔮 Possible Future Improvements

- [ ] Save test history using local storage
- [ ] Export results as CSV
- [ ] Add a connection quality indicator
- [ ] Add a test progress indicator and cancel control
- [ ] Show the selected test server and location
- [ ] Add comparison charts for previous tests

---

<div align="center">

### `MEASURE YOUR CONNECTION. KNOW YOUR SPEED.`

**NET//PULSE v2.0**

<sub>Built for the web · Powered by Cloudflare's public speed endpoints</sub>

</div>
'''
path = Path("/mnt/data/README.md")
path.write_text(readme, encoding="utf-8")
print(f"Created: {path} ({path.stat().st_size} bytes)")

