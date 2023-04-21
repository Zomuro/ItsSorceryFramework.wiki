## Summary

**LearningTrackerDefs** allow the player to define how and what pawns learn within the magic system, whether that means "skills" that grant buffs or abilities.

A **SorcerySchema’s LearningTracker** handles the question “How will a pawn learn **Sorceries** and other magical components of a system?” Like **EnergyTrackers**, a schema can have multiple **LearningTrackers**- this is meant to emulate various aspects of a system, from purchasing passives to differing magic types and even proficiency.

## General
#### learningTrackerClass
Used to set the type of **LearningTracker **the def defines. There are two base options: **Tree **and **Progress**.

#### bgPath
Used to set what image is used in a **LearningTracker_Progress**.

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