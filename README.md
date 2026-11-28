# vighneshsadvilkar.com

Source code for my personal portfolio website, live at **[vighneshsadvilkar.com](https://vighneshsadvilkar.com)**.

Built as a lightweight, zero-dependency static site to showcase my background in cybersecurity and software engineering, selected projects, technical skills, and certifications.

## Overview

- **Zero-build static architecture** — Pure HTML, CSS, and vanilla JavaScript with no external frameworks or build step.
- **Featured projects** — Covers my work in LLM prompt-injection detection (with an interactive verdict demo and benchmark charts), transfer-learning intrusion detection, blockchain-based secure communication, phishing detection, and encrypted storage.
- **Clean short-URL routes** — Dedicated redirect endpoints for `/cv`, `/github`, and `/linkedin`.
- **Custom domain deployment** — Hosted via GitHub Pages with custom DNS configured through `CNAME`.

## Repository Structure

```text
.
├── index.html                        # Main portfolio page (HTML, CSS, JS)
├── CNAME                             # Custom domain configuration (vighneshsadvilkar.com)
├── assets/
│   └── Vighnesh_Sadvilkar_General_Professional_CV_2026.pdf  # Downloadable CV
├── cv/
│   └── index.html                    # Redirect for /cv
├── github/
│   └── index.html                    # Redirect for /github
└── linkedin/
    └── index.html                    # Redirect for /linkedin
```

## Local Preview

Since the site has no build dependencies, you can preview it locally using any static file server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Deployment

Pushes to the `main` branch are automatically published via **GitHub Pages** to `vighneshsadvilkar.com`.

## Contact

- **Website:** [vighneshsadvilkar.com](https://vighneshsadvilkar.com)
- **Email:** [vasadvilkar@gmail.com](mailto:vasadvilkar@gmail.com) / [vighneshsadvilkar3@gmail.com](mailto:vighneshsadvilkar3@gmail.com)
- **GitHub:** [github.com/ver1812](https://github.com/ver1812)
- **LinkedIn:** [linkedin.com/in/vighnesh-sadvilkar](https://linkedin.com/in/vighnesh-sadvilkar)

---

&copy; 2026 Vighnesh Sadvilkar
