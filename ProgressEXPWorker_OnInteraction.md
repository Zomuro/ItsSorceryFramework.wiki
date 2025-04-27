## Summary
This worker, when attached to a tag, allows ProgressTrackers to gain EXP on a specific interaction.

The experience gained is calculated by: EXP = fixedEXP * scalingStatDef value.

If no interactionDefs are specified, all interactions give EXP - otherwise, only the specified ones do.

## Example
```XML
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_OnInteraction">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_OnInteraction</workerClass>
		<defName>ISFE_Logos_EXPTag_OnInteraction</defName>
		<fixedEXP>100</fixedEXP>
		<interactionDefs>
			<li>Chitchat</li>
			<li>DeepTalk</li>
		</interactionDefs>
	</ItsSorceryFramework.ProgressEXPTagDef>
```