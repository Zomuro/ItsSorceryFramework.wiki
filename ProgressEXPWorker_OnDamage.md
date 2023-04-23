## Summary
**ProgressTrackers** with a tag carrying this worker can gain experience by dealing damage. The experience gained is defined by:

EXP = damage amount * expFactor.

If the **ProgressEXPTagDef's damageDefs** is empty, all damage types provide experience. Otherwise, only damage types in the tag provide experience.

## Example
```XML
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_OnDamage">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_OnDamage</workerClass>
		<defName>ISFE_Logos_EXPTag_OnDamage</defName>
		<expFactor>1</expFactor>
		<damageDefs>
			<li>Cut</li>
			<li>Blunt</li>
			<li>ArrowHighVelocity</li>
		</damageDefs>
	</ItsSorceryFramework.ProgressEXPTagDef>
```