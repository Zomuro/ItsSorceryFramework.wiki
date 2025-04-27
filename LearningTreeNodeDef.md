## Summary

LearningTreeNodeDefs are meant to be paired with LearningTracker_Tree; the relationship is similar to ResearchTabDefs and ResearchProjectDefs. These nodes can be unlocked using some form of skill points, gained by leveling up according to the ProgressTrackerDef. 

Below, there's a variety of fields that define the requirements for "learning" a LearningTreeNodeDef.

## General

#### learningTrackerDef

The LearningTrackerDef that the node is associated with. Make sure that the def's class is LearningTracker_Tree.

#### coordX

X coordinate within the skill tree view.

#### coordY

Y coordinate within the skill tree view.

#### level

Level. Not used for now.

#### pointReq
The number of "skill points" required to gain this node, if its requirements are fulfilled.

#### condVisiblePrereq
Boolean determining if the node is not visible by default without its prerequisites fulfilled. By default, this is false.

## Requirements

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

#### exclusiveNodes
List of LearningTreeNodeDefs. If even one of the nodes in the list is completed, it will lock out this node. This also applies vise versa: if this node is done, it will lock out all the nodes on the list.

```XML
	<exclusiveNodes>
		<li>ISFE_Node_Coomsumerism_PartyCondition</li>
	</exclusiveNodes>
```

## Effects

#### abilityGain
If the node is completed, grant the pawn all the abilities on the list of AbilityDefs, if possible.

```XML
	<abilityGain>
		<li>ISFE_Sorcery_Coomsumerism_Pleasure</li>
	</abilityGain>
```

#### abilityRemove
If the node is completed, remove all the abilities on the list of AbilityDefs from the pawn, if possible.

```XML
	<abilityRemove>
		<li>ISFE_Sorcery_Coomsumerism_Pleasure</li>
	</abilityRemove>
```

#### hediffAdd
If the node is completed, add all the Hediffs on the list to the pawn at their defined severity, if possible.

```XML
	<hediffAdd>
		<li><hediffDef>ISFE_EnhancedIntel</hediffDef><severity>1</severity></li>
	</hediffAdd>
```

#### hediffAdjust
If the node is completed, adjust all the Hediffs on the list to the pawn by their defined severity, if possible. 

Note this is not setting a new severity.

```XML
	<hediffAdjust>
		<li><hediffDef>ISFE_EnhancedIntel</hediffDef><severity>3</severity></li>
	</hediffAdjust>
```

#### hediffRemove
If the node is completed, remove all the Hediffs on the list from the pawn.

```XML
	<hediffRemove>
		<li>ISFE_EnhancedIntel</li>
	</hediffRemove>
```

#### statOffsets
If the node is completed, add all the statOffsets to the ProgressTracker's Hediff.

```XML
	<statOffsets>
		<NegotiationAbility>0.05</NegotiationAbility>
	</statOffsets>
```

#### statFactors
If the node is completed, add all the statFactors to the ProgressTracker's Hediff.

Adjusting statFactors will not continually multiply, only add to the multiplier.

```XML
	<statFactors>
		<IncomingDamageFactor>0.85</IncomingDamageFactor>
	</statFactors>
```

#### capMods
If the node is completed, add all the capMods to the ProgressTracker's Hediff.

Only the capMod offset currently works.

```XML
	<capMods>
		<li>
			<capacity>Manipulation</capacity>
			<offset>0.25</offset>
		</li>
		<li>
			<capacity>BloodPumping</capacity>
			<offset>0.25</offset>
		</li>
	</capMods>
```

#### unlocks
List of LearningTrackerDefs; when this node is completed, it will unlock the defined LearningTrackers if they are locked.
```XML
	<unlocks>
		<li>ISFE_Logos_LearningTrackerTree_Two</li>
	</unlocks>
```



