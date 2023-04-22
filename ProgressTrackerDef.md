## Summary

**ProgressTrackerDefs** allow the player to define how pawns level up, and the benefits they gain by doing so.

A **SorcerySchema’s ProgressTracker** handles the question “How will a pawn level up?” Unlike with **EnergyTrackers** and **LearningTrackers**, a **SorcerySchema** only has one **ProgressTracker**. When you think of experience, stat gains on leveling up, etc., you want a **ProgressTracker**.

## General
#### progressTrackerClass
Used to set the type of **PearningTracker** the def defines. Currently, this is only the **ProgressTracker_RPG** class.

#### progressHediff
HediffDef of the Hediff linked to the **SorcerySchema**. The stat and capability modifiers are applied to this Hediff, and it serves as a way to quickly view the magic system AND the progress to the next level.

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
Translated key, used as the label for the "skill points" gained from the **ProgressTracker** and used in a **LearningTracker**.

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

#### levelFactors

#### levelSpecifics

#### expTags


## Example
```XML
<Defs>
	<ItsSorceryFramework.LearningTrackerDef ParentName = "LearningTrackerProgress">
		<learningTrackerClass>ItsSorceryFramework.LearningTracker_Progress</learningTrackerClass>
		<defName>ISFE_LearningTrackerProgress_Sin</defName>
		<label>sin summary</label>
		<bgPath>UI/LearningTracker/SinExorcism</bgPath>
	</ItsSorceryFramework.LearningTrackerDef>
</Defs>
```