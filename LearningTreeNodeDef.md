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

#### prereqs
List of LearningTreeNodeDefs that must be completed before the node itself can be done.

```XML
	<prereqs>
		<li>ISFE_Node_Coomsumerism_SeedGerm</li>
	</prereqs>
```

#### prereqMode
LearningNodePrereqMode used to determine how the prerequisite node system works.
* All: all prerequisite nodes must be done.
* Or: only one of the prerequisite nodes must be done.
* Min: a minimum number of prerequisite nodes must be done.

```XML
	<prereqMode>All</prereqMode>
```

#### prereqModeMin

Int used to define how many prerequisite nodes must be completed before allowing the node to be done.

```XML
	<prereqModeMin>1</prereqModeMin>
```

#### prereqsResearch
List of ResearchProjectDefs that must be completed before the node itself can be done.


```XML
	<prereqsResearch>
		<li>Brewing</li>
	</prereqsResearch>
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

Int used to define how many prerequisite researches must be completed before allowing the node to be done.

```XML
	<prereqResearchModeMin>1</prereqResearchModeMin>
```

#### prereqLevel

Int used to set the minimum level a pawn should be in a SorcerySchema to complete the node. Default value = 0; does not take effect if < 1.

```XML
	<prereqLevel>4</prereqLevel>
```

#### prereqsStats

List of NodeStatReqs that must be completed for node completion. Each NodeStatReqs is composed of a list of StatModifiers and a LearningNodeStatPrereqMode, which includes the following:
* Equal
* NotEqual
* Lesser
* LesserEqual
* Greater
* GreaterEqual

```XML
	<prereqsStats>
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
	</prereqsStats>
```

#### prereqsSkills

List of NodeSkillReqs that must be completed for node completion. Each NodeSkillReqs is composed of a list of SkillLevels (a skillDef and a int level) and a LearningNodeStatPrereqMode, which includes the following:
* Equal
* NotEqual
* Lesser
* LesserEqual
* Greater
* GreaterEqual

```XML
	<prereqsSkills>
		<li>
			<mode>GreaterEqual</mode>
			<skillReqs>
				<li><skillDef>Intellectual</skillDef><level>3</level></li>
			</skillReqs>
		</li>
	</prereqsSkills>
```

#### prereqsHediff
List of NodeHediffProps that must be completed before the node itself can be done.

```XML
	<prereqsHediff>
		<li><key>verysmort</key><value>2</value></li>
	</prereqsHediff>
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

