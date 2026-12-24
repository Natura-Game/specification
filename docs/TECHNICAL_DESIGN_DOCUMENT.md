# NATURA
## Technical Design Document (TDD)
### Architecture logicielle et spécifications techniques — Unity

**Version : 1.0**

**Document associé :** Game Design Document — NATURA v1.0  
**Moteur cible :** Unity 3D — URP  
**Langage :** C#  
**Plateforme initiale :** PC (Windows / Linux)  
**Type :** Real-Time Strategy / Ecological Simulation

---

# 1. OBJECTIFS TECHNIQUES

## 1.1. Objectif général

Ce document définit l'architecture technique nécessaire à la réalisation de NATURA.

Il doit permettre de développer progressivement un jeu de stratégie écologique comprenant :

- Un monde isométrique en 3D.
- Une simulation d'environnements naturels.
- Des populations végétales et animales.
- Des interactions écologiques.
- Des comportements animaux autonomes.
- Un système de contrôle progressif par le joueur.
- Une civilisation humaine autonome.
- Des événements naturels.
- Une interface de stratégie et de gestion.

L'architecture doit permettre d'ajouter progressivement de nouvelles espèces, de nouveaux comportements et de nouveaux mécanismes sans devoir modifier les systèmes fondamentaux.

## 1.2. Priorités techniques

Les priorités sont, dans l'ordre :

1. Robustesse de la simulation.
2. Modularité du code.
3. Facilité d'ajout de contenu.
4. Performance.
5. Qualité visuelle.
6. Facilité de maintenance.

La simulation écologique doit être indépendante du système graphique.

Une population animale doit pouvoir évoluer même lorsque ses individus ne sont pas représentés visuellement.

De même, une forêt doit pouvoir se développer sans nécessiter un GameObject Unity pour chaque plante.

## 1.3. Principes d'architecture

Le projet repose sur cinq principes.

**Séparation simulation / représentation.**

Les données écologiques et les objets graphiques sont indépendants.

**Architecture orientée données.**

Les espèces, les biomes, les interactions et les paramètres sont définis dans des fichiers de données ou des ScriptableObjects.

**Simulation à pas de temps fixe.**

Les calculs écologiques ne dépendent pas du nombre d'images affichées par seconde.

**Systèmes modulaires.**

Chaque grande fonctionnalité dispose de son propre système.

**Évolution progressive.**

Le premier prototype doit être fonctionnel avec peu d'espèces, mais l'architecture doit anticiper un catalogue beaucoup plus important.

---

# 2. ENVIRONNEMENT DE DÉVELOPPEMENT

## 2.1. Technologies

| Composant | Technologie recommandée |
|---|---|
| Moteur | Unity 6 LTS ou version LTS supportée au démarrage |
| Langage | C# |
| Rendu | URP |
| Modélisation | Blender |
| Textures | Blender / Substance Painter / outils équivalents |
| Animation | Unity Animator |
| Interface | Unity UI Toolkit ou uGUI |
| Données | ScriptableObjects + JSON |
| Navigation animale | Grille spatiale + A* |
| Versionnement | Git / GitHub |
| Tests | Unity Test Framework |

La version exacte d'Unity sera fixée au démarrage du développement et conservée pour éviter les migrations inutiles.

## 2.2. Organisation du projet Unity

Le projet doit être organisé en modules indépendants.

Arborescence recommandée :

```text
NATURA/
│
├── Assets/
│   │
│   ├── _Project/
│   │   │
│   │   ├── Art/
│   │   │   ├── Animals/
│   │   │   ├── Vegetation/
│   │   │   ├── Environment/
│   │   │   ├── Buildings/
│   │   │   ├── Materials/
│   │   │   ├── Textures/
│   │   │   ├── Animations/
│   │   │   └── VFX/
│   │   │
│   │   ├── Audio/
│   │   │
│   │   ├── Prefabs/
│   │   │   ├── Animals/
│   │   │   ├── Vegetation/
│   │   │   ├── Environment/
│   │   │   └── UI/
│   │   │
│   │   ├── Scenes/
│   │   │   ├── MainMenu/
│   │   │   ├── Prototype/
│   │   │   └── TestScenes/
│   │   │
│   │   ├── Scripts/
│   │   │   ├── Core/
│   │   │   ├── World/
│   │   │   ├── Environment/
│   │   │   ├── Species/
│   │   │   ├── Animals/
│   │   │   ├── Vegetation/
│   │   │   ├── Ecology/
│   │   │   ├── Player/
│   │   │   ├── Civilization/
│   │   │   ├── Events/
│   │   │   ├── Progression/
│   │   │   ├── Presentation/
│   │   │   ├── UI/
│   │   │   └── SaveSystem/
│   │   │
│   │   ├── Data/
│   │   │   ├── Species/
│   │   │   ├── Biomes/
│   │   │   ├── Interactions/
│   │   │   ├── Scenarios/
│   │   │   └── Balance/
│   │   │
│   │   └── Settings/
│   │
│   └── ...
│
├── Packages/
├── ProjectSettings/
│
└── docs/
    ├── GAME_DESIGN_DOCUMENT.md
    └── TECHNICAL_DESIGN_DOCUMENT.md
```

Les scripts doivent être regroupés en namespaces cohérents.

