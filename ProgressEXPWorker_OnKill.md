## Summary
ProgressTrackers with this worker gain a fixed amount of experience for each kill. The experience per kill is equal to fixedEXP * scalingStatDef value.

If the ProgressEXPTagDef's damageDefs is empty, all kills done by all damage types provide experience. Otherwise, only kills done with defined damage types provide experience.

## Example
```XML
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_OnKill">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_OnKill</workerClass>
		<defName>ISFE_Sin_EXPTag_OnKill</defName>
		<fixedEXP>100</fixedEXP>
		<damageDefs>
			<li>Cut</li>
			<li>Blunt</li>
			<li>ArrowHighVelocity</li>
		</damageDefs>
	</ItsSorceryFramework.ProgressEXPTagDef>
```