# Healing Grounds — Guide Complet du Jeu

> Version 2.0 · 31 décembre 2026 · Document de design.
> Compagnons : `DOCUMENTATION.md` (technique) et `CREATURES.md` (codex des créatures).
> Cette version intègre les retours de playtest et d'analyse : socle social collectif, narration évolutive, tempo doux, fin narrative, et resserrage du contenu (16 créatures au lieu de 21).

---

## Sommaire

1. Vision et piliers de design
2. La boucle de jeu
3. Le monde : lieux, événements et ambiances
4. Le·la Guérisseur·e (état joueur)
5. Les créatures
6. Actions de soin et résolution d'une action
7. Mécaniques uniques
8. **Le socle social : rassemblements, excursions, projets collectifs**
9. Liens sociaux vivants
10. Objets, crafting et objets périssables
11. Compétences narratives
12. Trésors (tous actifs)
13. Soin de soi
14. Progression, journal et carte sociale
15. **Fin narrative conditionnelle**
16. Monde personnel par joueur
17. Audio, sons et interface
18. Bilinguisme et introduction
19. Récapitulatif des formules
20. Points d'attention
21. Index des fichiers clés

---

## 1. Vision et piliers de design

**Healing Grounds** (Terres de Guérison) est un jeu narratif bilingue (EN/FR) de soin et d'accompagnement. Le·la joueur·euse incarne un·e **Guérisseur·e** qui parcourt six lieux et rencontre des créatures blessées — physiquement, psychologiquement, socialement — pour les aider à guérir… ou à trouver un équilibre.

| Pilier | Traduction concrète |
|---|---|
| **Empathie plutôt que combat** | Aucun point de vie, aucune attaque. Trois jauges d'état + une jauge de **confiance** par créature. |
| **La présence compte** | *Garder ses distances*, *Écouter en silence*, *Observer*, *Lire la pièce* soignent autant (ou plus) que les objets. |
| **La retenue comme soin** | Certaines créatures punissent l'intervention excessive et ne guérissent que si le joueur s'empêche d'agir. |
| **Le soin est un tissage social** | Le soin individuel est le début, pas la fin : les rassemblements, excursions et projets collectifs sont des mécaniques de première classe. |
| **Le soignant s'épuise** | Chaque action coûte de l'énergie ; un guérisseur épuisé soigne mal. Le soin de soi est une mécanique, pas un décor. |
| **Traumas du joueur** | Le joueur porte ses propres peurs (chiens/renards, hauteurs, espaces bondés) qui bloquent des actions jusqu'à ce que des créatures-aides l'aident à les surmonter. |
| **Chaque blessure est différente** | Trois sévérités : *bénigne* (guérit seule), *réparable* (guérison complète), *irréversible* (atteint un **équilibre**, jamais « guérie »). |
| **Personnalité** | Quatre archétypes (Reclus·e, Rêveur·se, Combattant·e, Créateur·trice) module l'efficacité des actions et la confiance. |
| **Déclencheurs (triggers)** | Un mauvais geste rouvre la blessure (retour de flamme) — et le jeu *explique pourquoi* (indice bienveillant). |
| **Vie du monde** | Un événement mondial quotidien modifie réellement l'efficacité de certains soins et l'ambiance sonore. |
| **Narration évolutive** | Chaque créature vit une **histoire en 3 chapitres** ; les compétences narratives progressent à l'usage et se dégradent sans pratique. |
| **Guérir n'est pas une destination** | La fin du jeu est **narrative et conditionnelle**, jamais une simple checklist. |

---

## 2. La boucle de jeu

```
Explorer un lieu → Chercher un objet / un fragment narratif
        │
        ▼
Rencontrer une créature → Lire la pièce (observer) → Chapitre 1 de son histoire
        │
        ▼
Choisir une action / un objet / une technique (palette progressive)
        │
        ▼
Résultat : soin, progrès partiel, retour de flamme — avec indice bienveillant
        │
        ▼
Chapitre suivant : la créature change de comportement, fait une demande
        │
        ▼
SOCIAL : inviter en rassemblement, emmener en excursion, lancer un projet collectif
        │
        ▼
Fatigue du joueur → Soin de soi (ou visite à une créature-aide)
        │
        ▼
Guérison / équilibre → Trésor, journal, compétence, lien social vivant
        │
        ▼
Fin narrative (écran de flamme de fin) selon COMMENT on a soigné
```

Les pages de l'application :

| Page | Rôle |
|---|---|
| **Home** | Carte du monde (6 lieux), événement du jour, recherche d'objets, tableau de bord, progression, inventaire, calendrier du monde. |
| **Encounter** (`?id=`) | Rencontre d'une créature : portrait, chapitre en cours, jauges, déclencheurs, palette d'actions, objets, techniques, présentations, invitations. |
| **Gathering** (`?type=gathering/excursion/project`) | Écran du socle social : composer un groupe, choisir un lieu/une activité, résoudre l'événement collectif. |
| **Journal** | Historique, galerie des compagnons, scènes marquantes. |
| **SocialMap** | Réseau social vivant : créatures, liens, projets en cours, souvenirs de rassemblements. |