Exemples :

```csharp
Natura.Core
Natura.World
Natura.Ecology
Natura.Species
Natura.Animals
Natura.Vegetation
Natura.Player
Natura.Presentation
```

Il est recommandé d'utiliser des Assembly Definitions (`.asmdef`) pour isoler les modules et éviter les dépendances circulaires.

---

# 3. ARCHITECTURE GÉNÉRALE

## 3.1. Vue d'ensemble

L'architecture repose sur quatre grandes couches.

```text
                PLAYER / UI
                     |
                     v
             PLAYER CONTROLLER
                     |
                     v
              GAME SYSTEMS
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
   ECOLOGY       ENVIRONMENT    CIVILIZATION
       |             |             |
       +-------------+-------------+
                     |
                     v
              WORLD SIMULATION
                     |
                     v
              WORLD DATA MODEL
                     |
                     v
              PRESENTATION LAYER
                     |
                     v
                UNITY RENDERING
```

La simulation constitue le cœur du jeu.

La présentation graphique récupère les informations de la simulation et les transforme en éléments visibles.

Les interactions du joueur sont transmises aux systèmes de simulation, qui vérifient leur validité avant de modifier le monde.

## 3.2. Les principaux systèmes

| Système | Responsabilité |
|---|---|
| GameManager | Cycle de vie du jeu |
| SimulationClock | Gestion du temps |
| WorldManager | Gestion de la carte |
| EnvironmentSystem | Sol, eau, température |
| SpeciesManager | Espèces et populations |
| VegetationSystem | Croissance végétale |
| AnimalSystem | Animaux et comportements |
| EcologySystem | Interactions biologiques |
| PlayerNatureController | Actions du joueur |
| ProgressionSystem | Déblocages |
| CivilizationSystem | IA humaine |
| EventSystem | Perturbations |
| PresentationSystem | Représentation graphique |
| UIManager | Interface |
| SaveSystem | Sauvegardes |

Chaque système doit être indépendant autant que possible.

---

# 4. MODÈLE DU MONDE

## 4.1. Grille spatiale

Pour le premier prototype, utiliser une grille carrée logique.

La représentation graphique peut être isométrique, sans que la structure de données soit elle-même isométrique.

Ce choix simplifie :
- La gestion des coordonnées.
- Les déplacements.
- La navigation A*.
- La recherche des voisins.
- Les calculs de diffusion.
- La gestion des habitats.

Une évolution vers une grille hexagonale pourra être envisagée ultérieurement.

## 4.2. WorldGrid

La classe `WorldGrid` représente le territoire.

Chaque cellule possède :
- Une coordonnée X.
- Une coordonnée Y.
- Une altitude.
- Un type de terrain.
- Une humidité.
- Une température.
- Une fertilité.
- Une disponibilité en eau.
- Une couverture végétale.
- Une liste de populations présentes.

Structure conceptuelle :

```csharp
public struct CellData
{
    public float Elevation;
    public float Moisture;
    public float Temperature;
    public float Fertility;
    public float WaterAvailability;

    public BiomeType Biome;
    public TerrainType Terrain;
}
```

Les données de populations et de végétation peuvent être stockées dans des structures séparées afin de ne pas alourdir chaque cellule.

## 4.3. WorldManager

Responsabilités :
- Créer la carte.
- Initialiser les cellules.
- Charger les biomes.
- Fournir les coordonnées.
- Gérer les voisins.
- Fournir les informations spatiales aux autres systèmes.

Interface indicative :

```csharp
public interface IWorldManager
{
    CellData GetCell(Vector2Int position);

    bool IsValidCell(Vector2Int position);

    IReadOnlyList<Vector2Int> GetNeighbors(
        Vector2Int position
    );

    Vector3 CellToWorld(Vector2Int position);

    Vector2Int WorldToCell(Vector3 position);
}
```

## 4.4. Conversion grille / monde

La caméra utilise une projection isométrique.

Les cellules logiques doivent pouvoir être converties en coordonnées Unity.

Cette conversion doit être centralisée dans `WorldManager`.

Aucun autre système ne doit réimplémenter sa propre conversion spatiale.

---

# 5. ENVIRONNEMENT ET RESSOURCES NATURELLES

## 5.1. EnvironmentSystem

Ce système gère les propriétés environnementales des cellules.

Variables principales :

- Humidité.
- Température.
- Fertilité.
- Disponibilité en eau.
- Matière organique.
- Exposition solaire.
- Couverture végétale.

Ces variables évoluent au cours du temps.

## 5.2. Gestion de l'eau

L'eau doit être représentée par un système simplifié de disponibilité et de circulation.

Pour le prototype :
- Chaque cellule possède un niveau d'humidité.
- Les précipitations augmentent l'humidité.
- L'évaporation la diminue.
- Les cellules voisines peuvent échanger de l'eau.
- Les terrains influencent la rétention.
- Les zones aquatiques constituent des réserves particulières.

La simulation hydraulique détaillée n'est pas nécessaire au départ.

## 5.3. Fertilité des sols

La fertilité évolue selon :
- La décomposition.
- La croissance végétale.
- L'accumulation de matière organique.
- L'érosion.
- Les perturbations.
- Les interactions biologiques.

