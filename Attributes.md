# Attributes

The simulation uses the [Big Five](https://en.wikipedia.org/wiki/Big_Five_personality_traits) personality trait model, which loosely defines five key attributes. Sometimes called the OCEAN model, it defines:

- **O**penness
- **C**onscientiousness
- **E**xtroversion
- **A**greeableness
- **N**euroticism

The simulation adds two more attributes to this:

- a**P**pearance
- **I**ntelligence

and creates the adapted OCEANPI model.

The reason this model was chosen was because the attributes are reasonably independent of each other, so they can be separately randomly generated without any odd combinations occurring. In the simulation, each attribute is a decimal between 0 and 1. Some attributes slowly change over time; O, E and N decrease, while C and A increase.