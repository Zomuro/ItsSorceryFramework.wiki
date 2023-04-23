## Summary
**ProgressTrackers** with a tag carrying this worker can gain experience by receiving damage. The experience gained is defined by:

EXP = incoming damage amount * expFactor.

If the **ProgressEXPTagDef's damageDefs** is empty, all damage types provide experience. Otherwise, only damage types in the tag provide experience.

## Example
```XML
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_OnDamaged">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_OnDamaged</workerClass>
		<defName>ISFE_Logos_EXPTag_OnDamaged</defName>
		<expFactor>1</expFactor>
	</ItsSorceryFramework.ProgressEXPTagDef>
```