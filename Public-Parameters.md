Public Parameters that all controllers has them.

Appearance
* caption
  * string value
* icon
  * string value
* graphics
  * Array of Graphic class objects

Control
* pos
  * Vector2 Value hold the position of controller depend on owner(parent)
* size
  * Vector2 Value
* owner
  * BUI SubClass object, this is the parent of the controller

* controllers
  * Array of BUI SubClass objects these are children controllers

* offset
  * Vector2 Value
* align
  * Align class Boolean Value (up, down, left, right, center)
* border
 * Edge class integer Value (up, down, left, right)

Flags (all flags are Boolean Vlaue)
* enabled
* moveable
* touchable
* visible

Funcions (function handler holders)

* onupdate
* onmove
* onclick
* ondoubleclick
* onpush
* onrelease
* ondrag
* onrightpush
* onrightrelease
* onrightclick
* onmiddlepush
* onmiddlerelease
* onmiddleclick
