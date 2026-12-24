# NATURA
## Game Design Document — Spécification générale du jeu

**Version : 1.0 — Document fondateur**

*Un jeu de stratégie et de simulation écologique en temps réel.*

> Vous ne construisez pas une civilisation. Vous faites vivre un monde.
>
> Vous êtes la Nature. Vous disposez du pouvoir de faire émerger des espèces, de transformer les paysages, d'influencer les populations animales et végétales, de façonner les interactions écologiques et d'accompagner l'évolution d'une civilisation humaine.
>
> Votre objectif n'est pas de conquérir le monde, mais de construire un écosystème vivant, diversifié, résilient et capable de se développer de manière autonome.

---

# 1. VISION ET IDENTITÉ DU JEU

## 1.1. Concept général

NATURA est un jeu de stratégie en temps réel (RTS), inspiré notamment d'Age of Empires I et II, mais qui inverse leur philosophie fondamentale.

Dans les RTS traditionnels, le joueur incarne une civilisation. Il développe son économie, collecte des ressources, construit des bâtiments, entraîne des unités et cherche à dominer ses adversaires.

Dans NATURA, le joueur incarne la Nature.

Il dispose d'un territoire constitué de différents environnements naturels : forêts, prairies, rivières, lacs, montagnes, zones humides, littoraux, etc.

Une civilisation humaine évolue simultanément sur ce territoire. Elle construit des villages, développe l'agriculture, exploite les ressources, construit des infrastructures et transforme progressivement son environnement.

Le joueur Nature ne dirige pas directement cette civilisation. Il doit composer avec son évolution, influencer ses conditions de développement et favoriser l'émergence d'une coexistence durable.

Le gameplay repose sur cinq dimensions complémentaires :

1. La gestion des ressources naturelles.
2. Le développement et la diversification des espèces.
3. La maîtrise progressive des organismes vivants.
4. La gestion des interactions et des équilibres écologiques.
5. L'adaptation aux perturbations naturelles et aux transformations humaines.

## 1.2. Les principes fondateurs

Le jeu repose sur les principes suivants.

**La Nature est le joueur.** Les plantes, les animaux, les micro-organismes, les sols, l'eau et le climat constituent les éléments centraux du gameplay.

**La diversité est une force.** La richesse d'un écosystème ne se mesure pas simplement au nombre d'individus, mais à la diversité des espèces, des fonctions écologiques et des interactions.

**Le contrôle est progressif.** Le joueur commence par influencer les organismes les plus simples et développe progressivement sa capacité à agir sur des populations et des dynamiques écologiques complexes.

**L'écosystème doit pouvoir devenir autonome.** Le joueur ne doit pas être obligé d'intervenir constamment. Un environnement bien construit doit pouvoir s'autoréguler partiellement.

**La civilisation n'est pas nécessairement l'ennemie.** Elle peut dégrader les écosystèmes, mais également apprendre, s'adapter et développer des activités compatibles avec la biodiversité.

**Le jeu récompense la construction plutôt que la destruction.** La satisfaction du joueur provient de la création d'un monde vivant, de la découverte de synergies et de l'observation de son évolution.

## 1.3. Genre et expérience recherchée

- Genre : stratégie en temps réel, gestion de ressources, simulation écologique.
- Vue : isométrique ou perspective 3D avec caméra oblique.
- Plateau : territoire découpé en cases ou cellules spatiales.
- Temps : temps réel avec possibilité de pause et d'accélération.
- Mode principal : campagne et scénarios.
- Mode complémentaire : bac à sable.
- Plateforme initiale envisagée : PC.
- Moteur recommandé : Unity.

Le jeu doit être accessible sans connaissances préalables en écologie, tout en proposant une profondeur stratégique importante.

---

# 2. UNIVERS ET ENVIRONNEMENT

## 2.1. Le territoire

Chaque partie se déroule sur une carte représentant un territoire naturel.

La carte est composée de cellules hexagonales ou carrées. Chaque cellule possède des caractéristiques environnementales :

- Type de sol.
- Altitude.
- Humidité.
- Température.
- Ensoleillement.
- Disponibilité en eau.
- Fertilité.
- Type d'habitat.
- Couverture végétale.
- Pression humaine.

Les cellules ne sont pas indépendantes : l'eau, les espèces, les nutriments et les perturbations peuvent circuler entre elles.

Le territoire doit être visuellement riche, mais suffisamment lisible pour permettre une gestion stratégique.

## 2.2. Les principaux biomes

Les environnements disponibles comprennent notamment :

| Biome | Caractéristiques |
|---|---|
| Forêt tempérée | Arbres caducs, sous-bois, champignons, mammifères |
| Forêt boréale | Conifères, mousses, grands mammifères |
| Prairie | Graminées, fleurs, herbivores, pollinisateurs |
| Savane | Herbes, arbres dispersés, grands troupeaux |
| Zone humide | Marais, roseaux, amphibiens, oiseaux |
| Milieu aquatique | Rivières, lacs, poissons, plantes aquatiques |
| Milieu méditerranéen | Garrigue, sécheresse, végétation adaptée au feu |
| Montagne | Étagement climatique, espèces spécialisées |
| Littoral | Dunes, marais salants, oiseaux migrateurs |

Chaque biome possède ses contraintes, ses espèces caractéristiques et ses dynamiques écologiques.

Les biomes peuvent également se rencontrer et former des zones de transition particulièrement intéressantes pour la biodiversité.

## 2.3. Le temps et les saisons

Le monde évolue au fil des saisons.

Les saisons influencent :

- La croissance végétale.
- Les périodes de floraison.
- La reproduction animale.
- Les migrations.
- Les disponibilités en eau.
- Les températures.
- Les risques d'incendie.
- Les ressources alimentaires.

