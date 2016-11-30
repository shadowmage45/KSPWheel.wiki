## KSP PartModule Setup
Uses a multi-module type setup to control the various functions of the wheels.  This nearly mimics the stock multi-module setup with a 'base' module necessary for all wheels, and various sub-modules that enable different functions (steering, motor, etc).

The modules include (Click the link on each one to see API / configurable details):

#### [KSPWheelBase](https://github.com/shadowmage45/KSPWheel/wiki/PartModules-%E2%80%90-KSPWheelBase)
  * The base module controls all suspension functionality, manages wheel-collider instances, and issues update calls to submodules.

#### [KSPWheelRotation](https://github.com/shadowmage45/KSPWheel/wiki/PartModules-%E2%80%90-KSPWheelRotation)
  * Updates visible wheel mesh rotation according to wheel RPM.

#### [KSPWheelSuspension](https://github.com/shadowmage45/KSPWheel/wiki/PartModules-%E2%80%90-KSPWheelSuspension)
  * Updates visible suspension mesh.

#### [KSPWheelSteering](https://github.com/shadowmage45/KSPWheel/wiki/PartModules-%E2%80%90-KSPWheelSteering)
  * Updates wheel collider steering data and visible steering transform from user input.

#### [KSPWheelMotor](https://github.com/shadowmage45/KSPWheel/wiki/PartModules-%E2%80%90-KSPWheelMotor)
 * Updates wheelCollider motorTorque data from user input.

#### [KSPWheelBrakes](https://github.com/shadowmage45/KSPWheel/wiki/PartModules-%E2%80%90-KSPWheelBrakes)
  * Updates wheelCollider brakeTorque data from user input.

#### [KSPWheelDamage](https://github.com/shadowmage45/KSPWheel/wiki/PartModules-%E2%80%90-KSPWheelDamage)
 * Manages the 'damaged wheel' mesh, handles collision response.

#### [KSPWheelBogey](https://github.com/shadowmage45/KSPWheel/wiki/PartModules-%E2%80%90-KSPWheelBogey)
 * Manages the visible wheel bogey system.

#### [KSPWheelDeployment](https://github.com/shadowmage45/KSPWheel/wiki/PartModules-%E2%80%90-KSPWheelDeployment)
 * Manages retract/deploy animations, and disabling of wheel functionality when in non-deployed state.

#### [KSPWheelTracks](https://github.com/shadowmage45/KSPWheel/wiki/PartModules-%E2%80%90-KSPWheelTracks)
* Manages torque, brake, and rmp for multiple wheels and updates track mesh texture coordinates.

#### [KSPWheelTransformRemoval](https://github.com/shadowmage45/KSPWheel/wiki/PartModules-%E2%80%90-KSPWheelTransformRemoval)
* Removes specified transforms from a model.

#### [KSPWheelRepulsor](https://github.com/shadowmage45/KSPWheel/wiki/PartModules-%E2%80%90-KSPWheelRepulsor)
* Adds adjustable suspension travel gui control.

#### [KSPWheelDebug](https://github.com/shadowmage45/KSPWheel/wiki/PartModules-%E2%80%90-KSPWheelDebug)
* This optional module adds tons of debug information and controls to the GUI.