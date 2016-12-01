## Function:

## General Configurable Fields and default values:

#### public int raycastMask = ~(1 << 26 | 1 << 10)
The raycast mask to use for the wheel-collider suspension sweep.  
By default ignore layers 26 and 10 (wheelCollidersIgnore & scaledScenery)  

#### public bool useParentRigidbody = true  
If true, will use the rigidbody of the parent part rather than this.part.  Aides in jitter reduction and joint flex by (hopefully) applying forces to a part with higher mass.

#### public float frictionMult = 1
Global multiplier to friction (both fwd and side).  Currently used to disable friction calculations for repulsors, but might have other effect (can be used as a surface-friction coefficient).

#### public float suspensionTarget = 0.5
How far along the suspension travel should the optimal position be located for the current loadRating.  Lower values result in less-compressed suspension, higher values in more compressed suspension.  Ideal ranges are between 0.25 and 0.75; outside of that range and physics/integration issues may occur.  It is also important that 'loadRating' be set properly, or the resultant ride-height will not properly reflect the suspension target value.

#### public float loadRating = 2.5
The amount of weight, in tons, that the wheel should be able to support at the given 'suspensionTarget'.  This determines the spring value for the wheel and is used in calculating damper ratio.

#### public float minLoadRating = 0.05
Minimum range for the loadRating GUI control

#### public float maxLoadRating = 5
Maximum range for the loadRating GUI control.

#### public float dampRatio = 0.65
Default/starting value for the damper ratio.  Saved persistently so any changes will persist with craft.  Newly spawned parts use the default value listed in the config.

#### public float minDampRatio = 0.05
Minimum range for the damper ratio GUI control.

#### public float maxDampRatio = 2
Maximum range for the damper ratio GUI control.

#### public bool autoTuneSuspension = false
If true, suspension will be auto-tuned to derive the proper suspension force for the currently set ride height.

#### public string boundsColliderName = String.Empty
If populated with a transform name, any transform found by that name will be removed from the model during the parts OnStart method.  This is used to remove the 'Bounds' colliders from the older KerbalFoundries models.

#### public float groundHeightOffset = 0
Used to determine how far off the ground to offset the craft when first spawning from VAB/SPH.  Higher values will result in a larger vertical offset.  Values used should be the length from the part.transform to the bottom of the wheel at max droop.

## Wheel Config Fields -- used in addition to any wheels defined in WHEEL subnodes

#### public string wheelColliderName
Name of the transform that the wheel collider component should be attached to/manipulate.  Added to any list of WHEELS specified through sub-nodes.  

#### public float wheelColliderOffset = 0
Determines how far above the initial position in the model that the wheel-collider should be located.
This is needed as the setup for stock models varies widely for wheel-collider positioning;
some have it near the top of suspension travel, others at the bottom.
Needs to be set on a per-part/model basis.  

#### public float wheelRadius = 0.25
The radius of the tire.  This should closely reflect the visible size of the wheel mesh.

#### public float wheelMass = 0.25
Mass to be used for torque and wheel inertia calculations.  Higher mass requires more torque for the same RPM output (though effective net force ouput is the same regardless of mass).

#### public float suspensionTravel = 0.25
Maximum suspension travel length for this wheel.

## WHEEL subnode configurable values

#### colliderName
#### radius
#### mass
#### length
#### load