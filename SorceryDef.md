## Summary
SorceryDefs are descended from AbilityDefs, and are designed to be compatible with existing ability comps and similar in structure to vanilla code. There are a couple of key differences:

First, SorceryDefs make use of the framework's own abilityClass, gizmoClass, and category:
```XML
	<abilityClass>ItsSorceryFramework.Sorcery</abilityClass>
	<gizmoClass>ItsSorceryFramework.Command_Sorcery</gizmoClass>
	<category>Sorcery</category>
```

Secondly, all SorceryDefs are linked to a SorcerySchema.
```XML
	<sorcerySchema>ISFE_LogosExperimentia</sorcerySchema>
```

Lastly, SorceryDefs must use the statDefs that were defined as the energy units for their SorcerySchema's EnergyTrackers.
```XML
	<statBases>
		<ISFE_Brainpower>25</ISFE_Brainpower>
		<ISFE_Mindpower>25</ISFE_Mindpower>
		<ISFE_Charges>1</ISFE_Charges>
		<ISFE_MaxCharges>10</ISFE_MaxCharges>
		<Ability_Duration>120</Ability_Duration>
	</statBases>
```

## Autocasting

<p align="center">
  <img width="768" src="https://imgur.com/y9dYMKA.png">
</p>

After the addition of the Biotech DLC, abilities could be used automatically by pawns if they fulfill certain conditions, even in vanilla. Sorceries (which are based on abilities) should be autocastable by pawns, following a similar method with gene-based abilities (ensuring that abilities have aiCanUse = true & cooldownTicksRange set on the XML side). See sample code and Biotech abilities for examples.

```XML
	<aiCanUse>true</aiCanUse>
	<cooldownTicksRange>300</cooldownTicksRange>
```

