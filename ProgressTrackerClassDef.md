## Summary

ProgressTrackerClassDefs allow the player to define how pawns level up, and the benefits they gain by doing so by belonging to a specific class. They also contain the requirements for changing into said class (given the opportunity) as well as any other classes it may be connected to.

## General
#### progressTrackerDef
ProgressTrackerDef that this ProgressTrackerClassDef is linked to.

## Leveling
#### baseEXP
Used to set up the experience required for each level, defined by the equation y = baseExp * scaling ^ (level - 1).

By default this value is 100.

#### scaling
Used to set up the experience required for each level, defined by the equation y = baseExp * scaling ^ (level - 1).

By default this value is 1.1.

#### levelLabels
List of ProgressLevelLabels (a level and a string) to define custom labels at particular level brackets.

```XML
<levelLabels>
	<li><level>1</level><label>exorcist</label></li>
	<li><level>10</level><label>high exorcist</label></li>		
	<li><level>20</level><label>great exorcist</label></li>
	<li><level>30</level><label>grand exorcist</label></li>
</levelLabels>
```

#### levelRange
IntRange that defines the lower and upper level bounds for the class.

```XML
<levelRange>1~20</levelRange>
```

#### levelFactors
List of ProgressLevelModifier to define what bonuses a pawn gains from a magic system. The levelFactor with the highest level that evenly divides the next level is used to determine the bonus when leveling up. 

If the next level is 5 and you have two levelFactors, one with level 1 and the other at level 5, the levelFactor with level 5 will be used. At level 6, the levelFactor with level 1 will be used.

See the page on ProgressLevelModifier for more specifics.

```XML
<levelFactors>
	<li>
		<level>5</level>
		<capMods>
			<li>
				<capacity>Manipulation</capacity>
				<offset>0.2</offset>
			</li>
		</capMods>
		<statOffsets>
			<PsychicSensitivity>1</PsychicSensitivity>
		</statOffsets>
	</li>
</levelFactors>
```

#### levelSpecifics
List of ProgressLevelModifier to define what bonuses a pawn gains from a magic system when they reach a particular level. 

See the page on ProgressLevelModifier for more specifics.

```XML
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

#### expTags
List of ProgressEXPTagDefs that defines how a pawn can level up through the ProgressTracker. The base worker classes are as below:

<div align="center">

| CastEnergyCost | DuringJob | OnDamage | OnDamaged | OnKill | OnSkillEXP | Passive | UseItem |
| --- | --- | --- | --- | --- | --- | --- | --- |
</div>

```XML
<expTags>
	<li>ISFE_Logos_EXPTag_CastEnergyCost</li>
	<li>ISFE_Logos_EXPTag_OnDamage</li>
	<li>ISFE_Logos_EXPTag_OnDamaged</li>
	<li>ISFE_Logos_EXPTag_OnSkillEXP</li>
</expTags>
```

## Class Info

#### linkedClasses
A list of ProgressLinkedClassMaps used to define possible class change opportunities.

```XML
<linkedClasses>
	<li>
		<classDef>ISFE_Logos_Class_Technician</classDef>
		<levelReset>True</levelReset>
		<benefitReset>True</benefitReset>
		<removePostClassChange>True</removePostClassChange>
	</li>
	<li>
		<classDef>ISFE_Logos_Class_Manager</classDef>
		<levelReset>True</levelReset>
		<benefitReset>True</benefitReset>
		<removePostClassChange>True</removePostClassChange>
	</li>
</linkedClasses>
```
## Requirements

#### prereqClasses
List of ProgressTrackerClassDefs that specify what classes the pawn must have previously had.

```XML
		<prereqClasses>
			<li>ISFE_Coomsumerism_Class_Acolyte</li>
		</prereqsClassDefs>
```

#### prereqClassMode
LearningNodePrereqMode used to determine how the prerequisite class system works.
* All: all prerequisite class must be done.
* Or: only one of the prerequisite class must be done.
* Min: a minimum number of prerequisite class must be done.

```XML
	<prereqMode>All</prereqMode>
