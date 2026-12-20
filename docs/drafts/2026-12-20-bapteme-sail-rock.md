# Brouillon Instagram + Facebook — dimanche 20/12/2026

> Statut : **WAITING_APPROVAL** (niveau 3) — rien n'est publié. Publication à la main par Cyril après validation.
> Dépôt dans `command_content` : **en attente** — le projet Supabase `jamin-depth` est `INACTIVE` et l'API publique répond 402. À déposer dès réactivation.

## Métadonnées (ContentDraft)

| Champ | Valeur |
|---|---|
| venture | DIVING |
| channel | instagram (+ copie identique pour facebook) |
| format | carousel (4 visuels : 1 cover + 3 slides) |
| goal | lead_generation |
| target_audience FR | Voyageurs francophones envisageant une sortie plongée à Koh Samui |
| target_audience EN | Travellers considering a dive trip from Koh Samui |
| thème | Baptême : la première plongée (pilier `first-dive-koh-samui`, angle Sail Rock) |
| page cible | `/baptism` |
| asset | Cover : photo Bloom « trois plongeurs en noir, vue verticale » (id `97d916bd-da6c-4d42-9670-2d4e98c0aa91`, 9:16, à recadrer en 4:5). Slides : photos propriétaire à fournir (Sail Rock) — **à fournir par Cyril** |

## Faits utilisés (et seulement ceux-là)

- Baptême à Sail Rock = « Discover Scuba Diving at Sail Rock », 1 journée, matériel inclus, sans brevet — `src/agents/catalog.ts` (`sail_rock_discovery`)
- Prix 5 850 THB par personne — `catalog.ts` ; PRICE_CAVEAT (FR/EN) repris tel quel
- Questionnaire médical à compléter avant l'arrivée — `config.ts` (`POLICIES.medicalProtocol`)
- Contact WhatsApp +66 63 375 3316 — `src/content/site.ts`
- **Non utilisés, faute de source** : espèces vues, visibilité, température, météo, horaires de bateau, acompte, moyens de paiement, langues parlées par l'équipe au-delà des chiffres de `POLICIES.staffLanguages`.

## Hook

- FR : Ta première plongée peut se faire à Sail Rock, sans brevet.
- EN : Your first dive can be at Sail Rock. No certificate needed.

## Légende FR (audience prioritaire)

Ta première plongée, à Sail Rock.

Pas besoin de brevet. Une journée encadrée, le matériel fourni. Tu fais ton briefing, tu entres dans l'eau, et tu prends tes premières respirations sous la surface, avec quelqu'un à tes côtés.

Ce qu'il faut savoir avant de venir :
• 1 journée, au site de Sail Rock
• matériel inclus
• questionnaire médical à compléter avant ton arrivée
• 5 850 THB par personne

Tarif par personne, susceptible d'évoluer et confirmé à la réservation.

Une question sur ce qui te correspond ? Écris-nous sur WhatsApp, on te répond franchement.

## Légende EN (version écrite pour un lecteur anglophone, pas une traduction)

Your first dive can be at Sail Rock.

No certification needed. One guided day, equipment included. You get a briefing, you get in the water, and you take your first breaths underwater with a guide beside you.

The basics:
• One day, at the Sail Rock site
• Equipment included
• A medical questionnaire to complete before you arrive
• 5,850 THB per person

Per-person price, subject to change and confirmed at booking.

Not sure if it's right for you? Message us on WhatsApp and we'll tell you straight.

## CTA

- FR : Écris-nous sur WhatsApp : +66 63 375 3316 (wa.me/66633753316)
- EN : Message us on WhatsApp: +66 63 375 3316 (wa.me/66633753316)

## Points à valider par Cyril avant publication

1. Confirmer que la formule « Baptême à Sail Rock » est bien proposée à la date de publication (PR #23 : Sail Rock ouvert aux non-certifiés) — c'est le fait sur lequel repose le post.
2. Fournir 3 photos authentiques du propriétaire (slides 2 à 4). Le carrousel ne doit pas reposer sur la récupération : l'expérience de plongée porte le post.
3. Format : le dernier post vidéo connu est un reel (Sail Rock / Chumphon) — le carrousel est choisi pour ne pas répéter le format. **Vérification impossible** : le calendrier est inaccessible, donc l'historique de la semaine précédente n'a pas pu être contrôlé.
4. Image Bloom : à valider visuellement (le cliché montre trois plongeurs sans visage identifiable).

## Ce qui n'a pas été fait

- Aucune publication. Aucun `/approve` émis. Aucune URL de publication enregistrée.
- Pas d'alerte Telegram : elle part du dépôt en base, qui n'a pas pu avoir lieu.
- Pas de relance dimanche 18h : pas de carte en attente.
