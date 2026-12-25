# Camera creativă în Codex

Un șef și 11 angajați, fiecare pe alt model: toate cele 12 modele din lista standard Codex (versiunea 0.180.0).

## Pornire

1. Instalează Codex, versiunea 0.180.0 sau mai nouă: `npm install -g @openai/codex`
2. Autentifică-te: `codex login`
3. Pune proiectele de verificat în `proiecte/`, câte un folder pentru fiecare. Folderul nu ajunge pe GitHub.
4. Deschide un terminal în acest folder și scrie `codex`. Când întreabă, acceptă folderul ca fiind de încredere; altfel echipa nu se încarcă.
5. Scrie: **Toată echipa pe toate proiectele.**

Echipa lucrează pe rând, câțiva odată. Fiecare angajat consumă din limita contului tău OpenAI, iar unele modele pot lipsi, în funcție de abonament.

## Schimbări

- Modelul unui angajat: linia `model` din `.codex/agents/<nume>.toml`
- Modelul șefului și câți lucrează deodată: `.codex/config.toml`
- Regulile echipei: `AGENTS.md`

Camera 3D rămâne pagina din Claude. În Codex, echipa lucrează în terminal sau în aplicație.
