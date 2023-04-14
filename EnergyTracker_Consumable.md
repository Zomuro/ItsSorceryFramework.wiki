<p align="center">
<i>Yes, you can run out of ammo.</i>
</p>

## Summary
In many magic systems, what fuels them is often immaterial, almost spiritually tinged. This can conflict with more science fiction systems, where the resource is tangible and easier to measure as well as explain. As a result, this **EnergyTracker** was built for systems that need to be refueled or reloaded.

I say this as if it was a serious design decision. It was, but I also wanted to make a milk-fueled **SorcerySchema** called Coomsumerism. 

The setup has the following key values:

* **energyRecoveryStatDef** - StatDef defining how energy changes over time.
* **energyMaxStatDef** - StatDef defining the maximum energy a pawn can carry.
* **consumables** - a list of ThingDef and float pairs that defines how much energy a pawn gets from consuming something on the list.

When a pawn uses an ability, energy will decrease (i.e. from 50 to 20).

## Examples

```XML
<Defs>
	<ItsSorceryFramework.EnergyTrackerDef ParentName = "EnergyTrackerBaseConsumable">
		<defName>ISFE_Consumable_Coomsumerism</defName>
		<label>coomsumption stamina</label>
		<energyLabelKey>ISFE_Consumable_Coomsumerism_Unit</energyLabelKey>
		<energyDescKey>ISFE_Consumable_Coomsumerism_UnitDesc</energyDescKey>
		<disableReasonKey>ISFE_DisableReason_CoomsumerismConsumable</disableReasonKey>
		
		<energyUnitStatDef>ISFE_SorceryStat_Coomsumerism_Stamina</energyUnitStatDef>
		<energyRecoveryStatDef>ISFE_Coomsumerism_StaminaRecovery</energyRecoveryStatDef>
		<energyMaxStatDef>ISFE_Coomsumerism_MaxEndurance</energyMaxStatDef>
		<consumables>
			<li>
				<thingDef>Milk</thingDef>
				<energy>5.0</energy>
			</li>
			<li>
				<thingDef>Chocolate</thingDef>
				<energy>10.0</energy>
			</li>
		</consumables>
	</ItsSorceryFramework.EnergyTrackerDef>
</Defs>
```
_Example 1: EnergyTrackerDef of Coomsumerism's EnergyTracker_Consumable._