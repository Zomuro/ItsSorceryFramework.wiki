## Summary
EXP tag that allows the **ProgressTracker** to gain EXP each time a pawn casts a related **Sorcery**. 

The experience gained is the total amount of energy used * expFactor.

## Example
```XML
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_CastEnergyCost">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_CastEnergyCost</workerClass>
		<defName>ISFE_Logos_EXPTag_CastEnergyCost</defName>
		<expFactor>1</expFactor>
	</ItsSorceryFramework.ProgressEXPTagDef>
```