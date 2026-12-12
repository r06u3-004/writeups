# Writeups

Bienvenue dans le dépôt **Writeups** de **R06U3 (ROGUE)** !

Ce dépôt centralise mes writeups de machines, challenges et rooms résolus sur différentes plateformes de cybersécurité. L'objectif est de documenter ma progression, de partager mes méthodologies et de servir de support de révision pour le pentesting et la sécurité offensive. 🛡️

>  Tous les flags et informations sensibles sont **redacted**. Ce contenu est uniquement à but éducatif.

## Structure du dépôt

```text
writeups/
│
├── README.md
├── CONTRIBUTING.md
├── LICENSE
│
├── PortSwigger-Academy/
│   ├── SQL-Injection/
│   ├── Cross-Site-Scripting/
│   ├── CSRF/
│   ├── XXE/
│   ├── SSRF/
│   ├── Authentication/
│   ├── Access-Control/
│   ├── Path-Traversal/
│   ├── File-Upload/
│   ├── OS-Command-Injection/
│   ├── Business-Logic/
│   ├── Information-Disclosure/
│   ├── API-Testing/
│   └── Other/
│
├── HTB/
│   ├── Machines/
│   │   ├── Linux/
│   │   ├── Windows/
│   │   └── Other/
│   ├── Challenges/
│   │   ├── Web/
│   │   ├── Pwn/
│   │   ├── Crypto/
│   │   ├── Forensics/
│   │   ├── Reversing/
│   │   ├── Misc/
│   │   └── Hardware/
│   ├── CTF/
│   └── Sherlocks/
│       ├── DFIR/
│       ├── Threat-Hunting/
│       ├── Malware-Analysis/
│       ├── Log-Analysis/
│       └── Other/
│
├── THM/
│   ├── Advent-of-Cyber/
│   ├── Rooms/
│   ├── Learning-Paths/
│   ├── SOC-Simulator/
│   └── Threat-Hunting-Simulator/
│
├── Hackviser/
│   ├── Web-Security/
│   ├── Network-Security/
│   ├── Linux/
│   ├── Windows/
│   └── Other/
│
├── BTLO/
│   ├── DFIR/
│   ├── Threat-Hunting/
│   ├── Malware-Analysis/
│   ├── Phishing/
│   ├── Network-Analysis/
│   ├── Log-Analysis/
│   └── Other/
│
├── CyberDefenders/
│   ├── DFIR/
│   ├── Threat-Hunting/
│   ├── Malware-Analysis/
│   ├── Network-Forensics/
│   ├── Memory-Forensics/
│   ├── Email-Forensics/
│   ├── Cloud-Forensics/
│   └── Other/
│
├── pwn.college/
│   ├── Program-Security/
│   ├── System-Security/
│   ├── Software-Exploitation/
│   ├── Cryptography/
│   ├── Reverse-Engineering/
│   └── Other/
│
├── CryptoHack/
│   ├── Introduction/
│   ├── Mathematics/
│   ├── Symmetric-Ciphers/
│   ├── Public-Key-Cryptography/
│   ├── RSA/
│   ├── Elliptic-Curves/
│   ├── Hash-Functions/
│   └── Other/
│
└── CTF/
    ├── 2025/
    │   └── CTF-NATIONAL-TOGO/
    ├── 2026/
    │   ├── ANCy-CTF/
    │   ├── Competition-02/
    │   └── Competition-03/
    ├── 2027/
    ├── ROPEmporium/
    └── Other/
```

## Plateformes couvertes

| Dossier | Plateforme | Contenu |
| --- | --- | --- |
| `PortSwigger-Academy/` | PortSwigger Web Security Academy | Labs web (injection, XSS, SSRF, etc.) |
| `HTB/` | Hack The Box | Machines, challenges, CTF et Sherlocks |
| `THM/` | TryHackMe | Rooms, paths, Advent of Cyber et simulations |
| `Hackviser/` | Hackviser | Web, réseau, Linux et Windows |
| `BTLO/` | Blue Team Labs Online | DFIR, threat hunting, phishing, etc. |
| `CyberDefenders/` | CyberDefenders | Forensic (DFIR, réseau, mémoire, cloud, etc.) |
| `pwn.college/` | pwn.college | Program security, exploitation, crypto, reversing |
| `CryptoHack/` | CryptoHack | Cryptographie (RSA, ECC, hash, etc.) |
| `CTF/` | Compétitions diverses | Writeups classés par année et événement |

## Writeups disponibles

### Hack The Box

- [Machines — Cap](HTB/Machines/Linux/Cap.md)
- [Machines — Chemistry](HTB/Machines/Linux/Chemistry.md)
- [Challenges Web — Flag Command](HTB/Challenges/Web/Flag-Command.md)
- [Challenges Reversing — SpookyPass](HTB/Challenges/Reversing/SpookyPass.md)
- [Challenges Reversing — BehindTheScenes](HTB/Challenges/Reversing/BehindTheScenes.md)
- [Challenges Pwn — Reg](HTB/Challenges/Pwn/Reg.md)
- [Challenges Pwn — Space Pirate: Going Deeper](HTB/Challenges/Pwn/Space-Pirate-Going-Deeper.md)

### TryHackMe

- [Rooms — Reversing ELF](THM/Rooms/Reversing_ELF_THM.md)

### CTF

- [ROPEmporium — ret2win](CTF/ROPEmporium/ret2win.md)
- [Index — PicoCTF](CTF/Other/PicoCTF.md)
- [Index — PatriotCTF 2025](CTF/Other/PatriotCTF-2025.md)
- [Index — NCTF 2025](CTF/2025/CTF-NATIONAL-TOGO/NCTF-2025.md)

## Conventions

- Chaque writeup est rédigé en **Markdown** (`.md`).
- Un sous-dossier par machine, challenge ou room lorsque plusieurs fichiers sont nécessaires.
- Les flags sont systématiquement remplacés par `REDACTED`.
- La méthodologie, les commandes et les captures d'écran sont privilégiées pour faciliter la révision.
- Les assets (images, scripts) sont stockés dans le dossier du writeup concerné.

## Contribuer

Les suggestions, corrections et améliorations sont les bienvenues.
Merci de consulter [CONTRIBUTING.md](CONTRIBUTING.md) avant d'ouvrir une issue ou une pull request.

## Licence

Ce projet est distribué sous licence **MIT**. Voir [LICENSE](LICENSE) pour plus de détails.

## Disclaimer

Ce dépôt est personnel et destiné exclusivement à un usage **éducatif** et à la préparation de certifications en sécurité offensive. Toute utilisation des techniques présentées sur des systèmes sans autorisation explicite est illégale et contraire à l'éthique.
