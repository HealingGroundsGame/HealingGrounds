# Codex des Créatures — Healing Grounds

> Version 2.0 · 2026-12-31 · Documente les **16 créatures** du jeu (EN / FR).
> Companion documents: `GAME_GUIDE.md` (règles) et `DOCUMENTATION.md` (technique).
> Chaque fiche détaille : identité, traumatisme (volets narratif et clinique), **chapitres narratifs** (avec demande), mécanique d'interaction, et voie de guérison ou d'équilibre.

---

## Sommaire

**Créatures soignables**
1. [Fennara — Renarde Tisseuse de Récits](#1-fennara--renarde-tisseuse-de-récits)
2. [Pip — Lézard Pierre-Soleil](#2-pip--lézard-pierre-soleil)
3. [Mira — Lutin de Mousse](#3-mira--lutin-de-mousse)
4. [Éliwen — Esprit de la Forêt](#4-éliwen--esprit-de-la-forêt)
5. [The Hollowed One / Le Creux — Esprit-Racine Ancien](#5-the-hollowed-one--le-creux--esprit-racine-ancien)
6. [Lyra — Apprentie-Esprit](#6-lyra--apprentie-esprit)
7. [The Shattered Mirror / Le Miroir Brisé — Esprit du Reflet](#7-the-shattered-mirror--le-miroir-brisé--esprit-du-reflet)
8. [Elara / Élara — Biche du Crépuscule](#8-elara--élara--biche-du-crépuscule)
9. [Ripple / Ondine — Loutre de Rivière](#9-ripple--ondine--loutre-de-rivière)
10. [Petal / Pétale — Renardeau](#10-petal--pétale--renardeau)
11. [The Abandoned Child / L'Enfant Abandonné — Faon des Ombres](#11-the-abandoned-child--lenfant-abandonné--faon-des-ombres)
12. [Summit / Névé — Bouquetin de Montagne](#12-summit--névé--bouquetin-de-montagne)
13. [The Silent Fury / La Fureur Silencieuse — Élémental de Tempête](#13-the-silent-fury--la-fureur-silencieuse--élémental-de-tempête)

**Aides (soignent les traumas du joueur)**

14. [Biscuit — Chien Doré (cynophobie)](#14-biscuit--chien-doré)
15. [Orion — Aigle Royal (acrophobie)](#15-orion--aigle-royal)
16. [Rosie — Lapin du Village (agoraphobie)](#16-rosie--lapin-du-village)

---

## Synthèse par sévérité

| Sévérité | Créatures |
|---|---|
| Bénignes (temps + visites) | Pip, Mira |
| Réparables | Fennara, Lyra, Éliwen, Ondine, Petal |
| Irréversibles (équilibre) | Le Creux, Élara, Névé |
| Boss réparables | Le Miroir Brisé, La Fureur Silencieuse, L'Enfant Abandonné |
| Aides | Biscuit (cynophobie), Orion (acrophobie), Rosie (agoraphobie) |

**Design rule v2** : chaque créature apporte un rôle mécanique ou narratif **distinct** — enseignante de compétence, retenue, équilibre, boss de méfiance, boss de rage, boss d'abandon, vitrine du tempo doux, etc. Les fiches génériques (Bramble, Echo, Weeping Stone, Hollow King) ont été retirées ; leurs meilleurs traits sont fusionnés ci-dessous (notés « héritage »).

---

## 1. Fennara — Renarde Tisseuse de Récits

| Champ | Valeur |
|---|---|
| Lieu | Prairie · Personnalité : Rêveur·e 🌙 · Sévérité : Réparable |
| Spécificité | Enseigne **tell_story** · `location_affinity` : bord de rivière |

### Traumatisme
Volet narratif : Fennara portait les histoires de tout son peuple ; le deuil a figé les récits en elle, sa voix s'est éteinte. Volet clinique : mutisme de deuil (gorge serrée, somatisation), perte du sens et de l'utilité (« plus rien à donner »).

### Chapitres
1. **La rencontre** — elle tourne le dos, croquis inachevés, mots barrés.
2. **Le tournant** (confiance ≥ 50) — elle laisse entrevoir une histoire à moitié dite. **Demande** : *« Apporte-moi une plume qui a volé. »* (Companion Feather, village). Résoudre : +15 confiance, fragment « La première histoire rendue ».
3. **L'aboutissement** — elle raconte ; sa voix revient par vagues. Scène de guérison où c'est *elle* qui donne au joueur le don du récit.

### Mécanique
- Triggers : `false_praise`, `empty_words`.
- Rêveur·e : résonne avec `listen`, `meditate`, `read_the_room` ; invasive : `affirm`, `use_item`, `gift`.
- Voie : Read the Room → écoute silencieuse → méditation à confiance 50 → guérison (85/70).

---

## 2. Pip — Lézard Pierre-Soleil

| Champ | Valeur |
|---|---|
| Lieu | Bord de rivière · Rêveur·e 🌙 · **Bénigne** |
| Spécificité | Vitrine du **tempo doux** · `location_affinity` : prairie (soleil) |

### Traumatisme
Terrifié par un orage : sursaut résiduel, perte d'appétit. Non pathologique, il guérit avec le temps.

### Chapitres
1. Il tressaille au moindre bruit, se cache sous sa pierre.
2. Il sort au soleil. **Demande** : *« Reste avec moi un moment, sans rien faire. »* (une visite où l'action choisie est *Garder ses distances* ou *Observer*).
3. Il prend un bain de soleil sans sursauter — scène de guérison douce.

### Mécanique
- +6/jour (auto-guérison). Après **5 jours** sans visite, il bascule en *réparable* : « le temps seul ne suffira plus » — mais aucune perte définitive.
- Message pédagogique du jeu : on peut *choisir* de laisser le temps faire.

---

## 3. Mira — Lutin de Mousse

| Champ | Valeur |
|---|---|
| Lieu | Forêt · Reclus·e 🌑 · **Bénigne** |
| Spécificité | Trigger `crowding` · hérite la sensibilité « brûlure » de l'ancien Bramble (héritage) |

### Traumatisme
Aile meurtrie après une chute ; se fige à chaque mouvement proche.

### Chapitres
1. Tournée vers le mur, épaules rentrées.
2. Elle observe le joueur du coin de l'œil. **Demande** : *« Ne me regarde pas. Mais reste. »*
3. Elle montre son aile en meilleure santé — guérison par la distance respectée.

### Mécanique
- `crowding` : toute action intrusive backfire fort (Reclus·e : confiance perdue ×1.5).
- Voie : keep_distance → Read the Room → listen. +6/jour sinon.

---

## 4. Éliwen — Esprit de la Forêt

| Champ | Valeur |
|---|---|
| Lieu | Forêt · Pas de personnalité · Réparable |
| Spécificité | **Bénéficiaire du premier projet collectif** (« Replanter le Bosquet ») · hérite la trame de "La Pierre qui Pleure" (héritage) |

### Traumatisme
Volet narratif : un incendie a détruit son bosquet ; elle erre, brûlures jamais refermées, isolée des autres esprits. Volet clinique : douleur fantôme, deuil environnemental (perte de lieu identitaire), retrait relationnel.

### Chapitres
1. Elle se tient au milieu de la cendre, immobile.
2. Elle parle du bosquet au futur. **Demande** : lance le projet collectif *Replanter le Bosquet* (voir GameGuide §8.3).
3. Le bosquet repousse — la scène finale se joue pendant le rassemblement de plantation.

### Mécanique
- Approche standard (présence, écoute, objets `best_for` brûlures/deuil), mais sa vraie guérison passe par le **projet collectif** : chaque étape terminée lui donne +10 social et +10 confiance, au-delà des plafonds normaux de gains.
- Le Creux (Combattant·e, forêt) est un participant naturel du projet : leur compatibilité (75, mentorat) crée le lien.

---

## 5. The Hollowed One / Le Creux — Esprit-Racine Ancien

| Champ | Valeur |
|---|---|
| Lieu | Forêt · Combattant·e 🔥 · **Irréversible** · Résistance 60 |
| `location_affinity` | village (voir la vie repartir) |

### Traumatisme
Une perte irréversible a laissé un creux à la place du cœur ; il craint d'être vu comme brisé. Clinique : deuil chronique inéluctable, incapacité à s'attacher, honte de la blessure.

### Chapitres
1. Il dresse ses racines comme des remparts.
2. Il construit quelque chose au bord de son creux. **Demande** : *« Aide-moi à porter une pousse jusqu'au village. »* (excursion → village).
3. Équilibre : il plante la pousse près du creux. *« Ils ne seront jamais "guéris" — mais ils portent leur douleur avec dignité. »*

### Mécanique
- Triggers : `false_praise`, `pity_hatred`, `forced_vulnerability`.
- Fighter : résonne avec `companionship`, `read_the_room`, `affirm` ; refuse le réconfort doucereux.
- Plafonds 80/70/75/65 ; équilibre à moyenne ≥ 62, confiance ≥ 50. Participant du projet du Bosquet.

---

## 6. Lyra — Apprentie-Esprit

| Champ | Valeur |
|---|---|
| Lieu | Caverne · Rêveur·e 🌙 · Réparable · **requires_restraint** |

### Traumatisme
Elle veut prouver qu'elle est capable — seule. Chaque aide vole la victoire dont elle a besoin pour grandir.

### Chapitres
1. Elle tourne en rond devant une énigme de cristal, de plus en plus tendue.
2. Elle s'arrête, regarde le joueur une longue seconde. **Demande** : *« Ne fais rien. Juste… reste. »*
3. Elle résout l'énigme seule — éclat de joie, la Rune de Confiance Lunaire.

### Mécanique (inchangée, cœur du jeu)
- Seules autorisées : `watch_silently` (guérison complète + Rune), `offer_hint` (partiel : +12 psy, +15 conf), `read_the_room`, `keep_distance`.
- Toute autre action : −20 psy, −10 soc, −15 conf — *« La vraie guérison, c'est parfois ne pas intervenir. »*
- RestraintProgress : 5 étapes (Première Rencontre → Confiance Méritée).
- Refuse les invitations aux rassemblements (« Lyra préfère la quiétude »).

---

## 7. The Shattered Mirror / Le Miroir Brisé — Esprit du Reflet

| Champ | Valeur |
|---|---|
| Lieu | Caverne · Boss · Résistance **100** |
| Spécificité | Boss de la **méfiance** — 5 triggers, hérite la haine du reflet de l'ancien Hollow King (héritage) |

### Traumatisme
Un être de verre brisé qui montre aux autres leurs défauts, hait son propre reflet, croit que toute positivité est un mensonge. Clinique : image corporelle fragmentée, auto-stigmatisation sévère, paranoïa méfiante.

### Chapitres
1. Elle reflète au joueur ses propres défauts, agressivement.
2. Le reflet montre un morceau de ciel, pas un défaut. **Demande** : *« Regarde avec moi. Ne dis rien. »* (meditate à confiance ≥ 50).
3. Elle se reforme — fissurée mais entière — et accepte une seule phrase sincère.

### Mécanique
- Triggers : `false_praise`, `distrust_words`, `empty_words`, `gift_aggression`, `pity_hatred` — presque tout backfire sévèrement au début.
- Voie : keep_distance / read_the_room / listen pur → résistance −5 par interaction efficace (> 0.8) → meditate à confiance 50 → objets craftés → 90/80.
- Larme de Compassion (+15 confiance de départ) change littéralement la partie ici.

---

## 8. Elara / Élara — Biche du Crépuscule

| Champ | Valeur |
|---|---|
| Lieu | Bord de rivière · Rêveur·e 🌙 · **Irréversible** · Résistance 50 |
| `location_affinity` | prairie (les anniversaires au grand jour) |

### Traumatisme
Elle a perdu son jumeau ; le deuil ne passera pas. Clinique : deuil chronique compliqué, retrait lors des anniversaires et soirées pluvieuses (déclencheurs saisonniers).

### Chapitres
1. Elle regarde l'eau à la tombée du jour, seule.
2. Elle accepte une présence au même horizon. **Demande** : *« Emmène-moi là où le soleil se couche sur les fleurs. »* (excursion → prairie, idéalement lors d'un Crépuscule Doré).
3. Équilibre : elle pleure encore, mais au milieu des autres.

### Mécanique
- Triggers : `forced_vulnerability`, `empty_words`, `false_praise`.
- Voie rêveur·e : Read the Room → listen → meditate (confiance 50). Équilibre ≥ 62/50.
- Excursion croisée avec Ondine (deuil/anhédonie partagés) : effet croisé +8/+8, lien kinship possible.

---

## 9. Ripple / Ondine — Loutre de Rivière

| Champ | Valeur |
|---|---|
| Lieu | Bord de rivière · Pas de personnalité · Réparable |
| Spécificité | Anhédonie ; excursions et rassemblements comme voie principale · hérite la solitude d'Echo (héritage) |

### Traumatisme
La pollution a détruit son ruisseau natal ; la joie ne revient pas. Clinique : anhédonie post-traumatique, auto-isolement dépressif (elle repousse les amis).

### Chapitres
1. Immobile au bord de l'eau, elle ne joue plus.
2. Elle touche l'eau d'une patte. **Demande** : *« Y a-t-il encore des endroits où l'eau chante ? »* (excursion → caverne ou rivière haute).
3. Elle glisse sur l'eau — un rire bref, le premier. Scène de guérison sur la joie retrouvée *par morceaux*.

### Mécanique
- Sans trigger codé : la douceur et la patience suffisent, mais sa guérison la plus rapide passe par les **excursions** (affinité eau) et un rassemblement réussi (elle est Créateur-compatible avec presque tout le monde via la neutralité).
- Fragments « Message en Bouteille » et la visite croisée avec Élara nourrissent son arc.

---

## 10. Petal / Pétale — Renardeau

| Champ | Valeur |
|---|---|
| Lieu | Village · Pas de personnalité · Réparable |
| Spécificité | Soumis à la **cynophobie** du joueur (espèce "fox") |

### Traumatisme
Il a vu sa mère mourir sous les chasseurs ; caché au village, il vole sa nourriture, ne fait confiance à personne. Clinique : malnutrition, deuil infantile, méfiance généralisée.

### Chapitres
1. Il fuit dès qu'on s'approche, une croûte volée dans les pattes.
2. Il mange à découvert, en gardant un œil sur le joueur. **Demande** : *« Apporte quelque chose de sucré, laisse-le et pars. »* (Honey Cake posé, puis quitter sans agir — une demande de retenue douce).
3. Il s'endort près du joueur. Scène de guérison sur la confiance réapprise.

### Mécanique
- Bloqué tant que la cynophobie du joueur n'est pas guérie (Biscuit, 3 visites) — c'est la récompense narrative du tutoriel émotionnel.
- Voie : objets food → keep_distance → read_the_room → présence régulière.

---

## 11. The Abandoned Child / L'Enfant Abandonné — Faon des Ombres

| Champ | Valeur |
|---|---|
| Lieu | Prairie · Combattant·e 🔥 · Boss · Résistance 60 |
| Spécificité | Boss de l'**abandon** — sa guérison est un test de régularité |

### Traumatisme
Abandonnée par son troupeau : désespérément avide de proximité, terrorisée par elle. Clinique : symptômes somatiques anxieux, conflit approche-évitement, trouble de l'attachement réactif.

### Chapitres
1. Elle surgit, puis disparaît — plusieurs fois dans la même visite.
2. Elle reste. **Demande** : *« Reviens demain. Et après-demain. »* (3 visites consécutives avec au moins une action — un test de régularité, façonné par le tempo doux).
3. Elle s'endort contre l'épaule du joueur. Scène de guérison : la régularité a désarmé la peur.

### Mécanique
- Triggers : `abandonment_fear`, `gift_aggression`, `bribery_trauma`, `impatience_trigger` — pas de cadeaux précipités, pas d'absence longue.
- Voie : companionship (présence égale), read_the_room (combattant), objets craftés, résistance décroissante, 90/80.

---

## 12. Summit / Névé — Bouquetin de Montagne

| Champ | Valeur |
|---|---|
| Lieu | Montagne · Pas de personnalité · **Irréversible** |
| Spécificité | Soumis à l'**acrophobie** du joueur |

### Traumatisme
Meilleur grimpeur devenu impossible : une chute l'a cloué aux sentiers bas, amer, agressif par compensation envers les jeunes bouquetins. Clinique : perte d'identité fonctionnelle, deuil de la capacité.

### Chapitres
1. Il arpente les sentiers bas, dos à la cime.
2. Il regarde la montagne longtemps. **Demande** : *« Décris-moi le sommet. Exactement. »* (une action `affirm` narrative — le joueur devient ses yeux).
3. Équilibre : il guide des jeunes sur les sentiers bas, fier autrement.

### Mécanique
- Irréversible (équilibre ≥ 62/50, plafonds 80/70/75/65). Bannière préventive : l'objectif n'est pas la guérison totale.
- Accessible pleinement après la guérison de l'acrophobie (Orion, 2 visites).

---

## 13. The Silent Fury / La Fureur Silencieuse — Élémental de Tempête

| Champ | Valeur |
|---|---|
| Lieu | Montagne · Boss · Résistance 60 |
| Spécificité | Boss de la **rage** — peut chasser le joueur (forced leave) |

### Traumatisme
Une douce brise devenue rage contenue : la présence l'exaspère, la parole aggrave, même le silence la déclenche si elle se sent jugée. Clinique : dysrégulation émotionnelle externalisée, colère explosive, rejet relationnel total.

### Chapitres
1. La tempête tourne autour du joueur, menaçante.
2. La tempête s'éloigne d'un pas — le premier espace offert. **Demande** : *« Reviens quand le vent sera tombé. »* (visiter un jour de Grand Silence ou Vent d'Automne : les événements du jour deviennent des fenêtres narrative).
3. Une brise légère, presque tiède, touche l'épaule du joueur. Scène de guérison : la rage déposée, pas effacée.

### Mécanique
- Triggers : `presence_rage`, `intrusion`, `silence_rage`, `forced_vulnerability`, `crowding` — backfire sévère → expulsion temporaire.
- Voie : keep_distance (bypass) → read_the_room → patience → fenêtres d'événement → objets craftés + meditate → 90/80.

---

## 14. Biscuit — Chien Doré

| Champ | Valeur |
|---|---|
| Lieu | Prairie · Créateur·trice 🌿 · **Aide** — guérit la cynophobie (3 visites) |
| Spécificité | **Porte d'entrée du jeu** (mise en avant à la première session) |

Un golden retriever chaleureux qui a connu la peur et trouvé la paix. Sa présence apaise les vieilles peurs. Chaque action positive le concernant avance la cynophobie du joueur ; au seuil, Fennara et Petal deviennent pleinement accessibles. Creator : résonne avec `gift`, `companionship`, `affirm`, `meditate`. Participe volontiers aux rassemblements (créateur, confiance rapide).

---

## 15. Orion — Aigle Royal

| Champ | Valeur |
|---|---|
| Lieu | Montagne · Rêveur·e 🌙 · **Aide** — guérit l'acrophobie (2 visites) |
| `location_affinity` | prairie (elle niche près du sol) |

Un aigle qui a choisi de nicher près du sol, patient, sans exigences. Elle a eu peur du ciel ouvert et l'a apprivoisée lentement. Guérit l'acrophobie du joueur → Summit, la Fureur Silencieuse et les hauteurs redeviennent accessibles. Rêveur·e : `listen`, `read_the_room`, `meditate`.

---

## 16. Rosie — Lapin du Village

| Champ | Valeur |
|---|---|
| Lieu | Village · Reclus·e 🌑 · **Aide** — guérit l'agoraphobie (2 visites) |
| Spécificité | Hôtesse naturelle du **Grand Festin du Village** (projet collectif) |

Un lapin doux qui sait ce que c'est d'être submergé par le monde. Sa présence calme rend les espaces ouverts sûrs. Guérit l'agoraphobie → Petal et le village redeviennent accessibles. Reclus·e : `keep_distance`, `read_the_room`, `listen`. Malgré sa réserve, elle co-organise le Festin : preuve narrative qu'on peut être introverti et socialement précieux.

---

## Ordre de jeu suggéré (v2)

1. **Biscuit** (tutoriel émotionnel) → cynophobie guérie → Petal, Fennara accessibles.
2. Les bénignes par présence répétée **ou** le choix de laisser le temps faire (Pip, Mira).
3. Fennara → débloque *Raconter une histoire* ; Éliwen, Ondine, Petal par écoute et soins.
4. **Lyra** — le test de retenue : comprendre que ne pas intervenir soigne.
5. Orion puis Rosie → toutes les espèces ouvertes.
6. Les irréversibles (Le Creux, Élara, Névé) avec la posture d'équilibre — et les premières **excursions croisées**.
7. **Projet collectif** (Replanter le Bosquet / Grand Festin) dès 2 guérisons : le soin social devient la norme.
8. Les boss en dernier, par patience : Miroir Brisé (méfiance), Enfant Abandonné (régularité), Fureur Silencieuse (fenêtres d'événement).
9. La fin : un récit conditionnel qui raconte *comment* on a soigné.

---

## Déclencheurs (triggers) — glossaire

| Trigger | Sens |
|---|---|
| `false_praise` | Compliments creux |
| `empty_words` | Paroles en l'air |
| `distrust_words` | Méfiance face aux mots |
| `pity_hatred` | Réaction à la pitié |
| `forced_vulnerability` | Exposition forcée |
| `presence_rage` | Rage face à la présence |
| `intrusion` | Intrusion perçue |
| `silence_rage` | Rage même au silence |
| `crowding` | Trop proche |
| `bribery_trauma` | Cadeau = corruption |
| `material_distrust` | Méfiance matérielle |
| `gift_aggression` | Agression par le cadeau |
| `abandonment_fear` | Peur de l'abandon |
| `impatience_trigger` | Réaction à l'impatience |

---

*Codex v2.0 — 16 créatures, chacune avec un rôle distinct. Toute évolution doit être répercutée ici et dans GAME_GUIDE.md.*