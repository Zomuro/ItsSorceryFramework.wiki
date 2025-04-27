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

### equationType
Enum to define what math equation is used to calculate xp. There are five equation types:
- Constant (baseExp)
- Linear (i.e. scaling * level + baseExp)
- Polynomial (i.e. scaling a * level^2 + scaling b * level + baseExp)
- Exponential (i.e. baseExp * scaling ^ level)
- Power (i.e. baseExp * level ^ scaling)

```XML
		<equationType>Polynomial</equationType>
```

#### baseEXP
Used to set up the experience required for each level. See equationType for how it is used.

By default this value is 100.

```XML
		<baseEXP>100</baseEXP>
```

#### scaling
Used to set up the experience required for each level. See equationType for how it is used.

By default this value is 1.1.

```XML
		<scaling>1.2</scaling>
```

#### powScalings
Dictionary to define scalings at different powers (i.e x to the power of 2, y to the power of 3, etc).

```XML
		<powScalings>
			<li><key>1</key><value>-0.4</value></li>
			<li><key>2</key><value>0.8</value></li>
		</powScalings>
```

## Class
#### baseClass
The ProgressTrackerClassDef that a pawn will be given by default, if not specified when gaining the SorcerySchema.

```XML
<baseClass>ISFE_Logos_Class_Scientist</baseClass>
```

## Example
```XML
	<!-- Example 1: Logos Experimentia -->
	<ItsSorceryFramework.ProgressTrackerDef ParentName = "ProgressTrackerLevelBase">
		<progressTrackerClass>ItsSorceryFramework.ProgressTracker_Level</progressTrackerClass>
		<defName>ISFE_ProgressTracker_Logos</defName>
		<label>Logic System</label>
		<bgPath>UI/ProgressTracker/ISFE_Logos_Banner</bgPath>
		
		<progressLevelUpKey>ISFE_Logos_LevelUp</progressLevelUpKey>
		<progressLevelUpDescKey>ISFE_Logos_LevelUpMessage</progressLevelUpDescKey>
		<skillPointLabelKey>ISFE_Logos_SkillPointLabel</skillPointLabelKey>
		
		<progressHediff>ISFE_ProgressTrackerRPG_Hediff_Logos</progressHediff>
		<baseClass>ISFE_Logos_Class_Scientist</baseClass>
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
	
	<!-- Example 2: Coomsumerism -->
	<ItsSorceryFramework.ProgressTrackerDef ParentName = "ProgressTrackerLevelBase">
		<progressTrackerClass>ItsSorceryFramework.ProgressTracker_Level</progressTrackerClass>
		<defName>ISFE_ProgressTracker_Coomsumerism</defName>
		<label>Coomer's Heart</label>
		<progressLevelUpKey>ISFE_Coomsumerism_LevelUp</progressLevelUpKey>
		<progressLevelUpDescKey>ISFE_Coomsumerism_LevelUpMessage</progressLevelUpDescKey>
		<skillPointLabelKey>ISFE_Coomsumerism_SkillPointLabel</skillPointLabelKey>
		<bgPath>UI/ProgressTracker/ISFE_Coomsumerism_Banner</bgPath>
		
		<progressHediff>ISFE_ProgressTrackerRPG_Hediff_Coomsumerism</progressHediff>
		<baseClass>ISFE_Coomsumerism_Class_Acolyte</baseClass>
	</ItsSorceryFramework.ProgressTrackerDef>
	
	<HediffDef ParentName="ProgressTrackerHediffBase"> 
		<defName>ISFE_ProgressTrackerRPG_Hediff_Coomsumerism</defName>
		<hediffClass>ItsSorceryFramework.Hediff_ProgressLevel</hediffClass>
		<label>Coomer's Heart</label>
		<defaultLabelColor>(1,1,1)</defaultLabelColor>
		<description>The source of a coomsumer's powers of pleasure and consumption- a sloshing heart of milk that demands tribute.</description>
		<initialSeverity>1</initialSeverity> <!-- Severity is bound to level of implant -->
		<minSeverity>0</minSeverity>
		<countsAsAddedPartOrImplant>false</countsAsAddedPartOrImplant>
		<stages/>
	</HediffDef>
```