Le cycle saisonnier constitue une mécanique importante du gameplay.

Le joueur doit anticiper les changements plutôt que simplement réagir aux événements.

---

# 3. LE JOUEUR : INCARNER LA NATURE

## 3.1. Trois niveaux de maîtrise

La progression du joueur repose sur trois niveaux de pouvoir qui restent disponibles tout au long de la partie.

**Niveau A — Créer les conditions**

Le joueur transforme les habitats et les conditions environnementales afin de favoriser l'apparition et le développement des espèces.

Exemples :
- Créer une mare.
- Favoriser une prairie fleurie.
- Développer une forêt.
- Améliorer la fertilité du sol.
- Favoriser la présence de zones humides.

**Niveau B — Influencer les populations**

Le joueur agit sur les organismes et leurs populations.

Exemples :
- Favoriser la reproduction.
- Attirer des animaux.
- Encourager la dispersion.
- Réguler une population.
- Favoriser les interactions entre espèces.

**Niveau C — Coordonner les dynamiques écologiques**

Le joueur peut agir sur des populations entières et des phénomènes à grande échelle.

Exemples :
- Guider un troupeau de bisons.
- Favoriser une migration saisonnière.
- Déplacer une population vers un habitat adapté.
- Favoriser la dispersion d'une espèce.
- Influencer les équilibres entre prédateurs et herbivores.

Ces niveaux ne remplacent pas les précédents : ils enrichissent les possibilités d'action.

## 3.2. Le contrôle n'est pas une commande absolue

Une espèce conserve ses besoins biologiques et ses comportements.

Le joueur peut influencer les déplacements d'un troupeau, mais ne peut pas lui imposer de traverser une zone dépourvue de nourriture ou d'eau.

Il peut favoriser la reproduction d'une espèce, mais celle-ci reste soumise à la qualité de son habitat et à ses ressources.

Cette règle est fondamentale : le joueur contrôle progressivement la Nature, mais ne peut jamais totalement s'affranchir de ses lois.

---

# 4. LES RESSOURCES

Le joueur dispose de cinq ressources principales.

## 4.1. Énergie vitale

Ressource nécessaire à l'apparition et au développement des organismes.

Utilisations :
- Favoriser la croissance végétale.
- Introduire certaines espèces.
- Accélérer la régénération d'un habitat.
- Favoriser la reproduction.

## 4.2. Eau

Ressource fondamentale pour le fonctionnement des écosystèmes.

Utilisations :
- Créer des mares.
- Développer des zones humides.
- Favoriser certaines espèces.
- Maintenir les habitats aquatiques.
- Influencer l'humidité des sols.

## 4.3. Fertilité

Représente la capacité du sol à soutenir la production biologique.

Elle dépend notamment :
- De la matière organique.
- De la décomposition.
- Des micro-organismes.
- Des champignons.
- Des cycles nutritifs.
- De l'érosion.

## 4.4. Influence naturelle

Ressource permettant d'agir directement sur les phénomènes environnementaux.

Utilisations :
- Influencer les précipitations.
- Orienter les vents.
- Favoriser la dispersion des graines.
- Influencer les migrations.
- Déclencher certains phénomènes naturels.

L'influence naturelle ne doit pas permettre de modifier arbitrairement la météo : elle agit sur des tendances ou des probabilités, dans les limites du système climatique du jeu.

## 4.5. Connaissance écologique

Ressource de progression permettant de débloquer de nouvelles capacités.

Elle est obtenue en :
- Découvrant de nouvelles espèces.
- Créant des associations écologiques.
- Atteignant des objectifs de biodiversité.
- Observant des interactions.
- Restaurer des habitats dégradés.
- Réussissant des défis écologiques.

La connaissance écologique est principalement une ressource de progression, et non une ressource à dépenser pour chaque action.

## 4.6. La résilience : un indicateur global

La résilience n'est pas une ressource consommable.

Elle mesure la capacité de l'écosystème à :
- Résister aux perturbations.
- Se régénérer.
- Maintenir ses fonctions.
- Éviter les effondrements de populations.
- Conserver sa biodiversité.

Elle dépend de plusieurs facteurs : diversité des espèces, diversité fonctionnelle, connectivité, qualité des sols et équilibre des interactions.

---

# 5. LE CATALOGUE DES ESPÈCES

Le catalogue des espèces constitue l'un des éléments centraux du jeu.

Chaque espèce doit être représentée par un objet de jeu disposant de caractéristiques biologiques, écologiques et comportementales.

## 5.1. Catégories

Le catalogue comprend :

**Végétaux**
- Arbres.
- Arbustes.
- Plantes herbacées.
- Graminées.
- Fleurs sauvages.
- Plantes aquatiques.

**Animaux**
- Mammifères.
- Oiseaux.
- Reptiles.
- Amphibiens.
- Poissons.

**Invertébrés**
- Insectes pollinisateurs.
- Insectes prédateurs.
- Décomposeurs.
- Autres invertébrés.

**Organismes du sol**
- Champignons.
- Bactéries.
- Micro-organismes.
- Vers de terre.

Les organismes du sol ne sont pas nécessairement représentés individuellement sur la carte. Ils peuvent être modélisés sous forme de populations ou de composantes environnementales.

## 5.2. Caractéristiques d'une espèce

Chaque espèce dispose d'une fiche descriptive contenant :

| Propriété | Description |
|---|---|
| Nom | Nom commun et nom scientifique |
| Catégorie | Végétal, mammifère, insecte, etc. |
| Habitat | Milieux préférentiels |
| Température | Plage de tolérance |
| Humidité | Besoins hydriques |
| Nourriture | Ressources nécessaires |
| Reproduction | Mode et rythme |
| Croissance | Vitesse de développement |
| Mobilité | Capacité de déplacement |
| Longévité | Durée de vie |
| Prédateurs | Espèces pouvant la consommer |
| Proies | Espèces qu'elle consomme |
| Interactions | Pollinisation, symbiose, compétition, etc. |
| Fonctions | Rôle écologique |
| Sensibilité | Maladies et perturbations |