```

#### prereqClassModeMin

Int used to define how many prerequisite class must be completed before allowing the node to be done.

```XML
	<prereqModeMin>1</prereqModeMin>
```

#### prereqNodes
List of LearningTreeNodeDefs that must be completed before completion.

```XML
	<prereqNodes>
		<li>ISFE_Node_Coomsumerism_SeedGerm</li>
	</prereqNodes>
```

#### prereqNodeMode
LearningNodePrereqMode used to determine how the prerequisite node system works.
* All: all prerequisite nodes must be done.
* Or: only one of the prerequisite nodes must be done.
* Min: a minimum number of prerequisite nodes must be done.

```XML
	<prereqNodeMode>All</prereqNodeMode>
```

#### prereqNodeModeMin

Int used to define how many prerequisite nodes must be completed before completion.

```XML
	<prereqNodeModeMin>1</prereqNodeModeMin>
```

#### prereqResearch
List of ResearchProjectDefs that must be completed before completion.


```XML
	<prereqResearch>
		<li>Brewing</li>
	</prereqResearch>
```

#### prereqResearchMode
LearningNodePrereqMode used to determine how the prerequisite research system works.
* All: all prerequisite researches must be done.
* Or: only one of the prerequisite researches must be done.
* Min: a minimum number of prerequisite researches must be done.

```XML
	<prereqResearchMode>Or</prereqResearchMode>
```

#### prereqResearchModeMin

Int used to define how many prerequisite researches must be completed before completion.

```XML
	<prereqResearchModeMin>1</prereqResearchModeMin>
```

#### prereqGenes
List of GenesDefs that must be completed before the node itself can be done.


```XML
	<prereqGenes>
		<li MayRequire="Ludeon.RimWorld.Biotech">NakedSpeed</li>
	</prereqGenes>

```

#### prereqGeneModeMin
LearningNodePrereqMode used to determine how the prerequisite gene system works.
* All: all prerequisite genes must be present.
* Or: only one of the prerequisite genes must be present.
* Min: a minimum number of prerequisite genes must be present.

```XML
	<prereqGeneMode>Or</prereqGeneMode>
```

#### prereqGeneModeMin

Int used to define how many prerequisite genes must be present before allowing completion.

```XML
	<prereqGeneModeMin>1</prereqGeneModeMin>
```

#### prereqTraits
List of TraitRequirements that must be completed.


```XML
	<prereqTraits>
		<Bloodlust/>
		<Nerves>-2</Nerves>
		<Neurotic>2</Neurotic>
	</prereqTraits>
```

#### prereqTraitModeMin
LearningNodePrereqMode used to determine how the prerequisite trait system works.
* All: all prerequisite traits must be present.
* Or: only one of the prerequisite traits must be present.
* Min: a minimum number of prerequisite traits must be present.

```XML
	<prereqTraitMode>Min</prereqTraitMode>
```

#### prereqTraitModeMin

Int used to define how many prerequisite traits must be present before allowing completion.

```XML
	<prereqTraitModeMin>2</prereqTraitModeMin>
```

#### prereqXenotype

XenotypeDef that is required for completion.

```XML
	<prereqXenotype>Baseliner</prereqXenotype>
```

#### prereqAge

Int used to set the level to be compared against for completion. Default value = 0.

```XML
	<prereqLevel>4</prereqLevel>
```

#### prereqLevelMode

LearningNodeStatPrereqMode used to set how we compare a pawn’s current level vs the requirement. Default value = GreaterEqual.

```XML
	<prereqLevelMode>GreaterEqual</prereqLevelMode>
```

#### prereqAge

Int used to set the age to be compared against for completion. Default value = 0.

```XML
	<prereqAge>50</prereqAge>
```

#### prereqAgeMode

LearningNodeStatPrereqMode used to set how we compare a pawn’s current level vs the requirement. Default value = GreaterEqual.

```XML
	<prereqAgeMode>GreaterEqual</prereqAgeMode>
