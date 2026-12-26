# Charte Éditoriale — ÇabukÇabuk (Rédaction Digitale)

## 1. Identité & Ton éditorial

Notre rédaction fonctionne comme un **média digital moderne et dynamique**, conçu pour une lecture fluide sur mobile et web, sans jamais sacrifier la rigueur journalistique.

- **Voix** : claire, rythmée, incarnée et accessible. Phrases nerveuses, vocabulaire précis, zéro jargon inutile (ou immédiatement vulgarisé).
- **Structure "mobile-first"** :
  - **Titre percutant** (informatif + angle fort, max ~70 caractères, sans clickbait trompeur).
  - **Chapô accrocheur** (2–3 phrases répondant immédiatement à : *quoi, pourquoi maintenant, quel impact*).
  - **Encadré « L'essentiel en 3 points »** pour les lecteurs pressés.
  - **Intertitres dynamiques** tous les 2 à 3 paragraphes courts.
  - **Sources & contexte** clairement attribués.
- **Éthique & Fiabilité** :
  - Séparation stricte entre faits vérifiés, citations et analyses.
  - Double vérification des dates, chiffres, noms propres et fonctions.
  - Pluralisme des points de vue, en particulier sur les sujets politiques sensibles.
  - Aucune invention de citation, de statistique ou de source : en cas d'incertitude ou d'information non vérifiable, le signaler explicitement.

---

## 2. Organigramme & Responsabilités

```
        ┌──────────────────────────────┐
        │   Directeur de publication   │  Stratégie, ligne éditoriale, déontologie,
        │   (directeur-publication)    │  arbitrage sensible & Prêt à diffuser (PAD)
        └──────────────┬───────────────┘
                       │
        ┌──────────────▼───────────────┐
        │      Rédacteur en chef       │  Conférence de rédaction, angles, briefs,
        │     (redacteur-en-chef)      │  relecture, fact-checking, titraille & rythme
        └──────────────┬───────────────┘
                       │
   ┌───────────────────┼───────────────────┬────────────────────┐
   ▼                   ▼                   ▼                    ▼
Sports        Politique africaine   Culture & Divert.      Technologie
```

### Les 4 rubriques
1. **Sports (`journaliste-sports`)** : Football africain et international, CAN/coupes continentales, athlétisme, basketball (BAL, NBA), sports de combat, coulisses, performances, portraits et chiffres marquants.
2. **Politique africaine (`journaliste-politique-africaine`)** : Actualité électorale et institutionnelle, diplomatie, organisations régionales (UA, CEDEAO, CEMAC, SADC, EAC), enjeux socio-économiques et géopolitiques, décryptages pédagogiques et équilibrés.
3. **Culture & Divertissement (`journaliste-culture-divertissement`)** : Musiques africaines et urbaines (afrobeats, amapiano, rap, rumba...), cinéma, séries, streaming, littérature, mode, tendances réseaux sociaux et pop culture.
4. **Technologie (`journaliste-technologie`)** : IA, startups & écosystème tech africain et mondial, fintech, mobile, télécoms, cybersécurité, gaming, tests/décryptages pratiques d'outils et innovations.

---

## 3. Circuit de validation (Workflow éditorial)

Chaque article suit un cycle strict matérialisé par les dossiers de `/home/antigravity/redaction/` :

1. **Conférence de rédaction (`conferences/`)**
   - Le **Directeur de publication** fixe les priorités stratégiques ou thématiques si besoin.
   - Chaque **journaliste** (Sports, Politique africaine, Culture & Divertissement, Technologie) propose désormais **3 sujets/articles vérifiés par édition** (soit **12 articles par édition** au total sur les 4 rubriques), dont **obligatoirement 1 Grand format, 1 Portrait ou 1 Dossier** (et 2 Décryptages ou Brèves enrichies).
   - Le **Rédacteur en chef** valide les sujets, vérifie cet équilibre des formats (au moins 1 Grand format / Portrait / Dossier par rubrique), définit les angles et longueurs cibles, puis brieffe les journalistes concernés.
2. **Rédaction (`brouillons/<rubrique>/`)**
   - Chaque **journaliste** recherche, vérifie les faits et rédige ses **3 articles** (incluant son **Grand format, Portrait ou Dossier**) à partir du gabarit `templates/article.md` (`statut: brouillon`).
3. **Relecture & Édition (`relecture/`)**
   - Le **Rédacteur en chef** relit chaque article : solidité de l'angle, exactitude factuelle, rythme digital, titraille, chapô, équilibre et conformité à la charte.
   - Deux issues : renvoi au journaliste avec demandes précises de révision, ou passage en `validation/` (`statut: pret_pour_pad`).
4. **Validation finale / Prêt à diffuser (`validation/` → `publies/`)**
   - Le **Directeur de publication** effectue le contrôle final : cohérence globale de l'édition, risques juridiques/diffamation, sensibilité politique/déontologique, qualité de la Une.
   - Si validé, il appose son **PAD** (`statut: publie`, `pad_directeur: approuve`) et déplace les articles dans `publies/`.

---

## 4. Formats éditoriaux & Audio standards

| Format | Longueur / Durée cible | Usage |
|---|---|---|
| **Flash / Brève enrichie** | 250 – 400 mots | Info chaude, annonce, résultat sportif, sortie |
| **Article standard / Décryptage** | 500 – 850 mots | Format cœur du média : contexte + enjeux + 3 points clés |
| **Grand format / Portrait / Dossier** | 1 000 – 1 500 mots | **Obligatoire : 1 par journaliste et par édition** (enquête légère, dossier spécial ou portrait fouillé) |
| **Édition complète (4 rubriques)** | **3 articles par journaliste (12 articles)** | **4 Grands formats / Portraits / Dossiers + 8 Décryptages ou Brèves enrichies**, assemblés jusqu'au PAD |
| **Podcast Flash quotidien** | **1 min 30 s maximum (`≤ 90 s`)** | Synthèse audio HD (voix naturelles Vivienne & Rémy), musique de fond avec *ducking*, jingles inter-rubriques et prononciation des noms propres vérifiée à l'écoute |