Le système doit permettre de différencier un sol fertile, pauvre, compacté ou dégradé.

## 5.4. Cycle des saisons

Un `SeasonSystem` gère les saisons.

Il transmet des informations aux autres systèmes :

```csharp
public enum Season
{
    Spring,
    Summer,
    Autumn,
    Winter
}
```

Les saisons influencent notamment :
- La croissance végétale.
- La floraison.
- La reproduction.
- La disponibilité alimentaire.
- Les migrations.
- Les températures.

Les effets saisonniers doivent être paramétrables par espèce et par biome.

---

# 6. SYSTÈME DES ESPÈCES

## 6.1. SpeciesManager

Le `SpeciesManager` gère le catalogue global des espèces.

Il permet :
- D'enregistrer les espèces disponibles.
- De récupérer leurs caractéristiques.
- De vérifier les conditions d'introduction.
- De suivre les populations.
- De gérer les déblocages.

Le catalogue doit être indépendant de la scène Unity.

## 6.2. SpeciesDefinition

Chaque espèce est définie par un `ScriptableObject`.

Exemple :

```csharp
[CreateAssetMenu(
    fileName = "NewSpecies",
    menuName = "Natura/Species"
)]
public class SpeciesDefinition : ScriptableObject
{
    public string speciesId;
    public string commonName;
    public string scientificName;

    public SpeciesCategory category;

    public float minTemperature;
    public float maxTemperature;

    public float minMoisture;
    public float maxMoisture;

    public float growthRate;
    public float reproductionRate;
    public float mortalityRate;

    public float foodRequirement;

    public List<HabitatType> preferredHabitats;

    public GameObject visualPrefab;
}
```

Ce modèle est volontairement simplifié.

Les propriétés pourront être enrichies progressivement.

Les identifiants `speciesId` doivent être uniques et stables. Ils ne doivent pas dépendre du nom affiché.

## 6.3. Catégories

```csharp
public enum SpeciesCategory
{
    Plant,
    Mammal,
    Bird,
    Reptile,
    Amphibian,
    Fish,
    Insect,
    Fungi,
    Microorganism
}
```

D'autres catégories pourront être ajoutées.

## 6.4. PopulationState

Une population représente une espèce présente dans une cellule ou un ensemble de cellules.

Elle comprend :

```csharp
public struct PopulationState
{
    public string SpeciesId;

    public float Abundance;
    public float Health;
    public float ReproductivePotential;

    public Vector2Int CellPosition;
}
```

Les valeurs peuvent être fractionnaires dans la simulation, même si l'interface affiche des nombres entiers.

La population peut évoluer par :
- Reproduction.
- Mortalité.
- Migration.
- Dispersion.
- Introduction.
- Prédation.

## 6.5. Conditions d'introduction

Une espèce ne peut être introduite que si certaines conditions sont réunies.

Exemples :
- Température compatible.
- Humidité suffisante.
- Habitat adapté.
- Ressources alimentaires disponibles.
- Conditions de reproduction satisfaisantes.

Une introduction forcée peut être autorisée par certains scénarios, mais elle ne garantit pas la survie de l'espèce.

---

# 7. SYSTÈME VÉGÉTAL

## 7.1. VegetationSystem

Le système végétal gère :
- L'apparition des plantes.
- Leur croissance.
- Leur reproduction.
- Leur dispersion.
- Leur mortalité.
- Leur évolution saisonnière.

Les plantes sont représentées par des populations associées aux cellules.

Les grands arbres peuvent également disposer d'un état individuel pour leur représentation graphique.

## 7.2. Croissance

La croissance dépend notamment de :

```text
Growth =
    BaseGrowth
    × WaterFactor
    × TemperatureFactor
    × SoilFactor
    × LightFactor
    × SeasonalFactor
```

Chaque facteur est compris dans une plage définie par le modèle biologique.

La formule définitive devra être équilibrée par espèce.

## 7.3. Stades de croissance

Les arbres possèdent plusieurs stades :

```csharp
public enum PlantGrowthStage
{
    Seed,
    Seedling,
    Young,
    Mature,
    Senescent,
    Dead
}
```

Chaque stade peut correspondre à un modèle ou à une variante graphique.

## 7.4. Représentation visuelle

Les petites plantes sont représentées par des groupes de végétation.

Les arbres importants sont des GameObjects individuels.

La quantité de végétation visible dépend de la densité calculée par la simulation.

Le rendu ne doit jamais devenir la source de vérité des populations végétales.

---

# 8. SYSTÈME ANIMAL

## 8.1. AnimalSystem

Le système animal gère :
- Les individus.
- Les groupes.
- Les besoins.
- Les déplacements.
- La reproduction.
- La mortalité.
- Les interactions sociales.
- Les migrations.

Les animaux visibles sont représentés par des GameObjects possédant un composant `AnimalView`.

Leurs états biologiques sont conservés dans le modèle de simulation.

## 8.2. AnimalDefinition

Chaque espèce animale possède une définition comprenant :

- Besoins alimentaires.
- Besoins en eau.
- Température de tolérance.
- Habitat.
- Mobilité.
- Comportement social.
- Vitesse.
- Reproduction.
- Longévité.
- Prédateurs.
- Proies.

## 8.3. AnimalState

