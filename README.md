# Jio WiFi Doctor Pro

A premium dark-mode, installable PWA starter for JioFiber diagnostics.

## Included
- Browser-based download/upload throughput test using Cloudflare's public speed-test endpoints
- Latency and jitter sampling
- Internet reachability and basic DNS reachability status
- Local test history for the current page session
- Guided JioFiber troubleshooting, router/security checklists and report copy
- Service worker and installable web-app manifest

## Important platform limitations
This app does **not** silently change router settings. iOS Safari/PWAs cannot scan nearby Wi-Fi channels, read Wi-Fi RSSI, enumerate LAN devices, change the Wi-Fi channel, restart the JioFiber router, or alter DNS/router firmware. Those require native OS privileges or an authenticated router interface. The app clearly provides guided checks rather than pretending to perform unsupported repairs.

## Run locally
Serve this folder over HTTP (service workers require HTTPS or localhost):
- Python: `python -m http.server 8000`
- Open `http://localhost:8000`

## Deploy free
Upload the folder to a static host such as GitHub Pages, Cloudflare Pages or Netlify. For GitHub Pages, enable Pages for the repository's main branch and root folder.

## Install on iPhone
1. Open the deployed HTTPS URL in Safari.
2. Tap Share → Add to Home Screen.
3. Enable "Open as Web App" if shown, then tap Add.

## Test methodology
- Latency: five sequential HTTPS requests; jitter is the mean absolute difference between adjacent samples.
- Download: 8 MB public test payload.
- Upload: 2 MB payload to a public test endpoint.
- Results vary with server distance, browser limits, mobile thermal state, concurrent traffic and the speed-test provider. Use repeated tests and compare with an Ethernet baseline before diagnosing an ISP fault.

## Privacy
No account, analytics SDK, or application backend is included. Measurements are held in page memory only and test traffic goes to Cloudflare's public endpoints. The DNS diagnostic link opens Cloudflare's own diagnostic page.
