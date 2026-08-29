# fast-mbps

A minimal internet speed test in a single HTML file — no build, no dependencies.

**Live:** https://aljucodes.github.io/fast-mbps/

- Measures download throughput in **MB/s** using parallel streams over a fixed window
- Excludes a warm-up window so TCP/QUIC ramp-up doesn't drag the number down
- Optional latency (min RTT of 6 probes) and upload measurement
- Automatic failover: Cloudflare → jsDelivr if the primary is rate-limited or unreachable
- Light/dark via `prefers-color-scheme`

Everything lives in `index.html`.
