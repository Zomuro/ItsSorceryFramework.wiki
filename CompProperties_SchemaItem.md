## Summary

This CompProperties is used to control adding a SorcerySchema, preventing a pawn from using it if they already have the relevant schema.

## Examples

```XML
	<ThingDef ParentName="ISF_SchemaItemBase">
		<defName>ISFE_SchemaItem_Logos</defName>
		<label>Logic Structurer</label>
		<description>A item meant to create a system in your mind to organize arcane knowledge.</description>
		<graphicData>
			<texPath>Things/Items/ISFE_SchemaItem_Logos</texPath>
			<graphicClass>Graphic_Single</graphicClass>
		</graphicData>
		<comps>
			<li Class="ItsSorceryFramework.CompProperties_SchemaItem">
				<compClass>ItsSorceryFramework.CompSchemaItem</compClass>
				<useJob>UseItem</useJob>
				<useLabel>Learn {0}</useLabel>
				<schemaDef>ISFE_LogosExperimentia</schemaDef>
			</li>
			<li Class="ItsSorceryFramework.CompProperties_UseEffectSchema">
				<compClass>ItsSorceryFramework.CompUseEffect_Schema</compClass>
				<schemaDef>ISFE_LogosExperimentia</schemaDef>
			</li>
			<li Class="CompProperties_UseEffectArtifact">
				<sound>PsychicAnimalPulserCast</sound>
			</li>
		</comps>
	</ThingDef>
```