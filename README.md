# 🛰️ Sniff - n - Snort

**An interactive, single-page reference for networking fundamentals and cybersecurity — built for students, instructors, and anyone studying for Network+, Security+, or a CTF.**

🔗 **[Live demo](#)** *(enable GitHub Pages — instructions below — then paste the link here)*

![theme](https://img.shields.io/badge/theme-dark%20%2F%20neon-7c3aed) ![status](https://img.shields.io/badge/status-active-00d9ff) ![license](https://img.shields.io/badge/license-MIT-00e5a0)

---

## What's inside

This isn't a slide deck — it's a working tool. Everything lives in **one self-contained `index.html`** file (no build step, no dependencies to install) and includes:

| Section | What it covers |
|---|---|
| 🧱 **OSI Model** | All 7 layers, click-to-expand, with mnemonics, real protocols, and the attack each layer is known for |
| 🪜 **TCP/IP Stack** | Side-by-side mapping of the academic OSI model to the 4-layer model the internet actually runs on |
| 🌐 **IP Addressing** | RFC 1918 private ranges, CIDR cheat table, IPv6 essentials |
| 🔌 **Port Recon Console** | A searchable, filterable database of 45+ ports — protocol, purpose, and a color-coded **risk level** for each |
| 🛡️ **Protocol Deep-Dives** | 12 cards covering HTTP/S, DNS, SSH, SMB, RDP, SNMP, LDAP, and more — what they do *and* how they get abused |
| ⚖️ **CIA Triad** | Confidentiality, Integrity, Availability — the three properties every control maps back to |
| 🎯 **Common Attacks** | ARP spoofing, SYN floods, DNS poisoning, amplification DDoS, pass-the-hash, and more, each tied to the ports/layers involved |
| ✅ **Blue Team Checklist** | A clickable hardening checklist for labs and real perimeters |
| 🖨️ **Quick Cheat Grid** | The 20 ports worth memorizing cold, printable at a glance |

The **Port Recon Console** is the centerpiece: type a port number, a service name, or a keyword (try `database`, `cleartext`, or `3389`) and it filters live — built to mirror how you'd actually triage a port scan.

---

## Why this exists

Most "cheat sheets" are static walls of text. This one is meant to be **used while you study**: search instead of `Ctrl+F`, click to expand instead of scroll past, and a risk rating on every port so the *why it matters* is never separated from the *what it is*.

Built and maintained for classroom use — instructors are welcome to fork it for their own course, students are welcome to fork it for their own notes.

---

## Getting started

### Just want to view it?
Open `index.html` in any browser. That's the whole app — no server, no `npm install`.

### Host it for free with GitHub Pages
1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, select the `main` branch and `/ (root)` folder.
4. Save — your live link will appear at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

### Run it locally with a dev server (optional)
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
python3 -m http.server 8000
# then open http://localhost:8000
```

---

## Customizing for your own class or notes

Everything is plain HTML/CSS/JS in a single file — no framework, no build pipeline.

- **Color theme** — all colors are CSS custom properties at the top of the `<style>` block (`:root { --violet, --cyan, --magenta, ... }`). Change the values once and the whole page updates.
- **Port database** — edit the `portData` array in the `<script>` block. Each entry is `{port, proto, svc, desc, risk}` — `risk` accepts `critical`, `high`, `medium`, or `low`.
- **Protocol cards / attacks / checklist** — same pattern: each section is driven by a small JS array (`protoCards`, `attacks`, `checks`) that's easy to extend without touching the layout code.
- **Sections** — add a new `<section id="...">` in the HTML and a matching link in the sidebar `<ul class="navlist">` to extend the manual (e.g. a wireless security or cryptography module).

---

## Contributing

Found an outdated port, a missing protocol, or want to add a new module (wireless security, cryptography basics, incident response)? PRs and issues are welcome — this is meant to grow as a community reference.

---

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, teach with it.

---

*Built for the next generation of defenders. Stay curious, patch your boxes, and never expose port 23 to the internet.*
