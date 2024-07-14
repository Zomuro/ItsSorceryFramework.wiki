<p align="center">
  <img width="512" src="https://i.imgur.com/qRWbaBe.png">
</p>

## Summary

As noted before, SorcerySchemaDefs are constructed with three primary components:
1. A list of EnergyTrackerDefs.
2. A list of LearningTrackerDefs.
3. A ProgressTrackerDef.

These in turn are used to construct the crucial components of a SorcerySchema, respectively:
1. A list of EnergyTrackers, defining how the system handles energy types.
2. A list of LearningTrackers, meant to show how pawns learn "skills" that grant buffs or abilities.
3. A ProgressTracker, which outlines how a pawn levels up the magic system.

As a side note, the initialization process also creates a LearningNodeRecord, which keeps track of node completion across all LearningTrackers.

## Example(s)

```XML
<Defs>

	<ItsSorceryFramework.SorcerySchemaDef ParentName = "SorcerySchemaBase">
		<defName>ISFE_LogosExperimentia</defName>
		<label>Logos Experimentia</label>
		<description>A magic system meant to do magic things magically or something- no wait, logically.</description>
	
		<energyTrackerDefs>
			<li>ISFE_Logos_Brainpower</li>
			<li>ISFE_Logos_Theory</li>
		</energyTrackerDefs>
		<learningTrackerDefs>
			<li>ISFE_Logos_LearningTrackerProgress</li>
			<li>ISFE_Logos_LearningTrackerTree</li>
			<li>ISFE_Logos_LearningTrackerTree_Two</li>
		</learningTrackerDefs>
		<progressTrackerDef>ISFE_ProgressTracker_Logos</progressTrackerDef>
	</ItsSorceryFramework.SorcerySchemaDef>
	
	<ItsSorceryFramework.SorcerySchemaDef ParentName = "SorcerySchemaBase">
		<defName>ISFE_Coomsumerism</defName>
		<label>Coomsumerism</label>
		<description>We were born by the coom, molded by the coom. And now, you shall consume the coom, and flood the world with milk.</description>
	
		<energyTrackerDefs>
			<li>ISFE_Coomsumerism_Stamina</li>
			<li>ISFE_Coomsumerism_Ecstasy</li>
		</energyTrackerDefs>
		<learningTrackerDefs>
			<li>ISFE_Coomsumerism_LearningTrackerProgress</li>
			<li>ISFE_Coomsumerism_CoomerBasics</li>
		</learningTrackerDefs>
		<progressTrackerDef>ISFE_ProgressTracker_Coomsumerism</progressTrackerDef>
	</ItsSorceryFramework.SorcerySchemaDef>
	
</Defs>
```