**Nouveauté clé (dégreissage de la première heure)** : la palette d'actions démarre à **3-4 actions** (Écouter, Garder ses distances, Lire la pièce, Utiliser un objet). Les autres actions se débloquent en jouant :

- *Offrir du réconfort* et *Rester à leurs côtés* : après 3 réussites « Résonant ».
- *Paroles d'affirmation* et *Offrir un cadeau* : après la première guérison.
- *Méditer ensemble* : après une première *Connexion de confiance* (une action qui a fait passer la confiance au-dessus de 50).
- *Connexion profonde* : via le trésor *Couronne d'Empathie*.

---

## 3. Le monde : lieux, événements et ambiances

### 3.1 Les six lieux

| Clé | Nom (EN / FR) | Créatures |
|---|---|---|
| `forest` | Whispering Forest / Forêt Murmurante | Mira, The Hollowed One, Éliwen |
| `meadow` | Sunlit Meadow / Prairie Ensoleillée | Fennara, Pip→non (voir liste), The Abandoned Child, Biscuit |
| `cave` | Crystal Cave / Caverne de Cristal | Lyra, The Shattered Mirror |
| `riverside` | Gentle Riverside / Bord de Rivière | Elara, Ripple, Pip |
| `mountain` | Serene Peak / Sommet Serein | Orion (Aigle), Summit, The Silent Fury |
| `village` | Haven Village / Village Refuge | Rosie, Petal |

**Roster resserré : 16 créatures** (voir CREATURES.md). Chacune a un rôle mécanique et narratif distinct ; aucun doublon de fonction.

**Chercher dans un lieu** : 70 % de chance de trouver un objet non ramassé, sinon 35 % de découvrir un fragment narratif. Les fragments sont des **amorces d'excursions** : plusieurs fragments pointent désormais vers des lieux de rassemblement ou déclenchent des demandes de créatures (« va porter ce message à Ondine »).

### 3.2 Les événements mondiaux

Un événement du jour est tiré au hasard (persisté par jour). Il modifie réellement l'efficacité des soins **et des événements sociaux** :

| Événement | Effet | Bonus |
|---|---|---|
| Brume Matinale 🌫️ | `psychological` | Soins psychologiques ×1.2 |
| Crépuscule Doré 🌅 | `social` | Soins sociaux ×1.2, **rassemblements ×1.15** |
| Nuit de Pleine Lune 🌕 | `trust` | Psycho, social, spécial, objets ×1.1 |
| Pluie de Printemps 🌧️ | `patience` | Spécial ×1.15, psychologique ×1.1 |
| Vent d'Automne 🍂 | `release` | Psychologique ×1.15 |
| Grand Silence ❄️ | `observation` | Spécial ×1.2, **excursions contemplatives ×1.2** |
| Floraison Sauvage 🌸 | `connection` | Social ×1.15, spécial ×1.1, objets ×1.05, **projets collectifs ×1.1** |

### 3.3 Le tempo doux (nouveau)

Le monde a un **compteur de jours** (`days_elapsed`, +1 à chaque session). Il crée une tension douce, sans stress, sans échéance punitive :

- **Bénignes** : guérissent seule avec les jours (+6/jour). Si ignorées plus de **5 jours**, elles basculent en *réparable* — on peut toujours les soigner, mais « le temps seul ne suffira plus ». Jamais de mort, jamais de perte définitive.
- **Créatures en équilibre ou guéries** : rien ne se dégrade. Le progrès est stable.
- **Demandes des créatures** : à chaque chapitre, une créature peut formuler une demande (« apporte-moi du miel », « emmène-moi voir la rivière »). Pas de délai ; c'est une boussole, pas une contrainte.
- **Saisons d'ambiance** : tous les 7 jours, la rotation des événements privilégie une catégorie (semaine 1 : observation, semaine 2 : social…), ce qui varie naturellement l'expérience.

> Principe : le tempo donne des *choix* (« je pourrais avancer sur Lyra, mais Pip attend »), jamais de punition.

---

## 4. Le·la Guérisseur·e (état joueur)

### 4.1 Les jauges

| Jauge | Initiale | Rôle |
|---|---|---|
| `physical_state` | 70 | Énergie physique. < 30 : épuisement, actions physiques bloquées ; < 40 : alerte. |
| `psychological_state` | 70 | Équilibre émotionnel. < 30 : doute, actions psychologiques bloquées. |
| `social_state` | 70 | Énergie sociale. Les actions de soin coûtent surtout du social. |

Bornes 10–100 après action ; soins de soi plafonnés à 100.

### 4.2 Fatigue (retravaillée pour avoir du poids)

| Statistique | Coût de base | Avec Amulette de Résilience |
|---|---|---|
| Physique | −3 | −1.5 |
| Psychologique | −2 (ou **−6** si efficacité < 0.7) | −1 / −3 |
| Social | −4 | −2 |

