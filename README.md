<div align="center">

# SubnetKit

**IPv4 subnetting, made visible. Calculate, split, plan and summarise, all in your browser.**

[**Live demo →**](https://shaim801.github.io/SubnetKit/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Vanilla JS](https://img.shields.io/badge/Vanilla_JS-F7DF1E?logo=javascript&logoColor=black)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

</div>

<img width="1440" height="900" alt="home" src="https://github.com/user-attachments/assets/e22d6b42-988c-4db9-b42f-eb1445c93ee5" />

## About

Most address plans look better on paper than in the router. Get the prefix boundary wrong and you get overlaps, wasted space and outages.

SubnetKit turns one address into a whole network: network, broadcast, usable hosts, masks and the binary behind them. Then it splits it, plans it and summarises it. One HTML file, no install, nothing sent anywhere.

## Features

- **Calculator:** network, broadcast, first and last usable host, total and usable counts, subnet and wildcard masks, address class and type, and a colour-coded binary view.
- **Splitter:** cut one network into equal smaller subnets and read every range in a single table.
- **VLSM planner:** give it the hosts each VLAN needs and it packs them largest-first so nothing overlaps.
- **Route summariser:** collapse many routes into the smallest single CIDR, and see exactly how many extra addresses it pulls in.
- **Edge cases handled:** `/31` point-to-point links (RFC 3021), `/32` host routes, `/0`, leading zeros, non-contiguous masks and overlapping networks, with clear error messages.
- **Verified:** 56 built-in self-tests run every time the calculator loads, and on demand from its footer.
- **Private by design:** all maths runs locally, no backend, no sign-up, no tracking.
- **Day and night theme:** your choice is remembered.
- **Made to feel good:** rolling-digit results, smooth page transitions, scroll animations and a mobile-friendly layout.

## How the maths works

```
total addresses = 2^(32 - prefix)
usable hosts    = total - 2          (network + broadcast)
                  /31 -> 2 usable    (RFC 3021)
                  /32 -> 1 usable    (host route)
network         = address AND mask
broadcast       = network + total - 1
wildcard        = NOT mask
```

All 32-bit arithmetic uses plain `Number` maths, so addresses above `2^31` are never turned into signed integers.

## How to use it

1. Open the site and press **Open calculator**.
2. Type an address with a prefix (`192.168.1.10/24`) or a dotted mask (`192.168.1.10/255.255.255.0`).
3. Or drag the **prefix slider** and watch everything update live.
4. Press **Copy report** to copy the result as plain text.
5. Open **Splitter**, enter a base network and a new prefix, then press **Split network**.
6. Open **VLSM planner**, add a name and host count per subnet, then press **Plan allocation**.
7. Open **Summariser**, paste your networks one per line, then press **Summarise**.

<img width="1440" height="900" alt="calculator" src="https://github.com/user-attachments/assets/6809f9b3-49b4-4ab1-8a0b-40af91e9573d" />


## Tech

- Plain **HTML, CSS and JavaScript** in a single file, no frameworks and no libraries
- A pure JavaScript subnetting engine with no DOM access, so it can be reused on its own
- **View Transitions API** for the day/night theme switch (with a fallback)
- `localStorage` to remember the theme
- Respects `prefers-reduced-motion`

## Project structure

```
.
├── index.html      # home page, calculator, engine and styles
├── screenshots/    # images used in this README
├── README.md
└── LICENSE
```

## Author

Made by [@shaim801](https://github.com/shaim801). If SubnetKit saved you from counting bits by hand, a ⭐ is appreciated.

## License

Released under the [MIT License](LICENSE).
