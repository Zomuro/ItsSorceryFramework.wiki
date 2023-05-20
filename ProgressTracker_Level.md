## Summary

This specific **ProgressTracker** class emulates a traditional RPG leveling system.

## Example
```XML
<Defs>
	<ItsSorceryFramework.ProgressTrackerDef ParentName = "ProgressTrackerLevelBase">
		<progressTrackerClass>ItsSorceryFramework.ProgressTracker_Level</progressTrackerClass>
		<defName>ISFE_ProgressTrackerRPG_Logos</defName>
		<label>Logic System</label>
		<bgPath>UI/ProgressTracker/Logos</bgPath>
		
		<progressHediff>ISFE_ProgressTrackerRPG_Hediff_Logos</progressHediff>
		<levelFactors>
			<li>
				<level>1</level>
				<capMods>
					<li>
						<capacity>Consciousness</capacity>
						<offset>0.1</offset>
					</li>
				</capMods>
			</li>
			<li>
				<level>3</level>
				<capMods>
					<li>
						<capacity>Consciousness</capacity>
						<offset>0.2</offset>
					</li>
				</capMods>
				<optionChoices>2</optionChoices>
				<options>
					<li>
						<label>Speed</label>
						<description>The quicker your legs, the quicker the mind.</description>
						<statOffsets>
							<MoveSpeed>0.25</MoveSpeed>
						</statOffsets>
					</li>
					<li>
						<label>Wit</label>
						<description>Clever men and women do much more with the same amount of knowledge.</description>
						<statOffsets>
							<GlobalLearningFactor>0.1</GlobalLearningFactor>
						</statOffsets>
					</li>
					<li>
						<label>Focus</label>
						<description>Steady towards the goal- that's how progress is really made.</description>
						<statOffsets>
							<PainShockThreshold>-0.05</PainShockThreshold>
						</statOffsets>
					</li>
				</options>
			</li>
			<li>
				<level>5</level>
				<statOffsets>
					<MoveSpeed>0.5</MoveSpeed>
				</statOffsets>
				<capMods>
					<li>
						<capacity>Consciousness</capacity>
						<offset>0.3</offset>
					</li>
				</capMods>
			</li>
		</levelFactors>
		<levelSpecifics>
			<li>
				<level>10</level>
				<capMods>
					<li>
						<capacity>Consciousness</capacity>
						<offset>0.5</offset>
					</li>
				</capMods>
			</li>
			<li>
				<level>20</level>
				<capMods>
					<li>
						<capacity>Consciousness</capacity>
						<offset>1</offset>
					</li>
				</capMods>
			</li>
		</levelSpecifics>
		<levelLabels>
			<li><level>1</level><label>initiate</label></li>
			<li><level>5</level><label>seeker</label></li>		
			<li><level>10</level><label>adjunct</label></li>
			<li><level>15</level><label>professor</label></li>
			<li><level>20</level><label>emeritus</label></li>
		</levelLabels>
		<expTags>
			<li>ISFE_Logos_EXPTag_CastEnergyCost</li>
			<li>ISFE_Logos_EXPTag_OnDamage</li>
			<li>ISFE_Logos_EXPTag_OnDamaged</li>
			<li>ISFE_Logos_EXPTag_OnSkillEXP</li>
		</expTags>
	</ItsSorceryFramework.ProgressTrackerDef>
</Defs>
```