## Examples
```XML
<Defs>
	<ItsSorceryFramework.SorceryDef ParentName="SorceryBase">
		<sorcerySchema>ISFE_LogosExperimentia</sorcerySchema>
		<defName>ISFE_Sorcery_Logos_Testing</defName>
		<label>Testing</label>
		<description>The basics of experimentation is the willingness to test your hypothesis.</description>
		<level>1</level>
		<!--<iconPath>UI/Sorceries/hea</iconPath>-->
		<warmupSound>ISFE_TomeFlip</warmupSound>
		<aiCanUse>true</aiCanUse>
		<cooldownTicksRange>300</cooldownTicksRange>
		
		<statBases>
			<ISFE_Brainpower>25</ISFE_Brainpower>
			<ISFE_Mindpower>25</ISFE_Mindpower>
			<ISFE_Charges>1</ISFE_Charges>
			<ISFE_MaxCharges>10</ISFE_MaxCharges>
			<Ability_Duration>120</Ability_Duration>
		</statBases>
		<verbProperties>		
			<verbClass>Verb_CastAbility</verbClass>
			<range>24.9</range>
			<requireLineOfSight>True</requireLineOfSight>
			<warmupTime>0.5</warmupTime>
			<targetParams>
				<canTargetLocations>true</canTargetLocations>
			</targetParams>
		</verbProperties>
		
		<comps>
			<li Class="CompProperties_AbilityFireSpew">
				<range>7.9</range>
				<lineWidthEnd>3</lineWidthEnd>
			</li>
			<li Class="CompProperties_AbilityFleckOnTarget">
				<fleckDef>PsycastPsychicEffect</fleckDef>
			</li>
		</comps>
	</ItsSorceryFramework.SorceryDef>
	
	<ItsSorceryFramework.SorceryDef ParentName="SorceryBase">
		<sorcerySchema>ISFE_Coomsumerism</sorcerySchema>
		<defName>ISFE_Sorcery_Coomsumerism_Pleasure</defName>
		<label>Pleasure</label>
		<description>The first technique of a coomsumer, the ability to pleasure others and (mostly) oneself.</description>
		<level>1</level>
		<!--<iconPath>UI/Sorceries/hea</iconPath>-->
		<warmupSound>ISFE_TomeFlip</warmupSound>
		<aiCanUse>true</aiCanUse>
		<cooldownTicksRange>300</cooldownTicksRange>
		
		<statBases>
			<ISFE_SorceryStat_Coomsumerism_Stamina>10</ISFE_SorceryStat_Coomsumerism_Stamina>
			<ISFE_SorceryStat_Coomsumerism_Ecstasy>25</ISFE_SorceryStat_Coomsumerism_Ecstasy>
			<Ability_Duration>120</Ability_Duration>
		</statBases>
		<verbProperties>		
			<verbClass>Verb_CastAbility</verbClass>
			<range>24.9</range>
			<requireLineOfSight>True</requireLineOfSight>
			<warmupTime>0.5</warmupTime>
			<targetParams>
				<canTargetBuildings>False</canTargetBuildings>
				<canTargetAnimals>False</canTargetAnimals>
				<thingCategory>Item</thingCategory>
				<mapObjectTargetsMustBeAutoAttackable>False</mapObjectTargetsMustBeAutoAttackable>
			</targetParams>
		</verbProperties>
		
		<comps>
			<li Class = "CompProperties_AbilityGiveHediff">
				<compClass>CompAbilityEffect_GiveHediff</compClass>
				<hediffDef>AmbrosiaHigh</hediffDef>
				<durationMultiplier>ISFE_Coomsumerism_CoomVirility</durationMultiplier>
				<psychic>false</psychic>
				<applicableToMechs>False</applicableToMechs>
			</li>
			<li Class="CompProperties_AbilityFleckOnTarget">
				<fleckDef>PsycastPsychicEffect</fleckDef>
			</li>
		</comps>
	</ItsSorceryFramework.SorceryDef>
	
	<ItsSorceryFramework.SorceryDef ParentName="SorceryBase">
		<sorcerySchema>ISFE_SinExorcism</sorcerySchema>
		<defName>ISFE_SinExorcism_SinTransfer</defName>
		<label>Sin transfer</label>
		<description>A method to take sin away from a target.</description>
		<level>1</level>
		<!--<iconPath>UI/Sorceries/hea</iconPath>-->
		<warmupSound>ISFE_TomeFlip</warmupSound>
		<aiCanUse>true</aiCanUse>
		<cooldownTicksRange>300</cooldownTicksRange>
		
		<statBases>
			<ISFE_SorceryStat_SinExcorcism_Sin>10</ISFE_SorceryStat_SinExcorcism_Sin>
			<ISFE_SorceryStat_SinExcorcism_Charms>2</ISFE_SorceryStat_SinExcorcism_Charms>
			<Ability_Duration>120</Ability_Duration>
		</statBases>
		<verbProperties>		
			<verbClass>Verb_CastAbility</verbClass>
			<range>24.9</range>
			<requireLineOfSight>True</requireLineOfSight>
			<warmupTime>0.5</warmupTime>
			<targetParams>
				<canTargetBuildings>False</canTargetBuildings>
				<canTargetAnimals>False</canTargetAnimals>
				<thingCategory>Item</thingCategory>
				<mapObjectTargetsMustBeAutoAttackable>False</mapObjectTargetsMustBeAutoAttackable>
			</targetParams>
		</verbProperties>
		
		<comps>
			<li Class = "CompProperties_AbilityGiveHediff">
				<compClass>CompAbilityEffect_GiveHediff</compClass>
				<hediffDef>PsychiteTeaHigh</hediffDef>
				<durationMultiplier>ISFE_SinExorcism_SinTolerance</durationMultiplier>
				<psychic>false</psychic>
				<applicableToMechs>False</applicableToMechs>
			</li>
			<li Class="CompProperties_AbilityFleckOnTarget">
				<fleckDef>PsycastPsychicEffect</fleckDef>
			</li>
		</comps>
	</ItsSorceryFramework.SorceryDef>
</Defs>
```