- **Épuisement réel** : sous 30 de social, l'efficacité de toutes les actions descend à 0.5 et les rassemblements sont impossibles (on n'organise pas une fête vidé·e). Le joueur doit se reposer ou rendre visite à un·e ami·e — la boucle « soignant soigné » devient une nécessité, pas une option.
- Les actions `special` (Lire la pièce, Garder ses distances, Observer, Offrir un indice, Travailler aux côtés) restent gratuites : la présence discrète n'épuise pas.

### 4.3 Blocages liés à l'état

- Physique < 30 → blocage des actions d'objet physique (`offer_medicine`, now une vraie action).
- Psychologique < 30 → blocage de `listen`, `comfort`, `meditate`.
- Levée dès que la jauge remonte à ≥ 40.

### 4.4 Les traumas du joueur

| Trauma | Espèces affectées | Créature-aide | Visites |
|---|---|---|---|
| `cynophobia` | fox, dog, canine, wolf | **Biscuit** (prairie) | 3 |
| `acrophobia` | eagle, hawk, mountain goat, ibex, condor | **Orion** (montagne) | 2 |
| `agoraphobia` | rabbit, hare, squirrel, chipmunk, villager | **Rosie** (village) | 2 |

En présence d'un trauma actif, seules les actions autorisées sont proposées (`keep_distance`, `read_the_room`, et selon le trauma `listen`, `comfort`…). La progression est affichée en barre. Au seuil, la peur disparaît et les créatures concernées deviennent pleinement accessibles.

> **Amélioration d'entrée en jeu** : Biscuit est la créature mise en avant sur Home à la première session (« Un·e guérisseur·e a aussi des peurs. Commencez par là. »). Les traumas deviennent le tutoriel émotionnel du jeu.

---

## 5. Les créatures

### 5.1 Anatomie d'une fiche

| Champ | Rôle |
|---|---|
| `name`/`name_fr`, `species`/`species_fr`, `description`/`description_fr` | Identité bilingue |
| `location` | Lieu de résidence |
| `personality` | `hider`, `dreamer`, `fighter`, `creator` |
| `physical_state`, `psychological_state`, `social_state` | 0–100 |
| `trust_level` | 0–100 |
| `*_trouble` (+ `_fr`) | Description des blessures (sert au matching des objets) |
| `trouble_severity` | `benign`, `reparable`, `irreversible` |
| `is_boss`, `resistance` | Boss : seuils 90/80, résistance, médecines craftées uniquement |
| `is_helper` + `heals_trauma` | Créature-aide du joueur |
| `requires_restraint` | Créature « retenue » |
| `requires_collaboration` | Créature « collaborative » (Travailler aux côtés) |
| `teaches_storytelling` | Guérison → débloque *Raconter une histoire* |
| `triggers[]` | Déclencheurs (retours de flamme) |
| `story_stage` | **Nouveau** : chapitre narratif en cours (0–3) |
| `pending_request` | **Nouveau** : demande formulée par la créature |
| `times_visited`, `is_healed` | Interaction et guérison |
| `is_template` | Modèle maître, cloné par joueur |

### 5.2 Les sévérités et seuils

| Sévérité | Comportement |
|---|---|
| **Bénigne** | Guérit seule avec les jours (+6/jour). Après 5 jours d'ignorance, bascule en réparable. Guérie dès que physique ≥ 85 et psy ≥ 80. |
| **Réparable** | Moyenne ≥ 85 et confiance ≥ 70. |
| **Irréversible** | Plafonds (phys ≤ 80, psy ≤ 70, soc ≤ 75, conf ≤ 65) ; équilibre à moyenne ≥ 62 et confiance ≥ 50. |

Boss : moyenne ≥ 90 et confiance ≥ 80 ; médecines non craftées rejetées ; la résistance baisse de 5 par interaction efficace (> 0.8), monte de 10 sur un retour de flamme sévère.

### 5.3 Les 16 créatures

| Créature | Lieu | Personnalité | Sévérité | Spécificité |
|---|---|---|---|---|
| Fennara (Renarde Tisseuse) | Prairie | Rêveur·se | Réparable | Enseigne *Raconter une histoire* |
| Pip (Lézard Pierre-Soleil) | Rivière | Rêveur·se | Bénigne | Auto-guérison (ex. de tempo doux) |
| Mira (Lutin de Mousse) | Forêt | Reclus·e | Bénigne | Trigger `crowding` |
| Éliwen (Esprit de la Forêt) | Forêt | — | Réparable | Lieu du 1er projet collectif |
| The Hollowed One (Le Creux) | Forêt | Combattant·e | Irréversible | Résistance 60 |
| Lyra (Apprentie-Esprit) | Caverne | Rêveur·se | Réparable | **Retenue** |
| The Shattered Mirror (Miroir Brisé) | Caverne | — | Boss | Résistance 100, 5 déclencheurs |
| Elara (Biche du Crépuscule) | Rivière | Rêveur·se | Irréversible | Résistance 50 |
| Ripple (Ondine, Loutre) | Rivière | — | Réparable | Anhédonie ; excursions adaptées |
| Petal (Renardeau) | Village | — | Réparable | Cynophobie du joueur |
| The Abandoned Child (Enfant Abandonné) | Prairie | Combattant·e | Boss | Déclencheurs d'abandon |
| Summit (Névé, Bouquetin) | Montagne | — | Irréversible | Acrophobie du joueur |
| The Silent Fury (Fureur Silencieuse) | Montagne | — | Boss | Peut chasser le joueur |
| Biscuit (Chien Doré) | Prairie | Créateur·trice | Aide | Guérit la cynophobie |
| Orion (Aigle Royal) | Montagne | Rêveur·se | Aide | Guérit l'acrophobie |
| Rosie (Lapin du Village) | Village | Reclus·e | Aide | Guérit l'agoraphobie |

