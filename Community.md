# The Community Class

The Community class is the base class in which all other objects are stored by reference. It handles community-wide aspects of the simulation, such as tracking the date, the families in the community, generating interactions inside and across families, generating random events etc.

## Initialisation

When initialised, the class creates empty lists to keep track of the references to families in the simulation and community wide events.

### The Date
In the simulation, time is measured in [[seasons]], of which there are four in a year. So, the date is stored as an amount of season starting from 0. To create the displayed date, this is added to the base year (a [[config]] value) which is purely cosmetic.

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

- **Harsh winter** - this is a seasonal event, occurring only in the winter. Everyone in the community recieves the 'cold' mood modifier, and the `harshWinter` flag is set. This flag reduces yields in Autumn by another config modifier, and is reset every winter if a harsh winter isn't triggered.

- **Invading army** - this prevents communities from getting too large, triggering if the number of families  crosses a set value in the config file. It can be disabled by setting this value to an extremely high number. The invading army will kill off a set number of families (another config value). This is unforgiving and merciless. No one in the family is spared.

#### `families` and `deadFamilies`

The families list holds references to all families with alive people in them. When someone dies, they aren't removed from the family, rather held in a different list of dead people. The deadFamilies list, then, holds references to all families which contain no alive people. This allows the community class to generate the graveyard, while still stopping the [[interface]] from displaying the families with no one in.