Chaque animal individuel peut être représenté par :

```csharp
public struct AnimalState
{
    public int AnimalId;
    public string SpeciesId;

    public Vector3 Position;
    public float Energy;
    public float Health;

    public AnimalBehaviorState Behavior;

    public int GroupId;
}
```

Les informations détaillées doivent être adaptées aux espèces.

## 8.4. AnimalBehaviorState

```csharp
public enum AnimalBehaviorState
{
    Idle,
    Wander,
    SeekFood,
    Eat,
    Drink,
    Rest,
    Socialize,
    Reproduce,
    Flee,
    Follow,
    Migrate
}
```

Les transitions entre états sont gérées par un système de comportement autonome.

## 8.5. Architecture comportementale

Pour le prototype, utiliser une machine à états finis (Finite State Machine).

Elle doit être suffisamment simple pour faciliter le débogage.

À terme, certaines espèces pourront utiliser des Behavior Trees ou des systèmes de décision plus avancés.

Le système doit éviter de multiplier inutilement les comportements spécifiques codés en dur.

---

# 9. GESTION DES GROUPES ET DES TROUPEAUX

Cette partie est particulièrement importante pour les bisons.

## 9.1. HerdSystem

Les espèces grégaires doivent pouvoir former des groupes.

Un groupe possède :
- Un identifiant.
- Une espèce.
- Une position moyenne.
- Un nombre d'individus.
- Une zone d'activité.
- Une destination éventuelle.
- Un état collectif.

Exemple :

```csharp
public class AnimalHerd
{
    public int HerdId;

    public string SpeciesId;

    public Vector3 CenterPosition;

    public List<int> MemberIds;

    public HerdBehaviorState Behavior;

    public Vector3? TargetPosition;
}
```

Pour les grands groupes, tous les individus ne doivent pas nécessairement être simulés individuellement.

La simulation peut utiliser un état agrégé pour le troupeau et ne matérialiser qu'une partie des individus.

## 9.2. Cas particulier du bison

Le bison doit être conçu dès le départ comme une espèce grégaire.

Ses comportements comprennent :

- Déplacement collectif.
- Recherche de pâturages.
- Alimentation.
- Repos.
- Regroupement.
- Dispersion.
- Déplacement saisonnier.
- Migration.

Le joueur peut progressivement débloquer différentes capacités :

1. Observation du troupeau.
2. Attraction vers une prairie.
3. Orientation vers une zone.
4. Coordination des déplacements.
5. Migration saisonnière.

Le bison doit conserver une autonomie comportementale.

Le joueur ne peut pas imposer un déplacement incompatible avec les besoins du troupeau.

## 9.3. Coordination collective

Pour les déplacements collectifs, utiliser une combinaison de :

- Cohésion.
- Alignement.
- Séparation.
- Recherche de ressources.
- Évitement des obstacles.

Les règles de type Boids peuvent constituer une première base.

Il faudra cependant éviter que tous les animaux suivent exactement les mêmes trajectoires.

Des variations individuelles doivent être introduites.

---

# 10. SYSTÈME DE NAVIGATION

## 10.1. Pathfinding

Le déplacement des animaux doit prendre en compte les cellules accessibles.

Utiliser A* pour le calcul de chemins sur la grille.

Le coût de déplacement dépend :
- Du terrain.
- De la pente.
- De l'habitat.
- Des obstacles.
- Des risques.
- Des capacités de l'espèce.

Un animal ne doit pas traverser une rivière profonde ou un obstacle infranchissable simplement parce que le chemin géométrique est court.

## 10.2. Navigation locale

Une fois le chemin global calculé, le déplacement local doit être lissé.

Cela permet :
- D'éviter les mouvements anguleux.
- De limiter les collisions.
- De gérer les déplacements collectifs.
- D'obtenir des trajectoires naturelles.

## 10.3. Optimisation

Les chemins doivent être recalculés uniquement lorsque cela est nécessaire.

Un animal ne doit pas demander un nouveau calcul A* à chaque frame.

Les demandes de navigation doivent être regroupées et priorisées.

---

# 11. SYSTÈME ÉCOLOGIQUE

## 11.1. EcologySystem

Le système écologique gère les relations entre espèces.

Il doit être indépendant des comportements individuels.

Les interactions principales sont :

```csharp
public enum InteractionType
{
    Predation,
    Herbivory,
    Pollination,
    Competition,
    Mutualism,
    Decomposition,
    SeedDispersal
}
```

## 11.2. InteractionDefinition

Chaque interaction est définie par des données.

Exemple :

```csharp
[CreateAssetMenu(
    menuName = "Natura/Ecology Interaction"
)]
public class InteractionDefinition : ScriptableObject
{
    public string interactionId;

    public string sourceSpeciesId;
    public string targetSpeciesId;

    public InteractionType type;

    public float interactionStrength;

    public float optimalDistance;
}
```

Les interactions pourront également posséder des conditions environnementales et des paramètres spécifiques.

## 11.3. Réseau trophique

Le système doit permettre de construire un réseau de relations alimentaires.

Exemple :

```text
Herbes
  |
  v
Lapins
  |
  v
Renards
```

Autre exemple :