Les caractéristiques doivent être définies de manière simplifiée, cohérente et configurable.

Il n'est pas nécessaire de reproduire intégralement la biologie réelle : le modèle doit avant tout être suffisamment crédible pour soutenir les mécaniques de jeu.

## 5.3. Les populations

Pour éviter de devoir simuler individuellement des milliers d'organismes, le jeu utilise une représentation hybride.

- Les grands animaux sont représentés individuellement ou en petits groupes visibles.
- Les insectes peuvent être représentés par des essaims ou des populations.
- Les végétaux sont représentés individuellement lorsqu'ils sont visuellement importants.
- Les petites plantes peuvent être regroupées en populations par cellule.
- Les organismes microscopiques sont représentés par des indicateurs de sol.

Cette architecture permet de conserver un monde visuellement vivant sans rendre la simulation trop coûteuse.

---

# 6. LA PROGRESSION ET L'ARBRE DE CONNAISSANCES

## 6.1. Principe général

La progression est conditionnée par les découvertes et la construction de l'écosystème.

Le joueur ne débloque pas une nouvelle capacité uniquement en accumulant des points : il doit avoir créé les conditions écologiques qui la rendent possible.

## 6.2. Les cinq stades de maîtrise

**Stade 1 — L'émergence**

Espèces pionnières :
- Mousses.
- Lichens.
- Graminées.
- Fleurs sauvages.
- Petits insectes.

Capacités :
- Semer.
- Favoriser la croissance.
- Améliorer les sols.
- Introduire des plantes pionnières.

**Stade 2 — La diversification**

Espèces :
- Arbustes.
- Jeunes arbres.
- Pollinisateurs.
- Oiseaux.
- Petits mammifères.
- Champignons.

Capacités :
- Développer les habitats.
- Favoriser les interactions.
- Introduire des espèces animales.
- Influencer les populations.

**Stade 3 — Les écosystèmes complexes**

Espèces :
- Arbres matures.
- Cerfs.
- Sangliers.
- Renards.
- Rapaces.
- Amphibiens.
- Poissons.

Capacités :
- Favoriser la reproduction.
- Influencer les déplacements.
- Réguler les populations.
- Développer les chaînes alimentaires.

**Stade 4 — Les grands équilibres**

Espèces :
- Bisons.
- Grands herbivores.
- Loups.
- Grands prédateurs.
- Espèces migratrices.

Capacités :
- Guider des troupeaux.
- Favoriser les migrations.
- Coordonner des populations.
- Développer les corridors écologiques.

**Stade 5 — La régulation globale**

Capacités :
- Influencer les cycles saisonniers.
- Favoriser les migrations à grande échelle.
- Coordonner plusieurs habitats.
- Favoriser les dynamiques de régénération.
- Maintenir les équilibres à l'échelle du territoire.

## 6.3. Les spécialisations

L'arbre de progression doit proposer plusieurs branches.

- Maîtrise végétale.
- Maîtrise aquatique.
- Maîtrise des pollinisateurs.
- Maîtrise des sols.
- Maîtrise des populations animales.
- Maîtrise des prédateurs.
- Maîtrise des migrations.
- Maîtrise des phénomènes climatiques.

Les spécialisations permettent de développer différentes stratégies sans imposer un parcours unique.

---

# 7. LE GAMEPLAY : LES ACTIONS DU JOUEUR

Les actions doivent être accessibles depuis une interface simple, inspirée des RTS classiques.

## 7.1. Actions végétales

- Planter une espèce.
- Semer une prairie.
- Favoriser une espèce existante.
- Développer une forêt.
- Créer une haie.
- Favoriser la régénération naturelle.
- Introduire des plantes aquatiques.

## 7.2. Actions animales

- Introduire une population.
- Favoriser la reproduction.
- Attirer une population.
- Encourager la dispersion.
- Influencer les déplacements.
- Guider un troupeau.
- Favoriser les migrations.

## 7.3. Actions environnementales

- Créer une mare.
- Favoriser un cours d'eau.
- Modifier localement l'humidité.
- Favoriser la formation d'humus.
- Influencer les vents.
- Favoriser les précipitations.
- Favoriser la dispersion des graines.

## 7.4. Actions écologiques

- Favoriser la pollinisation.
- Développer les relations entre espèces.
- Favoriser les interactions prédateur-proie.
- Favoriser la décomposition.
- Réguler une espèce trop abondante.
- Restaurer un habitat.
- Créer un corridor écologique.

Chaque action doit avoir :
- Un coût.
- Une portée.
- Une durée éventuelle.
- Des conditions d'utilisation.
- Des effets directs et indirects.
- Des conséquences écologiques possibles.

---

# 8. LES INTERACTIONS ÉCOLOGIQUES

C'est l'un des systèmes les plus importants du jeu.

Les espèces ne sont pas indépendantes : elles forment un réseau d'interactions.

## 8.1. Types d'interactions

**Prédation**

Un organisme consomme un autre organisme.

Exemple : renards et lapins.

**Herbivorie**

Un animal consomme des végétaux.

Exemple : cerfs et jeunes pousses.

**Pollinisation**

Un organisme facilite la reproduction d'une plante.

Exemple : abeilles et fleurs.

**Dispersion**

Un organisme favorise la propagation d'une autre espèce.

Exemple : oiseaux et graines.

**Décomposition**

Les organismes décomposeurs transforment la matière organique et contribuent au recyclage des nutriments.

