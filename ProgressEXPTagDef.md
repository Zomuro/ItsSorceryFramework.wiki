## Summary

**ProgressEXPTagDefs** allow the player to define how the **ProgressTracker** gains experience. Modders can put in a wide variety of these defs to cover a variety of scenarios, from only gaining experience by killing to gaining EXP from tomes of knowledge.

## General
#### workerClass
Used to set the type of **ProgressEXPWorker** the def defines. Below are the base worker classes.

<div align="center">

| CastEnergyCost | DuringJob | OnDamage | OnDamaged | OnKill | OnSkillEXP | Passive | UseItem |
| --- | --- | --- | --- | --- | --- | --- | --- |
</div>

#### expFactor
Float multiplying a value to get the final experience gained. By default this value is 1.
```XML
<expFactor>0.3</expFactor>
```

#### fixedEXP
Float providing a fixed experience value. By default this value is 0.
```XML
<fixedEXP>1</fixedEXP>
```

#### jobSets
List of **EXPJobSets**, which in turn are defined by a string label and a list of JobDefs.
```XML
<jobSets>
	<li>
		<label>Hauling</label>
		<jobDefs>
			<li>HaulToCell</li>
			<li>HaulToContainer</li>
		</jobDefs>
	</li>
</jobSets>
```

#### damageDefs
List of DamageDefs that certain classes use to determine experience gain.
```XML
<damageDefs>
	<li>Cut</li>
	<li>Blunt</li>
	<li>ArrowHighVelocity</li>
</damageDefs>
```

#### skillDefs
List of SkillDefs used by certain worker classes to determine experience gain.

```XML
<skillDefs>
	<li>Melee</li>
	<li>Shooting</li>
</skillDefs>
```

#### expItems
List of **EXPConsumableItems**, "consumable" items that provide experience. These items are in turn defined by:

* **thingDef**, for whichever item gives EXP.
* **exp**, how much EXP is given upon using the item.
* **expFactorStat**, a StatDef whose value multiplies the EXP gained. By default, it is null; if null, exp is multiplied by 1.
* **gainEXPTransKey**, a translated key used in the FloatMenu. By default this key is "ISF_UseEXPItem".

```XML
<expItems>
	<li>
		<thingDef>Milk</thingDef>
		<exp>50</exp>
		<expFactorStat>MoveSpeed</expFactorStat>
	</li>
</expItems>
```

## Example(s)
```XML
<Defs>
	<!-- Example 1 - Logos Experimentia --> 
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_CastEnergyCost">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_CastEnergyCost</workerClass>
		<defName>ISFE_Logos_EXPTag_CastEnergyCost</defName>
		<expFactor>1</expFactor>
	</ItsSorceryFramework.ProgressEXPTagDef>
	
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_OnDamage">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_OnDamage</workerClass>
		<defName>ISFE_Logos_EXPTag_OnDamage</defName>
		<expFactor>1</expFactor>
		<damageDefs>
			<li>Cut</li>
			<li>Blunt</li>
			<li>ArrowHighVelocity</li>
		</damageDefs>
	</ItsSorceryFramework.ProgressEXPTagDef>
	
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_OnDamaged">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_OnDamaged</workerClass>
		<defName>ISFE_Logos_EXPTag_OnDamaged</defName>
		<expFactor>1</expFactor>
	</ItsSorceryFramework.ProgressEXPTagDef>
	
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_OnSkillEXP">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_OnSkillEXP</workerClass>
		<defName>ISFE_Logos_EXPTag_OnSkillEXP</defName>
		<expFactor>0.3</expFactor>
		<skillDefs>
			<li>Melee</li>
			<li>Shooting</li>
		</skillDefs>
	</ItsSorceryFramework.ProgressEXPTagDef>
	
	<!-- Example 2 - Coomsumerism -->
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_OnDamage">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_OnDamage</workerClass>
		<defName>ISFE_Coomsumerism_EXPTag_OnDamage</defName>
		<expFactor>1</expFactor>
		<damageDefs>
			<li>Blunt</li>
		</damageDefs>
	</ItsSorceryFramework.ProgressEXPTagDef>
	
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_OnDamaged">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_OnDamaged</workerClass>
		<defName>ISFE_Coomsumerism_EXPTag_OnDamaged</defName>
		<expFactor>1</expFactor>
	</ItsSorceryFramework.ProgressEXPTagDef>
	
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_Passive">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_Passive</workerClass>
		<defName>ISFE_Coomsumerism_EXPTag_Passive</defName>
		<fixedEXP>1</fixedEXP>
	</ItsSorceryFramework.ProgressEXPTagDef>
	
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_UseItem">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_UseItem</workerClass>
		<defName>ISFE_Coomsumerism_EXPTag_UseItem</defName>
		<expFactor>1</expFactor>
		<expItems>
			<li>
				<thingDef>Milk</thingDef>
				<exp>50</exp>
				<expFactorStat>MoveSpeed</expFactorStat>
			</li>
		</expItems>
	</ItsSorceryFramework.ProgressEXPTagDef>
	
	<!-- Example 3 - Sin Exorcism -->
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_DuringJob">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_DuringJob</workerClass>
		<defName>ISFE_Sin_EXPTag_DuringJob</defName>
		<fixedEXP>5</fixedEXP>
		<jobSets>
			<li>
				<label>Hauling</label>
				<jobDefs>
					<li>HaulToCell</li>
					<li>HaulToContainer</li>
				</jobDefs>
			</li>
		</jobSets>
	</ItsSorceryFramework.ProgressEXPTagDef>
	
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_OnKill">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_OnKill</workerClass>
		<defName>ISFE_Sin_EXPTag_OnKill</defName>
		<fixedEXP>100</fixedEXP>
		<damageDefs>
			<li>Cut</li>
			<li>Blunt</li>
			<li>ArrowHighVelocity</li>
		</damageDefs>
	</ItsSorceryFramework.ProgressEXPTagDef>
	
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_UseItem">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_UseItem</workerClass>
		<defName>ISFE_Sin_EXPTag_UseItem</defName>
		<expFactor>1</expFactor>
		<expItems>
			<li>
				<thingDef>Gold</thingDef>
				<exp>10</exp>
				<expFactorStat/>
			</li>
		</expItems>
	</ItsSorceryFramework.ProgressEXPTagDef>
</Defs>
```

