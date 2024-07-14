<p align="center">
  <img width="1024" src="https://i.imgur.com/JsFdLMs.png">
</p>

## Summary

ProgressTrackerDefs allow the player to define how pawns level up, and the benefits they gain by doing so.

A SorcerySchema’s ProgressTracker handles the question “How will a pawn level up?” Unlike with EnergyTrackers and LearningTrackers, a SorcerySchema only has one ProgressTracker. When you think of experience, stat gains on leveling up, etc., you want a ProgressTracker.

## General
#### progressTrackerClass
Used to set the type of ProgressTracker the def defines. Currently, this is only the ProgressTracker_RPG class.

#### progressHediff
HediffDef of the Hediff linked to the SorcerySchema. The stat and capability modifiers are applied to this Hediff, and it serves as a way to quickly view the magic system's benefits.

The hediff class should also be of Hediff_ProgressLevel.

```XML
<HediffDef ParentName="ProgressTrackerHediffBase"> 
	<defName>ISFE_ProgressTrackerRPG_Hediff_Logos</defName>
	<hediffClass>ItsSorceryFramework.Hediff_ProgressLevel</hediffClass>
	<label>Logic Gate</label>
	<defaultLabelColor>(0.8,0.8,0.8)</defaultLabelColor> <!-- gray color -->
	<description>The gate to a user's knowledge, where all that can and must be known passes through. Abandon your irrationality here, for only pure truth may pass... and only truth may be transmuted into power.</description>
	<initialSeverity>1</initialSeverity> <!-- Severity is bound to level of implant -->
	<minSeverity>0</minSeverity>
	<countsAsAddedPartOrImplant>false</countsAsAddedPartOrImplant>
	<stages>	
	</stages>
</HediffDef>
```

#### progressLevelUpKey
Translated key, used as the label for the notification letter. By default, this key is "ISF_LevelUp".

```XML
<ISF_LevelUp>Level up: {0}</ISF_LevelUp>
```

#### progressLevelUpDescKey
Translated key, used as the label for the notification letter's description. By default, this key is "ISF_LevelUpMessage".

```XML
<ISF_LevelUpMessage>This pawn has leveled up from {0} to {1}.</ISF_LevelUpMessage>
```

#### skillPointLabelKey
Translated key, used as the label for the "skill points" gained from the ProgressTracker and used in a LearningTracker.

By default, this key is "ISF_SkillPointLabel".

```XML
<ISF_SkillPointLabel>skill point(s)</ISF_SkillPointLabel>
```

## Leveling
#### baseEXP
Used to set up the experience required for each level, defined by the equation y = baseExp * scaling ^ (level - 1).

By default this value is 100.

#### scaling
Used to set up the experience required for each level, defined by the equation y = baseExp * scaling ^ (level - 1).

By default this value is 1.1.

#### maxEXP
Unused.

#### levelLabels
List of ProgressLevelLabels (a level and a string) to define custom labels at particular level brackets.

```XML
<levelLabels>
	<li><level>1</level><label>exorcist</label></li>
	<li><level>10</level><label>high exorcist</label></li>		
	<li><level>20</level><label>great exorcist</label></li>
	<li><level>30</level><label>grand exorcist</label></li>
</levelLabels>
```

#### levelRange
IntRange that defines the lower and upper bounds of the level.

```XML
<levelRange>1~20</levelRange>
```

#### levelFactors
List of ProgressLevelModifier to define what bonuses a pawn gains from a magic system. The levelFactor with the highest level that evenly divides the next level is used to determine the bonus when leveling up. 

If the next level is 5 and you have two levelFactors, one with level 1 and the other at level 5, the levelFactor with level 5 will be used. At level 6, the levelFactor with level 1 will be used.

See the page on ProgressLevelModifier for more specifics.

```XML
<levelFactors>
	<li>
		<level>5</level>
		<capMods>
			<li>
				<capacity>Manipulation</capacity>
				<offset>0.2</offset>
			</li>
		</capMods>
		<statOffsets>
			<PsychicSensitivity>1</PsychicSensitivity>
		</statOffsets>
	</li>
</levelFactors>
```

#### levelSpecifics
List of ProgressLevelModifier to define what bonuses a pawn gains from a magic system when they reach a particular level. 

See the page on ProgressLevelModifier for more specifics.

```XML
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
```

#### expTags
List of ProgressEXPTagDefs that defines how a pawn can level up through the ProgressTracker. The base worker classes are as below:

<div align="center">

| CastEnergyCost | DuringJob | OnDamage | OnDamaged | OnKill | OnSkillEXP | Passive | UseItem |
| --- | --- | --- | --- | --- | --- | --- | --- |
</div>

```XML
<expTags>
	<li>ISFE_Logos_EXPTag_CastEnergyCost</li>
	<li>ISFE_Logos_EXPTag_OnDamage</li>
	<li>ISFE_Logos_EXPTag_OnDamaged</li>
	<li>ISFE_Logos_EXPTag_OnSkillEXP</li>
</expTags>
```

## Example
```XML
	<ItsSorceryFramework.ProgressTrackerDef ParentName = "ProgressTrackerLevelBase">
		<progressTrackerClass>ItsSorceryFramework.ProgressTracker_Level</progressTrackerClass>
		<defName>ISFE_ProgressTracker_Logos</defName>
		<label>Logic System</label>
		<bgPath>UI/ProgressTracker/ISFE_Logos_Banner</bgPath>
		
		<progressLevelUpKey>ISFE_Logos_LevelUp</progressLevelUpKey>
		<progressLevelUpDescKey>ISFE_Logos_LevelUpMessage</progressLevelUpDescKey>
		<skillPointLabelKey>ISFE_Logos_SkillPointLabel</skillPointLabelKey>
		<progressHediff>ISFE_ProgressTrackerRPG_Hediff_Logos</progressHediff>
		<levelRange>1~20</levelRange>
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
			<li>ISFE_Logos_EXPTag_UseItem</li>
		</expTags>
	</ItsSorceryFramework.ProgressTrackerDef>
	
	<HediffDef ParentName="ProgressTrackerHediffBase"> 
		<defName>ISFE_ProgressTrackerRPG_Hediff_Logos</defName>
		<hediffClass>ItsSorceryFramework.Hediff_ProgressLevel</hediffClass>
		<label>Logic Gate</label>
		<defaultLabelColor>(0.8,0.8,0.8)</defaultLabelColor> <!-- gray color -->
		<description>The gate to a user's knowledge, where all that can and must be known passes through. Abandon your irrationality here, for only pure truth may pass... and only truth may be transmuted into power.</description>
		<initialSeverity>1</initialSeverity> <!-- Severity is bound to level of implant -->
		<minSeverity>0</minSeverity>
		<countsAsAddedPartOrImplant>false</countsAsAddedPartOrImplant>
		<stages>	
		</stages>
	</HediffDef>
```