**Compétition**

Plusieurs espèces utilisent les mêmes ressources ou habitats.

**Symbiose et mutualisme**

Deux organismes bénéficient d'une interaction.

Exemple : arbres et champignons mycorhiziens.

## 8.2. Les chaînes alimentaires

Le jeu doit permettre de visualiser les principales chaînes alimentaires.

Exemple :

Prairie → Lapins → Renards.

Autre exemple :

Végétation aquatique → Insectes → Amphibiens → Oiseaux prédateurs.

Les chaînes alimentaires peuvent se combiner pour former des réseaux trophiques.

Le joueur doit pouvoir identifier les relations manquantes ou déséquilibrées.

## 8.3. Les synergies

Certaines associations d'espèces créent des bénéfices supplémentaires.

Exemples :
- Haies + pollinisateurs + cultures.
- Arbres + champignons + micro-organismes.
- Mare + roseaux + amphibiens.
- Prairie + herbivores + décomposeurs.
- Forêt diversifiée + oiseaux + prédateurs.

Ces synergies constituent une source importante de progression et de récompense.

Elles doivent cependant rester dépendantes des conditions locales, plutôt que fonctionner comme des bonus automatiques.

---

# 9. LES DÉSÉQUILIBRES ET LES PERTURBATIONS

Les perturbations constituent un moteur central du gameplay.

Le joueur doit apprendre à anticiper et gérer les risques.

## 9.1. Les risques naturels

**Incendies**

Facteurs :
- Sécheresse.
- Température élevée.
- Accumulation de biomasse.
- Conditions météorologiques.
- Végétation inflammable.

Conséquences :
- Destruction de végétation.
- Mortalité animale.
- Modification des habitats.
- Érosion éventuelle.

La régénération post-incendie doit faire partie du gameplay.

**Maladies**

Facteurs :
- Densité de population.
- Sensibilité des espèces.
- Conditions environnementales.
- Transmission entre individus.

Conséquences :
- Mortalité.
- Réduction de la reproduction.
- Déclin d'une population.

**Sécheresses**

Conséquences :
- Diminution de la disponibilité en eau.
- Stress végétal.
- Déplacement des animaux.
- Risques d'incendie.

**Inondations**

Conséquences :
- Modification des habitats.
- Déplacement des populations.
- Érosion.
- Régénération de certaines zones humides.

**Tempêtes**

Conséquences :
- Chute d'arbres.
- Destruction d'habitats.
- Dispersion des organismes.
- Modification du paysage.

## 9.2. Les déséquilibres biologiques

Le jeu doit également gérer :

- Surpopulation d'une espèce.
- Surpâturage.
- Monoculture.
- Espèces invasives.
- Disparition de prédateurs.
- Dégradation des sols.
- Prolifération d'algues.
- Isolement des populations.

## 9.3. Les risques ne sont pas toujours négatifs

Une perturbation peut également contribuer à la régénération.

Un incendie modéré peut favoriser certaines espèces pionnières. Une crue peut enrichir des sols. La présence d'herbivores peut maintenir une prairie ouverte.

Le jeu doit donc éviter de présenter toute perturbation comme une catastrophe.

L'objectif est de comprendre les dynamiques et d'en limiter les conséquences destructrices, sans chercher à supprimer tous les changements naturels.

---

# 10. LA CIVILISATION HUMAINE

## 10.1. Une civilisation autonome

La civilisation est contrôlée par une intelligence artificielle.

Elle possède :
- Une population.
- Des besoins alimentaires.
- Des besoins en matériaux.
- Des besoins en eau.
- Des besoins en espace.
- Des infrastructures.
- Des orientations économiques.

Elle évolue sans être directement commandée par le joueur Nature.

## 10.2. Les bâtiments et infrastructures

La civilisation peut construire :

- Habitations.
- Champs agricoles.
- Routes.
- Exploitations forestières.
- Moulins.
- Barrages.
- Villages.
- Villes.
- Infrastructures industrielles.

Chaque infrastructure transforme son environnement.

Une route fragmente les habitats. Un champ transforme la végétation. Un barrage modifie le fonctionnement d'une rivière.

## 10.3. Les trajectoires de développement

La civilisation peut suivre différentes orientations :

1. Expansion intensive.
2. Développement agricole.
3. Industrialisation.
4. Gestion raisonnée des ressources.
5. Développement symbiotique avec la nature.

Ces orientations ne sont pas des choix directs du joueur. Elles résultent des conditions économiques, environnementales et des possibilités d'adaptation de la civilisation.

## 10.4. Coopération et coexistence

Le joueur peut favoriser des conditions permettant à la civilisation de développer des pratiques compatibles avec la biodiversité.

Exemples :
- Agroforesterie.
- Haies agricoles.
- Zones humides protégées.
- Corridors écologiques.
- Agriculture diversifiée.
- Villes végétalisées.
- Gestion durable des ressources.

La coexistence constitue une voie de réussite particulièrement intéressante.

---

# 11. CONDITIONS DE RÉUSSITE ET OBJECTIFS

Le jeu ne doit pas se limiter à un score unique.

Il propose plusieurs indicateurs complémentaires.

## 11.1. Indicateurs écologiques

- Richesse spécifique.
- Diversité fonctionnelle.
- État des populations.
- Qualité des sols.
- Qualité de l'eau.
- Connectivité des habitats.
- Fonctionnement des chaînes trophiques.
- Résilience écologique.

## 11.2. Indicateurs de coexistence

- Part du territoire conservant des habitats naturels.
- Fragmentation écologique.
- Compatibilité des activités humaines.
- Disponibilité des ressources.
- État des écosystèmes à proximité des villes.

## 11.3. Les objectifs de scénario

