## TODO:

#### General Implementation
* Investigate allowing collider to search for a rigidbody if none has been provided and the update method is called (either automatically or manually).

#### Sticky friction
* Clean up so that gravity still pulls downhill along fwd axis as long as brakes are not engaged.
  * Should be able to handle brake forces as part of the integration as well
* Add calculations of actual static friction; use slope, gravity, and specified wheel static friction to enable/disable the gravity fixes
* Investigate force application more thoroughly, still some sliding occurring in some situations
  * Is the gravity vector incorrect for the frame in which the forces are applied? -- is it behind a frame?
    * Minor sliding was still occurring in the unity editor, which used a static gravity vector, so probably not.  
  * Could be floating point imprecision?
  * In KSP could it be caused/aplified by rotating reference frame?
* Should investigate using a joint to finish the sticky portion

#### Bump-stop / anti-punchthrough
* Should probably add a standard cylinder mesh to be used for wheels stand-in collider; scaled appropriately to fit the wheel.

#### Suspension Forces
* Need to handle of angled suspension hit; how to handle cases of, for example, wheel laying on its side
  * Obviously the wheel needs to exert some force so as to not clip through the ground, but it probably should not exert the full force for the calculated compression.
* Need to better handle large single-tick changes in suspension compression better; current implementation results in massive change in force output between ticks, can result in flipping vehicles; more noticeable with raycast than sphere or capsule cast setups.
  * Compression depth with sphere-cast seems to be off, gives inappropriate suspension response when rolling up onto an object; overly stiff
  * For example, when first contacting a discrete step/vertical height difference; the first tick suspension force is massive
  * This should, in theory, be reduced substantially by the damper, but appears to not be working properly and/or damper is operating in wrong direction or with not enough force.
* Need to handle locked suspension.  
  * This might be handled at the controller level with stand-in colliders, but would be nice to handle at the collider level.

#### Friction Forces
* Allow for specifying a rolling friction value