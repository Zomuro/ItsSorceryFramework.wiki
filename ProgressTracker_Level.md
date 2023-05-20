## Summary

This specific **ProgressTracker** class emulates a traditional RPG leveling system.

## Example
```XML
<Defs>
	<ItsSorceryFramework.ProgressTrackerDef ParentName = "ProgressTrackerBase">
		<progressTrackerClass>ItsSorceryFramework.ProgressTracker_RPG</progressTrackerClass>
		<defName>ISFE_ProgressTrackerRPG_Coomsumerism</defName>
		<label>Coomer's Heart</label>
		<progressLevelUpKey>ISFE_Coomsumerism_LevelUp</progressLevelUpKey>
		<progressLevelUpDescKey>ISFE_Coomsumerism_LevelUpMessage</progressLevelUpDescKey>
		<skillPointLabelKey>ISFE_ProgressTrackerRPG_Coomsumerism_PointLabel</skillPointLabelKey>
		
		<progressHediff>ISFE_ProgressTrackerRPG_Hediff_Coomsumerism</progressHediff>
		<levelFactors>
			<li>
				<level>1</level>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>0.1</offset>
					</li>
				</capMods>
			</li>
			<li>
				<level>3</level>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>0.2</offset>
					</li>
				</capMods>
			</li>
		</levelFactors>
		<levelSpecifics>
			<li>
				<level>5</level>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>1</offset>
					</li>
				</capMods>
			</li>
		</levelSpecifics>
		<levelLabels>
			<li><level>1</level><label>Coomer novice</label></li>
			<li><level>3</level><label>Coomer apprentice</label></li>		
			<li><level>5</level><label>Coomer adept</label></li>
			<li><level>10</level><label>Coomer master</label></li>
		</levelLabels>
		<expTags>
			<li>ISFE_Coomsumerism_EXPTag_OnDamage</li>
			<li>ISFE_Coomsumerism_EXPTag_OnDamaged</li>
			<li>ISFE_Coomsumerism_EXPTag_Passive</li>
			<li>ISFE_Coomsumerism_EXPTag_UseItem</li>
		</expTags>
	</ItsSorceryFramework.ProgressTrackerDef>
</Defs>
```