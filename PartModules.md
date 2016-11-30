## KSP PartModule Setup
Uses a multi-module type setup to control the various functions of the wheels.  This nearly mimics the stock multi-module setup (though with different field names and functions).

The modules include:

#### KSPWheelBase
* The base module controls all suspension functionality
* Manages wheel collider updates and sets WC suspension parameters
* Allows for a 'wheelColliderOffset' value -- moves the wheel collider into proper position due to stock having colliders all over the place.  Collider is moved along the y+/- axis by the specified amount
* Updates part landed/grounded state.

#### KSPWheelRotation
* Updates visible wheel mesh rotation.

#### KSPWheelSuspension
* Updates visible suspension mesh.
* Allows for specifying what axis the suspension should be moved on
* Allows for a static suspension offset value specified in config
* Manages the 'suspension-locked' behaviour by inserting a standard collider into the model and -slowly- moving it into place.  Only available on landing legs.  When suspension locked it uses the standard collider friction (so, quite sticky)

#### KSPWheelSteering
* Updates visible steering transform from user input.
* Updates wheelCollider steering data from user input.
* Supports steering invert
* Supports steering lock
* Allows for specifying steering axis to be used

#### KSPWheelMotor
* Updates wheelCollider motorTorque data from user input.
* Supports 'tank-steering', with steering invert.
* Supports 'motor-lock' functionality to disable motors on a per-wheel basis.

#### KSPWheelBrakes
* Updates wheelCollider brakeTorque data from user input.
* Manages brake status light modules if present.

#### KSPWheelDamage
* Manages the 'damaged wheel' mesh.
* Eventually this will be responsible for setting the 'broken' status of a wheel. (currently non-functional)

#### KSPWheelBogey
* Manages the visible wheel bogey system.
* Uses the wheel grounded state combined with the wheel hit-normal to determine surface orientation for bogey alignment.

#### KSPWheelDeployment
* Manages retract/deploy animations, and disabling of wheel functionality when in non-deployed state.
* Also manages light animation for stock wheels with landing lights.
* Wheel collider is disabled during gear retracting, stowed, and deploying states.

#### KSPWheelTracks
* Manages torque and brake input for multiple wheels
* Manages rpm averaging across wheels in a track
* Handles updating of track texture coordinates

#### KSPWheelTransformRemoval
* Removes specified transforms from a model

#### KSPWheelRepulsor
* Adds adjustable suspension travel gui control

#### KSPWheelDebug
* This optional module adds tons of debug information and controls to the GUI.
  * GUI output for spring, lateral, and longitudinal forces, spring and damper values, lat/long slip values, and gravity-localized motion and force vectors
  * GUI controls for friction multipliers (lat/long) and suspension offset
  * Toggles to enable/disable debug rendering
    * Hit-point, to show where the wheel detected its collision.
    * Force-lines for spring, lat, long, total, normal, and gravity