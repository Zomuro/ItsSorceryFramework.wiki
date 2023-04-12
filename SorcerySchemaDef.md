```XML Property List
	<ItsSorceryFramework.SorcerySchemaDef ParentName = "SorcerySchemaBase">
		<defName>SorcerySchema_Base</defName>
		<label>Logos Experimentia</label>
		<description>A magic system meant to do magic things magically or something- no wait, logically.</description>
	
		<energyTrackerDefs>
			<li>EnergyTrackerRPG_Test</li>
			<li>EnergyTrackerRPGTurnBasedTest</li>
			<li>EnergyTrackerConsumableTest</li>
			<li>EnergyTrackerVancianTest</li>
		</energyTrackerDefs>
		<learningTrackerDefs>
			<li>LearningTrackerProgress_Test</li>
			<li>LearningTrackerTree_Test</li>
		</learningTrackerDefs>
		<progressTrackerDef>ProgressTrackerRPG_Test</progressTrackerDef>
	</ItsSorceryFramework.SorcerySchemaDef>
```
_Example 1: Sample SorcerySchema (see the example mod)._


## Summary

As noted before, SorcerySchemaDefs are constructed with three primary components:
1. A list of **EnergyTrackers**, defining how the system handles energy types.
2. A list of **LearningTrackers**, meant to show how pawns learn sorceries.
3. A **ProgressTracker**, which outlines how a pawn levels up the magic system.