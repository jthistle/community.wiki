# The Family Class

The Family class holds references to all people in a **household**, and handles the generation of new people for a family, the generation and allocation of food, and the passing of time for people in the family.

The Family class does *not* hold references to the genetic family - to find that, use [[Person]] [[attributes]] such as `children` and `parents`.

## Initialisation

When created, the family object must be passed a valid [[Community]] object, which is the community it is a part of. An optional family name can be set as well.

Empty lists are created to hold people, and people who were members of the household but have died (the `people` and `deadPeople` lists respectively).

A profession is chosen randomly from a config value that holds professions, and if no familyName has been set it is randomly generated.

## The generatePerson method

This method creates a person from the Person class, and adds them to the family. In the case that they have the same first name as another member of the family, they are given a Roman numeral to distinguish them.

## The memberDied method

Upon death, this method is called by the Person object to its parent family. The Family object removes the person from its list of people references, moving it to the deadPeople list. It then logs a message to the community, and adds the '[relation] died' modifiers to each person in the family and to the person's partner.

## The passTime method

As with other classes, this is the core method of the class. When it is called by the community class, it is passed the community's `harshWinter` flag.

The first thing the method does is to call the passTime method of each person in the family individually.

### Food generation

The next thing that is done is to update the family's food stores. 

In the case that the family is a family of farmers, if the current season is Autumn, the harvest is done. Each adult and every child above working age (a config value) generates food for the family during the harvest. A single yield modifier is generated from a randomly generated number (based on a gaussian distribution truncated between 0.8 - 1.2). If the `harshWinter` flag is set, this modifier is reduced by a multiplier set in the config file. Food is then increased for each adult and working child (adults yield more food than children, however). If the ending yield modifier was greater than 1, the harvest is deemed good, and this results in the addition of the 'good harvest' mood modifier for every person in the family.

In the case that the family is a merchant family, only adults can produce food. However, merchant families generate food every season. How much food each adult generates is a function of a intelligence. Instead of a yield modifier, an income modifier is generated, using another random gaussian distribution truncated between 0.5 and 1.5. An intelligence modifier, a number between -0.5 and 0.5, is generated from the person's intelligence - 0.5. Where M(income) is the income modifier, M(intelligence) is the income modifier, and Income(base) is the base income, the formula is:

![equation](https://latex.codecogs.com/gif.latex?food&space;=&space;(Income_{base}&space;\cdot&space;M_{income})&space;&plus;&space;(Income_{base}&space;\cdot&space;M_{intelligence}))

### Food allocation

Food is then allocated between all people in the family, prioritising children over adults.

Depending on how much food each person has received, they are given one of the modifiers out of: nourished, hungry, malnourished, and starving.

If the family is a merchant family, and they end with more food than they started, everyone in the family gains the 'made a profit' modifier.

Food storage is limited so that families don't end up stockpiling massive amounts of food, and is limited by the number of people in the family multiplied by a config modifier.

***

This ends the summary of the passTime method, and the Family class as a whole.