Chaque scénario peut proposer plusieurs objectifs :

- Restaurer une forêt dégradée.
- Faire revenir une espèce disparue localement.
- Développer une prairie riche en pollinisateurs.
- Restaurer une rivière.
- Créer un corridor écologique.
- Maintenir une population de grands herbivores.
- Préserver un écosystème face à une sécheresse.
- Accompagner une civilisation vers un développement durable.

La réussite peut être obtenue de différentes manières.

La victoire ultime consiste à obtenir un écosystème suffisamment diversifié, fonctionnel et résilient pour se maintenir avec peu d'interventions du joueur.

---

# 12. STRUCTURE DES PARTIES ET MODES DE JEU

## 12.1. Campagne

La campagne accompagne la progression du joueur à travers plusieurs environnements.

Exemples de scénarios :

1. Les premières pousses : développer un environnement pionnier.
2. La forêt renaissante : construire un écosystème forestier.
3. La prairie vivante : développer des interactions entre plantes et herbivores.
4. Le retour des grands troupeaux : rétablir les populations de grands mammifères.
5. La rivière oubliée : restaurer un écosystème aquatique.
6. La civilisation grandissante : gérer les pressions humaines.
7. Le monde résilient : développer un territoire autonome et équilibré.

Chaque scénario introduit de nouvelles mécaniques.

## 12.2. Bac à sable

Le mode bac à sable permet de créer librement un environnement.

Paramètres :
- Taille de la carte.
- Biome.
- Climat.
- Ressources initiales.
- Présence humaine.
- Espèces disponibles.
- Intensité des perturbations.
- Vitesse du temps.

Ce mode permet également de tester les mécaniques écologiques.

## 12.3. Difficulté

La difficulté peut être modulée selon :

- Ressources disponibles.
- Pression humaine.
- Intensité des perturbations.
- Vitesse de croissance des espèces.
- Difficulté de régulation.
- Prévisibilité des événements.

---

# 13. INTERFACE ET ERGONOMIE

## 13.1. Philosophie

L'interface doit reprendre la lisibilité des RTS classiques.

L'écran principal comprend :

**Zone centrale :** la carte du territoire, les espèces, les animations et les interactions.

**Barre supérieure :** ressources, indicateurs écologiques, saison et progression.

**Panneau inférieur :** actions disponibles et catalogue des espèces.

**Panneau latéral :** informations détaillées sur une espèce, un habitat ou une population sélectionnée.

## 13.2. Sélection des espèces

Un clic sur une espèce permet d'afficher :

- Son nom.
- Sa population.
- Son état.
- Ses besoins.
- Son habitat.
- Ses interactions.
- Ses déplacements.
- Les risques éventuels.

## 13.3. Cartes d'analyse

Plusieurs modes d'affichage doivent être disponibles :

- Carte des habitats.
- Carte de biodiversité.
- Carte de fertilité.
- Carte de disponibilité en eau.
- Carte de température.
- Carte des populations.
- Carte des interactions.
- Carte des risques.
- Carte de connectivité écologique.

Ces couches doivent rester facultatives afin de ne pas surcharger l'expérience.

## 13.4. Interface de découverte

Les nouvelles espèces, interactions et capacités doivent être présentées avec des illustrations, de courtes descriptions et des informations pédagogiques.

L'information scientifique doit être accessible sans imposer la lecture de longues fiches.

---

# 14. DIRECTION ARTISTIQUE

## 14.1. Références visuelles

La référence principale est l'esthétique d'Age of Empires I et II.

L'objectif n'est pas de reproduire leurs graphismes, mais de reprendre leurs qualités :

- Lecture immédiate de la carte.
- Unités facilement identifiables.
- Décors riches mais non surchargés.
- Couleurs naturelles.
- Perspective isométrique.
- Animations simples et expressives.
- Interface fonctionnelle.
- Bonne lisibilité à distance.

Le jeu doit avoir une identité visuelle chaleureuse, naturelle et intemporelle.

## 14.2. Modélisation

Les objets doivent être réalisés en 3D, avec une esthétique stylisée semi-réaliste.

Caractéristiques :
- Modèles relativement simples.
- Textures naturelles.
- Géométrie lisible.
- Silhouettes distinctes.
- Palette de couleurs cohérente.
- Niveau de détail adapté à la distance de caméra.

Les modèles ne doivent pas rechercher le photoréalisme.

## 14.3. Végétation

La végétation constitue une part majeure du décor.

Chaque espèce importante doit disposer d'un modèle reconnaissable.

Les arbres doivent notamment pouvoir être représentés à différents stades :
- Jeune pousse.
- Jeune arbre.
- Arbre adulte.
- Arbre sénescent.

Les prairies doivent être composées de plusieurs espèces et varier selon les saisons.

Les animations végétales doivent rester discrètes :
- Mouvement sous le vent.
- Oscillation des tiges.
- Mouvement des feuilles.
- Croissance progressive.
- Floraison.
- Changement saisonnier.

## 14.4. Animaux

Les animaux doivent être particulièrement soignés.

Ils doivent posséder :
- Un modèle 3D identifiable.
- Des animations de déplacement.
- Des animations de repos.
- Des animations alimentaires.
- Des animations sociales.
- Des animations de reproduction.
- Des réactions à l'environnement.

Pour les grands mammifères, prévoir notamment :
- Marche.
- Course.
- Broutage.
- Boisson.
- Repos.
- Déplacement en groupe.
- Réaction à un danger.

Les animaux doivent se déplacer de manière crédible, sans donner l'impression de simples unités militaires.

## 14.5. Animation et comportement

Les mouvements doivent être fluides et variés.

Éviter les déplacements trop mécaniques et les changements brusques de direction.