> **Supprimés par rapport à v1** : The Weeping Stone, The Hollow King (boss redondants), Bramble, Echo (réparables génériques sans mécanique propre). Leurs meilleurs traits narratifs sont fusionnés dans les fiches restantes (voir CREATURES.md).

---

## 6. Actions de soin et résolution d'une action

### 6.1 Palette d'actions (progressive)

| Action | Catégorie | Effets (base) | Déblocage | Triggers possibles |
|---|---|---|---|---|
| **Utiliser un objet** | item | (selon objet) | dès le début | — |
| **Écouter en silence** | psy | +15 psy, +5 soc, +15 conf | dès le début | `forced_vulnerability`, `silence_rage` |
| **Garder ses distances** | spécial | +5 conf, +2 psy | dès le début | aucun (immunisée) |
| **Lire la pièce** | spécial | +12 conf, +5 psy, révèle les triggers | dès le début | rares |
| **Offrir du réconfort** | psy | +10 psy, +10 conf | 3 réussites résonantes | `touch_aversion`, `independence`, `pity_hatred` |
| **Rester à leurs côtés** | social | +15 soc, +5 psy, +20 conf | 3 réussites résonantes | `presence_rage`, `crowding`, `intrusion` |
| **Paroles d'affirmation** | psy | +12 psy, +8 soc, +5 conf | 1ère guérison | `false_praise`, `distrust_words`, `empty_words` |
| **Offrir un cadeau** | social | +10 soc, +15 conf | 1ère guérison ; **requiert un objet gift** (corrigé) | `bribery_trauma`, `material_distrust`, `gift_aggression` |
| **Méditer ensemble** | spécial | +20 psy, +10 soc, +15 conf | confiance ≥ 50 atteinte une fois | — |
| **Observer en silence** | spécial | +30 psy, +20 soc, +35 conf | créature `requires_restraint` | aucun |
| **Offrir un indice** | psy | +10 psy, +12 conf | créature `requires_restraint` | aucun |
| **Travailler aux côtés** | social | +8 psy, +8 soc, +12 conf | créature `requires_collaboration` | aucun |
| **Soigner physiquement** (`offer_medicine`) | item/phys | selon objet médecine ; **applique les plafonds d'équilibre** (corrigé) | 1er objet médecine possédé | — |
| **Connexion profonde** | spécial | +25/25/25, +30 conf | trésor *Couronne d'Empathie* | — |

### 6.2 Efficacité

```
efficacité = aléa(0.7–1.0)
           × (1 + confiance/100 × 0.3)
           × efficacitéJoueur
           × modificateurRésistance (boss)
           × bonusTrésor
           × multiplicateurPersonnalité
           × bonusÉvénement
```

- **efficacitéJoueur** : 0.3 sous le seuil requis, 0.7 sous 60, **0.5 si social < 30 (épuisement social)**, sinon 1.0.
- **bonusTrésor** : Cristal de l'Esprit +0.25 (psychologique), **Pierre du Cœur +0.25 sur l'action `offer_medicine` (désormais câblé)**.
- **multiplicateurPersonnalité** : modificateur de catégorie, ×1.25 si résonante, ×0.75 si invasive (§8).
- **bonusÉvénement** : §3.2.

Issue « positive » si efficacité > 0.85 → message de personnalité.

### 6.3 Retours de flamme et indice bienveillant

| Source | Condition | Gravité |
|---|---|---|
| Déclencheur | l'action touche un trigger présent | Sévère |
| Confiance basse | confiance < 30, 30 % | Légère (modérée chez boss) |
| Résistance boss | tirage < résistance/100 | Modérée |

| Gravité | Créature | Joueur |
|---|---|---|
| Légère | −5 psy, −10 conf | — |
| Modérée | −10 psy, −15 conf | −5 psy |
| Sévère | −20 psy, −25 conf, +10 résist. | −10 psy, −5 phys ; forçage au départ possible |

