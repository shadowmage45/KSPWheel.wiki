## Function:

## General Configurable Fields and default values:

#### public int raycastMask = ~(1 << 26 | 1 << 10)
The raycast mask to use for the wheel-collider suspension sweep.  
By default ignore layers 26 and 10 (wheelCollidersIgnore & scaledScenery)  

#### public bool useParentRigidbody = true  
If true, will use the rigidbody of the parent part rather than this.part.  Aides in jitter reduction and joint flex by (hopefully) applying forces to a part with higher mass.

#### public float frictionMult = 1

#### public float suspensionTarget = 0.5

#### public float loadRating = 2.5

#### public float minLoadRating = 0.05

#### public float maxLoadRating = 5

#### public float dampRatio = 0.65

#### public float minDampRatio = 0.05

#### public float maxDampRatio = 2

#### public float guiCompression = 0.65f

#### public bool autoTuneSuspension = false

#### public string boundsColliderName = String.Empty

#### public float groundHeightOffset = 0

## Wheel Config Fields -- used in addition to any wheels defined in WHEEL subnodes

#### public string wheelColliderName
Name of the transform that the wheel collider component should be attached to/manipulate.  Added to any list of WHEELS specified through sub-nodes.  

#### public float wheelColliderOffset = 0
Determines how far above the initial position in the model that the wheel-collider should be located.
This is needed as the setup for stock models varies widely for wheel-collider positioning;
some have it near the top of suspension travel, others at the bottom.
Needs to be set on a per-part/model basis.  

#### public float wheelRadius = 0.25

#### public float wheelMass = 0.25

#### public float suspensionTravel = 0.25

## WHEEL subnode configurable values

#### colliderName
#### radius
#### mass
#### length
#### load