Les animaux doivent pouvoir :
- Se regrouper.
- Se disperser.
- Suivre un individu.
- Éviter des obstacles.
- Chercher de la nourriture.
- Se reposer.
- Changer de direction progressivement.

## 14.6. Effets visuels

Les effets doivent rester subtils :

- Ondulations de l'eau.
- Vent dans les arbres.
- Feuilles qui tombent.
- Pollen en suspension.
- Insectes en mouvement.
- Reflets.
- Pluie.
- Neige.
- Brouillard léger.
- Poussière.

La priorité est de rendre le monde vivant, pas de multiplier les effets spectaculaires.

## 14.7. Palette graphique

Privilégier :
- Verts naturels.
- Bruns terreux.
- Ocres.
- Bleus doux.
- Couleurs florales ponctuelles.
- Lumières chaudes.

Le contraste doit permettre de distinguer les espèces et les habitats.

---

# 15. SON ET AMBIANCE

L'environnement sonore doit renforcer l'impression d'un monde vivant.

Chaque biome possède une ambiance spécifique.

Exemples :
- Forêt : oiseaux, vent, bruissement des feuilles.
- Prairie : insectes, oiseaux, herbes.
- Rivière : eau, grenouilles, oiseaux aquatiques.
- Montagne : vent, sons animaux plus espacés.
- Marais : amphibiens, insectes, oiseaux.

Les saisons modifient également les ambiances.

La musique doit être discrète, orchestrale ou acoustique, avec des variations selon l'évolution du territoire.

Les événements importants peuvent déclencher de courtes séquences musicales.

L'interface sonore doit être informative sans devenir intrusive.

---

# 16. SPÉCIFICATION TECHNIQUE : UNITY

## 16.1. Choix du moteur

Unity est le moteur recommandé pour le premier développement.

Il permet :
- La création d'environnements 3D.
- La gestion d'une caméra isométrique.
- L'animation des animaux.
- La simulation des populations.
- La création d'interfaces.
- L'utilisation de systèmes de particules.
- La gestion de grandes cartes.
- La production d'une version PC.

URP (Universal Render Pipeline) est recommandé pour le rendu initial, afin de conserver de bonnes performances et une esthétique stylisée.

## 16.2. Architecture générale

Le projet doit être modulaire.

Les principaux systèmes sont :

**WorldManager**
- Création de la carte.
- Gestion des cellules.
- Gestion des biomes.
- Gestion des saisons.

**EnvironmentSystem**
- Eau.
- Sols.
- Température.
- Humidité.
- Fertilité.
- Météo.

**SpeciesManager**
- Catalogue des espèces.
- Introduction des populations.
- Croissance.
- Mortalité.
- Reproduction.

**AnimalAI**
- Déplacements.
- Recherche alimentaire.
- Comportements sociaux.
- Migration.
- Évitement.

**VegetationSystem**
- Croissance.
- Dispersion.
- Floraison.
- Régénération.

**EcologySystem**
- Prédation.
- Pollinisation.
- Compétition.
- Décomposition.
- Interactions écologiques.

**PlayerNatureController**
- Actions du joueur.
- Gestion des ressources.
- Capacités débloquées.
- Influence sur les espèces.

**CivilizationAI**
- Expansion.
- Agriculture.
- Exploitation des ressources.
- Construction.
- Adaptation.

**EventSystem**
- Incendies.
- Maladies.
- Sécheresses.
- Inondations.
- Tempêtes.

**ProgressionSystem**
- Connaissances.
- Déblocages.
- Objectifs.
- Scénarios.

**UIManager**
- Interface.
- Sélection.
- Indicateurs.
- Cartes d'analyse.

## 16.3. Données des espèces

Les espèces doivent être définies dans des fichiers de données indépendants du code.

Utiliser des ScriptableObjects Unity ou des fichiers JSON/YAML selon les besoins.

Chaque espèce possède une définition commune et des paramètres spécifiques.

Cela permettra d'ajouter de nouvelles espèces sans modifier les systèmes fondamentaux.

## 16.4. Simulation hybride

La simulation doit combiner trois niveaux :

**Niveau individuel**

Pour les grands animaux visibles et les organismes importants.

Chaque individu dispose de :
- Position.
- État.
- Besoins.
- Comportement.
- Énergie.
- État de santé.

**Niveau population**

Pour les espèces nombreuses.

La population est représentée par des agrégats numériques associés à des cellules ou habitats.

**Niveau écosystème**

Pour les organismes microscopiques, les sols et les processus collectifs.

Cette approche permet de limiter le coût informatique tout en conservant une représentation visuelle crédible.

## 16.5. Gestion du temps

Le temps de simulation doit être indépendant du framerate.

Les systèmes écologiques peuvent être mis à jour à différentes fréquences.

Exemple :
- Animation : chaque frame.
- Déplacements : plusieurs fois par seconde.
- Interactions animales : périodiquement.
- Croissance végétale : à intervalles réguliers.
- Reproduction : à intervalles plus longs.
- Évolution des sols : à intervalles encore plus longs.

La simulation doit rester cohérente lorsque le joueur met le jeu en pause ou accélère le temps.

## 16.6. Optimisation

Prévoir :
- LOD pour les modèles 3D.
- Instancing pour la végétation.
- Culling des objets hors champ.
- Agrégation des populations.
- Mise à jour différenciée des systèmes.
- Limitation des calculs individuels.
- Gestion efficace des animations.

Le jeu doit conserver une bonne fluidité avec de nombreux organismes visibles.

---

# 17. SPÉCIFICATION DE L'INTELLIGENCE ARTIFICIELLE ANIMALE

## 17.1. Principe

Les animaux ne doivent pas être de simples objets qui attendent les ordres du joueur.

Ils doivent posséder des comportements autonomes.

