## Summary

LearningTrackerDefs allow the player to define how and what pawns learn within the magic system, whether that means "skills" that grant buffs or abilities.

A SorcerySchema’s LearningTracker handles the question “How will a pawn learn Sorceries and other magical components of a system?” Like EnergyTrackers, a schema can have multiple LearningTrackers- this is meant to emulate various aspects of a system, from purchasing passives to differing magic types and even proficiency.

## General
#### learningTrackerClass
Used to set the type of LearningTracker the def defines. There are two base options: Tree and Progress.

#### bgPath
Used to set what image is used in a LearningTracker_Progress.

#### defaultLocked
Boolean that sets if the LearningTracker will be hidden. Only applies to LearningTrakcers that are of class LearningTracker_Tree.

```XML
<defaultLocked>true</defaultLocked>
```

#### lockedLabel
String shown when a LearningTracker is locked.

```XML
<lockedLabel>Unknown</lockedLabel>
```

#### unlockTip
String shown explaining how to unlock a LearningTracker.
	
```XML
<unlockTip>Learn about this skill tree through a certain item, or by completing First Studies.</unlockTip>
```	

## Example
```XML
	<ItsSorceryFramework.LearningTrackerDef ParentName = "LearningTrackerTree">
		<learningTrackerClass>ItsSorceryFramework.LearningTracker_Tree</learningTrackerClass>
		<defName>ISFE_Logos_LearningTrackerTree_Two</defName>
		<label>Experimentation</label>
		
		<defaultLocked>true</defaultLocked>
		<lockedLabel>Unknown</lockedLabel>
		<unlockTip>Learn about this skill tree through a certain item, or by completing First Studies.</unlockTip>
	</ItsSorceryFramework.LearningTrackerDef>
```