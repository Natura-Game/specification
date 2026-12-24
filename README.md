# NATURA
### A strategy game where Nature is the player.

**What if you could play as Nature itself?**

Imagine a strategy game inspired by *Age of Empires*, but with a fundamental twist: you do not control a human civilization. You shape the living world around it.

You nurture forests, restore wetlands, encourage biodiversity, guide animal populations, and influence the delicate relationships between species and their environment. Meanwhile, human societies emerge, expand, develop technologies, and transform the landscape — largely following their own goals and decisions.

Your challenge is not to conquer the world. It is to make it thrive.

---

## 🌱 The idea

Most strategy games put human civilization at the centre of the world. Nature is often reduced to a resource, a backdrop, or an obstacle to overcome.

**NATURA turns this perspective upside down.**

You are the force that shapes ecosystems. You can encourage the growth of a forest, help a species return to a region, create a pond, guide a herd of bison across the plains, or restore ecological balance after a disturbance.

But nature is not a machine that obeys every command. Ecosystems have their own dynamics. Species interact, compete, cooperate, adapt, migrate, and sometimes disappear. A seemingly small intervention can trigger unexpected consequences.

And humans are part of this living world. A civilization develops alongside the ecosystems you influence. Its choices affect biodiversity, resources, and landscapes — while the state of nature can, in turn, shape its future.

The game explores a different kind of strategy: **understanding complex interactions, anticipating consequences, and finding ways to make life flourish.**

## 🌍 A living, evolving world

NATURA is built around several interconnected dimensions:

- **Ecosystems:** forests, grasslands, wetlands, rivers, and other habitats, each with their own environmental conditions and dynamics.
- **Biodiversity:** plants, mammals, birds, insects, fungi, and many other forms of life, with distinct needs and ecological roles.
- **Species interactions:** predation, herbivory, pollination, competition, mutualism, decomposition, and seed dispersal.
- **Animal behaviour:** feeding, reproduction, social interactions, territorial behaviour, herd dynamics, and migration.
- **Environmental dynamics:** vegetation growth, water availability, soil conditions, ecological succession, and natural disturbances such as fires, droughts, and floods.
- **Human civilization:** an autonomous society that develops, consumes resources, builds settlements, and interacts with the surrounding environment.

These systems are not meant to be independent features. Their interactions are the heart of the game.

## 🐾 Your role: guide, nurture, influence

You do not directly control individual animals or dictate every ecological process. Instead, you progressively acquire ways to influence the world.

You might:
- Encourage the development of a particular plant species.
- Introduce or help restore an animal population.
- Create favourable conditions for a new habitat.
- Attract wildlife to a region.
- Guide a herd of bison towards suitable grazing grounds.
- Influence environmental conditions and help ecosystems recover.
- Discover new ways of acting as your understanding of nature grows.

The objective is not simply to maximise the number of species. It is to develop resilient, diverse, and interconnected ecosystems.

## 🏘️ And what about humans?

Human civilization is an important part of the simulation, but it is not the player.

It evolves autonomously, with its own needs, resources, priorities, and development choices. It may expand into natural habitats, exploit resources, adapt to environmental changes, or discover ways to coexist with the surrounding ecosystems.

This creates a distinctive strategic relationship: you influence the conditions in which civilization develops, but you do not control its decisions.

Can a thriving ecosystem support a thriving society? Can nature recover from human pressure? Can a civilization learn to live within ecological limits?

These are some of the questions the game aims to explore.

---

## 🎮 Gameplay principles

NATURA is guided by a few core principles:

**1. Nature is an active system.**  
The world evolves continuously, even without player intervention.

**2. Everything is connected.**  
Changes in one part of an ecosystem can affect many others, sometimes in unexpected ways.

**3. Influence rather than control.**  
The player acts through ecological mechanisms, not through direct command of every living organism.

**4. Complexity should emerge from simple rules.**  
The goal is to create interesting ecological dynamics through understandable, modular simulation systems.

**5. There is no single definition of success.**  
Biodiversity, ecosystem resilience, species recovery, and coexistence with human civilization can all contribute to a thriving world.

---

## 🛠️ Technology and architecture

NATURA is being developed as a modular simulation-driven game.

The initial technical foundations are:

- **Engine:** Unity 6 LTS
- **Language:** C#
- **Rendering:** Universal Render Pipeline (URP)
- **World representation:** logical grid with an isometric 3D presentation
- **Simulation:** modular ecological systems, with data-driven species definitions
- **Visual assets:** 3D models, animations, and procedural or instanced vegetation

Visual identity: A colorful, stylized voxel world where forests, animals, rivers and ecosystems come to life. Inspired by voxel animal design, the game combines the charm and readability of miniature worlds with the complexity of an evolving ecological simulation.

A key architectural principle is the separation between the simulation and its visual representation. The ecosystem should be able to evolve independently of the objects currently displayed on screen.

This makes it possible to simulate large populations and complex ecological interactions without requiring a separate GameObject for every living organism.

### Project documentation

The repository includes the following design documents:

- **[Game Design Document](docs/GAME_DESIGN_DOCUMENT.md)** — the game's vision, mechanics, systems, and gameplay principles.
- **[Technical Design Document](docs/TECHNICAL_DESIGN_DOCUMENT.md)** — the proposed software architecture, simulation systems, data structures, and development roadmap.

These documents are evolving alongside the project.

---

## 🚧 Development status

NATURA is currently in its design and early development stage.

The immediate objective is to build a first playable prototype featuring:

1. A small, explorable natural environment.
2. Basic vegetation growth and environmental conditions.
3. Several animal species with autonomous behaviours.
4. Fundamental ecological interactions.
5. The first player actions to influence the ecosystem.
6. A simple autonomous human settlement.

The prototype will focus on a small number of interconnected systems rather than attempting to simulate the entire complexity of nature from the outset.

The ambition is substantial, but the development approach is incremental: build, observe, experiment, and refine.

---

## 🤝 Contributing

NATURA is an open project, and contributions are welcome.

There are many ways to help shape it:

- **Game design:** propose mechanics, gameplay loops, and new interactions.
- **Ecology:** suggest species, behaviours, ecological relationships, and realistic environmental mechanisms.
- **Development:** contribute to simulation systems, AI, rendering, UI, or performance.
- **Art and animation:** create plants, animals, environments, and visual effects.
- **Ideas and feedback:** challenge assumptions, identify interesting possibilities, and help improve the overall experience.

Whether you are a developer, ecologist, game designer, artist, or simply curious about the idea, your perspective can be valuable.

Start by exploring the design documents, opening an issue, or proposing a contribution.

---

## 🌳 The bigger picture

NATURA is more than an attempt to make another strategy game.

It is an invitation to experience the world from a different perspective: not as its ruler, but as the living system that makes life possible.

A forest is not just a collection of trees. A herd is not just a group of animals. A wetland is not just a patch of water.

They are parts of an interconnected world, constantly changing, adapting, and creating new possibilities.

**What kind of world would you help nature build?**

---

*Project under development. Ideas, contributions, and constructive feedback are welcome.*