Leur comportement dépend :
- Des besoins.
- De l'environnement.
- De la disponibilité des ressources.
- Des interactions sociales.
- Des risques.
- Des saisons.

## 17.2. Comportements de base

Chaque animal peut avoir plusieurs états :

- Idle : repos ou observation.
- Wander : déplacement exploratoire.
- SeekFood : recherche de nourriture.
- Eat : alimentation.
- Drink : hydratation.
- Rest : repos.
- Socialize : interaction sociale.
- Reproduce : reproduction.
- Flee : fuite.
- Follow : suivi d'un groupe.
- Migrate : migration.

Les transitions sont conditionnées par l'état de l'animal et son environnement.

## 17.3. Comportements collectifs

Les espèces grégaires doivent pouvoir former des groupes.

Exemples :
- Troupeaux de bisons.
- Troupeaux de cerfs.
- Meutes de loups.
- Volées d'oiseaux.
- Bancs de poissons.

Prévoir des comportements de cohésion, séparation, alignement, suivi et évitement.

## 17.4. Migration

La migration constitue une mécanique avancée.

Elle doit intégrer :
- La disponibilité alimentaire.
- Les ressources en eau.
- Les conditions climatiques.
- La saison.
- La connectivité des habitats.
- Les obstacles.
- Les zones de repos.

Le joueur peut progressivement influencer ces mouvements.

---

# 18. SPÉCIFICATION DE LA CIVILISATION IA

La civilisation doit posséder une IA indépendante.

Elle prend des décisions en fonction de ses besoins et des ressources disponibles.

Son fonctionnement peut reposer sur plusieurs priorités :

1. Nourrir la population.
2. Assurer l'accès à l'eau.
3. Construire des habitations.
4. Développer les infrastructures.
5. Exploiter les ressources.
6. Améliorer sa production.
7. S'adapter aux contraintes environnementales.

La civilisation peut apprendre de ses expériences.

Exemple : des inondations répétées peuvent favoriser des aménagements hydrauliques. Une baisse de fertilité peut encourager une diversification agricole.

Les décisions humaines doivent être compréhensibles pour le joueur et produire des conséquences visibles.

---

# 19. MÉTHODE DE DÉVELOPPEMENT ET PRIORISATION

Il est essentiel de ne pas chercher à développer immédiatement toutes les fonctionnalités.

Le jeu doit être construit progressivement, en validant d'abord les mécaniques fondamentales.

## Phase 1 — Prototype jouable

Objectif : vérifier que le gameplay central fonctionne.

Fonctionnalités :
- Carte isométrique.
- Grille de cellules.
- Sols et humidité.
- Quelques espèces végétales.
- Croissance et disparition.
- Quelques espèces animales.
- Déplacements autonomes.
- Ressources du joueur.
- Actions de plantation et d'introduction.

Livrable : une petite carte sur laquelle le joueur peut développer un premier écosystème.

## Phase 2 — Simulation écologique

Ajouter :
- Reproduction.
- Mortalité.
- Besoins alimentaires.
- Pollinisation.
- Prédation.
- Compétition.
- Interactions entre espèces.
- Premiers déséquilibres.

Livrable : un écosystème capable d'évoluer de manière autonome.

## Phase 3 — Progression du joueur

Ajouter :
- Connaissances écologiques.
- Déblocages.
- Arbre de progression.
- Contrôle progressif des espèces.
- Influence sur les populations.
- Premières migrations.

Livrable : un véritable jeu de stratégie avec une progression.

## Phase 4 — Civilisation

Ajouter :
- Village.
- Population humaine.
- Champs.
- Routes.
- Exploitation des ressources.
- Expansion.
- Pression sur les habitats.
- Adaptation humaine.

Livrable : une interaction stratégique entre Nature et civilisation.

## Phase 5 — Perturbations et résilience

Ajouter :
- Incendies.
- Maladies.
- Sécheresses.
- Inondations.
- Événements saisonniers.
- Régénération.
- Résilience écologique.

Livrable : un monde vivant soumis à des contraintes dynamiques.

## Phase 6 — Direction artistique finale

Améliorer :
- Modèles 3D.
- Textures.
- Animations.
- Végétation.
- Eau.
- Lumières.
- Effets climatiques.
- Sons.
- Interface.

Livrable : une version visuellement aboutie.

## Phase 7 — Campagne et contenu

Ajouter :
- Biomes supplémentaires.
- Espèces.
- Scénarios.
- Objectifs.
- Tutoriel.
- Équilibrage.
- Sauvegarde et chargement.
- Optimisation.

Livrable : une première version complète du jeu.

---

# 20. PREMIER PROTOTYPE : PÉRIMÈTRE FONCTIONNEL

Le premier prototype doit rester volontairement limité.

Il doit permettre de tester la boucle de gameplay fondamentale avant d'investir dans la production de nombreux assets.

## 20.1. Carte

Une carte de taille modeste comprenant :
- Une prairie.
- Une forêt.
- Une rivière.
- Une mare.
- Quelques zones de transition.

## 20.2. Espèces

Un premier catalogue d'environ 15 espèces :

**Végétaux**
1. Graminées.
2. Trèfle.
3. Fleurs sauvages.
4. Ronce.
5. Bouleau.
6. Chêne.

**Animaux**
7. Abeille.
8. Papillon.
9. Lapin.
10. Souris.
11. Cerf.
12. Renard.
13. Oiseau insectivore.
14. Grenouille.

**Organismes du sol**
15. Champignons décomposeurs.

Ces espèces permettent déjà de tester différentes interactions écologiques.

## 20.3. Mécaniques

Le prototype doit permettre :

