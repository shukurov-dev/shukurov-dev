![Rustam Shukurov](./header.svg)

[🇺🇿 O‘zbekcha](https://github.com/shukurov-dev) · **🇬🇧 English**

## Network administration & IT support

I troubleshoot network connections, configure Windows PCs and automate routine tasks. During my internships, I worked on network connectivity at **Uztelecom** and software issues at **IT TIME AKADEMIYA**.

### Internships

| Organization and dates | My responsibilities |
| --- | --- |
| **IT TIME AKADEMIYA** · Tashkent<br>February–April 2026 | As an IT intern, I configured computers and diagnosed software issues. |
| **Uztelecom** · Samarkand<br>July–August 2025 | As a network administration intern, I helped configure the network and diagnose connectivity issues. |

### Troubleshooting example · Windows networking

**A PC connects to Wi-Fi but cannot open websites.** I start by checking whether other devices on the same network are affected.

<details>
<summary>How I narrow down the cause</summary>

1. I run `ipconfig /all` and check the active adapter’s IPv4 address, subnet mask, default gateway and DNS servers.
2. If a DHCP client has a self-assigned `169.254.x.x` address, I check whether it can reach the DHCP server and request a new lease with `ipconfig /renew`.
3. With a valid configuration, I test the gateway and an external IP address separately. A failed ping alone is inconclusive because some devices block ICMP.
4. If the external IP responds, I run `nslookup example.com` to check DNS resolution. After fixing the issue, I reopen the original website to verify the result.

</details>

### Project · Telegram video bot

I built a **JavaScript** bot that sends users a video when they enter its code. I deployed it on **Cloudflare Workers** and used **Workers KV** to map codes to Telegram video IDs. I also added limits on repeated incorrect entries and a broadcast feature for administrators.

### Technical skills

- **Networking** — IP addressing, router and switch configuration, Wireshark
- **Programming** — Dart, Flutter, JavaScript, Python, C++, C#
- **Databases** — MySQL, PostgreSQL
- **Version control** — Git, GitHub
- **Multimedia and design** — Unity, Figma

### Education

**Tashkent University of Information Technologies named after Muhammad al-Khwarizmi**  
Faculty of Computer Engineering, Multimedia Technologies · Bachelor’s degree · 2022–2026

Network Administration course · April 2025