```

#### prereqCheckBioAge

Bool that determines whether or not this age check references biological or chronological age.

```XML
	<prereqCheckBioAge>true</prereqCheckBioAge>
```

#### prereqStats

List of NodeStatReqs that must be completed. Each NodeStatReqs is composed of a list of StatModifiers and a LearningNodeStatPrereqMode, which includes the following:
* Equal
* NotEqual
* Lesser
* LesserEqual
* Greater
* GreaterEqual

```XML
	<prereqStats>
		<li>
			<mode>Greater</mode>
			<statReqs>
				<MoveSpeed>3</MoveSpeed>
			</statReqs>
		</li>
		<li>
			<mode>LesserEqual</mode>
			<statReqs>
				<PsychicSensitivity>1.1</PsychicSensitivity>
			</statReqs>
		</li>
	</prereqStats>
```

#### prereqSkills

List of NodeSkillReqs that must be completed. Each NodeSkillReqs is composed of a list of SkillLevels (a skillDef and a int level) and a LearningNodeStatPrereqMode, which includes the following:
* Equal
* NotEqual
* Lesser
* LesserEqual
* Greater
* GreaterEqual

```XML
	<prereqSkills>
		<li>
			<mode>GreaterEqual</mode>
			<skillReqs>
				<li><skillDef>Intellectual</skillDef><level>3</level></li>
			</skillReqs>
		</li>
	</prereqSkills>
```

#### prereqHediff
List of NodeHediffProps that must be completed.

```XML
	<prereqHediff>
		<li><key>verysmort</key><value>2</value></li>
	</prereqHediff>
