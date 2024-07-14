<p align="center">
  <img width="1024" src="https://imgur.com/1U1b0Tk.png">
</p>

## Summary

This specific LearningTracker is designed to serve as a summary page of all the LearningTrackers, interfacing with the magic system's ProgressTracker to display crucial information about the magic system. This includes the following:

* Schema description.
* Current bonuses.
* Future level up bonuses.
* EXP sources.
* Energy sources.
* List of all relevant Sorceries to the magic system.

## Example
```XML
	<ItsSorceryFramework.LearningTrackerDef ParentName = "LearningTrackerProgress">
		<learningTrackerClass>ItsSorceryFramework.LearningTracker_Progress</learningTrackerClass>
		<defName>ISFE_Logos_LearningTrackerProgress</defName>
		<label>Summary</label>
	</ItsSorceryFramework.LearningTrackerDef>
```