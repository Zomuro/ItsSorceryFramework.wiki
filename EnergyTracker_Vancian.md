<p align="center">
<i>Your recommended daily dose of spells.</i>
</p>

## Summary
Vancian magic represents an interesting possibility in terms of gameplay mechanics, in my own opinion. By constraining players to a limited number of casts, it forces them to carefully utilize their sorceries to the greatest extent. Cast count also represents a useful method of balancing sorceries against each other.

The setup involves the following key values:
* **refreshTicks**

## Example(s)
```XML
<Defs>
	<ItsSorceryFramework.EnergyTrackerDef ParentName = "EnergyTrackerBaseVancian">
		<energyTrackerClass>ItsSorceryFramework.EnergyTracker_Vancian</energyTrackerClass>
		<defName>ISFE_Vancian_Logos</defName>
		<label>charges</label>
		<energyUnitStatDef>ISFE_Charges</energyUnitStatDef>
		<energyMaxCastStatDef>ISFE_MaxCharges</energyMaxCastStatDef>
		
		<refreshNotifKey>ISFE_Vancian_Logos_RefreshNotif</refreshNotifKey>
		<refreshInfoKey>ISFE_Vancian_Logos_Info</refreshInfoKey>
		<refreshInfoDescKey>ISFE_Vancian_Logos_InfoDesc</refreshInfoDescKey>
		
		<refreshTicks>1500</refreshTicks>
		<energyLabelKey>ISFE_Vancian_Logos_Unit</energyLabelKey>
	</ItsSorceryFramework.EnergyTrackerDef>
</Defs>
```