```text
Fleurs
  |
  v
Abeilles
  |
  v
Pollinisation
  |
  v
Reproduction des plantes
```

Le réseau doit pouvoir être consulté par l'interface.

## 11.4. Régulation des populations

Les populations doivent évoluer en fonction de :

- La disponibilité des ressources.
- La reproduction.
- La mortalité.
- Les prédateurs.
- La compétition.
- Les conditions environnementales.

Une première version peut utiliser des modèles de croissance logistique.

Exemple :

```text
dN/dt = r × N × (1 - N/K)
```

Avec :
- N : population.
- r : taux de croissance.
- K : capacité d'accueil du milieu.

La capacité d'accueil doit dépendre des ressources et des caractéristiques de l'habitat.

Ce modèle constitue une base de départ, pas une représentation universelle de la dynamique de toutes les espèces.

## 11.5. Maladies

Les maladies sont modélisées comme des processus affectant certaines populations.

Paramètres :
- Probabilité de transmission.
- Sensibilité.
- Taux de mortalité.
- Durée de maladie.
- Influence de la densité.

La diversité génétique pourra être ajoutée ultérieurement.

---

# 12. CONTRÔLE DU JOUEUR

## 12.1. PlayerNatureController

Ce système gère toutes les actions du joueur.

Il ne modifie pas directement les objets du monde.

Il transmet des commandes aux systèmes concernés.

Exemple :

```csharp
public interface INatureAction
{
    bool CanExecute(
        GameContext context
    );

    void Execute(
        GameContext context
    );
}
```

Chaque action vérifie :
- Les ressources disponibles.
- Les conditions environnementales.
- Les capacités débloquées.
- La validité de la cible.

## 12.2. NatureActionManager

Le gestionnaire centralise les actions.

Exemples :
- PlantSpeciesAction.
- IntroduceAnimalAction.
- CreatePondAction.
- AttractPopulationAction.
- GuideHerdAction.
- InfluenceWeatherAction.

Chaque action doit pouvoir retourner un résultat compréhensible par l'interface.

## 12.3. Influence écologique

L'influence naturelle est gérée par un système de ressources.

Les actions de contrôle des espèces consomment une quantité variable de cette ressource.

Le coût dépend :
- De la taille de la population.
- De la distance.
- De la complexité de l'action.
- Du niveau de maîtrise.
- Des conditions écologiques.

Les coûts doivent être configurables.

---

# 13. PROGRESSION

## 13.1. ProgressionSystem

Ce système gère :
- Les connaissances.
- Les découvertes.
- Les capacités.
- Les espèces débloquées.
- Les spécialisations.

## 13.2. UnlockDefinition

Chaque capacité possède des conditions de déblocage.

Exemple conceptuel :

```csharp
public class UnlockDefinition : ScriptableObject
{
    public string unlockId;

    public string displayName;

    public List<string> requiredUnlocks;

    public List<ProgressionCondition> conditions;
}
```

Une condition peut être :
- Nombre d'espèces découvertes.
- Diversité minimale.
- Présence d'un habitat.
- Population suffisante.
- Interaction écologique observée.
- Objectif de scénario atteint.

Le système doit séparer les conditions de progression des effets produits par un déblocage.

## 13.3. Progression du contrôle

Le contrôle d'une espèce est défini par plusieurs capacités distinctes.

Exemple pour le bison :

```text
Observation
    |
    v
Attraction
    |
    v
Orientation
    |
    v
Coordination
    |
    v
Migration
```

Chaque capacité peut être débloquée indépendamment si ses conditions sont réunies.

---

# 14. CIVILISATION

## 14.1. CivilizationSystem

La civilisation constitue un système indépendant.

Elle possède :
- Une population.
- Des ressources.
- Des besoins.
- Des bâtiments.
- Des activités économiques.
- Une orientation de développement.

## 14.2. Civilisation et territoire

Les bâtiments humains sont associés aux cellules de la grille.

Ils modifient :
- L'occupation du sol.
- La disponibilité des habitats.
- Les ressources.
- La connectivité écologique.
- Les pressions environnementales.

## 14.3. Intelligence artificielle

L'IA doit fonctionner avec un système de priorités.

Exemple :

```text
Si nourriture insuffisante :
    développer agriculture

Si ressources insuffisantes :
    exploiter ressources

Si population augmente :
    construire habitations

Si eau insuffisante :
    rechercher nouvelles sources

Si risques importants :
    adapter les infrastructures
```

Les décisions doivent être prises à intervalles réguliers et non à chaque frame.

La civilisation doit pouvoir évoluer vers des pratiques plus compatibles avec la nature.

---

# 15. ÉVÉNEMENTS NATURELS

## 15.1. EventSystem

Les événements naturels sont définis par des données.

Exemples :
- Incendie.
- Sécheresse.
- Inondation.
- Tempête.
- Maladie.
- Invasion biologique.

Chaque événement comprend :
- Des conditions de déclenchement.
- Une probabilité.
- Une portée spatiale.
- Une durée.
- Des conséquences.
- Des conditions de fin.

## 15.2. Simulation des incendies

Pour le prototype, un incendie peut se propager entre cellules voisines.

La probabilité de propagation dépend :
- De la végétation.
- De son état hydrique.
- Du vent.
- De la température.
- Des caractéristiques du biome.

