## Summary
The ProgressLevelModifier gets used whenever a pawn levels up, causing several effects. This includes stat changes, Hediff alterations, and changes to abilities. It also governs stat point buildup.

Note that the values in here are applied differently depending on the following conditions.
* If used in a ProgressTrackerDef's levelFactors, the ProgressLevelModifier with the highest level that evenly divides the next level is used. This allows there to be a pattern of leveling bonuses.
* If used in a ProgressTrackerDef's levelSpecifics, the ProgressLevelModifier with a level that equals the next level is used. In other words, the bonus for a levelSpecifics ProgressLevelModifier only applies once.

In terms of structure, there are a lot of similarities between ProgressLevelModifiers and LearningTreeNodeDefs.

## N.B.
With v1.1.5's introduction of the ProgressDiffLog, leveling up enables the ProgressTracker to track stat/capacity modifier, hediff adjustments, and ability gain/removal at each level. Certain aspects can cause a discrepancy between expected results from the difference log and the actual results on the pawn:
* Comps that adjust the severity of a hediff or remove it after a time can cause unexpected and inconsistent behavior.
* Duplicate ability addition/removals can lead to inaccuracies in a pawn's set of abilities.

## General
#### level
Int used either like minSeverity in HediffStages or as a requirement.

```XML
<level>1</level>
```

#### pointGain
Defines the amount of skill points gained/lost. Default value = 1.

```XML
<pointGain>1</pointGain>
```

#### statOffsets
List of StatModifiers that offsets the associated stat.
```XML
<statOffsets>
	<MoveSpeed>0.5</MoveSpeed>
</statOffsets>
```

#### statFactorOffsets
List of StatModifiers that offsets the factor of the associated stat.

```XML
<statFactorOffsets>
	<MoveSpeed>0.1</MoveSpeed> <!-- MoveSpeed Factor 1.1x -->
</statFactorOffsets>
```

#### capMods
List of PawnCapacityModifiers that offsets the associated pawn capacity.

```XML
<capMods>
	<li>
		<capacity>Consciousness</capacity>
		<offset>0.2</offset>
	</li>
</capMods>
```

#### abilityGain
List of AbilityDefs used to add abilities to pawns.

```XML
<abilityGain>
	<li>ISFE_Sorcery_Coomsumerism_Pleasure</li>
</abilityGain>
```

#### abilityRemove
List of AbilityDefs used to remove all abilities with matching defs on the pawn.

```XML
<abilityRemove>
	<li>ISFE_Sorcery_Coomsumerism_Pleasure</li>
</abilityRemove>
```

#### hediffAdd
Used to add all the Hediffs on the list to the pawn at their defined severity, if possible.

```XML
<hediffAdd>
	<li><hediffDef>ISFE_EnhancedIntel</hediffDef><severity>1</severity></li>
</hediffAdd>
```

#### hediffAdjust
Used to adjust all the severities for pawn Hediffs with matching HediffDefs by their respective severity.

```XML
<hediffAdjust>
	<li><hediffDef>ISFE_EnhancedIntel</hediffDef><severity>1</severity></li>
</hediffAdjust>
```

#### hediffRemove
Used to remove all Hediffs with matching HediffDefs.

```XML
<hediffRemove>
	<li>ISFE_EnhancedIntel</li>
</hediffRemove>
```

## Options
#### options
Provides the ability to choose from a set of bonuses. Similar to ProgressLevelModifier in structure.

```XML
<options>
	<li>
		<label>Speed</label>
		<description>The quicker your legs, the quicker the mind.</description>
		<statOffsets>
			<MoveSpeed>0.25</MoveSpeed>
		</statOffsets>
	</li>
	<li>
		<label>Wit</label>
		<description>Clever men and women do much more with the same amount of knowledge.</description>
		<statOffsets>
			<GlobalLearningFactor>0.1</GlobalLearningFactor>
		</statOffsets>
	</li>
	<li>
		<label>Focus</label>
		<description>Steady towards the goal- that's how progress is really made.</description>
		<statOffsets>
			<PainShockThreshold>-0.05</PainShockThreshold>
		</statOffsets>
	</li>
</options>
```

#### optionChoices
Sets the number of options a player can select from when leveling up. If the value of this field is -1 or greater than the number of options, the game will allow all options to show. Default value = -1.

```XML
<optionChoices>2</optionChoices>
```

## LearningTrackers
#### specialUnlocks
List of LearningTrackerDefs that specifies what LearningTrackers are unlocked when this modifier takes effect.

