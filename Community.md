# The Community Class

The Community class is the base class in which all other objects are stored by reference. It handles community-wide aspects of the simulation, such as tracking the date, the families in the community, generating interactions inside and across families, generating random events etc.

## Initialisation

When initialised, the class creates empty lists to keep track of the references to families in the simulation and community wide events.

### The Date
In the simulation, time is measured in seasons, of which there are four in a year: Spring, Summer, Autumn, and Winter. So, the date is stored as an amount of season starting from 0. To create the displayed date, this is added to the base year (a [[config]] value) which is purely cosmetic.

### Initial person generation

When a community is initialised, it automatically generates three families, each with 2-4 children. To do this, six adults are generated through the `generatePerson` method of the [[Family]] class.

Every possible combination of these six adults is tested to see which combinations have the highest mutual [[romantic interest]]. This is done by calculating the romantic interests of each adult to the other one, adding these values together and then dividing this by the difference of the values. In this way, values that are closer together are higher valued, as well as values that are higher being higher valued.

Children are then generated entirely randomly, and assigned a base [[rapport]] with their parents, who are also given a base rapport with the newly generated child.

Finally, food enough for a year is given to the family.

## The passTime method

As with the other classes, the `passTime` method is a key part of the simulation. The simulation is essentially turn-based, all events for a season happen in one go, one season at a time.

In the community passTime method, this order of operations is executed:

1. Increase date
2. Update [[moods]] (remove expired modifiers and decrease timers)
3. Generate random events
4. Pass time in each family class
5. Generate social interactions and on-the-fly mood changes

### Random events

These are generated in the community class. These are based on chances defined in the config file.

- **Harsh winter** - this is a random seasonal event, occurring only in the winter. Everyone in the community receives the 'cold' mood modifier, and the `harshWinter` flag is set. This flag reduces yields in Autumn by another config modifier, and is reset every winter if a harsh winter isn't triggered.

- **Invading army** - this prevents communities from getting too large, triggering if the number of families  crosses a set value in the config file. It can be disabled by setting this value to 0. The invading army will kill off a set number of families (another config value). This is unforgiving and merciless. No one in a killed-off family is spared.

- **Family joins** - the opposite of invading army, this prevents communities from getting too small, triggering if the number of families falls below a set value in the config file. It can be disabled by setting it to 0. A number of families defined in the config file will join in this event.

#### `families` and `deadFamilies`

The families list holds references to all families with alive people in them. When someone dies, they aren't removed from the family, rather held in a different list of dead people. The deadFamilies list, then, holds references to all families which contain no alive people. This allows the community class to generate the graveyard, while still stopping the [[interface]] from displaying the families with no one in.

### Social interactions

Social interactions are also generated in the passTime method. Generation works by going through every person in the community in turn - the person becomes the **initiator** of the interaction. There is a minimum age, set in the config file, for being an initiator. This initiator will initiate a number of interactions (1-10) based on their extroversion attribute:

![Equation](https://latex.codecogs.com/gif.latex?interactions&space;=&space;\left&space;\lceil&space;E&space;\cdot&space;10&space;\right&space;\rceil)

For every interaction generated, the following process is used:

#### Preparation

Every person in the community is put into a dictionary, with the person as the key and the rapport that the initiator has with them as the key. The rapport has 1 added to it so that it becomes, in this dictionary, a positive number from 0-2 incl. The effect of this is that someone who has had more positive interactions with someone before will be more likely to talk generate an interaction with them than someone they have had negative interactions with.

Before anything else happens, for every person not in the initiator's family, the rapport is further modified. An addition is calculated likes so (where `a` is the initiator, `b` is the other person, and `AGE` is the age of one of these):

![Equation](https://latex.codecogs.com/gif.latex?addition&space;=&space;(8&space;-&space;\left&space;\lfloor&space;\left&space;|&space;\frac{b_{Age}-a_{Age}}{4}&space;\right&space;|\right&space;\rfloor)&space;\cdot&space;(max(0,&space;(\frac{(16\cdot4-a_{Age})}{16\cdot4}))))

This addition takes into account these rules:

- A person will be more likely to interact with someone closer to their own age...
- **IF** said person is under a certain age...
- **AND** and the effect of the age difference will decrease as the person approaches this age (i.e. they become more open to talking with people not their age as they get older)

It's worth remembering that age is measured in seasons, which is why it's divided by 4 in some places, to reflect how children tend to focus on 'years' (US. grades) rather than actual age.

#### Generation

With these people finally mapped a rapport value that may have been modified, interactions can be generated. A person to be interacted with (let's call them the target) is randomly chosen, but weighted based on this value (i.e. a higher value = a higher chance of being picked). The maths behind this isn't too complex, but it's difficult to explain - see the code to see how it works.

#### The interaction

An interaction can, at the moment, be one of three things:

- A **quick chat**
- A **deep talk**
- An **argument**

A quick chat or deep talk occur when person A gets on well with person B and vice versa (something that is decided in the Person class's `likes` method, which is explained on the [[Person]] page).

A quick chat is more likely than a deep talk, with probabilities defined in the config file. For both of these interactions, the rapport of the initiator with the target is updated by a base value multiplied by the '[[Cap]]' value (which is itself decreased by a config value for scaling). The target also gains the same amount of rapport, except decreased by a modifier, to reflect how the person generating an interaction will gain more rapport with a person than the person will with them.

Arguments result in a decrease in rapport for both people, but the target's rapport with the initiator decreases *more* than the other way round. If either person is below a set age, then they will just give someone an 'angry look', which carries lower rapport penalties.

Interaction flavour text is then logged for both people.

#### Deep talks in detail

A deep talk can, at the moment, lead to the initiator trying to ask out the target. A romantic interest is calculated for both people towards each other, but if either value is lower than the romantic interest that the person has for their current partner (if they have one), then the proposal doesn't go ahead.

In the case that it does go ahead, if the target does romantically like the initiator, they will accept. Any breakups that need to happen are triggered in the Person class's `breakUp` method, and flavour text is logged. The 'new partner' mood modifier is then applied to each person.

In the rare case that the target doesn't romantically like the initiator, they will 'rebuff' the initiator, leading to the initiator receiving the 'rebuffed' mood modifier.

***

This ends the summary of the passTime method, and the Community class as a whole.