Les cellules touchées subissent une modification de leur végétation et de leur habitat.

La régénération est ensuite gérée par les systèmes végétaux.

## 15.3. Système de régénération

Après une perturbation, les espèces pionnières peuvent recoloniser les zones.

La succession écologique doit être représentée progressivement.

Les mécanismes de régénération sont particulièrement importants pour rendre le jeu intéressant sur le long terme.

---

# 16. SIMULATION ET GESTION DU TEMPS

## 16.1. SimulationClock

Le jeu possède une horloge centrale.

Elle gère :
- La pause.
- La vitesse normale.
- L'accélération.
- Le temps écoulé.
- Les saisons.

La simulation doit être indépendante du framerate.

## 16.2. Fréquences de mise à jour

Les systèmes ne doivent pas nécessairement être mis à jour à la même fréquence.

Proposition initiale :

| Système | Fréquence indicative |
|---|---|
| Animations | Chaque frame |
| Déplacements locaux | 5 à 10 Hz |
| Comportements animaux | 1 à 2 Hz |
| Recherche de nourriture | 0,5 à 1 Hz |
| Interactions écologiques | 0,2 à 1 Hz |
| Croissance végétale | Toutes les 5 à 30 secondes simulées |
| Reproduction | Selon les cycles biologiques |
| Sols et fertilité | Toutes les 30 à 60 secondes simulées |
| Événements | Selon leurs propres conditions |

Ces fréquences sont des valeurs initiales de conception, à ajuster par expérimentation.

## 16.3. Simulation à pas fixe

Le système doit utiliser un accumulateur de temps.

Chaque mise à jour reçoit un pas de simulation fixe.

Cela permet :
- D'éviter les résultats dépendant du framerate.
- De faciliter les tests.
- De rendre les sauvegardes cohérentes.
- De permettre l'accélération du temps.

---

# 17. REPRÉSENTATION GRAPHIQUE

## 17.1. PresentationSystem

Le système graphique représente les données du monde.

Il gère :
- Les arbres.
- Les plantes.
- Les animaux.
- Les groupes.
- Les effets visuels.
- Les changements environnementaux.

Il ne doit pas modifier directement les populations ou les variables écologiques.

## 17.2. Animaux

Chaque animal visible possède un prefab spécifique.

Architecture indicative :

```text
AnimalPrefab
│
├── Transform
├── Animator
├── AnimalView
├── AnimationController
├── MovementController
├── SelectionIndicator
└── AudioSource
```

`AnimalView` fait le lien entre le modèle de simulation et le GameObject.

Le système graphique reçoit les changements de position et d'état.

## 17.3. Animations

Prévoir une bibliothèque d'animations réutilisables.

Animations génériques :
- Idle.
- Walk.
- Run.
- Eat.
- Drink.
- Rest.
- LookAround.
- Socialize.
- Flee.

Certaines espèces nécessiteront des animations spécifiques.

Pour le bison, prévoir notamment :
- Marche en troupeau.
- Course collective.
- Broutage.
- Repos.
- Interaction sociale.
- Rotation de la tête.
- Déplacement saisonnier.

## 17.4. Végétation

La végétation doit utiliser :
- Des modèles individuels pour les grands arbres.
- Du GPU instancing pour les plantes nombreuses.
- Des variations de modèles et de matériaux.
- Des animations de vent.
- Des variantes saisonnières.

Le système de rendu doit pouvoir actualiser les végétaux lorsque les données de simulation changent.

## 17.5. Caméra

La caméra doit être inspirée des RTS classiques.

Fonctionnalités :
- Déplacement horizontal.
- Zoom.
- Rotation limitée ou désactivable.
- Suivi d'une unité.
- Centrage sur une sélection.
- Déplacement aux bords de l'écran.
- Contrôle à la souris et au clavier.

La caméra doit rester suffisamment éloignée pour permettre de comprendre le territoire.

---

# 18. INTERFACE UTILISATEUR

## 18.1. UIManager

Le système d'interface reçoit les informations des systèmes de jeu.

Il ne doit pas contenir de logique écologique.

## 18.2. Écrans principaux

**Interface principale**
- Ressources.
- Saison.
- Temps.
- Indicateurs.
- Progression.

**Catalogue des espèces**
- Espèces disponibles.
- Espèces découvertes.
- Conditions d'introduction.
- Capacités.

**Panneau d'inspection**
- Informations sur une espèce.
- Population.
- Santé.
- Habitat.
- Interactions.

**Panneau écologique**
- Réseau trophique.
- Biodiversité.
- Risques.
- Résilience.

**Arbre de progression**
- Connaissances.
- Déblocages.
- Spécialisations.

## 18.3. Sélection

Le système doit permettre :
- De sélectionner une cellule.
- De sélectionner un animal.
- De sélectionner un groupe.
- De sélectionner une population.
- De sélectionner une infrastructure humaine.

Les actions disponibles dépendent de la sélection.

---

# 19. SAUVEGARDE ET CHARGEMENT

## 19.1. SaveSystem

Les sauvegardes doivent conserver :
- L'état de la carte.
- Les variables environnementales.
- Les populations.
- Les individus animaux.
- Les groupes.
- Les structures végétales.
- Les ressources.
- Les déblocages.
- L'état de la civilisation.
- Les événements actifs.
- Le temps de simulation.

