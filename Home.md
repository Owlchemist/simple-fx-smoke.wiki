This wiki explains how other modders can add smoke fx to their own assets. I recommend using _MayRequire_ directly within the definition itself, as this in-line patching is easiest to do, and more lightweight to load.

```
<comps>
	<li MayRequire="owlchemist.simplefx.smoke2" Class="Flecker.CompProperties_Smoker" />
</comps>
```

This is the bare minimum to get things smoking, assuming all the default values. The below list documents all the nodes available and their defaults:

* FleckDef
  * **fleckDef**: _(RimWorld.FleckDefOf.Smoke)_ The definition of the fleck. See the list below for options, or make your own
  * **indoorAlt**: _(null)_ A different def to use if indoors (roofed)
  * **idleAlt**: _(null)_ A different def to use if the building is idle (only used when billsOnly bool is set)

* bool
  * **billsOnly** _(false)_ Only emit when bills are being worked on
  * **alwaysSmoke** _(false)_ Always emit, not matter what. Otherwise, it's based on whether or not fuel/power is being used

* Vector3
  * **particleOffset** _(0, 0, 0)_ Offset where smoke emits from
  * **particleOffsetEast** _(0, 0, 0)_ East rotation offset, added to the normal offset
  * **particleOffsetNorth** _(0, 0, 0)_ North...
  * **particleOffsetSouth** _(0, 0, 0)_ South...
  * **particleOffsetWest** _(0, 0, 0)_ West...

* float 
  * **particleSize** _(1.0)_ How  big the particle will grow to become

# Built-in fleck defs

The default, normal smoke def is _RimWorld.FleckDefOf.Smoke_, which is a vanilla fleckDef. Other options include:
* **Owl_Vapor**: designed for food cooking fx
* **Owl_SmokeHeavy**: designed for heavy industry
* **Owl_SmokeIndoors**: a subtle indoor smoker, like a brazier

(Owl_ prefix just to avoid defName collisions).
You can of course define your own fleckDefs through the usual vanilla modding methods. Check the defs folder for some examples.

# Other examples

```
<comps>
	<li MayRequire="owlchemist.simplefx.smoke2" Class="Flecker.CompProperties_Smoker">
		<fleckDef>Owl_Vapor</fleckDef>
		<billsOnly>true</billsOnly>
		<particleSize>0.66</particleSize>
	</li>
<comps>
```

```
<comps>
	<li MayRequire="owlchemist.simplefx.smoke2" Class="Flecker.CompProperties_Smoker">
		<fleckDef>Owl_SmokeHeavy</fleckDef>
		<particleOffset>(-0.5,0,-0.5)</particleOffset>
	</li>
<comps>
```