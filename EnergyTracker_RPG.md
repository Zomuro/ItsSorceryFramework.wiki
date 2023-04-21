<p align="center">
<i>It’s like one of my Japanese <s>animes</s> RPGs…</i>
</p>

## Summary
I’ve termed this **EnergyTracker_RPG** for the following reasons:
* There’s a clear limit on the maximum amount of energy (or mana) usable to cast spells and/or skills.
* Utilizing spells and/or skills consumes mana, reducing energy.
* My memory is getting worse, and pithy names are easier to remember.

It also supports the ability for a pawn’s energy to go below 0 or above the maximum energy. Option one there is intended to be akin to “breaking limits”- a last resort. In comparison, option two refers to a sort of energy overload- this idea was borrowed from TF2’s overheal.

The setup involves the following key values:
* **energyMaxStatDef**
* **energyMinStatDef**
* **energyRecoveryStatDef**
* **underBarRecoveryFactor**

When a pawn uses an ability, energy will decrease (i.e. from 40 to 30).

## Example(s)
```XML
<Defs>
	<ItsSorceryFramework.EnergyTrackerDef ParentName = "EnergyTrackerBaseRPG">
		<energyTrackerClass>ItsSorceryFramework.EnergyTracker_RPG</energyTrackerClass>
		<defName>ISFE_RPG_Logos</defName>
		<label>brainpower</label>
		
		<energyUnitStatDef>ISFE_Brainpower</energyUnitStatDef>
		<energyMaxStatDef>MaxEnergy_ItsSorcery</energyMaxStatDef>
		<energyMinStatDef>MinEnergy_ItsSorcery</energyMinStatDef>
		<energyRecoveryStatDef>EnergyRecovery_ItsSorcery</energyRecoveryStatDef>
		
		<energyLabelKey>ISFE_RPG_Logos_Unit</energyLabelKey>
	</ItsSorceryFramework.EnergyTrackerDef>
</Defs>
```
_Example 1: Sample code for EnergyTracker_