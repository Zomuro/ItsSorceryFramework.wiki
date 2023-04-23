## Summary
The **ProgressLevelModifier** gets used whenever a pawn levels up, causing several effects. This includes stat changes, Hediff alterations, and changes to abilities. It also governs stat point buildup.

Note that the values in here are applied differently depending on the following conditions.
* If used in a **ProgressTrackerDef's levelFactors**, the **ProgressLevelModifier** with the highest level that evenly divides the next level is used. This allows there to be a pattern of leveling bonuses.
* If used in a **ProgressTrackerDef's levelSpecifics**, the **ProgressLevelModifier** with a level that equals the next level is used. In other words, the bonus for a **levelSpecifics ProgressLevelModifier** only applies once.

In terms of structure, there are a lot of similarities between **ProgressLevelModifiers** and **LearningTreeNodeDefs**.

## General
#### level
Int used either like minSeverity in HediffStages or as a requirement.

```XML
<level>1</level>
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

#### pointGain
Defines the amount of skill points gained/lost. Default value = 1.

```XML
<pointGain>1</pointGain>
```

## Example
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