**Indice bienveillant (nouveau, systématique)** : chaque retour de flamme s'accompagne d'une explication narrative : *« Elle a fui quand vous vous êtes approché. Peut-être trop près, trop vite ? (sensibilité : intrusion) »*. L'échec devient une information apprise, jamais une punition opaque. Les triggers déjà révélés s'affichent désormais **avant** de choisir l'action (icône d'avertissement), et pas seulement après *Lire la pièce*.

### 6.4 Chapitres narratifs (nouveau)

Chaque créature a une **histoire en 3 chapitres**, liée à `story_stage` :

1. **Chapitre 1 — La rencontre** : la fiche initiale, la blessure visible.
2. **Chapitre 2 — Le tournant** (déclenché vers confiance 50 ou milieu de la guérison) : la créature **change de comportement** (la fiche se réécrit), formule une **demande** (`pending_request`) : apporter un objet précis, visiter un lieu, rencontrer quelqu'un. Répondre à la demande donne un gros bonus de confiance (+15) et un fragment narratif unique.
3. **Chapitre 3 — L'aboutissement** : scène de guérison (ou d'équilibre) dédiée, avec texte spécifique à la créature et à la manière dont elle a été soignée (voir §15).

C'est ce système qui remplace la répétition de boutons : après 5-6 visites, une créature n'est plus « une barre à remplir » mais un personnage qui évolue.

---

## 7. Mécaniques uniques

### 7.1 Lire la pièce (observation progressive)

Modale en 3 étapes propres à la personnalité : langage corporel → indice narratif → choix de dialogue (2 positives, 1 négative). Réponse positive : confiance +18, psy +12, **révélation des déclencheurs**. Progression persistée par créature.

### 7.2 La retenue (Lyra)

La voie de la non-intervention : seules *Observer en silence*, *Offrir un indice*, *Lire la pièce*, *Garder ses distances* sont proposées. *Observer en silence* guérit entièrement et octroie la **Rune de Confiance Lunaire**. Toute autre action : −20 psy, −10 soc, −15 conf, avec le rappel : *« La vraie guérison, c'est parfois ne pas intervenir. »* Les 5 étapes de RestraintProgress sont conservées.

### 7.3 La collaboration, généralisée

La Gardienne infatigable reste le prototype (`requires_collaboration`, action *Travailler aux côtés*), mais le principe s'étend : toute créature en chapitre 2 dont la demande est un projet matériel (reconstruire, préparer, réparer) peut devenir partenaire d'un **projet collectif** (§8.3).

### 7.4 Les blessures irréversibles et l'équilibre

Le Creux, Élara et Névé ne guérissent jamais : plafonds, écran « … a trouvé son équilibre », bannière préventive. Leur chapitre 3 est écrit pour célébrer la dignité, pas la guérison.

### 7.5 Les créatures-aides et les traumas du joueur

Voir §4.4. Porte d'entrée du jeu : Biscuit est suggéré dès la première session.

### 7.6 Les créatures bénignes et le tempo doux

Pip et Mira guérissent avec les jours. Le système est désormais la vitrine du tempo doux (§3.3) : on peut laisser le temps faire — ou pas.

### 7.7 Les boss

Seuils 90/80, rejet des médecines non craftées, résistance dynamique. Le Miroir Brisé conserve ses 5 déclencheurs et la Fureur Silencieuse son forçage au départ ; le roster réduit rend chaque boss mécaniquement distinct.

---

## 8. Le socle social : rassemblements, excursions, projets collectifs

C'est la principale évolution de la v2 : **le soin social devient une mécanique de première classe**. Trois formats, accessibles depuis Home (« Organiser… ») ou depuis une fiche (« Inviter… », « Emmener… »).

### 8.1 Rassemblements (la fête)

