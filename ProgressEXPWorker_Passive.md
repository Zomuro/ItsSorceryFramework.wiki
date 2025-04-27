## Summary
ProgressTrackers with this worker gain a fixed amount of experience per second.

The experience per second is equal to fixedEXP * scalingStatDef value.

## Example
```XML
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_Passive">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_Passive</workerClass>
		<defName>ISFE_Coomsumerism_EXPTag_Passive</defName>
		<fixedEXP>1</fixedEXP>
	</ItsSorceryFramework.ProgressEXPTagDef>
```