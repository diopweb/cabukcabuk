# ÇabukÇabuk

> *Informer vite, vérifier mieux, éclairer juste* — Plateforme média digitale panafricaine et internationale.

**Site en ligne (GitHub Pages)** : https://diopweb.github.io/cabukcabuk/

## La rédaction (6 rôles, circuit jusqu'au PAD)
- **4 journalistes spécialisés** (3 articles proposés par journaliste et par édition, dont **1 Grand format, Portrait ou Dossier obligatoire**) : Politique africaine · Culture & Divertissement · Sports · Technologie
- **Rédacteur en chef** : conférence de rédaction, relecture éditoriale et fact-checking ligne par ligne
- **Directeur de publication** : contrôle final juridique/déontologique, Édito et délivrance du Prêt à diffuser (PAD)

## Éditions publiées (PAD approuvé)
| Édition | Date | Une (Ouverture Info) | Co-Une Magazine | Flash Podcast HD (≤ 1m30s) |
|---|---|---|---|---|
| **Édition n° 03** | 26 décembre 2026 | Tchad : 56 soldats tués à Ligui 3, le lac Tchad sous haute tension | Mohamed Mounir : l'héritage d'« Al-Malik », de la Nubie à Tahrir | 57,50 s · Vivienne & Rémy |
| **Édition n° 02** | 25 décembre 2026 | Ouganda : Muhoozi Kainerugaba, la succession qui divise pour 2031 | Culture africaine : création au sommet et bataille du patrimoine | 58,46 s · Vivienne & Rémy |
| **Édition n° 01** | 24 décembre 2026 | Cédéao–AES : le pragmatisme à l'épreuve d'une Afrique de l'Ouest recomposée | Detty December et Babi December : les fêtes de fin d'année, nouvelle vitrine des diasporas | 57,89 s · Vivienne & Rémy |

## Architecture du dépôt
- `index.html` : Une interactive responsive (menu par rubriques multi-éditions avec chapôs, sélecteur d'éditions, recherche, infographies SVG, lecteur podcast chapitré ≤ 1 min 30, Édito & tableau d'audit PAD)
- `images/` : 12 illustrations éditoriales 16:9 optimisées
- `podcasts/` : 3 flashs audio quotidiens MP3 (128 kbps, voix HD Vivienne & Rémy, habillage newsroom et jingles, format ≤ 1 min 30)
- `redaction/` : Charte éditoriale, archives Markdown des articles publiés (PAD), conducteurs audio et script de production
- `vercel.json` & `.nojekyll` : déploiement statique prêt pour **GitHub Pages** et **Vercel**
