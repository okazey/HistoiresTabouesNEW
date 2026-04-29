# HISTOIRES TABOUES — Pipeline de Production YouTube

## Vue d'ensemble

Ce dossier contient le pipeline de production complet pour la chaîne YouTube **HISTOIRES TABOUES**.
Il couvre **26 vidéos** planifiées sur **90 jours** (du 2 mai au 28 juillet 2026).

**Rythme de publication :**
- **Mardi à 23h30** — Vidéo principale
- **Samedi à 23h30** — Vidéo complémentaire

---

## Structure du pipeline

```
Histoires_Taboues_Production/
├── README.md                  ← Ce fichier
├── suivi_production.md        ← Suivi avec checkboxes par vidéo
├── 01_Recherche/              ← Dossiers vides (référence catégorie)
├── 02_Scripts/                ← Dossiers vides (référence catégorie)
├── 03_Prompts_Midjourney/     ← Dossiers vides (référence catégorie)
├── 04_Thumbnails/             ← Dossiers vides (stockage miniatures)
├── 05_Metadata/               ← Dossiers vides (référence catégorie)
├── 06_Publication/            ← Dossiers vides (planning publication)
└── Video_01/ à Video_26/      ← Dossiers de production par vidéo
    ├── recherche.md           ← Dossier de recherche historique
    ├── script_tts.txt         ← Script narratif (ElevenLabs TTS)
    ├── prompts_midjourney.txt ← 30 prompts MidJourney par vidéo
    └── metadata.txt           ← Titre, description, tags YouTube
```

---

## Liste des 26 vidéos

| # | Date | Titre |
|---|------|-------|
| 01 | Sam 2 mai 2026 | Les survivants de Thiaroye : pourquoi ils ont été réduits au silence |
| 02 | Mar 5 mai 2026 | Thiaroye 1944 : Ce qui s'est vraiment passé |
| 03 | Sam 9 mai 2026 | La capture de Samory Touré : la trahison qui a changé l'histoire |
| 04 | Mar 12 mai 2026 | Samory Touré : pourquoi la France a décidé de le détruire |
| 05 | Sam 16 mai 2026 | Sétif 1945 : combien de morts ont vraiment été cachés |
| 06 | Mar 19 mai 2026 | Le massacre de Sétif : l'Algérie que la France ne veut pas raconter |
| 07 | Sam 23 mai 2026 | Cameroun : la guerre secrète que personne n'enseigne |
| 08 | Mar 26 mai 2026 | Ruben Um Nyobè : l'homme que la France a fait disparaître |
| 09 | Sam 30 mai 2026 | Qui a vraiment tué Thomas Sankara |
| 10 | Mar 2 juin 2026 | Thomas Sankara : pourquoi il dérangeait le monde |
| 11 | Sam 6 juin 2026 | Madagascar : la répression coloniale la plus violente |
| 12 | Mar 9 juin 2026 | Le massacre de Madagascar 1947 : une révolte noyée dans le sang |
| 13 | Sam 13 juin 2026 | La CIA et Lumumba : la vérité révélée des années plus tard |
| 14 | Mar 16 juin 2026 | Patrice Lumumba : l'assassinat qui a changé l'Afrique |
| 15 | Sam 20 juin 2026 | Biafra : pourquoi le monde a laissé mourir un peuple |
| 16 | Mar 23 juin 2026 | La guerre du Biafra : les enfants morts de faim |
| 17 | Sam 27 juin 2026 | Apartheid : la police qui tirait sur les civils |
| 18 | Mar 30 juin 2026 | Le massacre de Sharpeville : l'Afrique du Sud sous le feu |
| 19 | Sam 4 juil 2026 | La trahison qui a tué Amílcar Cabral |
| 20 | Mar 7 juil 2026 | Amílcar Cabral : le leader que le Portugal a voulu faire taire |
| 21 | Sam 11 juil 2026 | Kenya : les crimes coloniaux révélés des décennies plus tard |
| 22 | Mar 14 juil 2026 | La révolte des Mau Mau : la torture dans les camps britanniques |
| 23 | Sam 18 juil 2026 | Les peuples autochtones : une histoire effacée |
| 24 | Mar 21 juil 2026 | Le massacre de Wounded Knee : quand l'Amérique a tué les siens |
| 25 | Sam 25 juil 2026 | Qui vendait les esclaves africains |
| 26 | Mar 28 juil 2026 | La traite négrière interne en Afrique : la vérité taboue |

---

## Workflow de production par vidéo

### Étape 1 — Recherche (J-14)
1. Ouvrir `Video_XX/recherche.md`
2. Vérifier et compléter les sources
3. Ajouter toute nouvelle découverte
4. Valider la chronologie et les personnages

### Étape 2 — Script (J-10)
1. Ouvrir `Video_XX/script_tts.txt`
2. Adapter le script au ton souhaité
3. Lire à voix haute pour vérifier le rythme
4. Tester sur ElevenLabs (voix de référence)
5. Ajuster la ponctuation pour la TTS

### Étape 3 — Visuels (J-7)
1. Ouvrir `Video_XX/prompts_midjourney.txt`
2. Copier les prompts dans MidJourney
3. Sélectionner les 15-20 meilleures images
4. Stocker dans `04_Thumbnails/Video_XX/`

### Étape 4 — Montage (J-4)
1. Assembler audio TTS + images dans le logiciel de montage
2. Ajouter transitions, zooms Ken Burns, effets
3. Ajouter sous-titres
4. Export final

### Étape 5 — Publication (J-0)
1. Ouvrir `Video_XX/metadata.txt`
2. Copier titre, description, tags dans YouTube Studio
3. Uploader la vidéo
4. Programmer la publication (23h30)
5. Cocher dans `suivi_production.md`

---

## Conseils pour maximiser la croissance

- **Hook** : Les 15 premières secondes déterminent 80% de la rétention
- **Miniature** : Le visage + l'émotion = le meilleur CTR
- **Description** : Toujours inclure les mots-clés dans les 2 premières lignes
- **Tags** : Mélanger tags larges et tags de niche
- **Régularité** : Ne jamais sauter un créneau Mardi/Samedi
- **Engagement** : Poser une question en fin de vidéo pour les commentaires
- **Playlists** : Regrouper les vidéos par thème (Thiaroye, Sankara, etc.)

---

## Outils recommandés

| Outil | Usage |
|-------|-------|
| ElevenLabs | Voix-off TTS |
| MidJourney | Génération d'images historiques |
| CapCut / DaVinci Resolve | Montage vidéo |
| YouTube Studio | Publication et analytics |
| TubeBuddy / vidIQ | Optimisation SEO YouTube |

---

*Pipeline généré automatiquement — Histoires Taboues Production*
