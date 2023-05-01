<p align="center">
<i>Limitation breeds creativity.</i>
</p>

## Summary
This is intended to be a spin on Vancian magic: the **EnergyTracker** looks at the total number of casts a pawn can do, and limits usage through that upper limit. Casts can be refreshed, as with the **Vancian EnergyTracker** - but it won’t refresh all the casts possible, forcing players to ration **Sorceries** even more carefully.

The setup involves the following key values:
* **energyMaxStatDef**
* **energyRecoveryStatDef**
* **refreshTicks**

When a pawn uses an ability, casts will decrease (i.e. from 40 to 30).

## Example(s)
```XML
<Defs>
	<ItsSorceryFramework.EnergyTrackerDef ParentName = "EnergyTrackerBaseVancianLifetime">
		<energyTrackerClass>ItsSorceryFramework.EnergyTracker_VancianLifetime</energyTrackerClass>
		<defName>ISFE_VancianLifetime_SinExorcism</defName>
		<label>charms</label>
		<energyLabelKey>ISFE_VancianLifetime_SinExorcism_Unit</energyLabelKey>
		<energyDescKey>ISFE_VancianLifetime_SinExorcism_UnitDesc</energyDescKey>
		<disableReasonKey>ISFE_DisableReason_SinExorcismVancianLifetime</disableReasonKey>
		
		<refreshNotifKey>ISFE_VancianLifetime_Sin_RefreshNotif</refreshNotifKey>
		<refreshInfoKey>ISFE_VancianLifetime_SinExorcism_RefreshInfo</refreshInfoKey>
		<refreshInfoDescKey>ISFE_VancianLifetime_SinExorcism_RefreshInfoDesc</refreshInfoDescKey>
		
		<energyUnitStatDef>ISFE_SorceryStat_SinExcorcism_Charms</energyUnitStatDef>
		<energyMaxStatDef>ISFE_SinExorcism_MaxCharms</energyMaxStatDef>
		<energyRecoveryStatDef>ISFE_SinExorcism_CharmRecovery</energyRecoveryStatDef>
		<refreshTicks>60000</refreshTicks>
	</ItsSorceryFramework.EnergyTrackerDef>
</Defs>
```