## Example(s)
```XML
<Defs>
	
	<!-- Example 1: Logos Experimentia -->
	<ItsSorceryFramework.LearningTrackerDef ParentName = "LearningTrackerProgress">
		<learningTrackerClass>ItsSorceryFramework.LearningTracker_Progress</learningTrackerClass>
		<defName>ISFE_LearningTrackerProgress_Logos</defName>
		<label>learning progress</label>
		<bgPath>UI/LearningTracker/Logos</bgPath>
	</ItsSorceryFramework.LearningTrackerDef>
	
	<ItsSorceryFramework.LearningTrackerDef ParentName = "LearningTrackerTree">
		<learningTrackerClass>ItsSorceryFramework.LearningTracker_Tree</learningTrackerClass>
		<defName>ISFE_LearningTrackerTree_Logos</defName>
		<label>First Studies</label>
	</ItsSorceryFramework.LearningTrackerDef>
	
	<ItsSorceryFramework.LearningTrackerDef ParentName = "LearningTrackerTree">
		<learningTrackerClass>ItsSorceryFramework.LearningTracker_Tree</learningTrackerClass>
		<defName>ISFE_LearningTrackerTree_Logos_Two</defName>
		<label>Experimentation</label>
	</ItsSorceryFramework.LearningTrackerDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_LearningTrackerTree_Logos</learningTrackerDef>
		<defName>ISFE_Node_Logos_BirdBees</defName>
		<label>Birds and bees</label>
		<description>The literal basics on being smart.</description>
		
		<prereqsSkills>
			<li>
				<mode>GreaterEqual</mode>
				<skillReqs>
					<li><skillDef>Intellectual</skillDef><level>3</level></li>
				</skillReqs>
			</li>
		</prereqsSkills>
		
		<coordX>0</coordX>
		<coordY>0</coordY>
		<pointReq>1</pointReq>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_LearningTrackerTree_Logos</learningTrackerDef>
		<defName>ISFE_Node_Logos_Mediocrity</defName>
		<label>Mediocrity</label>
		<description>Becoming average is incredibly difficult, you know? You need to be better than 50% of all the people in the world, straddling the 100 IQ line.</description>
		
		<prereqs>
			<li>ISFE_Node_Logos_BirdBees</li>
		</prereqs>
		<prereqsStats>
			<li>
				<mode>LesserEqual</mode>
				<statReqs>
					<PsychicSensitivity>1.1</PsychicSensitivity>
				</statReqs>
			</li>
		</prereqsStats>
		<prereqsSkills>
			<li>
				<mode>GreaterEqual</mode>
				<skillReqs>
					<li><skillDef>Intellectual</skillDef><level>4</level></li>
				</skillReqs>
			</li>
		</prereqsSkills>
		
		<coordX>1</coordX>
		<coordY>0</coordY>
		<pointReq>1</pointReq>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_LearningTrackerTree_Logos_Two</learningTrackerDef>
		<defName>ISFE_Node_Logos_Tools</defName>
		<label>Experimental tools</label>
		<description>You need the capability to test things, and that requires you to figure out what tools you need.</description>
		
		<coordX>0</coordX>
		<coordY>0</coordY>
		<pointReq>1</pointReq>
		
		<abilityGain>
			<li>ISFE_Sorcery_Logos_Testing</li>
		</abilityGain>
		
		<hediffAdd>
			<li><hediffDef>ISFE_EnhancedIntel</hediffDef><severity>1</severity></li>
		</hediffAdd>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_LearningTrackerTree_Logos_Two</learningTrackerDef>
		<defName>ISFE_Node_Logos_Design</defName>
		<label>Experimental design</label>
		<description>Having a good experimental design allows you to determine the true effect of different factors.</description>
		
		<coordX>1</coordX>
		<coordY>0</coordY>
		<pointReq>3</pointReq>
				
		<prereqs>
			<li>ISFE_Node_Logos_Tools</li>
		</prereqs>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_LearningTrackerTree_Logos_Two</learningTrackerDef>
		<defName>ISFE_Node_Logos_Surrender</defName>
		<label>Give up</label>
		<description>It's too hard. I give up.</description>
		
		<coordX>2</coordX>
		<coordY>1</coordY>
		<pointReq>0</pointReq>
				
		<prereqs>
			<li>ISFE_Node_Logos_Design</li>
			<li>ISFE_Node_Logos_Tools</li>
		</prereqs>
		<prereqMode>Min</prereqMode>
		<prereqModeMin>1</prereqModeMin>
		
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
		<learningTrackerDef>ISFE_LearningTrackerTree_Logos_Two</learningTrackerDef>
		<defName>ISFE_Node_Logos_Refinement</defName>
		<label>Experimental refinement</label>
		<description>Make sure to develop proper controls.</description>
		
		<coordX>2</coordX>
		<coordY>0</coordY>
		<pointReq>2</pointReq>
				
		<prereqs>
			<li>ISFE_Node_Logos_Design</li>
		</prereqs>
		<exclusiveNodes>
			<li>ISFE_Node_Logos_Surrender</li>
		</exclusiveNodes>
		
		<hediffAdjust>
			<li><hediffDef>ISFE_EnhancedIntel</hediffDef><severity>3</severity></li>
		</hediffAdjust>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_LearningTrackerTree_Logos_Two</learningTrackerDef>
		<defName>ISFE_Node_Logos_Collection</defName>
		<label>Data collection</label>
		<description>Good data collection now saves a lot of heartache later.</description>
		
		<coordX>3</coordX>
		<coordY>0</coordY>
		<pointReq>2</pointReq>
				
		<prereqs>
			<li>ISFE_Node_Logos_Refinement</li>
		</prereqs>
		
		<hediffAdjust>
			<li><hediffDef>ISFE_EnhancedIntel</hediffDef><severity>3</severity></li>
		</hediffAdjust>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_LearningTrackerTree_Logos_Two</learningTrackerDef>
		<defName>ISFE_Node_Logos_Conclusion</defName>
		<label>Research conclusion</label>
		<description>A through analysis allows the next bit of research to reach new heights.</description>
		
		<coordX>4</coordX>
		<coordY>0</coordY>
		<pointReq>2</pointReq>
				
		<prereqs>
			<li>ISFE_Node_Logos_Collection</li>
		</prereqs>
		
		<hediffAdjust>
			<li><hediffDef>ISFE_EnhancedIntel</hediffDef><severity>3</severity></li>
		</hediffAdjust>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<!-- Example 2: Coomsumerism -->
	<ItsSorceryFramework.LearningTrackerDef ParentName = "LearningTrackerProgress">
		<learningTrackerClass>ItsSorceryFramework.LearningTracker_Progress</learningTrackerClass>
		<defName>ISFE_LearningTrackerProgress_Coomsumerism</defName>
		<label>Coomer Stats</label>
		<bgPath>UI/LearningTracker/CoomerMeme</bgPath>
	</ItsSorceryFramework.LearningTrackerDef>
	
	<ItsSorceryFramework.LearningTrackerDef ParentName = "LearningTrackerTree">
		<learningTrackerClass>ItsSorceryFramework.LearningTracker_Tree</learningTrackerClass>
		<defName>ISFE_LearningTrackerTree_Coomsumerism_CoomerBasics</defName>
		<label>Coomer Basics</label>
	</ItsSorceryFramework.LearningTrackerDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_LearningTrackerTree_Coomsumerism_CoomerBasics</learningTrackerDef>
		<defName>ISFE_Node_Coomsumerism_SeedFound</defName>
		<label>Seed foundation</label>
		<description>A crash course on the miracle of life, and how you can bring it about.</description>
		
		<coordX>0</coordX>
		<coordY>0</coordY>
		<pointReq>1</pointReq>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_LearningTrackerTree_Coomsumerism_CoomerBasics</learningTrackerDef>
		<defName>ISFE_Node_Coomsumerism_SeedPlanting</defName>
		<label>Seeding techniques</label>
		<description>A study on how to plant seeds deep into fertile soil, providing the best methods for fertilization for only $19.99 per month (additional conditions may apply).</description>
		
		<coordX>1</coordX>
		<coordY>0</coordY>
		<pointReq>1</pointReq>
		
		<prereqs>
			<li>ISFE_Node_Coomsumerism_SeedFound</li>
		</prereqs>
		
		<abilityGain>
			<li>ISFE_Sorcery_Coomsumerism_Pleasure</li>
		</abilityGain>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_LearningTrackerTree_Coomsumerism_CoomerBasics</learningTrackerDef>
		<defName>ISFE_Node_Coomsumerism_SeedGerm</defName>
		<label>Seed germination</label>
		<description>A course on the tools of the trade needed to nurture the best possible seedling possible, including a catalog where you can learn to find a good bargain for sowing seeds.</description>
		
		<coordX>2</coordX>
		<coordY>0</coordY>
		<pointReq>1</pointReq>
		
		<prereqs>
			<li>ISFE_Node_Coomsumerism_SeedPlanting</li>
		</prereqs>
		<prereqLevel>4</prereqLevel>
		
		<statOffsets>
			<NegotiationAbility>0.05</NegotiationAbility>
		</statOffsets>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_LearningTrackerTree_Coomsumerism_CoomerBasics</learningTrackerDef>
		<defName>ISFE_Node_Coomsumerism_SeedPurchase</defName>
		<label>Seed-o-coomics</label>
		<description>The advanced course on learning how the seeding market works, allowing you to retire early to a life of pleasure.</description>
		
		<coordX>3</coordX>
		<coordY>0</coordY>
		<pointReq>2</pointReq>
		
		<prereqs>
			<li>ISFE_Node_Coomsumerism_SeedGerm</li>
		</prereqs>
		
		<statOffsets>
			<NegotiationAbility>0.1</NegotiationAbility>
		</statOffsets>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_LearningTrackerTree_Coomsumerism_CoomerBasics</learningTrackerDef>
		<defName>ISFE_Node_Coomsumerism_PartyCondition</defName>
		<label>Party conditioning</label>
		<description>Training meant to provide the endurance required to work long and hard, through exccessive consumption. This includes learning how to waste conditioner on yourself, for a soft touch from even the hardest body parts.</description>
		
		<coordX>3</coordX>
		<coordY>1</coordY>
		<pointReq>2</pointReq>
		
		<prereqs>
			<li>ISFE_Node_Coomsumerism_SeedGerm</li>
		</prereqs>
		<prereqsResearch>
			<li>Brewing</li>
		</prereqsResearch>
		<prereqsStats>
			<li>
				<mode>Greater</mode>
				<statReqs>
					<MoveSpeed>3</MoveSpeed>
				</statReqs>
			</li>
		</prereqsStats>
		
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
		<learningTrackerDef>ISFE_LearningTrackerTree_Coomsumerism_CoomerBasics</learningTrackerDef>
		<defName>ISFE_Node_Coomsumerism_OiledMuscles</defName>
		<label>Oiled muscles</label>
		<description>Training meant to provide increase strength and resilience. Nothing says beauty like a glistening body in the sun on a nice beach.</description>
		
		<coordX>3</coordX>
		<coordY>2</coordY>
		<pointReq>2</pointReq>
		
		<prereqs>
			<li>ISFE_Node_Coomsumerism_SeedGerm</li>
		</prereqs>
		<exclusiveNodes>
			<li>ISFE_Node_Coomsumerism_PartyCondition</li>
		</exclusiveNodes>
		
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
		<learningTrackerDef>ISFE_LearningTrackerTree_Coomsumerism_CoomerBasics</learningTrackerDef>
		<defName>ISFE_Node_Coomsumerism_ExpandedDesires</defName>
		<label>Desire expanded</label>
		<description>Training meant to aid a practitioner with reflecting and refining their desires, while making him or her more desirable in turn. The greatest beauty only comes when a goal is aligned with a will.</description>
		
		<coordX>3</coordX>
		<coordY>3</coordY>
		<pointReq>2</pointReq>
		
		<prereqs>
			<li>ISFE_Node_Coomsumerism_SeedGerm</li>
		</prereqs>
		<prereqsResearch>
			<li>PsychiteRefining</li>
		</prereqsResearch>
		<exclusiveNodes> <!-- you only need one of the two exclusive nodes to include this -->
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
	
	
	<!-- Example 3: Sin Exorcism -->
	<ItsSorceryFramework.LearningTrackerDef ParentName = "LearningTrackerProgress">
		<learningTrackerClass>ItsSorceryFramework.LearningTracker_Progress</learningTrackerClass>
		<defName>ISFE_LearningTrackerProgress_Sin</defName>
		<label>sin summary</label>
		<bgPath>UI/LearningTracker/SinExorcism</bgPath>
	</ItsSorceryFramework.LearningTrackerDef>
	
	<ItsSorceryFramework.LearningTrackerDef ParentName = "LearningTrackerTree">
		<learningTrackerClass>ItsSorceryFramework.LearningTracker_Tree</learningTrackerClass>
		<defName>ISFE_LearningTrackerTree_Sin</defName>
		<label>1st Book of Sin</label>
	</ItsSorceryFramework.LearningTrackerDef>
	
	<ItsSorceryFramework.LearningTreeNodeDef ParentName = "LearningTreeNodeBase">
		<learningTrackerDef>ISFE_LearningTrackerTree_Sin</learningTrackerDef>
		<defName>ISFE_Node_Sin_Initiation</defName>
		<label>Initiation</label>
		<description>Gain the power to fight evil spirits.</description>
		
		<coordX>0</coordX>
		<coordY>0</coordY>
		<pointReq>0</pointReq>
		
		<abilityGain>
			<li>ISFE_SinExorcism_SinTransfer</li>
		</abilityGain>
	</ItsSorceryFramework.LearningTreeNodeDef>
	
</Defs>
```