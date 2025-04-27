## Summary
This worker, when attacked to a tag, allows ProgressTrackers to gain EXP when the pawn uses an item.

The experience gained is calculated by: EXP = item exp * expFactorStat value.

If the ProgressEXPTagDef's expItems is empty, this worker does nothing. Otherwise, only the ThingDefs defined in the tag provide experience.

## Example
```XML
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_UseItem">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_UseItem</workerClass>
		<defName>ISFE_Logos_EXPTag_UseItem</defName>
		<expItems>
			<li>
				<thingDef>Milk</thingDef>
				<exp>50</exp>
				<expFactorStat>GlobalLearningFactor</expFactorStat>
			</li>
		</expItems>
	</ItsSorceryFramework.ProgressEXPTagDef>
```