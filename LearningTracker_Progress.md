## Summary

This specific **LearningTracker** is designed to serve as a summary page of all the **LearningTrackers**, interfacing with the magic system's **ProgressTracker** to display crucial information about the magic system. This includes the following:

* Future level up bonuses and current bonuses.
* EXP sources.
* List of all relevant **Sorceries** to the magic system.

## Example
```XML
<Defs>
	<ItsSorceryFramework.LearningTrackerDef ParentName = "LearningTrackerProgress">
		<learningTrackerClass>ItsSorceryFramework.LearningTracker_Progress</learningTrackerClass>
		<defName>ISFE_LearningTrackerProgress_Logos</defName>
		<label>learning progress</label>
		<bgPath>UI/LearningTracker/Logos</bgPath>
	</ItsSorceryFramework.LearningTrackerDef>
</Defs>
```