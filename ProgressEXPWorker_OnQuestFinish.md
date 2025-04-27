## Summary
This worker, when attacked to a tag, allows ProgressTrackers to gain EXP when a quest is finished.

The experience gained is calculated by: EXP = fixedEXP * scalingStatDef value.

## Example
```XML
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_OnQuestFinish">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_OnQuestFinish</workerClass>
		<defName>ISFE_Logos_EXPTag_OnQuestFinish</defName>
		<fixedEXP>100</fixedEXP>
		<questOutcome>Fail</questOutcome>
		<questDefs/>
	</ItsSorceryFramework.ProgressEXPTagDef>
```