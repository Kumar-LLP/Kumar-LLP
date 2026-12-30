![Harsh Kumar Jha — Computer engineering, networks and security in Pokhara, Nepal](./horizon.svg)

## What happens when a router stays silent?

A packet can reach its destination even when a router along the way never replies. In [NetScope](https://github.com/Kumar-LLP/NetScope), I mark that hop as **no reply** and keep tracing. That way, you can see the gap and still follow the route.

I’m **Harsh**, a Computer Engineering student at **IOE Paschimanchal Campus** in Pokhara. I like building tools that make it easier to understand what a computer is doing, from tracing packets to turning a finger movement into handwriting.

**I also publish as [@Pixel-Collector](https://github.com/Pixel-Collector).** Both accounts are mine. [@Kumar-LLP](https://github.com/Kumar-LLP) is my main account.

## Pick a project

| If you’re curious about… | Start here |
| --- | --- |
| **What’s happening on my home network?** | [**NetScope**](https://github.com/Kumar-LLP/NetScope) · Follow network routes and explore live diagnostics with FastAPI and React. |
| **How does traffic turn into an alert?** | [**NIDS Sentinel**](https://github.com/Kumar-LLP/nids-sentinel) · Explore a Docker lab with Suricata and 30 custom detection rules mapped to MITRE ATT&CK. |
| **Can I give someone just one download?** | [**VaultShare**](https://github.com/Kumar-LLP/vaultshare-secure-file-sharing) · Share encrypted files with expiring links, email codes and download limits. |
| **Can a touchpad double as a notebook?** | [**TouchWrite**](https://github.com/Kumar-LLP/TouchWrite) · Write with one finger on a Windows laptop touchpad. I’m still refining how the app separates strokes. |

## A small detail that mattered

A VaultShare download once looked like gibberish after decryption. The bytes matched the original PDF exactly. The clue was the filename.

`report.pdf (2).enc` → `report.pdf (2)` → **`report (2).pdf`**

Moving the duplicate counter before the extension let Windows recognize the document again. [See the fix and its tests](https://github.com/Kumar-LLP/vaultshare-secure-file-sharing/commit/0e6f8fe).

---

**Let’s build together.** I’m interested in cybersecurity collaborations and internships. [Connect on LinkedIn](https://www.linkedin.com/in/harsh-kumar-jha-83188a3a1/) or open an issue on a project you’ve tried.