```XML
<specialUnlocks>
	<li>ISFE_Coomsumerism_CoomerBasics</li>
</specialUnlocks>
```

## Classes
#### specialClasses
List of ProgressLinkedClassMaps that specify what class change opportunities are given to the pawn. These class opportunities only work within ProgressTrackeClassDef's levelSpecifics.

```XML
				<specialClasses>
					<li>
						<classDef>ISFE_Coomsumerism_Class_Adherent</classDef>
						<levelReset>False</levelReset>
						<benefitReset>False</benefitReset>
						<removePostClassChange>True</removePostClassChange>
					</li>
					<li>
						<classDef>ISFE_Coomsumerism_Class_Apostate</classDef>
						<levelReset>False</levelReset>
						<benefitReset>False</benefitReset>
						<removePostClassChange>True</removePostClassChange>
					</li>
				</specialClasses>
```

## Examples
```XML
<levelFactors>
	<li>
		<level>1</level>
		<capMods>
			<li>
				<capacity>Consciousness</capacity>
				<offset>0.1</offset>
			</li>
		</capMods>
	</li>
	<li>
		<level>3</level>
		<capMods>
			<li>
				<capacity>Consciousness</capacity>
				<offset>0.2</offset>
			</li>
		</capMods>
	</li>
	<li>
		<level>5</level>
		<statOffsets>
			<MoveSpeed>0.5</MoveSpeed>
		</statOffsets>
		<capMods>
			<li>
				<capacity>Consciousness</capacity>
				<offset>0.3</offset>
			</li>
		</capMods>
	</li>
</levelFactors>
<levelSpecifics>
	<li>
		<level>10</level>
		<capMods>
			<li>
				<capacity>Consciousness</capacity>
				<offset>0.5</offset>
			</li>
		</capMods>
	</li>
	<li>
		<level>20</level>
		<capMods>
			<li>
				<capacity>Consciousness</capacity>
				<offset>1</offset>
			</li>
		</capMods>
	</li>
</levelSpecifics>
```

```XML
<levelFactors>
	<li>
		<level>1</level>
		<capMods>
			<li>
				<capacity>Manipulation</capacity>
				<offset>0.1</offset>
			</li>
		</capMods>
	</li>
	<li>
		<level>3</level>
		<capMods>
			<li>
				<capacity>Manipulation</capacity>
				<offset>0.2</offset>
			</li>
		</capMods>
	</li>
</levelFactors>
<levelSpecifics>
	<li>
		<level>2</level>
		<specialUnlocks>
			<li>ISFE_Coomsumerism_CoomerBasics</li>
		</specialUnlocks>
		<hediffAdd>
			<li>
				<hediffDef>ISFE_Coomsumerism_CoomerPleasure</hediffDef>
				<severity>0.3</severity>
			</li>
		</hediffAdd>
	</li>
	<li>
		<level>3</level>
		<optionChoices>3</optionChoices>
		<options>
			<li>
				<label>Be like cream</label>
				<description>Clotting and thick, be as light as whipped cream.</description>
				<statOffsets>
					<MoveSpeed>0.25</MoveSpeed>
				</statOffsets>
				<hediffAdjust>
					<li>
						<hediffDef>ISFE_Coomsumerism_CoomerPleasure</hediffDef>
						<severity>0.15</severity>
					</li>
				</hediffAdjust>
			</li>
			<li>
				<label>Be like milk</label>
				<description>Be fluid, be adaptive and flexible in thought.</description>
				<statOffsets>
					<GlobalLearningFactor>0.1</GlobalLearningFactor>
				</statOffsets>
				<hediffAdjust>
					<li>
						<hediffDef>ISFE_Coomsumerism_CoomerPleasure</hediffDef>
						<severity>0.3</severity>
					</li>
				</hediffAdjust>
			</li>
			<li>
				<label>Be like butter</label>
				<description>Slick and solid, let pain slide off of you.</description>
				<statOffsets>
					<PainShockThreshold>-0.05</PainShockThreshold>
				</statOffsets>
			</li>
		</options>
	</li>
	<li>
		<level>5</level>
		<capMods>
			<li>
				<capacity>Manipulation</capacity>
				<offset>1</offset>
			</li>
		</capMods>
		<hediffAdjust>
			<li>
				<hediffDef>ISFE_Coomsumerism_CoomerPleasure</hediffDef>
				<severity>0.3</severity>
			</li>
		</hediffAdjust>
	</li>
</levelSpecifics>
```