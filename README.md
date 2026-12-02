# IPv6 Trainer

An interactive website for people who grew up on IPv4 and want IPv6 to feel just as natural.

Open `index.html` in a browser. There's no build step and nothing to install.

| Section | What you do |
|---|---|
| **Explorer** | Type any address and see it as 32 hex digits, with the network/host split you can drag. Also shows the type, compressed and full forms, range, solicited-node and reverse DNS. |
| **Learn** | IPv4 → IPv6 cheat sheet, the 4 rules for reading addresses, common prefix sizes, Windows/Linux commands. |
| **Drill** | Endless practice with instant feedback across 10 skills: expand, compress, address type, network, subnet math, hex↔binary, IPv4→IPv6, valid/invalid, EUI-64, solicited-node. |
| **Subnets** | Split a /48 (or any prefix) and see which hex digits become the subnet number. |
| **SLAAC lab** | Step by step: MAC → EUI-64 → link-local + global address. |
| **NDP sim** | Animated packets from plug-in to first ping: DAD, RS, RA, NS/NA, echo. |
| **Test** | 20 random questions, scored at the end with a review. 80% passes. |

Progress is saved in your browser only (localStorage).

## Host it on GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → `main` / `(root)`.
