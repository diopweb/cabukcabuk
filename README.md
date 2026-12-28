# ÇabukÇabuk

> *Informer vite, vérifier mieux, éclairer juste* — Plateforme média digitale panafricaine et internationale.

**Site en ligne (GitHub Pages)** : https://diopweb.github.io/cabukcabuk/

## La rédaction (6 rôles, circuit jusqu'au PAD)
- **4 journalistes spécialisés** (3 articles proposés par journaliste et par édition, dont **1 Grand format, Portrait ou Dossier obligatoire**) : Politique africaine · Culture & Divertissement · Sports · Technologie
- **Rédacteur en chef** : conférence de rédaction, relecture éditoriale et fact-checking ligne par ligne
- **Directeur de publication** : contrôle final juridique/déontologique, Édito et délivrance du Prêt à diffuser (PAD)

## Éditions publiées (PAD approuvé)
| Édition | Date | Volume | Une (Ouverture Info) | Co-Une Magazine | Flash Podcast HD (≤ 1m30s) |
|---|---|---|---|---|---|
| **Édition n° 06** | 28 décembre 2026 (Matin) | **12 articles** (4 longs formats) | Soudan–Éthiopie : Gallabat fermé, la crise portée devant l'ONU *(Dossier)* | Football féminin : 2026, l'année des sacres historiques africains *(Dossier)* | **86,30 s** · Vivienne & Rémy (+0 %) |
| **Édition n° 05** | 27 décembre 2026 (Soir) | **12 articles** (4 longs formats) | Yaoundé : 21 morts dans une bousculade avant un concert de Tiakola *(Décryptage)* | Boxing Day : le week-end contrasté des joueurs africains en Europe *(Dossier)* | **87,96 s** · Vivienne & Rémy (+0 %) |
| **Édition n° 04** | 27 décembre 2026 (Matin) | **12 articles** (4 longs formats) | Afrique 2026 : urnes, ruptures et recompositions politiques *(Dossier)* | WeLovEya 2026 : Cotonou capitale afro-urbaine et modèle social *(Grand format)* | **87,86 s** · Vivienne & Rémy |
| **Édition n° 03** | 26 décembre 2026 | 4 articles | Tchad : 56 soldats tués à Ligui 3, le lac Tchad sous haute tension | Mohamed Mounir : l'héritage d'« Al-Malik », de la Nubie à Tahrir | 57,50 s · Vivienne & Rémy |
| **Édition n° 02** | 25 décembre 2026 | 4 articles | Ouganda : Muhoozi Kainerugaba, la succession qui divise pour 2031 | Culture africaine : création au sommet et bataille du patrimoine | 58,46 s · Vivienne & Rémy |
| **Édition n° 01** | 24 décembre 2026 | 4 articles | Cédéao–AES : le pragmatisme à l'épreuve d'une Afrique de l'Ouest recomposée | Detty December et Babi December : les fêtes de fin d'année, nouvelle vitrine des diasporas | 57,89 s · Vivienne & Rémy |

## Architecture du dépôt
- `index.html` : Une interactive responsive (menu par rubriques multi-éditions avec chapôs, sélecteur 6 éditions / 48 articles, recherche globale, infographies SVG, lecteur podcast chapitré ≤ 1 min 30, Édito & tableau d'audit PAD)
- `images/` : 48 illustrations éditoriales 16:9 optimisées
- `podcasts/` : 6 flashs audio quotidiens MP3 (128 kbps, voix HD Vivienne & Rémy, habillage newsroom et jingles, format ≤ 1 min 30)
- `redaction/` : Charte éditoriale, archives Markdown des articles publiés (PAD), conducteurs audio et script de production
- `vercel.json` & `.nojekyll` : déploiement statique prêt pour **GitHub Pages** et **Vercel**
