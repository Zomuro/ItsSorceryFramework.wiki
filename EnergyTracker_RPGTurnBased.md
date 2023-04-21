<p align="center">
<i>Gotta wait for your turn, man.</i>
</p>

## Summary

This version of the RPG EnergyTracker class causes energy / mana to regenerate in intervals. If a pawn with a SorcerySchema that uses a RPGTurnBased EnergySchema is both selected and drafted, the game pauses each time the pawn gains energy. Doing so simulates “turns” in a real-time colony simulator game.

The setup involves the following key values:

* **energyMaxStatDef**
* **energyMinStatDef**
* **energyRecoveryStatDef**
* **underBarRecoveryFactor**
* **turnTicks**

When a pawn uses an ability, energy will decrease (i.e. from 40 to 30).

## Example(s)
```XML
<Defs>	
	<ItsSorceryFramework.EnergyTrackerDef ParentName = "EnergyTrackerBaseRPGTurnBased">
		<energyTrackerClass>ItsSorceryFramework.EnergyTracker_RPGTurnBased</energyTrackerClass>
		<defName>ISFE_RPGTurnBased_Logos</defName>
		<label>mindpower</label>
		
		<energyUnitStatDef>ISFE_Mindpower</energyUnitStatDef>
		<energyMaxStatDef>MaxEnergy_ItsSorcery</energyMaxStatDef>
		<energyMinStatDef>MinEnergy_ItsSorcery</energyMinStatDef>
		<energyRecoveryStatDef>EnergyRecovery_ItsSorcery</energyRecoveryStatDef>
		
		<turnInfoKey>ISFE_RPGTurnBased_Logos_TurnInfo</turnInfoKey>
		<turnInfoDescKey>ISFE_RPGTurnBased_Logos_TurnInfoDesc</turnInfoDescKey>
		
		<turnTicks>180</turnTicks>
		<energyLabelKey>ISFE_RPGTurnBased_Logos_Unit</energyLabelKey>
	</ItsSorceryFramework.EnergyTrackerDef>
</Defs>
```
_Example 1: Sample code for EnergyTracker_
