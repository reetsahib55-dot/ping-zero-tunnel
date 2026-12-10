# NETPULSE ZERO — Direct Backbone Gaming Tunnel (Prank Template)

A lightweight, zero-dependency HTML/CSS/JS prank webpage disguised as an enterprise UDP Gaming Tunnel & BGP Anycast Ping Optimizer. It measures the visitor's actual live browser latency and jitter to look convincing before triggering a fullscreen local Rickroll video upon activating a zero-ping route.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

---

## Live Demo

- **Netlify:** [https://ping-zero-tunnel.netlify.app](https://ping-zero-tunnel.netlify.app)

---

## Features

- **Real Browser Latency Telemetry:**
  - **Live HTTP RTT Probe:** Uses `performance.now()` and `fetch()` requests to measure the visitor's actual round-trip ping on load.
  - **Jitter & Packet Loss Metrics:** Calculates real variance across multiple sample probes to flag "sub-optimal ISP hops."
- **Selectable Fiber Relay Nodes:** Interactive node cards (`Mumbai-IXP Tier-1`, `Singapore-SG1 Edge`, `Frankfurt-DE Core`) that dynamically update projected tunnel ping and console logs.
- **Simulated BGP Handshake:** Live terminal logs and a 1.6-second routing bypass animation before triggering the fullscreen video.
- **Self-Hosted Video Playback:** Uses a local `rickroll.mp4` file for instant, ad-free playback with full audio on user click.

---

## Project Structure

```text
ping-zero-tunnel/
├── index.html      # Complete UI, live browser RTT scanner, and terminal animation
└── rickroll.mp4    # Local video triggered after simulated tunnel activation

## Deployment

### GitHub Pages
1. Upload `index.html` and `rickroll.mp4` to your `main` branch.
2. Open **Settings > Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, pick `main` (`/root`), and click **Save**.

### Netlify Drop
1. Visit [https://netlify.com](https://netlify.com).
2. Drag and drop your `cloud-gpu-boost` folder onto the upload area.

---

## Disclaimer

This project is a harmless parody created strictly for entertainment and educational purposes. It does not modify system hardware, drivers, or registry settings.

---

## License

This project is open source and available under the [MIT License](LICENSE).