## Example(s)
```XML
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Logos_LearningTrackerTree</learningTrackerDef>
		<defName>ISFE_Node_Logos_BirdBees</defName>
		<label>Birds and bees</label>
		<description>The literal basics on being smart.</description>
		
		<prereqSkills>
			<li>
				<mode>GreaterEqual</mode>
				<skillReqs>
					<li><skillDef>Intellectual</skillDef><level>3</level></li>
				</skillReqs>
			</li>
		</prereqSkills>
		
		<coordX>0</coordX>
		<coordY>0</coordY>
		<pointReq>1</pointReq>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Logos_LearningTrackerTree</learningTrackerDef>
		<defName>ISFE_Node_Logos_Mediocrity</defName>
		<label>Mediocrity</label>
		<description>Becoming average is incredibly difficult, you know? You need to be better than 50% of all the people in the world, straddling the 100 IQ line.</description>
		
		<prereqNodes>
			<li>ISFE_Node_Logos_BirdBees</li>
		</prereqNodes>
		<prereqStats>
			<li>
				<mode>LesserEqual</mode>
				<statReqs>
					<PsychicSensitivity>1.1</PsychicSensitivity>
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
		
		<unlocks>
			<li>ISFE_Logos_LearningTrackerTree_Two</li>
		</unlocks>
		
		<coordX>1</coordX>
		<coordY>0</coordY>
		<pointReq>1</pointReq>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Logos_LearningTrackerTree_Two</learningTrackerDef>
		<defName>ISFE_Node_Logos_Tools</defName>
		<label>Experimental tools</label>
		<description>You need the capability to test things, and that requires you to figure out what tools you need.</description>
		
		<coordX>0</coordX>
		<coordY>0</coordY>
		<pointReq>1</pointReq>
		
		<prereqNodes>
			<li>ISFE_Node_Logos_BirdBees</li>
		</prereqNodes>
		
		<abilityGain>
			<li>ISFE_Sorcery_Logos_Experiment</li>
		</abilityGain>
		
		<hediffAdd>
			<li><hediffDef>ISFE_EnhancedIntel</hediffDef><severity>1</severity></li>
		</hediffAdd>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Logos_LearningTrackerTree_Two</learningTrackerDef>
		<defName>ISFE_Node_Logos_Design</defName>
		<label>Experimental design</label>
		<description>Having a good experimental design allows you to determine the true effect of different factors.</description>
		
		<coordX>1</coordX>
		<coordY>0</coordY>
		<pointReq>3</pointReq>
				
		<prereqNodes>
			<li>ISFE_Node_Logos_Tools</li>
		</prereqNodes>
		
		<abilityGain>
			<li>ISFE_Sorcery_Logos_Reasoning</li>
		</abilityGain>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Logos_LearningTrackerTree_Two</learningTrackerDef>
		<defName>ISFE_Node_Logos_Surrender</defName>
		<label>Give up</label>
		<description>It's too hard. I give up.</description>
		
		<coordX>2</coordX>
		<coordY>1</coordY>
		<pointReq>0</pointReq>
				
		<prereqNodes>
			<li>ISFE_Node_Logos_Design</li>
			<li>ISFE_Node_Logos_Tools</li>
		</prereqNodes>
		<prereqNodeMode>Min</prereqNodeMode>
		<prereqNodeModeMin>1</prereqNodeModeMin>
		<prereqTraits>
			<Bloodlust/>
			<Nerves>-2</Nerves>
			<Neurotic>2</Neurotic>
		</prereqTraits>
		<prereqTraitMode>Min</prereqTraitMode>
		<prereqTraitModeMin>2</prereqTraitModeMin>
		
		<capMods>
			<li>
				<capacity>Manipulation</capacity>
				<offset>1</offset>
			</li>
			<li>
				<capacity>BloodPumping</capacity>
				<offset>0.5</offset>
			</li>
		</capMods>
		
		<hediffRemove>
			<li>ISFE_EnhancedIntel</li>
		</hediffRemove>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Logos_LearningTrackerTree_Two</learningTrackerDef>
		<defName>ISFE_Node_Logos_Refinement</defName>
		<label>Experimental refinement</label>
		<description>Make sure to develop proper controls.</description>
		
		<coordX>2</coordX>
		<coordY>0</coordY>
		<pointReq>2</pointReq>
				
		<prereqNodes>
			<li>ISFE_Node_Logos_Design</li>
		</prereqNodes>
		<exclusiveNodes>
			<li>ISFE_Node_Logos_Surrender</li>
		</exclusiveNodes>
		
		<hediffAdjust>
			<li><hediffDef>ISFE_EnhancedIntel</hediffDef><severity>3</severity></li>
		</hediffAdjust>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Logos_LearningTrackerTree_Two</learningTrackerDef>
		<defName>ISFE_Node_Logos_Collection</defName>
		<label>Data collection</label>
		<description>Good data collection now saves a lot of heartache later.</description>
		
		<coordX>3</coordX>
		<coordY>0</coordY>
		<pointReq>2</pointReq>
				
		<prereqNodes>
			<li>ISFE_Node_Logos_Refinement</li>
		</prereqNodes>
		
		<hediffAdjust>
			<li><hediffDef>ISFE_EnhancedIntel</hediffDef><severity>3</severity></li>
		</hediffAdjust>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Logos_LearningTrackerTree_Two</learningTrackerDef>
		<defName>ISFE_Node_Logos_Conclusion</defName>
		<label>Research conclusion</label>
		<description>A through analysis allows the next bit of research to reach new heights.</description>
		
		<coordX>4</coordX>
		<coordY>0</coordY>
		<pointReq>2</pointReq>
				
		<prereqNodes>
			<li>ISFE_Node_Logos_Collection</li>
		</prereqNodes>
		
		<hediffAdjust>
			<li><hediffDef>ISFE_EnhancedIntel</hediffDef><severity>3</severity></li>
		</hediffAdjust>
	</ItsSorceryFramework.LearningTreeNodeDef>

	<ItsSorceryFramework.LearningTrackerDef ParentName = "LearningTrackerTree">
		<learningTrackerClass>ItsSorceryFramework.LearningTracker_Tree</learningTrackerClass>
		<defName>ISFE_Coomsumerism_CoomerBasics</defName>
		<label>Coomer Basics</label>
		
		<defaultLocked>true</defaultLocked>
		<lockedLabel>Unprepared</lockedLabel>
		<unlockTip>Reach level 2 to unlock this skill tree.</unlockTip>
	</ItsSorceryFramework.LearningTrackerDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Coomsumerism_CoomerBasics</learningTrackerDef>
		<defName>ISFE_Node_Coomsumerism_SeedFound</defName>
		<label>Seed foundation</label>
		<description>A crash course on the miracle of life, and how you can bring it about.</description>
		
		<coordX>0</coordX>
		<coordY>0</coordY>
		<pointReq>1</pointReq>
		<statOffsets>
			<ISFE_Coomsumerism_CoomVirility>0.2</ISFE_Coomsumerism_CoomVirility>
		</statOffsets>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Coomsumerism_CoomerBasics</learningTrackerDef>
		<defName>ISFE_Node_Coomsumerism_SeedPlanting</defName>
		<label>Seeding techniques</label>
		<description>A study on how to plant seeds deep into fertile soil, providing the best methods for fertilization for only $19.99 per month (additional conditions may apply).</description>
		
		<coordX>1</coordX>
		<coordY>0</coordY>
		<pointReq>1</pointReq>
		
		<prereqNodes>
			<li>ISFE_Node_Coomsumerism_SeedFound</li>
		</prereqNodes>
		
		<abilityGain>
			<li>ISFE_Sorcery_Coomsumerism_Pleasure</li>
		</abilityGain>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Coomsumerism_CoomerBasics</learningTrackerDef>
		<defName>ISFE_Node_Coomsumerism_SeedGerm</defName>
		<label>Seed germination</label>
		<description>A course on the tools of the trade needed to nurture the best possible seedling possible, including a catalog where you can learn to find a good bargain for sowing seeds.</description>
		
		<coordX>2</coordX>
		<coordY>0</coordY>
		<pointReq>1</pointReq>
		
		<prereqNodes>
			<li>ISFE_Node_Coomsumerism_SeedPlanting</li>
		</prereqNodes>
		<prereqLevel>4</prereqLevel>
		
		<statOffsets>
			<NegotiationAbility>0.05</NegotiationAbility>
		</statOffsets>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Coomsumerism_CoomerBasics</learningTrackerDef>
		<defName>ISFE_Node_Coomsumerism_SeedPurchase</defName>
		<label>Seed-o-coomics</label>
		<description>The advanced course on learning how the seeding market works, allowing you to retire early to a life of pleasure.</description>
		
		<coordX>3</coordX>
		<coordY>0</coordY>
		<pointReq>2</pointReq>
		
		<prereqNodes>
			<li>ISFE_Node_Coomsumerism_SeedGerm</li>
		</prereqNodes>
		
		<statOffsets>
			<NegotiationAbility>0.1</NegotiationAbility>
		</statOffsets>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Coomsumerism_CoomerBasics</learningTrackerDef>
		<defName>ISFE_Node_Coomsumerism_PartyCondition</defName>
		<label>Party conditioning</label>
		<description>Training meant to provide the endurance required to work long and hard, through exccessive consumption. This includes learning how to waste conditioner on yourself, for a soft touch from even the hardest body parts.</description>
		
		<coordX>3</coordX>
		<coordY>1</coordY>
		<pointReq>2</pointReq>
		
		<prereqNodes>
			<li>ISFE_Node_Coomsumerism_SeedGerm</li>
		</prereqNodes>
		<prereqResearch>
			<li>Brewing</li>
		</prereqResearch>
		<prereqStats>
			<li>
				<mode>Greater</mode>
				<statReqs>
					<MoveSpeed>3</MoveSpeed>
				</statReqs>
			</li>
		</prereqStats>
		<prereqGenes>
			<li MayRequire="Ludeon.RimWorld.Biotech">NakedSpeed</li>
		</prereqGenes>
		
		<capMods>
			<li>
				<capacity>Manipulation</capacity>
				<offset>0.25</offset>
			</li>
			<li>
				<capacity>BloodPumping</capacity>
				<offset>0.25</offset>
			</li>
		</capMods>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Coomsumerism_CoomerBasics</learningTrackerDef>
		<defName>ISFE_Node_Coomsumerism_OiledMuscles</defName>
		<label>Oiled muscles</label>
		<description>Training meant to provide increase strength and resilience. Nothing says beauty like a glistening body in the sun on a nice beach.</description>
		
		<coordX>3</coordX>
		<coordY>2</coordY>
		<pointReq>2</pointReq>
		
		<prereqNodes>
			<li>ISFE_Node_Coomsumerism_SeedGerm</li>
		</prereqNodes>
		<exclusiveNodes>
			<li>ISFE_Node_Coomsumerism_PartyCondition</li>
		</exclusiveNodes>
		<prereqXenotype MayRequire="Ludeon.RimWorld.Biotech">Baseliner</prereqXenotype>
		<prereqAge>50</prereqAge>
		<prereqCheckBioAge>True</prereqCheckBioAge>
		<prereqAgeMode>LesserEqual</prereqAgeMode>
		
		<capMods>
			<li>
				<capacity>Manipulation</capacity>
				<offset>0.30</offset>
			</li>
		</capMods>
		<statFactors>
			<IncomingDamageFactor>0.85</IncomingDamageFactor>
		</statFactors>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_Coomsumerism_CoomerBasics</learningTrackerDef>
		<defName>ISFE_Node_Coomsumerism_ExpandedDesires</defName>
		<label>Desire expanded</label>
		<description>Training meant to aid a practitioner with reflecting and refining their desires, while making him or her more desirable in turn. The greatest beauty only comes when a goal is aligned with a will.</description>
		
		<coordX>3</coordX>
		<coordY>3</coordY>
		<pointReq>2</pointReq>
		
		<prereqNodes>
			<li>ISFE_Node_Coomsumerism_SeedGerm</li>
		</prereqNodes>
		<prereqResearch>
			<li>PsychiteRefining</li>
		</prereqResearch>
		<prereqGenes>
			<li MayRequire="Ludeon.RimWorld.Biotech">Libido_High</li>
		</prereqGenes>
		<exclusiveNodes>
			<li>ISFE_Node_Coomsumerism_PartyCondition</li>
			<li>ISFE_Node_Coomsumerism_OiledMuscles</li>
		</exclusiveNodes>
		
		<capMods>
			<li>
				<capacity>Consciousness</capacity>
				<offset>0.1</offset>
			</li>
		</capMods>
		<statOffsets>
			<PawnBeauty>1</PawnBeauty>
		</statOffsets>
	</ItsSorceryFramework.LearningTreeNodeDef>
```