**Principe** : inviter 2 à 4 créatures **déjà rencontrées** (`times_visited > 0`) dans un lieu (la clairière de la prairie, la place du village, la rive, l'entrée de la caverne…). Le joueur choisit le lieu, puis éventuellement un objet à apporter (gâteau, thé, instrument).

**Résolution** (un « tick » d'action, fatigue social −5) :

```
score = 50
      + somme des compatibilités de personnalité des invités / nombre de paires
      − 25 par invité avec trigger `crowding`, `presence_rage` ou `intrusion`
      + 10 si l'événement du jour est Crépuscule Doré ou Floraison Sauvage
      + 10 si un objet festif approprié est apporté
      + 5 si l'instrument est apporté et la compétence musique ≥ 25
```

| Résultat | Effets |
|---|---|
| **Fête réussie** (≥ 65) | Tous : +10 social, +8 confiance. Bonds créés/renforcés entre invités compatibles. Fragment narratif ou objet festif parfois obtenu. |
| **Moment doux** (40–64) | Tous : +5 social, +3 confiance. |
| **Incident** (< 40) | Invités en tension : −8 social ; les paires incompatibles créent des liens `tension`. Message explicatif (indice bienveillant). |

**Contraintes cohérentes** : une créature à `requires_restraint` refuse l'invitation (bannière « Lyra préfère la quiétude ») ; les boss acceptent seulement si confiance ≥ 60 ; un trauma actif du joueur sur une espèce invitée bloque l'invitation (on n'invite pas ce qui nous fait peur).

**Pourquoi c'est fort** : le rassemblement rend la matrice de compatibilité *causale*, donne une raison de revenir vers les créatures déjà guéries (elles redeviennent utiles), et crée les meilleurs moments de la SocialMap.

### 8.2 Excursions partagées

**Principe** : emmener une créature (guérie, en équilibre, ou en chapitre 2 dont la demande le réclame) visiter **un autre lieu ou une autre créature**.

- **Exemples** : emmener Elara au bord de la rivière pendant une pluie de printemps ; emmener Ondine rendre visite à Echo ; emmener Petal à la prairie pour voir les fleurs.
- **Résolution** : score = compatibilité de la créature avec le lieu (chaque créature a une `location_affinity`) + confiance + événement du jour. Le Grand Silence amplifie les excursions contemplatives (×1.2).
- **Effets** : +12 social, +10 confiance, et surtout **effet croisé** : si la créature visitée partage une blessure (deuil avec deuil, isolement avec isolement), les deux gagnent des états (+8 chacun) et un lien `kinship` peut naître.
- Les demandes de chapitre 2 (« emmène-moi voir la rivière ») pointent vers ces excursions.

### 8.3 Projets collectifs

**Principe** : un chantier en 3 étapes, où le joueur **coordonne** plutôt qu'il n'agit. Deux projets au lancement :

| Projet | Lieu | Étapes | Participants idéaux |
|---|---|---|---|
| **Replanter le Bosquet** (pour Éliwen) | Forêt | 1. Trouver les pousses (chercher) · 2. Préparer le sol (travailler aux côtés ×2) · 3. Le jour de la plantation (rassemblement) | Éliwen, Mira, Le Creux |
| **Le Grand Festin du Village** | Village | 1. Cueillir (objets) · 2. Cuisiner (crafting du Festin) · 3. Le festin (rassemblement de 4) | Rosie, Petal, toute créature guérie |

- Chaque étape consomme une action et de la fatigue. Les étapes font appel à des mécaniques déjà existantes (chercher, travailler aux côtés, crafter, rassembler) — le projet est un **recadrage narratif** de la boucle, pas un système nouveau à apprendre.
- **Récompense** : tous les participants gagnent des états et de la confiance ; un **trésor unique** est obtenu à la fin (ex. *Graine de Renouveau* : +1 visite de trauma-aide effective double) ; un souvenir est ajouté au Journal et à la SocialMap.
- **Extension** : chaque créature en chapitre 2 avec une demande matérielle peut générer un mini-projet.

### 8.4 Conditions d'accès

- Rassemblements : après 3 créatures rencontrées.
- Excursions : après la première guérison.
- Projets : après 2 guérisons.
- Épuisement social (< 30) : tous les formats sont bloqués (« Vous n'avez plus l'énergie pour les autres aujourd'hui ») — le soin de soi redevient le chemin.

---

## 9. Liens sociaux vivants

### 9.1 Création

- **Introductions** (inchangées) : matrice de compatibilité, score, type de lien.
- **Nouvelles sources** : rassemblements, excursions croisées, projets collectifs — les liens naissent désormais surtout d'expériences partagées, pas seulement de présentations formelles.

### 9.2 Types de liens

| Type | Nom | Emoji | Couleur |
|---|---|---|---|
| `friendship` | Amitié | 💚 | vert |
| `mentorship` | Mentorat | 🌟 | bleu |
| `kinship` | Parenté | 🔮 | violet |
| `tension` | Tension | ⚡ | ambre |
| `rivalry` | Rivalité | 🔥 | rose |

### 9.3 Les liens ont des effets (désormais câblés)

- **Bonus passif de soin** : `getBondSocialBonus` est branché — chaque lien positif de force ≥ 40 donne +1 social par action de soin sur la créature concernée (max +5).
- **Évolution passive** : à chaque retour dans un lieu, les liens du lieu évoluent (+2 force si compatibles, −2 si tension) et un événement de lien peut apparaître dans le journal (« Ondine et Écho ont chanté ensemble au bord de l'eau : +force »). Le monde social vit entre les visites.
- **Tensions réparables** : une tension peut être apaisée par une excursion commune ou une présentation réussie — le joueur peut recoudre ce qu'il a mal cousu.

---

## 10. Objets, crafting et objets périssables

Mécaniques inchangées (18 objets, 4 recettes, périssables en actions), avec corrections :

- **Offrir un cadeau** requiert désormais réellement un objet `gift` (le drapeau `requiresItem` est vérifié).
- **Soigner physiquement** (`offer_medicine`) est une vraie action qui consomme un objet médecine et **respecte les plafonds d'équilibre**.
- Les fragments narratifs servent aussi d'**amorces** : certains déclenchent des demandes de chapitre 2 ou suggèrent une excursion.
- Les objets festifs (Honey Cake, Warm Honey, Festin de Restauration) ont un rôle propre dans les rassemblements.

---

## 11. Compétences narratives

Inchangées dans le principe : *Jouer de la musique* (débloquée par le Old Reed Flute) et *Raconter une histoire* (débloquée en guérissant Fennara). Valeur 0–100, +8 par usage, −2 par 10 actions d'inactivité, multiplicateurs 0.5/0.7/1.0/1.4/1.8, backfire 40 % en dessous de 25.

**Nouveaux usages sociaux** :
- *Musique* dans un rassemblement : +10 au score.
- *Raconter une histoire* à deux créatures en tension : chance d'apaiser le lien (+15 force, convertit `tension` en neutre).
- À *Maître* (≥ 90), la musique permet un **concert de clôture de projet collectif** (bonus de fin).

---

## 12. Trésors — tous actifs

| Trésor | Rareté | Effet | État |
|---|---|---|---|
| Amulette de Résilience | commune | Fatigue × 0.5 | Actif |
| Cristal de l'Esprit | commune | +25 % efficacité psychologique | Actif |
| Pierre du Cœur | commune | +25 % efficacité de l'action *Soigner physiquement* | **Actif (corrigé)** |
| Couronne d'Empathie | rare | Débloque *Connexion profonde* | Actif |
| Œil de la Perspicacité | rare | Révèle les déclencheurs dès la première visite | **Actif (corrigé)** |
| Larme de Compassion | légendaire | +15 confiance de départ auprès des boss | **Actif (corrigé)** |
| Plume de Phénix | légendaire | Annule un retour de flamme par rencontre | **Actif (corrigé)** |
| Rune de Confiance Lunaire | rare | Emblème Lyra ; +10 % d'efficacité des actions « spéciales » | **Actif (corrigé)** |
| Graine de Renouveau (nouveau) | unique | Récompense de projet collectif ; double la progression de trauma à la prochaine visite d'une aide | Actif |

Les trésors légendaires (Larme, Plume) sont désormais tirés en fin de partie (derniers boss) pour garder de la montée en puissance.

---

## 13. Soin de soi

Inchangé dans le principe, ajusté dans les plafonds pour l'aligner sur la nouvelle fatigue :

| Action | Effets | Plafond psy |
|---|---|---|
| Se reposer | +18 phys, +4 psy | 60 |
| Se promener | +10 phys, +6 psy | 50 |
| Réfléchir | +8 psy | 55 |
| Se nourrir | +14 phys, +2 psy | 60 |
| Parler à un·e ami·e *(≥ 1 guérison)* | +22 social, +15 psy | — |
| Recevoir du réconfort *(≥ 1 guérison)* | +22 psy, +10 social | — |

Avec la fatigue renforcée (§4.2), le soin de soi n'est plus décoratif : c'est le garant de l'accès au socle social.

---

## 14. Progression, journal et carte sociale

- **Panneau « Mon parcours »** : créatures apaisées X/Y, actions, rencontres, peurs guéries, trésors, **souvenirs de rassemblements et projets**.
- **Journal** : entrées d'actions + **événements de liens** (§9.3) + scènes de chapitres (§6.4).
- **SocialMap** : créatures par lieu, liens colorés, projets en cours, et légende. Chaque nœud indique son chapitre (1/2/3).

---

## 15. Fin narrative conditionnelle

La checklist « tout guéri + jauges ≥ 60 » est remplacée par une **fin en deux temps** :

1. **Condition d'ouverture** (inchangée, douce) : toutes les créatures non-aides sont apaisées (guéries **ou** en équilibre) et les trois jauges ≥ 60.
2. **L'écran de flamme de fin** est un **récit généré** qui reflète *comment* le joueur a soigné :

| Facteur observé | Teinte du récit final |
|---|---|
| Équilibres atteints (irréversibles) | « Vous avez appris que certaines blessures se portent avec dignité. » |
| Retenue réussie (Lyra) | « Vous avez appris que le plus grand soin peut être le silence. » |
| Rassemblements / projets / liens forts | « Vous avez appris qu'on ne guérit jamais seul — et que les soignés se soignent entre eux. » |
| Tensions apaisées | « Vous avez recousu ce qui pouvait l'être. » |
| Soin de soi régulier (jauges rarement < 50) | « Vous avez appris que le guérisseur se soigne d'abord. » |
| Boss approchés par la patience (résistance → 0) | « Vous avez désarmé la méfiance sans jamais forcer une porte. » |

L'écran se conclut : *« Guérir n'est pas une destination — c'est une façon de marcher. »* Le jeu continue après la fin ; les couleurs du récit final peuvent être revues dans le Journal.

---

## 16. Monde personnel par joueur

Inchangé : templates clonés par joueur, RLS sur toutes les entités, progression individuelle. Les nouvelles entités (voir DOCUMENTATION.md) suivent le même schéma de propriété.

---

## 17. Audio, sons et interface

Inchangés : ambiances par lieu et par événement (le lieu prime), sons synthétiques Web Audio (heal, collect, treasure, action, backfire, **gathering** — nouveau carillon de fête), direction artistique parchemin (Cinzel + Lato), Framer Motion. Nouveau son `chapter` (cloche douce) pour les chapitres narratifs.

---

## 18. Bilinguisme et introduction

- EN/FR instantané, persisté (`hg_lang`).
- **IntroGuide repensé en 5 étapes** centrées sur l'expérience : (1) Vous portez aussi des peurs → Biscuit. (2) Observez avant d'agir → Lire la pièce. (3) Chaque être est différent → personnalités. (4) Certaines blessures ne guérissent pas — elles s'équilibrent. (5) Le soin tisse des liens → organisez, emmenez, rassemblez.

---

## 19. Récapitulatif des formules

| Mécanique | Formule / règle |
|---|---|
| Efficacité d'une action | `aléa(0.7–1.0) × (1 + conf/100×0.3) × effJoueur × (1 − résist/200 si boss) × bonusTrésor × multiPerso × bonusÉvénement` |
| Efficacité joueur | 0.3 sous seuil ; 0.7 si < 60 ; **0.5 si social < 30** ; sinon 1.0 |
| Fatigue (non-spécial) | phys −3, psy −2 (−6 si affaibli), social −4 ; ×0.5 avec Amulette |
| Guérison régulière / boss | moyenne ≥ 85 & conf ≥ 70 / moyenne ≥ 90 & conf ≥ 80 |
| Équilibre (irréversible) | moyenne ≥ 62 & conf ≥ 50 ; plafonds 80/70/75/65 |
| Bénigne | +6/jour ; bascule en réparable après 5 jours d'ignorance |
| Chapitres | Chap. 2 à confiance ≥ 50 (ou mi-parcours) ; demande résolue → +15 conf |
| Rassemblement | `50 + moy. compatibilités − 25 × triggers présents + 10 (événement) + 10 (objet festif) + 5 (musique ≥ 25)` ; réussi ≥ 65 |
| Excursion | `affinité lieu + confiance + événement` ; Grand Silence ×1.2 |
| Introduction | `scoreBase + 12 (même lieu) + 8 (conf. moy. ≥ 60) − 10 (conf. moy. < 30)` ; positif ≥ 68 |
| Bonus de lien | +1 social par lien positif de force ≥ 40 (max +5) — **branché** |
| Compétences narratives | mult. 0.5/0.7/1.0/1.4/1.8 ; +8/usage ; −2 par 10 actions d'inactivité |
| Chercher un objet | 70 % objet, sinon 35 % fragment |
| Condition d'ouverture de fin | toutes les créatures non-aides apaisées ET 3 jauges ≥ 60 |

---

## 20. Points d'attention

- Le socle social (§8) demande 3 nouveaux composants (GatheringScreen, ProjectScreen, ExcursionScreen) et 2 entités (`GatheringEvent`, `SocialProject`) — voir DOCUMENTATION.md.
- Les chapitres narratifs (§6.4) nécessitent l'écriture de 3 textes × 15 créatures (changement de comportement du chapitre 2 + demande + scène finale) : le plus gros chantier d'écriture.
- La génération du récit final (§15) est une sélection de fragments conditionnels, pas de la génération de texte : à implémenter comme un simple assemblage de blocs bilingues.
- Veiller à ce que le tempo doux ne devienne jamais une source d'anxiété : aucun compte à rebours visible, aucune perte définitive.

---

## 21. Index des fichiers clés (v2)

| Domaine | Fichiers |
|---|---|
| Pages | `Home.jsx`, `Encounter.jsx`, `Gathering.jsx` (nouveau), `Journal.jsx`, `SocialMap.jsx` |
| Socle social | `lib/gatheringLogic.js`, `lib/projectLogic.js` (nouveaux) |
| Chapitres | `lib/storyChapters.js` (nouveau) |
| Fin narrative | `components/game/EndingFlame.jsx` (nouveau, remplace une partie de VictoryScreen) |
| Tempo | `lib/worldClock.js` (nouveau : `days_elapsed`, bénignes, événements de liens) |
| Constantes | `gameConstants.js` (actions progressives, fatigue, seuils) |
| Logique de rencontre | `encounterLogic.js` (+ plafonds sur `offer_medicine`) |
| Personnalités | `personalityEngine.js` |
| Liens | `bondCompatibility.js` (+ `getBondSocialBonus` branché, `tickBonds`) |
| Compétences | `narrativeSkills.js` (+ usages sociaux) |
| Monde par joueur | `usePlayerWorld.js` |
| Audio | `useAmbience.js`, `useSound.js` (+ `gathering`, `chapter`) |
| Traductions | `i18n.jsx` |
| Documents | `GAME_GUIDE.md` (ce guide), `DOCUMENTATION.md`, `CREATURES.md` |

---

*Guide v2.0 — état cible du jeu après intégration des retours. Toute évolution doit être répercutée ici et dans DOCUMENTATION.md.*