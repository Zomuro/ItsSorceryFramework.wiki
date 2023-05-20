## Summary

As noted before, SorcerySchemaDefs are constructed with three primary components:
1. A list of EnergyTrackerDefs.
2. A list of LearningTrackerDefs.
3. A ProgressTrackerDef.

These in turn are used to construct the crucial components of a **SorcerySchema**, respectively:
1. A list of **EnergyTrackers**, defining how the system handles energy types.
2. A list of **LearningTrackers**, meant to show how pawns learn "skills" that grant buffs or abilities.
3. A **ProgressTracker**, which outlines how a pawn levels up the magic system.

As a side note, the initialization process also creates a LearningNodeRecord, which keeps track of node completion across all LearningTrackers.

## Example(s)

```XML
<Defs>
	<ItsSorceryFramework.SorcerySchemaDef ParentName = "SorcerySchemaBase">
		<defName>ISFE_LogosExperimentia</defName>
		<label>Logos Experimentia</label>
		<description>A magic system meant to do magic things magically or something- no wait, logically.</description>
	
		<energyTrackerDefs>
			<li>ISFE_RPG_Logos</li>
			<li>ISFE_RPGTurnBased_Logos</li>
			<li>ISFE_Vancian_Logos</li>
		</energyTrackerDefs>
		<learningTrackerDefs>
			<li>ISFE_LearningTrackerProgress_Logos</li>
			<li>ISFE_LearningTrackerTree_Logos</li>
			<li>ISFE_LearningTrackerTree_Logos_Two</li>
		</learningTrackerDefs>
		<progressTrackerDef>ISFE_ProgressTrackerRPG_Logos</progressTrackerDef>
	</ItsSorceryFramework.SorcerySchemaDef>
</Defs>
```
Example 1: **SorcerySchemaDef** of Logos Experimentia.

```XML
<Defs>
	<ItsSorceryFramework.SorcerySchemaDef ParentName = "SorcerySchemaBase">
		<defName>ISFE_Coomsumerism</defName>
		<label>Coomsumerism</label>
		<description>We were born by the coom, molded by the coom. And now, you shall consume the coom, and flood the world with milk.</description>
	
		<energyTrackerDefs>
			<li>ISFE_Consumable_Coomsumerism</li>
			<li>ISFE_Inverted_Coomsumerism</li>
		</energyTrackerDefs>
		<learningTrackerDefs>
			<li>ISFE_LearningTrackerProgress_Coomsumerism</li>
			<li>ISFE_LearningTrackerTree_Coomsumerism_CoomerBasics</li>
		</learningTrackerDefs>
		<progressTrackerDef>ISFE_ProgressTrackerRPG_Coomsumerism</progressTrackerDef>
	</ItsSorceryFramework.SorcerySchemaDef>
</Defs>
```
Example 2: **SorcerySchemaDef** of Coomsumerism.

```XML
<Defs>
	<ItsSorceryFramework.SorcerySchemaDef ParentName = "SorcerySchemaBase">
		<defName>ISFE_SinExorcism</defName>
		<label>Sin Exorcism</label>
		<description>Take in the world filth, then purge it internally. By doing so, you cleanse the world.</description>
	
		<energyTrackerDefs>
			<li>ISFE_InvertedTurnBased_SinExorcism</li>
			<li>ISFE_VancianLifetime_SinExorcism</li>
		</energyTrackerDefs>
		<learningTrackerDefs>
			<li>ISFE_LearningTrackerProgress_Sin</li>
			<li>ISFE_LearningTrackerTree_Sin</li>
		</learningTrackerDefs>
		<progressTrackerDef>ISFE_ProgressTrackerRPG_Sin</progressTrackerDef>
	</ItsSorceryFramework.SorcerySchemaDef>
</Defs>
```
Example 3: **SorcerySchemaDef** of Sin Exorcism.