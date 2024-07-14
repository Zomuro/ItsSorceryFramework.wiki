## Summary

This CompProperties is used to add a SorcerySchema, specifying which one to initialize upon use.

## Examples

```XML
	<ThingDef ParentName="ISF_SchemaItemBase">
		<defName>ISFE_SchemaItem_Coomsumerism</defName>
		<label>The Initiate's Guide to Coomsumerism</label>
		<description>A catalog detailing the ravishing techniques of the Coomsumers.</description>
		<graphicData>
			<texPath>Things/Items/ISFE_SchemaItem_Coomsumerism</texPath>
			<graphicClass>Graphic_Single</graphicClass>
		</graphicData>		
		<comps>
			<li Class="ItsSorceryFramework.CompProperties_SchemaItem">
				<compClass>ItsSorceryFramework.CompSchemaItem</compClass>
				<useJob>UseItem</useJob>
				<useLabel>"Coomsume" the foundations of {0}</useLabel>
				<schemaDef>ISFE_Coomsumerism</schemaDef>
			</li>
			<li Class="ItsSorceryFramework.CompProperties_UseEffectSchema">
				<compClass>ItsSorceryFramework.CompUseEffect_Schema</compClass>
				<schemaDef>ISFE_Coomsumerism</schemaDef>
			</li>
			<li Class="CompProperties_UseEffectArtifact">
				<sound>PsychicAnimalPulserCast</sound>
			</li>
		</comps>
	</ThingDef>
```