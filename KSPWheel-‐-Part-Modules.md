## TODO

#### General
* **Figure out best default scaling powers for...everything...**
* Investigate if wheels should be made a bit more configurable
  * select 'light/med/heavy' structure 
    * adjust impact tolerance and stress tolerance
    * effects part mass directly
    * light and heavy both cost more, med uses default cost
  * select 'spiked/soft/med/hard' wheel type 
    * adjusts friction output, max safe speed, and wheel persistent wear rate
    * does not effect part mass or cost
  * some other method to adjust max safe speed of the wheel, that comes with some other negative tradeoff (mass, cost, heat tolerance, ??)

#### KSPWheelBase
* Add methods to disable/remove most/all colliders from the part, except those needed
  * This is a workaround for some of the funny rigging that other mod parts use.
* check how 'manual suspension' effects various features -- do things still work with it enabled?
* continue investigations of zero-suspension setups
  * best way to manipulate external colliders safely - does assigning a material result in an allocation?  How about querying a material?
  * what else is effected by the change in collider mechanics?
    * anything resting on that terrain or static should be effected, but how bad? Is it even noticeable?
  * what are the settings of the default (no material), and what are the settings of the terrain that has a material?

#### KSPWheelSuspension

#### KSPWheelSteering

#### KSPWheelMotor
* Add handling for motor response curve/throttle response/spool-up?
* Check for water contact and submersion depth
  * Add some manual force output for some wheels/tracks as they are usable as 'paddle wheels'
* When reversing motor at high rpm, should it put out more power?
* When integrating motor values -- only subtract brake torque from motor torque if they would act in opposite directions.
* Regenerative braking?
  * Configurable regenerative efficiency factor
  * Examine long force when motor not engaged, convert back to torque (or convert back into kw/kj/ec?)

#### KSPWheelBrakes

#### KSPWheelDamage
* Implement 'advanced' persistent wheel wear model based on speed, load, and slip
* Add flight-logging of break and repair events.
* KF-small wheel at 200% scale will 'jump' when repaired.  Likely a collider issue
* Fix the settings menu values for damage.

#### KSPWheelBogey
* handle lerp of bogey pre-retract animation being played (delay animation until retracted)
  * no clue where to best handle this

#### KSPWheelDeployment
* Make sure 'lights' action group is enabled and/or light is enabled in the lights module before turning the actual light on and off.

#### KSPWheelTracks
* **Overall traction on tracks seems rather low; hard to climb slopes.  A very low powered 4x4 was climbing better than more powerful mole tracks.  Could simply be unbalanced configs / unconfigured values.**

#### KSPWheelWaterPropulsion

#### KSPWheelRepulsor

#### KSPWheelAdjustableGear

#### KSPWheelDebug

## Vessel Modules

### KSPWheelVesselDebug

### KSPWheelVesselControl