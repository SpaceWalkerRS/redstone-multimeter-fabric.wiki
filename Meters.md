## Properties

* `Pos`: the meter's position, expressed in
  - x-, y- and z-coordinates
  - dimension
* `Name`: this name is displayed in the meter list in the HUD
* `Color`: the meter's color in `RRGGBB` format - it is used for
  - the meter's highlight in the world
  - events displayed in the HUD
* `Movable`: whether the meter follows the block when it is moved by a piston - you can easily recognize a movable meter by the extra wireframe it renders on its highlight
* `Event Types`: the types of events that this meter is currently logging - the following events are available
  - `powered`: keep track of when the block is receiving redstone power
  - `active`: keep track of when the block is emitting redstone power or otherwise 'active' (e.g. a piston is active when it is extended, a lamp is active when it is lit)
  - `moved`: keep track of when the block is moved by a piston
  - `power_change`: keep track of changes in the power level of the block
  - `random_tick`
  - `scheduled_tick`
  - `block_event`
  - `entity_tick`
  - `block_entity_tick`
  - `block_update`
  - `comparator_update`
  - `shape_update`
  - `interact_block`