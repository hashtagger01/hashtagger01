# Abhinav Kumar

Cybersecurity & Systems Developer completing B.Tech CSE (Cybersecurity) at Quantum University, Roorkee. Focusing on Linux kernel/eBPF hardening, ML threat classification, SOC automation, and AppSec-first full-stack web engineering. Part-time AI & Python Instructor at [SCEF](https://scef.in/).

[Portfolio](https://abhinav-cyber-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/abhinav-kumar-linkdin/) · [Email](mailto:abhinavkrai0@gmail.com)

---

### Selected Projects

- **[ArxOS](https://github.com/hashtagger01/arxos)** — Security-hardened Alpine-based `x86_64` Linux distribution featuring KSPP kernel config, `sysctl` lockdown, AppArmor profiles (`firefox`, `nmap`, `zenmap`, daemon default), an eBPF syscall monitor (`execve`, `connect`, sensitive `openat`), post-boot `security_audit.sh`, and a Unix-socket local AI daemon.
- **[PhishLens](https://github.com/hashtagger01/phishlens)** — Static SSRF-safe phishing URL classifier combining character TF-IDF with Shannon domain entropy, punycode (`xn--`), IP literals, and Levenshtein brand-typosquatting features behind a hardened FastAPI scanner API and web UI.
- **[SOC Log & Threat Analyzer](https://github.com/hashtagger01/soc-log-analyzer)** — Zero-dependency Python triage CLI detecting SSH brute-force/compromise chains, HTTP SQLi/XSS/traversal probes, and ArxOS eBPF syscall anomalies with MITRE ATT&CK mapping and JSON/Markdown exports.
- **[TriageBoard](https://github.com/hashtagger01/triageboard)** — Full-stack Next.js 16 and TypeScript remediation workspace ingesting `soc-log-analyzer` JSON reports with strict CSP headers, schema validation, audit trails, and CSV formula-injection escaping.
- **[Hardened Security Portfolio](https://github.com/hashtagger01/abhinav-cyber-portfolio)** — Next.js + TypeScript portfolio configured with strict Content Security Policy (`frame-ancestors 'none'`, `object-src 'none'`), HSTS preload, `Permissions-Policy`, and role-specific resumes.
- **[India Property Intelligence](https://github.com/hashtagger01/india-property-intelligence)** — Full-stack FastAPI, Leaflet.js, and XGBoost property price estimator with security middleware and rate-limited Nominatim reverse geocoding.
- **[3D Hand-Gesture Controller](https://github.com/hashtagger01/scef)** — Real-time MediaPipe + OpenCV + NumPy 3D wireframe controller built for live classroom computer-vision demonstrations.

---

### Technical Stack

- **Security & Linux:** Alpine/Ubuntu Linux, AppArmor MAC, eBPF (`libbpf`), `sysctl` Hardening, SOC Triage, VAPT, Nmap, Wireshark, Burp Suite, Metasploit
- **Web & AI/ML:** Next.js 16, React 19, TypeScript, FastAPI, scikit-learn, XGBoost, NumPy, Pandas, OpenCV, MediaPipe
- **Languages & Tools:** Python, C, C++, Bash, SQL, Docker, Docker Compose, Git
