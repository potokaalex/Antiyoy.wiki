The game map is divided into cells. A cell acts as a link between the Ecs world and the world of GameObjects. A cell consists of CellObject and CellComponent. CellObject has an entity with CellComponent, and CellComponent has a reference to CellObject. This structure allows, for example:
* Get CellObject through a raycast and access components on the entity with CellComponent.
* Access CellObject through CellComponent and get the cell's GameObject. 

Regions and tiles are based on these cells.