## 19.2. Format

Pour les premières versions, utiliser un format JSON structuré.

Les données graphiques ne doivent pas être sauvegardées directement.

On sauvegarde les états logiques, puis on reconstruit les GameObjects au chargement.

## 19.3. Identifiants

Les espèces utilisent des identifiants stables.

Les individus et les groupes disposent d'identifiants uniques.

Les références entre objets doivent rester cohérentes après un chargement.

## 19.4. Versionnement

Chaque sauvegarde possède une version de schéma.

Cela permettra de faire évoluer le jeu sans rendre systématiquement les anciennes sauvegardes inutilisables.

---

# 20. PERFORMANCES ET OPTIMISATION

## 20.1. Objectifs

Le jeu doit conserver une bonne fluidité avec :
- Plusieurs milliers de cellules.
- De nombreuses populations.
- Plusieurs centaines d'animaux visibles.
- Une végétation dense.
- Des interactions écologiques nombreuses.

Ces objectifs sont des cibles à valider progressivement, pas des garanties de performance initiales.

## 20.2. Optimisation des calculs

Prévoir :
- Des mises à jour différenciées.
- Des calculs agrégés.
- Des structures de données efficaces.
- Une spatialisation des recherches.
- Une limitation des recalculs.
- Une séparation des populations visibles et non visibles.

## 20.3. Optimisation graphique

Prévoir :
- LOD.
- GPU Instancing.
- Occlusion Culling si pertinent.
- Frustum Culling.
- Animation culling.
- Pooling des GameObjects.

## 20.4. Objectif architectural

Le système doit permettre d'augmenter le nombre d'espèces et de populations sans augmenter proportionnellement le nombre de GameObjects et les coûts de calcul.

L'utilisation d'ECS/DOTS n'est pas obligatoire pour le premier prototype. Une architecture C# classique, correctement organisée et profilée, est préférable pour commencer.

Une migration vers des systèmes orientés données plus avancés pourra être envisagée lorsque les mesures de performance le justifieront.

---

# 21. TESTS ET VALIDATION

## 21.1. Tests unitaires

Chaque système doit disposer de tests ciblés.

Exemples :
- Croissance végétale.
- Reproduction animale.
- Mortalité.
- Prédation.
- Déplacement.
- Conditions d'introduction.
- Déblocages.
- Consommation des ressources.

## 21.2. Tests d'intégration

Tester les interactions entre systèmes.

Exemples :
- Une population de lapins augmente.
- La végétation disponible diminue.
- La population de renards augmente.
- Les lapins diminuent.
- La végétation peut se régénérer.

Le scénario doit pouvoir être reproduit avec des paramètres identiques.

## 21.3. Tests de simulation longue

Le jeu doit être capable de simuler plusieurs saisons sans intervention.

Vérifier :
- L'absence d'explosion incontrôlée des populations.
- L'absence de disparition systématique des espèces.
- La stabilité des ressources.
- La cohérence des interactions.
- La possibilité de régénération.

Il ne faut pas chercher à imposer une stabilité artificielle à tous les écosystèmes. Certaines fluctuations sont normales et intéressantes.

## 21.4. Outils de débogage

Prévoir un mode développeur permettant d'afficher :

- Les populations.
- Les ressources.
- Les besoins des animaux.
- Les états comportementaux.
- Les chemins calculés.
- Les interactions.
- Les événements.
- Les coûts des actions.

Ces outils sont essentiels pour comprendre les comportements émergents.

---

# 22. DÉVELOPPEMENT DU PROTOTYPE

Le développement doit suivre un ordre précis.

L'objectif est de valider rapidement une première boucle de gameplay.

## Étape 1 — Initialisation Unity

Créer :
- Le projet URP.
- La scène Prototype.
- La caméra isométrique.
- Le système de grille.
- Le WorldManager.

Résultat attendu : une carte navigable.

## Étape 2 — Environnement

Ajouter :
- Types de terrain.
- Eau.
- Humidité.
- Fertilité.
- Température.
- Saisons.

Résultat attendu : une carte dont les cellules possèdent des propriétés environnementales.

## Étape 3 — Végétation

Ajouter :
- Graminées.
- Trèfle.
- Fleurs sauvages.
- Ronce.
- Bouleau.
- Chêne.
- Croissance.
- Mortalité.
- Stades de développement.

Résultat attendu : une végétation qui évolue sans intervention constante.

## Étape 4 — Animaux

Ajouter :
- Abeille.
- Papillon.
- Lapin.
- Souris.
- Cerf.
- Renard.
- Oiseau insectivore.
- Grenouille.
- Bison.

Résultat attendu : des animaux capables de se déplacer, de se nourrir et d'interagir avec leur environnement.

Le bison est inclus dans le catalogue et dans le modèle de groupe dès cette étape. Les migrations complexes peuvent être réservées à une étape ultérieure.

## Étape 5 — Interactions écologiques

Ajouter :
- Pollinisation.
- Herbivorie.
- Prédation.
- Dispersion.
- Décomposition.

Résultat attendu : des populations qui influencent réellement les autres composantes du système.

## Étape 6 — Contrôle du joueur

