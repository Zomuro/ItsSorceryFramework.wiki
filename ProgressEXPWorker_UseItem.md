## Summary
This worker, when attacked to a tag, allows **ProgressTrackers** to gain EXP when the pawn uses an item.

The experience gained is calculated by: EXP = item exp * expFactor * expFactorStat value.

If the **ProgressEXPTagDef's expItems** is empty, this worker does nothing. Otherwise, only the ThingDefs defined in the tag provide experience.

## Example
```XML
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_UseItem">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_UseItem</workerClass>
		<defName>ISFE_Sin_EXPTag_UseItem</defName>
		<expFactor>1</expFactor>
		<expItems>
			<li>
				<thingDef>Gold</thingDef>
				<exp>10</exp>
				<expFactorStat/>
			</li>
		</expItems>
	</ItsSorceryFramework.ProgressEXPTagDef>
```