- De planter des végétaux.
- De favoriser leur croissance.
- De créer une mare.
- D'introduire des animaux.
- D'observer leurs déplacements.
- De gérer les populations.
- De simuler la reproduction.
- De simuler la prédation.
- D'observer les conséquences d'un déséquilibre.
- De découvrir de nouvelles capacités.

La civilisation humaine peut être absente de cette première version.

Il est préférable de valider d'abord le plaisir de construire et d'observer un écosystème.

## 20.4. Critères de validation

Le prototype est considéré comme satisfaisant lorsque :

- Le joueur comprend rapidement comment agir.
- Les espèces se développent sans intervention permanente.
- Les interactions produisent des conséquences visibles.
- Les déséquilibres peuvent être anticipés et corrigés.
- La progression apporte de nouvelles possibilités.
- Le joueur a envie de continuer à développer son territoire.

---

# 21. PRINCIPES DE QUALITÉ ET POINTS DE VIGILANCE

Plusieurs risques doivent être anticipés.

**Risque 1 : une simulation trop complexe.**

La solution consiste à privilégier des modèles simplifiés, des règles compréhensibles et des conséquences visibles.

**Risque 2 : un gameplay trop passif.**

Le joueur doit toujours disposer de décisions intéressantes : anticiper, développer, diversifier, réguler, explorer et expérimenter.

**Risque 3 : une interface trop technique.**

Les informations écologiques doivent être accessibles progressivement. Le joueur doit pouvoir jouer sans connaître le vocabulaire scientifique.

**Risque 4 : une nature trop contrôlable.**

Les espèces doivent conserver une autonomie. Le joueur influence le vivant sans pouvoir ignorer ses contraintes.

**Risque 5 : une civilisation réduite à un ennemi.**

L'interaction doit être suffisamment riche pour permettre des trajectoires de coopération.

**Risque 6 : une esthétique trop réaliste.**

La lisibilité et l'identité visuelle doivent rester proches des RTS classiques. Les animaux et les végétaux doivent être immédiatement reconnaissables.

**Risque 7 : trop de contenu avant d'avoir validé le gameplay.**

La priorité est de construire un petit monde vivant et amusant, puis d'étendre progressivement les espèces, les biomes et les mécaniques.

---

# 22. PHILOSOPHIE FINALE DU JEU

NATURA doit proposer une expérience différente des jeux de stratégie traditionnels.

Le joueur ne cherche pas à posséder le territoire, à éliminer des adversaires ou à accumuler une puissance militaire.

Il cherche à comprendre un environnement, à construire des interactions favorables et à développer un monde capable de fonctionner de manière autonome.

Le plaisir du jeu repose sur plusieurs expériences :

- Voir une prairie se transformer progressivement.
- Observer le retour des pollinisateurs.
- Découvrir qu'une espèce peut en favoriser plusieurs autres.
- Voir un troupeau traverser le territoire.
- Restaurer une forêt.
- Prévenir une catastrophe écologique.
- Observer une civilisation adapter ses pratiques.
- Découvrir de nouvelles interactions.
- Construire un écosystème résilient.

La progression ultime du joueur n'est donc pas le contrôle absolu, mais la capacité à intervenir de moins en moins parce que le système fonctionne de mieux en mieux.

**La véritable victoire est un monde vivant qui n'a presque plus besoin de vous.**

---

# ANNEXE A — PRINCIPES DE CONCEPTION À NE PAS PERDRE

Les décisions suivantes doivent guider tous les développements futurs.

1. Le jeu reste avant tout un jeu de stratégie et de gestion, pas un simulateur scientifique.
2. La biodiversité et les interactions écologiques constituent le cœur du gameplay.
3. Le contrôle des espèces se développe progressivement.
4. Les animaux possèdent des comportements autonomes.
5. Les grands mouvements collectifs, notamment les migrations, constituent des mécaniques majeures.
6. La civilisation est autonome et peut devenir un partenaire de la nature.
7. Les perturbations sont des événements stratégiques, pas uniquement des punitions.
8. La résilience est une condition centrale de réussite.
9. L'esthétique privilégie la lisibilité et la simplicité d'Age of Empires I et II.
10. La qualité des mouvements et des animations est essentielle à l'immersion.
11. La complexité écologique doit rester compréhensible et progressive.
12. Le gameplay doit toujours primer sur la sophistication technique.

# ANNEXE B — PRINCIPES TECHNIQUES À PRÉSERVER

- Séparer les données biologiques du code.
- Concevoir les espèces de manière modulaire.
- Utiliser une simulation hybride individu/population/écosystème.
- Séparer les fréquences de mise à jour des systèmes.
- Prévoir l'extension du catalogue sans réécriture de l'architecture.
- Préserver une distinction entre simulation et représentation graphique.
- Ne jamais faire dépendre la simulation du framerate.
- Concevoir les comportements animaux de manière autonome.
- Prévoir des outils de débogage et de visualisation des interactions.
- Valider les performances avant d'augmenter la taille des cartes et le nombre d'organismes.

# ANNEXE C — VISION À LONG TERME

À terme, NATURA pourrait évoluer vers un jeu particulièrement riche comprenant :

- Plusieurs continents et climats.
- Des centaines d'espèces.
- Des migrations interrégionales.
- Des cycles écologiques complexes.
- Des interactions entre écosystèmes.
- Des civilisations aux trajectoires variées.
- Des transformations climatiques.
- Des scénarios historiques ou prospectifs.
- Un mode bac à sable avancé.
- Des outils de création de cartes et de scénarios.
- Éventuellement, un mode multijoueur coopératif dans lequel plusieurs joueurs influencent différentes composantes du vivant.

Ces perspectives ne constituent pas des exigences pour la première version. Elles définissent les possibilités d'évolution du projet.

---

**NATURA — Faire vivre un monde plutôt que le conquérir.**
