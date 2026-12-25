# Abhinav Kumar

Cybersecurity & Systems Engineer completing B.Tech CSE (Cybersecurity) at Quantum University, Roorkee. Focusing on Linux kernel/eBPF hardening, ML threat classification, SOC automation, and AppSec-first full-stack engineering. Part-time AI & Python Instructor at [SCEF](https://scef.in/).

[Portfolio](https://abhinav-cyber-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/abhinav-kumar-sec/) · [Email](mailto:abhinavkrai0@gmail.com)

---

### Selected Projects

- **[ArxOS](https://github.com/hashtagger01/arxos)** — Security-hardened Alpine `x86_64` Linux distribution enforcing KSPP kernel config, `sysctl` lockdown, 4 AppArmor profiles (`firefox`, `nmap`, `zenmap`, default), an eBPF syscall monitor (`execve`, `connect`, sensitive `openat`), `security_audit.sh`, and a Unix-socket local AI daemon.
- **[PhishLens](https://github.com/hashtagger01/phishlens)** — Static SSRF-safe phishing URL classifier combining character TF-IDF with 17 lexical features (Shannon domain entropy, punycode `xn--`, IP literals, Levenshtein brand typosquatting) behind a hardened FastAPI API (`158`-URL baseline, `ROC-AUC 1.0`, `3/3` pytest suites).
- **[SOC Log & Threat Analyzer](https://github.com/hashtagger01/soc-log-analyzer)** — Zero-dependency Python triage CLI running 13 MITRE ATT&CK detectors across SSH auth bursts, HTTP SQLi/XSS/traversal probes, and ArxOS eBPF telemetry with JSON/Markdown reports (`7/7` unit tests passing).
- **[TriageBoard](https://github.com/hashtagger01/triageboard) ([Live Demo](https://triageboard-alpha.vercel.app/))** — Full-stack Next.js 16 and TypeScript remediation workspace ingesting `soc-log-analyzer` JSON reports with strict CSP headers, schema validation, immutable audit trails, and CSV formula-injection escaping (`4/4` unit tests).
- **[Hardened Security Portfolio](https://github.com/hashtagger01/abhinav-cyber-portfolio)** — Next.js 16 + TypeScript portfolio configured with strict CSP (`frame-ancestors 'none'`, `object-src 'none'`), HSTS preload, `Permissions-Policy`, semantic `/projects/[slug]` routes, `ProfilePage` JSON-LD, and tailored single-page resumes.
- **[India Property Intelligence](https://github.com/hashtagger01/india-property-intelligence)** — Full-stack FastAPI, Leaflet.js, and ML valuation app evaluated across `10,376` housing records (Random Forest `R² 0.6946`, MAE `₹32.35L`) with SHA-256 model manifests and rate-limited Nominatim reverse geocoding.
- **[3D Hand-Gesture Controller](https://github.com/hashtagger01/scef)** — Real-time MediaPipe + OpenCV + NumPy 3D wireframe controller built for live classroom computer-vision demonstrations.

---

### Technical Stack

- **Security & Linux:** Alpine/Ubuntu Linux, AppArmor MAC, eBPF (`libbpf`), `sysctl` Hardening, SOC Triage, Wireshark, Splunk, VAPT, Nmap, Burp Suite, OWASP Top 10, MITRE ATT&CK
- **Web & AI/ML:** Next.js 16, React 19, TypeScript, FastAPI, scikit-learn, XGBoost, NumPy, Pandas, OpenCV, MediaPipe
- **Languages & Tools:** Python, C, C++, Bash, SQL, Docker, Docker Compose, Git
