This wiki explains how other modders can add smoke fx to their own assets. I recommend using [_MayRequire_](#full-example) directly within the definition itself, as this in-line patching is easiest to do, and more lightweight to load.

```xml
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

```xml
<comps>
	<li MayRequire="owlchemist.simplefx.smoke2" Class="Flecker.CompProperties_Smoker">
		<fleckDef>Owl_Vapor</fleckDef>
		<billsOnly>true</billsOnly>
		<particleSize>0.66</particleSize>
	</li>
<comps>
```

```xml
<comps>
	<li MayRequire="owlchemist.simplefx.smoke2" Class="Flecker.CompProperties_Smoker">
		<fleckDef>Owl_SmokeHeavy</fleckDef>
		<particleOffset>(-0.5,0,-0.5)</particleOffset>
	</li>
<comps>
```

# Full example
If you're not familiar with MayRequire-based patching, here's what a full example of it would look like. Check the last part at the bottom. This is the bloomery from the Simple Chains: Steel mod:

```xml
<Defs>
	<ThingDef ParentName="BuildingBase">
		<defName>Owl_Bloomery</defName>
		<label>bloomery</label>
		<description>Used to refine steel, but this primitive design is both more labor intensive and less fuel efficient than a proper smelting station.</description>    
		<thingClass>Building_WorkTable</thingClass>
		<graphicData>
			<texPath>Things/Building/Production/bloomery</texPath>
			<graphicClass>Graphic_Multi</graphicClass>
			<shaderType>CutoutComplex</shaderType>
			<drawSize>(1.25,1.25)</drawSize>
			<drawOffset>(0,0,0.3)</drawOffset>
			<damageData>
				<rectN>(0.125,0.296875,0.734375,0.421875)</rectN>
				<rectS>(0.125,0.296875,0.734375,0.421875)</rectS>
				<rectE>(0.234375,0.296875,0.5,0.546875)</rectE>
				<rectW>(0.234375,0.296875,0.5,0.546875)</rectW>
				<cornerTL>Damage/Corner</cornerTL>
				<cornerTR>Damage/Corner</cornerTR>
				<cornerBL>Damage/Corner</cornerBL>
				<cornerBR>Damage/Corner</cornerBR>
			</damageData>
			<shadowData>
				<volume>(0.5, 0.5, 0.5)</volume>
			</shadowData>
		</graphicData>
		<uiIconPath>Things/Building/Production/bloomery_north</uiIconPath>
		<stuffCategories>
			<li>Chunky</li>
		</stuffCategories>
		<costStuffCount>3</costStuffCount>
		<altitudeLayer>Building</altitudeLayer>
		<fillPercent>0.5</fillPercent>
		<castEdgeShadows>true</castEdgeShadows>
		<statBases>
			<Mass>10</Mass>
			<MaxHitPoints>250</MaxHitPoints>
			<WorkToBuild>2500</WorkToBuild>
			<Flammability>0</Flammability>
			<WorkTableWorkSpeedFactor>0.7</WorkTableWorkSpeedFactor>
			<Cleanliness>-3</Cleanliness>
		</statBases>
		<designationCategory>Production</designationCategory>
		<passability>PassThroughOnly</passability>
		<pathCost>70</pathCost>
		<hasInteractionCell>True</hasInteractionCell>
		<interactionCellOffset>(0,0,-1)</interactionCellOffset>
		<surfaceType>Item</surfaceType>
		<inspectorTabs>
			<li>ITab_Bills</li>
		</inspectorTabs>
		<building>
			<spawnedConceptLearnOpportunity>BillsTab</spawnedConceptLearnOpportunity>
		</building>
		<recipes>
			<li>ExtractMetalFromSlag</li>
			<li>SmeltWeapon</li>
			<li>SmeltApparel</li>
			<li>DestroyWeapon</li>
			<li>DestroyApparel</li>
			<li>BurnDrugs</li>
		</recipes>
		<comps>
			<li Class="CompProperties_Refuelable">
				<fuelConsumptionRate>80.0</fuelConsumptionRate>
				<fuelCapacity>50.0</fuelCapacity>
				<fuelFilter>
					<thingDefs>
						<li>WoodLog</li>
					</thingDefs>
				</fuelFilter>
				<consumeFuelOnlyWhenUsed>true</consumeFuelOnlyWhenUsed>
			</li>
			<li Class="CompProperties_HeatPusher">
				<compClass>CompHeatPusherPowered</compClass>
				<heatPerSecond>12</heatPerSecond>
			</li>
			<li MayRequire="owlchemist.simplefx.smoke2" Class="Flecker.CompProperties_Smoker">
				<fleckDef>Owl_SmokeHeavy</fleckDef>
				<billsOnly>true</billsOnly>
				<particleOffset>(0,0,0.5)</particleOffset>
			</li>
		</comps>
	</ThingDef>
</Defs>
```