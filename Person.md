# The Person Class

The Person class is a key class of the simulation, which handles person creation and the generation of the [[Cap]], as well as the generation of other values such as [[Romantic Interest]] and other traits. It also stores references to key relatives: parents, children, the person's partner, and the family object they are a part of.

## Initialisation

On initialisation, many empty lists and dictionaries are created to store various references, allowing the Person class to keep track of relatives, events, mood modifiers and rapport.

One value *must* be passed on initialisation - the `parents` parameter. This is a list of the two Person objects that are the parents of the new Person object.

A gender is then generated for the Person, if not specified.

[[Attributes]] are then generated for the person, using a random gaussian distribution between 0-1 with a mean of 0.5.

A name is then generated for the person.