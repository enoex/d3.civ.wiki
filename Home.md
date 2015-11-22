# Idea 1: Encoding data with Civilization styled sprites
Instead of using area or color to represent data dimensions with hexbins, Civilization sprites are used instead. It may not be the most efficient way to represent a dataset, but it could create a compelling experience and generate interest (especially among people familar with the gaming and civ metaphors we use), which could help it reach a large audience that otherwise might not think too deeply about it.

## Questions
* What kind of dimensions could we encode? How much information could we pack into a single tile? e.g., snow / grass / desert tile to represent one dimension, town / city sprites to represent another, units to represent yet another...
* How could roads / paths be used to represent data?
* How could different players be used? As a representation of categorical data? 
* How could data over time be represented? Moving around units? Cities being created and destroyed?
* How could Fog of War be incorporated? As a way to filter data? Direct attention? Another possible way to encode a dimension of the data?
* How could interaction be handled? Would it feel like playing Civ?
* Would the mental translation be too painful between what the civ sprites are and what data they represent? Would a legend be enough?
* Will Edward Tufte send data viz hitmen after us?

# Resources: 
* Freeciv has some ok assets licensed under GPL (e.g, https://play.freeciv.org/tileset/freeciv-web-tileset-amplio2-0.png?ts=20151110-2103 )
* Amit Patel's has some excellent resources on how to display a two dimensional grid in an isometric / dimetric way (http://www-cs-students.stanford.edu/~amitp/gameprog.html#tiles under "Displaying Tiles")