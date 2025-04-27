## Summary
EXP tag that allows the ProgressTracker to gain EXP each time a pawn casts a related Sorcery. 

The experience gained is the absolute value of energy used * scalingStatDef value.

## Example
```XML
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_CastEnergyCost">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_CastEnergyCost</workerClass>
		<defName>ISFE_Logos_EXPTag_CastEnergyCost</defName>
	</ItsSorceryFramework.ProgressEXPTagDef>
```