Ajouter :
- Introduction des espèces.
- Plantation.
- Actions environnementales.
- Influence écologique.
- Déblocages.

Résultat attendu : une boucle de stratégie fonctionnelle.

## Étape 7 — Contrôle avancé

Ajouter :
- Groupes animaux.
- Orientation des troupeaux.
- Coordination.
- Migrations.

Résultat attendu : le joueur peut agir sur des dynamiques collectives.

## Étape 8 — Civilisation

Ajouter :
- Village.
- Population humaine.
- Agriculture.
- Routes.
- Exploitation des ressources.
- Expansion.

Résultat attendu : coexistence et compétition entre nature et civilisation.

## Étape 9 — Perturbations

Ajouter :
- Sécheresse.
- Incendie.
- Maladie.
- Inondation.
- Régénération.

Résultat attendu : un écosystème confronté à des événements dynamiques.

## Étape 10 — Finalisation

Ajouter :
- Assets définitifs.
- Animations.
- Sons.
- Interface.
- Campagne.
- Sauvegardes.
- Optimisation.

---

# 23. CRITÈRES D'ACCEPTATION DU PREMIER PROTOTYPE

Le premier prototype est validé lorsque les conditions suivantes sont remplies.

| Fonctionnalité | Critère de validation |
|---|---|
| Grille | Carte navigable et cellules sélectionnables |
| Environnement | Variables écologiques modifiables |
| Végétation | Croissance et mortalité fonctionnelles |
| Animaux | Déplacements autonomes |
| Alimentation | Les animaux consomment les ressources adaptées |
| Reproduction | Les populations peuvent évoluer |
| Prédation | Les prédateurs influencent leurs proies |
| Pollinisation | Les insectes contribuent à la reproduction des plantes |
| Bison | Troupeau visible et déplacements collectifs |
| Joueur | Possibilité d'introduire et de favoriser des espèces |
| Temps | Pause et accélération fonctionnelles |
| Interface | Informations essentielles accessibles |
| Simulation | Évolution cohérente sur plusieurs saisons |

La validation ne dépend pas encore de la présence d'une civilisation ou de tous les événements naturels.

---

# 24. DÉCISIONS ARCHITECTURALES ET ÉVOLUTIONS FUTURES

Les décisions suivantes sont volontairement réservées aux versions ultérieures :

- Simulation climatique avancée.
- Diversité génétique.
- Évolution et adaptation des espèces.
- Migrations interrégionales.
- Modélisation détaillée des sols.
- Hydrologie avancée.
- Intelligence artificielle humaine complexe.
- Mode multijoueur.
- Génération procédurale avancée.
- Modélisation détaillée des chaînes trophiques.

L'architecture initiale doit permettre d'ajouter ces fonctionnalités sans les implémenter prématurément.

---

# 25. CONCLUSION TECHNIQUE

La priorité technique de NATURA est de construire un moteur de simulation écologique modulaire, indépendant de sa représentation graphique.

Le jeu doit pouvoir simuler un monde vivant composé d'organismes autonomes, d'interactions biologiques et de dynamiques environnementales.

La progression du joueur repose sur sa capacité croissante à comprendre et influencer ce monde.

Le premier prototype doit rester limité, mais être construit sur des fondations solides.

Il doit notamment démontrer trois propriétés essentielles :

1. Les espèces peuvent vivre et évoluer de manière autonome.
2. Le joueur peut influencer leurs interactions et leurs populations.
3. Les conséquences de ses décisions sont visibles et stratégiquement intéressantes.

La qualité graphique et les animations doivent accompagner ces mécanismes sans les remplacer.

**NATURA est avant tout un jeu de stratégie dont le terrain de jeu est un écosystème vivant.**

---

# ANNEXE A — CONVENTIONS DE CODE

- Classes et méthodes en PascalCase.
- Variables privées en camelCase.
- Champs sérialisés explicitement.
- Interfaces préfixées par `I`.
- Enums en PascalCase.
- Identifiants de données stables.
- Aucun paramètre d'équilibrage important codé en dur.
- Pas de logique écologique dans les scripts de rendu.
- Pas de dépendance circulaire entre systèmes.
- Tests unitaires pour les mécanismes fondamentaux.

# ANNEXE B — PRINCIPES DE MODULARITÉ

Chaque nouveau contenu doit pouvoir être ajouté avec un minimum de modifications du code existant.

Ajouter une nouvelle espèce devrait idéalement nécessiter :

1. Une définition de l'espèce.
2. Ses caractéristiques écologiques.
3. Ses interactions.
4. Son prefab graphique.
5. Ses animations.
6. Ses conditions de déblocage.

Il ne devrait pas être nécessaire de modifier `EcologySystem` ou `SpeciesManager` pour chaque nouvelle espèce.

# ANNEXE C — LIVRABLES DU PROJET

Les livrables techniques attendus sont :

- Projet Unity fonctionnel.
- Architecture documentée.
- Catalogue d'espèces.
- Systèmes écologiques.
- Systèmes de comportement animal.
- Bibliothèque d'assets.
- Scènes de test.
- Outils de débogage.
- Tests automatisés.
- Documentation des paramètres.
- Version jouable du prototype.

**Fin du Technical Design Document — NATURA v1.0**
