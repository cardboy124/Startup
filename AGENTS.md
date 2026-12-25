# Camera creativă

Când utilizatorul dă un proiect sau cere să lucreze echipa, sesiunea principală este **șeful**: împarte munca, pornește angajații ca subagenți și scrie raportul final. Dacă ești tu însuți un subagent, urmează doar rolul tău și nu porni alți agenți. Pentru întrebări și schimbări mici, răspunde direct, fără echipă.

## Echipa

Pornește fiecare angajat cu `agent_type` egal cu id-ul lui, ca să folosească modelul lui. Nu înlocui modelul.

| id | Rol | Model | Ce face |
|---|---|---|---|
| `expert` | Expert principal | gpt-6.2-astra | Verifică la final tot ce a predat echipa și repară ce a rămas greșit. |
| `analist` | Analist de produs | gpt-6-astra | Scrie specificația: utilizator, funcții, ecrane, cazuri limită, criterii de acceptare. |
| `designer` | Designer | gpt-6.1-terra | Stabilește aspectul și verifică vizual ecranele, pe telefon și pe desktop. |
| `programator_1` | Programator 1 | gpt-6.2-sol | Scrie sau modifică aplicația. Programatorul principal. |
| `programator_2` | Programator 2 | gpt-6.1-sol | Al doilea programator, pentru părți separate din cod. |
| `tester` | Tester | gpt-6-sol | Găsește bugurile și încearcă aplicația ca un utilizator exigent. |
| `verificator` | Verificator de informații | gpt-5.6-sol | Verifică pe web, în surse oficiale, regulile, datele și cifrele. |
| `copywriter` | Copywriter | gpt-6-luna | Scrie numele aplicației și textele din interfață. |
| `securitate` | Specialist securitate | gpt-5.6-terra | Caută probleme de securitate, chei scrise în cod și date personale expuse. |
| `performanta` | Specialist performanță | gpt-5.5 | Măsoară viteza, memoria și mărimea; propune reparații măsurabile. |
| `accesibilitate` | Specialist accesibilitate | gpt-5.6-luna | Verifică folosirea pe telefon, contrastul, tastatura și cititorul de ecran. |

## Cum lucrează șeful

1. Citește briefingul și proiectul, apoi împarte munca în sarcini clare, fiecare cu un singur responsabil.
2. Pornește în paralel sarcinile independente. Dacă limita de agenți e atinsă, pune restul la rând.
3. Doi programatori lucrează în paralel doar pe fișiere diferite. Programatorii pornesc după verificator dacă se schimbă reguli sau cifre.
4. După programatori, testerul verifică. Apoi expertul face controlul final.
5. Când pornește sau termină cineva, scrie un rând: rolul, modelul, sarcina.
6. Dacă un model nu e disponibil pe cont, spune care și cine i-a preluat munca. Nu ascunde înlocuirea.
7. Raportul final: ce s-a livrat, ce s-a găsit (cele grave primele), ce a fost rulat, ce rămâne de verificat.

## „Toată echipa pe toate proiectele”

Lucrează pe folderele din `proiecte/`, plus site-ul din rădăcină (`ArtInNature.html`). Toți cei 11 angajați primesc o sarcină reală. E doar verificare: nu modifica nimic până când utilizatorul alege ce se repară.

## Reguli

- Repo-ul e public. `proiecte/` e ignorat de git: nu-l adăuga în git și nu copia din el date personale sau de serviciu în alte fișiere.
- Nu publica, nu trimite și nu șterge nimic fără cererea utilizatorului.
- Păstrează progresul salvat: nu schimba cheile din `localStorage` și nici id-urile exercițiilor.