```

## Effects

#### unlocks
List of LearningTrackerDefs with class LearningTracker_Tree. When a pawn changes to this class, they unlock the ability to complete nodes within said LearningTracker_Trees.

## Example
```XML
	<ItsSorceryFramework.ProgressTrackerClassDef Abstract = "True" Name = "ISFE_Logos_ClassBase" ParentName = "ProgressTrackerClassBase">
		<progressTrackerDef>ISFE_ProgressTracker_Logos</progressTrackerDef>
	</ItsSorceryFramework.ProgressTrackerClassDef>	
	
	<ItsSorceryFramework.ProgressTrackerClassDef ParentName = "ISFE_Logos_ClassBase">
		<defName>ISFE_Logos_Class_Scientist</defName>
		<label>Scientist</label>
		<description>Experimentation + Recordkeeping = knowledge.</description>
		
		<linkedClasses>
			<li>
				<classDef>ISFE_Logos_Class_Technician</classDef>
				<levelReset>True</levelReset>
				<benefitReset>True</benefitReset>
				<removePostClassChange>True</removePostClassChange>
			</li>
			<li>
				<classDef>ISFE_Logos_Class_Manager</classDef>
				<levelReset>True</levelReset>
				<benefitReset>True</benefitReset>
				<removePostClassChange>True</removePostClassChange>
			</li>
		</linkedClasses>
		
		<levelRange>1~20</levelRange>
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
				<optionChoices>2</optionChoices>
				<options>
					<li>
						<label>Speed</label>
						<description>The quicker your legs, the quicker the mind.</description>
						<statOffsets>
							<MoveSpeed>0.25</MoveSpeed>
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
				<specialClasses>
					<li>
						<classDef>ISFE_Logos_Class_Technician</classDef>
						<levelReset>True</levelReset>
						<benefitReset>True</benefitReset>
						<removePostClassChange>True</removePostClassChange>
					</li>
					<li>
						<classDef>ISFE_Logos_Class_Manager</classDef>
						<levelReset>True</levelReset>
						<benefitReset>True</benefitReset>
						<removePostClassChange>True</removePostClassChange>
					</li>
				</specialClasses>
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
		<levelLabels>
			<li><level>1</level><label>scientist initiate</label></li>
			<li><level>5</level><label>scientist seeker</label></li>		
			<li><level>10</level><label>scientist adjunct</label></li>
			<li><level>15</level><label>scientist professor</label></li>
			<li><level>20</level><label>scientist emeritus</label></li>
		</levelLabels>
		<expTags>
			<li>ISFE_Logos_EXPTag_CastEnergyCost</li>
			<li>ISFE_Logos_EXPTag_OnDamaged</li>
			<li>ISFE_Logos_EXPTag_OnSkillEXP</li>
			<li>ISFE_Logos_EXPTag_OnQuestFinish</li>
		</expTags>
		
		<prereqLevel>10</prereqLevel>
		<prereqNodes>
			<li>ISFE_Node_Logos_BirdBees</li>
			<li>ISFE_Node_Logos_Mediocrity</li>
		</prereqNodes>
		<prereqResearch>
			<li>Electricity</li>
		</prereqResearch>
		<prereqStats>
			<li>
				<mode>GreaterEqual</mode>
				<statReqs>
					<ResearchSpeed>1.0</ResearchSpeed>
				</statReqs>
			</li>
		</prereqStats>
		<prereqSkills>
			<li>
				<mode>GreaterEqual</mode>
				<skillReqs>
					<li><skillDef>Intellectual</skillDef><level>4</level></li>
				</skillReqs>
			</li>
		</prereqSkills>
	</ItsSorceryFramework.ProgressTrackerClassDef>
	
	<ItsSorceryFramework.ProgressTrackerClassDef ParentName = "ISFE_Logos_ClassBase">
		<defName>ISFE_Logos_Class_Technician</defName>
		<label>Technician</label>
		<description>The devil's in the details.</description>
		
		<linkedClasses>
			<li>
				<classDef>ISFE_Logos_Class_Scientist</classDef>
				<levelReset>True</levelReset>
				<benefitReset>True</benefitReset>
				<removePostClassChange>True</removePostClassChange>
			</li>
			<li>
				<classDef>ISFE_Logos_Class_Manager</classDef>
				<levelReset>True</levelReset>
				<benefitReset>True</benefitReset>
				<removePostClassChange>True</removePostClassChange>
			</li>
		</linkedClasses>
		
		<levelRange>1~20</levelRange>
		<levelFactors>
			<li>
				<level>1</level>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>0.15</offset>
					</li>
				</capMods>
			</li>
			<li>
				<level>3</level>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>0.3</offset>
					</li>
				</capMods>
				<optionChoices>2</optionChoices>
				<options>
					<li>
						<label>Speed</label>
						<description>The quicker your legs, the quicker the mind.</description>
						<statOffsets>
							<MoveSpeed>0.25</MoveSpeed>
						</statOffsets>
					</li>
					<li>
						<label>Focus</label>
						<description>Steady towards the goal- that's how progress is really made.</description>
						<statOffsets>
							<PainShockThreshold>-0.075</PainShockThreshold>
						</statOffsets>
					</li>
				</options>
			</li>
			<li>
				<level>5</level>
				<statOffsets>
					<MoveSpeed>0.25</MoveSpeed>
				</statOffsets>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>0.45</offset>
					</li>
				</capMods>
			</li>
		</levelFactors>
		<levelSpecifics>
			<li>
				<level>10</level>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>0.5</offset>
					</li>
				</capMods>
				<specialClasses>
					<li>
						<classDef>ISFE_Logos_Class_Scientist</classDef>
						<levelReset>True</levelReset>
						<benefitReset>True</benefitReset>
						<removePostClassChange>True</removePostClassChange>
					</li>
					<li>
						<classDef>ISFE_Logos_Class_Manager</classDef>
						<levelReset>True</levelReset>
						<benefitReset>True</benefitReset>
						<removePostClassChange>True</removePostClassChange>
					</li>
				</specialClasses>
			</li>
			<li>
				<level>20</level>
				<capMods>
					<li>
						<capacity>Consciousness</capacity>
						<offset>0.5</offset>
					</li>
				</capMods>
			</li>
		</levelSpecifics>
		<levelLabels>
			<li><level>1</level><label>technician amateur</label></li>
			<li><level>5</level><label>technician apprentice</label></li>		
			<li><level>10</level><label>technician senior</label></li>
			<li><level>15</level><label>technician professional</label></li>
			<li><level>20</level><label>technician expert</label></li>
		</levelLabels>
		<expTags>
			<li>ISFE_Logos_EXPTag_OnDamage</li>
			<li>ISFE_Logos_EXPTag_OnDamaged</li>
			<li>ISFE_Logos_EXPTag_OnSkillEXP</li>
			<li>ISFE_Logos_EXPTag_OnKill</li>
		</expTags>
		
		<prereqLevel>10</prereqLevel>
		<prereqNodes>
			<li>ISFE_Node_Logos_BirdBees</li>
			<li>ISFE_Node_Logos_Mediocrity</li>
		</prereqNodes>
		<prereqResearch>
			<li>Electricity</li>
		</prereqResearch>
		<prereqStats>
			<li>
				<mode>GreaterEqual</mode>
				<statReqs>
					<ResearchSpeed>1.0</ResearchSpeed>
				</statReqs>
			</li>
		</prereqStats>
		<prereqSkills>
			<li>
				<mode>GreaterEqual</mode>
				<skillReqs>
					<li><skillDef>Intellectual</skillDef><level>4</level></li>
				</skillReqs>
			</li>
		</prereqSkills>
	</ItsSorceryFramework.ProgressTrackerClassDef>
	
	<ItsSorceryFramework.ProgressTrackerClassDef ParentName = "ISFE_Logos_ClassBase">
		<defName>ISFE_Logos_Class_Manager</defName>
		<label>Manager</label>
		<description>Moving people is a science of its own.</description>
		
		<linkedClasses>
			<li>
				<classDef>ISFE_Logos_Class_Scientist</classDef>
				<levelReset>True</levelReset>
				<benefitReset>True</benefitReset>
				<removePostClassChange>True</removePostClassChange>
			</li>
			<li>
				<classDef>ISFE_Logos_Class_Technician</classDef>
				<levelReset>True</levelReset>
				<benefitReset>True</benefitReset>
				<removePostClassChange>True</removePostClassChange>
			</li>
		</linkedClasses>
		
		<levelRange>1~20</levelRange>
		<levelFactors>
			<li>
				<level>1</level>
				<capMods>
					<li>
						<capacity>Talking</capacity>
						<offset>0.1</offset>
					</li>
				</capMods>
			</li>
			<li>
				<level>3</level>
				<capMods>
					<li>
						<capacity>Hearing</capacity>
						<offset>0.1</offset>
					</li>
				</capMods>
				<optionChoices>2</optionChoices>
				<options>
					<li>
						<label>Wit</label>
						<description>Clever men and women do much more with the same amount of knowledge.</description>
						<statOffsets>
							<GlobalLearningFactor>0.25</GlobalLearningFactor>
						</statOffsets>
					</li>
					<li>
						<label>Speed</label>
						<description>The quicker your legs, the quicker the mind.</description>
						<statOffsets>
							<MoveSpeed>0.25</MoveSpeed>
						</statOffsets>
					</li>
				</options>
			</li>
			<li>
				<level>5</level>
				<statOffsets>
					<MoveSpeed>0.25</MoveSpeed>
				</statOffsets>
				<capMods>
					<li>
						<capacity>Talking</capacity>
						<offset>0.45</offset>
					</li>
				</capMods>
			</li>
		</levelFactors>
		<levelSpecifics>
			<li>
				<level>10</level>
				<capMods>
					<li>
						<capacity>Talking</capacity>
						<offset>0.5</offset>
					</li>
				</capMods>
				<specialClasses>
					<li>
						<classDef>ISFE_Logos_Class_Scientist</classDef>
						<levelReset>True</levelReset>
						<benefitReset>True</benefitReset>
						<removePostClassChange>True</removePostClassChange>
					</li>
					<li>
						<classDef>ISFE_Logos_Class_Technician</classDef>
						<levelReset>True</levelReset>
						<benefitReset>True</benefitReset>
						<removePostClassChange>True</removePostClassChange>
					</li>
				</specialClasses>
			</li>
			<li>
				<level>20</level>
				<capMods>
					<li>
						<capacity>Consciousness</capacity>
						<offset>0.5</offset>
					</li>
				</capMods>
			</li>
		</levelSpecifics>
		<levelLabels>
			<li><level>1</level><label>managerial junior analyst</label></li>
			<li><level>5</level><label>managerial senior analyst</label></li>		
			<li><level>10</level><label>managerial junior consultant</label></li>
			<li><level>15</level><label>managerial senior consultant</label></li>
			<li><level>20</level><label>manager</label></li>
		</levelLabels>
		<expTags>
			<li>ISFE_Logos_EXPTag_CastEnergyCost</li>
			<li>ISFE_Logos_EXPTag_OnSkillEXP</li>
			<li>ISFE_Logos_EXPTag_UseItem</li>
			<li>ISFE_Logos_EXPTag_OnInteraction</li>
		</expTags>
		
		<prereqLevel>10</prereqLevel>
		<prereqNodes>
			<li>ISFE_Node_Logos_BirdBees</li>
			<li>ISFE_Node_Logos_Mediocrity</li>
		</prereqNodes>
		<prereqResearch>
			<li>Electricity</li>
		</prereqResearch>
		<prereqStats>
			<li>
				<mode>GreaterEqual</mode>
				<statReqs>
					<ResearchSpeed>1.0</ResearchSpeed>
				</statReqs>
			</li>
		</prereqStats>
		<prereqSkills>
			<li>
				<mode>GreaterEqual</mode>
				<skillReqs>
					<li><skillDef>Social</skillDef><level>4</level></li>
				</skillReqs>
			</li>
		</prereqSkills>
	</ItsSorceryFramework.ProgressTrackerClassDef>
	
	<!-- Coomsumerism -->
	<ItsSorceryFramework.ProgressTrackerClassDef Abstract = "True" Name = "ISFE_Coomsumerism_ClassBase" ParentName = "ProgressTrackerClassBase">
		<progressTrackerDef>ISFE_ProgressTracker_Coomsumerism</progressTrackerDef>
	</ItsSorceryFramework.ProgressTrackerClassDef>	
	
	<ItsSorceryFramework.ProgressTrackerClassDef ParentName = "ISFE_Coomsumerism_ClassBase">
		<defName>ISFE_Coomsumerism_Class_Acolyte</defName>
		<label>Acolyte</label>
		<description>A student of the devourers, learned in both taking and giving.</description>
		<linkedClasses>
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
		</linkedClasses>
		<levelRange>1~10</levelRange>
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
				<level>2</level>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>0.1</offset>
					</li>
				</capMods>
				<statFactorOffsets>
					<MoveSpeed>0.1</MoveSpeed>
				</statFactorOffsets>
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
			<li>
				<level>10</level>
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
			</li>
		</levelSpecifics>
		<levelLabels>
			<li><level>1</level><label>Coomer novice</label></li>
			<li><level>3</level><label>Coomer apprentice</label></li>		
			<li><level>5</level><label>Coomer adept</label></li>
			<li><level>10</level><label>Coomer master</label></li>
		</levelLabels>
		<expTags>
			<li>ISFE_Coomsumerism_EXPTag_OnDamage</li>
			<li>ISFE_Coomsumerism_EXPTag_OnDamaged</li>
			<li>ISFE_Coomsumerism_EXPTag_Passive</li>
			<li>ISFE_Coomsumerism_EXPTag_UseItem</li>
			<li>ISFE_Coomsumerism_EXPTag_DuringJob</li>
		</expTags>
	</ItsSorceryFramework.ProgressTrackerClassDef>	
	
	<ItsSorceryFramework.ProgressTrackerClassDef ParentName = "ISFE_Coomsumerism_ClassBase">
		<defName>ISFE_Coomsumerism_Class_Adherent</defName>
		<label>Adherent</label>
		<description>Anointed by the pearly waves.</description>
		<levelRange>10~20</levelRange>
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
				<level>2</level>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>0.1</offset>
					</li>
				</capMods>
				<statFactorOffsets>
					<MoveSpeed>0.1</MoveSpeed>
				</statFactorOffsets>
			</li>
		</levelFactors>
		<levelSpecifics>
			<li>
				<level>13</level>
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
				<level>17</level>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>1</offset>
					</li>
				</capMods>
			</li>
		</levelSpecifics>
		<levelLabels>
			<li><level>10</level><label>Adherent</label></li>
			<li><level>13</level><label>Lesser adherent</label></li>		
			<li><level>17</level><label>Greater adherent</label></li>
			<li><level>20</level><label>True adherent</label></li>
		</levelLabels>
		<expTags>
			<li>ISFE_Coomsumerism_EXPTag_OnDamage</li>
			<li>ISFE_Coomsumerism_EXPTag_OnDamaged</li>
			<li>ISFE_Coomsumerism_EXPTag_Passive</li>
			<li>ISFE_Coomsumerism_EXPTag_UseItem</li>
			<li>ISFE_Coomsumerism_EXPTag_DuringJob</li>
		</expTags>
		
		<prereqLevel>10</prereqLevel>
		<prereqClasses>
			<li>ISFE_Coomsumerism_Class_Acolyte</li>
		</prereqClasses>
	</ItsSorceryFramework.ProgressTrackerClassDef>	
	
	<ItsSorceryFramework.ProgressTrackerClassDef ParentName = "ISFE_Coomsumerism_ClassBase">
		<defName>ISFE_Coomsumerism_Class_Apostate</defName>
		<label>Apostate</label>
		<description>You will cast away modernity and find grass.</description>
		<levelRange>10~20</levelRange>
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
				<level>2</level>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>0.1</offset>
					</li>
				</capMods>
				<statFactorOffsets>
					<MoveSpeed>0.1</MoveSpeed>
				</statFactorOffsets>
			</li>
		</levelFactors>
		<levelSpecifics>
			<li>
				<level>13</level>
				<optionChoices>2</optionChoices>
				<options>
					<li>
						<label>Meditations</label>
						<description>Reflect on the past and learn for the future.</description>
						<statOffsets>
							<GlobalLearningFactor>0.1</GlobalLearningFactor>
						</statOffsets>
					</li>
					<li>
						<label>Health</label>
						<description>Good health is required to seize good fortune.</description>
						<statOffsets>
							<PainShockThreshold>-0.05</PainShockThreshold>
						</statOffsets>
					</li>
				</options>
			</li>
			<li>
				<level>17</level>
				<capMods>
					<li>
						<capacity>Manipulation</capacity>
						<offset>1</offset>
					</li>
				</capMods>
			</li>
		</levelSpecifics>
		<levelLabels>
			<li><level>10</level><label>Apostate</label></li>
			<li><level>13</level><label>Lesser apostate</label></li>		
			<li><level>17</level><label>Greater apostate</label></li>
			<li><level>20</level><label>True apostate</label></li>
		</levelLabels>
		<expTags>
			<li>ISFE_Coomsumerism_EXPTag_OnDamage</li>
			<li>ISFE_Coomsumerism_EXPTag_OnDamaged</li>
			<li>ISFE_Coomsumerism_EXPTag_Passive</li>
			<li>ISFE_Coomsumerism_EXPTag_UseItem</li>
			<li>ISFE_Coomsumerism_EXPTag_DuringJob</li>
		</expTags>
		
		<prereqLevel>10</prereqLevel>
		<prereqClasses>
			<li>ISFE_Coomsumerism_Class_Acolyte</li>
		</prereqClasses>
		<prereqHediffs>
			<li><key>FoodPoisoning</key><value>0.01</value></li>
		</prereqHediffs>
	</ItsSorceryFramework.ProgressTrackerClassDef>	
```