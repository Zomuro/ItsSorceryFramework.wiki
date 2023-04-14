<p align="center">
<i>It’s like one of my Rimworld DLCs…</i>
</p>

## Summary
For some **SorcerySchema**, it makes more sense for the upper limit of a pawn’s energy bar to be the limiting factor from a lore perspective. In cases such as overheating or mental disturbance, where overuse of something can lead to deleterious conditions, an inverted energy system works best. 

The setup involves the following key values that need to be defined in some form within the **EnergyTrackerDef**:

* **energyOverMaxStatDef** - StatDef that defines the absolute maximum amount of energy a pawn can carry.
* **energyMaxStatDef** - StatDef that defines the normal maximum amount of energy a pawn can carry.
* **energyMinStatDef** - StatDef that defines the minimum amount of energy a pawn can carry.
* **energyRecoveryStatDef** - StatDef that defines how much energy changes every second.
* **overBarRecoveryFactor** - float value modifying the recovery rate when the pawn is in an "overloading" state energywise. By default this value is 1.

When a pawn uses an ability, energy will increase (i.e. from 30 to 40).

## Examples

```XML
<Defs>
	<ItsSorceryFramework.EnergyTrackerDef ParentName = "EnergyTrackerBaseInverted">
		<energyTrackerClass>ItsSorceryFramework.EnergyTracker_Inverted</energyTrackerClass>
		<defName>ISFE_Inverted_Coomsumerism</defName>
		<label>coomsumption ecstasy</label>
		<energyLabelKey>ISFE_Inverted_Coomsumerism_Unit</energyLabelKey>
		<energyDescKey>ISFE_Inverted_Coomsumerism_UnitDesc</energyDescKey>
		<disableReasonKey>ISFE_DisableReason_CoomsumerismInverted</disableReasonKey>
		
		<energyUnitStatDef>ISFE_SorceryStat_Coomsumerism_Ecstasy</energyUnitStatDef>
		<energyOverMaxStatDef>ISFE_Coomsumerism_OverMaxEcstasy</energyOverMaxStatDef>
		<energyMaxStatDef>ISFE_Coomsumerism_MaxEcstasy</energyMaxStatDef>
		<energyMinStatDef>ISFE_Coomsumerism_MinEcstasy</energyMinStatDef>
		<energyRecoveryStatDef>ISFE_Coomsumerism_EcstasyRecovery</energyRecoveryStatDef>
		<sideEffect>ISFE_Coomsumerism_CoomerPleasure</sideEffect>
	</ItsSorceryFramework.EnergyTrackerDef>
</Defs>
```
_Example 1: EnergyTrackerDef of Coomsumerism's EnergyTracker_Inverted._