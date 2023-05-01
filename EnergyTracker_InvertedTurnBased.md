<p align="center">
<i>look i’m already running out of funny things to say</i>
</p>

## Summary
This version of the **Inverted EnergyTracker** class implements the same “turn-based” mode of **RPGTurnBased**.

The setup involves the following key values that need to be defined in some form within the **EnergyTrackerDef**:

* **energyOverMaxStatDef**
* **energyMaxStatDef**
* **energyMinStatDef** 
* **energyRecoveryStatDef**
* **overBarRecoveryFactor**
* **turnTicks**

When a pawn uses an ability, energy will increase (i.e. from 30 to 40).

## Examples

```XML
<Defs>
	<ItsSorceryFramework.EnergyTrackerDef ParentName = "EnergyTracker_InvertedTurnBased">
		<energyTrackerClass>ItsSorceryFramework.EnergyTracker_InvertedTurnBased</energyTrackerClass>
		<defName>ISFE_InvertedTurnBased_SinExorcism</defName>
		<label>sin accumulation</label>
		<energyLabelKey>ISFE_InvertedTurnBased_SinExorcism_Unit</energyLabelKey>
		<energyDescKey>ISFE_InvertedTurnBased_SinExorcism_UnitDesc</energyDescKey>
		<disableReasonKey>ISFE_DisableReason_SinExorcismInvertedTurnBased</disableReasonKey>
		
		<turnInfoKey>ISFE_InvertedTurnBased_SinExorcism_TurnInfo</turnInfoKey>
		<turnInfoDescKey>ISFE_InvertedTurnBased_SinExorcism_TurnInfoDesc</turnInfoDescKey>
		
		<energyUnitStatDef>ISFE_SorceryStat_SinExcorcism_Sin</energyUnitStatDef>
		<energyOverMaxStatDef>ISFE_SinExorcism_OverMaxSin</energyOverMaxStatDef>
		<energyMaxStatDef>ISFE_SinExorcism_MaxSin</energyMaxStatDef>
		<energyMinStatDef>ISFE_SinExorcism_MinSin</energyMinStatDef>
		<energyRecoveryStatDef>ISFE_SinExorcism_SinRecovery</energyRecoveryStatDef>
		<overBarRecoveryFactor>0.5</overBarRecoveryFactor>
		<turnTicks>600</turnTicks>
	</ItsSorceryFramework.EnergyTrackerDef>
</Defs>
```