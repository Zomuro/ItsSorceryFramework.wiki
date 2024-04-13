## Summary
This EnergyTrackerCompProperties handles energy changes as a result of killing a pawn.

The change in energy is defined by a base amount multiplied by a StatDef's value.

## Fields
#### scalingStatDef
StatDef whose value multiplies the damage amount to give energy gain or loss. 

If left empty, it defaults to ISF_ScalingStat.

```XML
	<StatDef>
		<defName>ISF_ScalingStat</defName>
		<label>energy scaling factor</label>
		<description>A multiplier on the energy change from various EnergyTrackerComps.</description>
		<category>BasicsPawn</category>
		<defaultBaseValue>0.5</defaultBaseValue>
		<toStringStyle>PercentZero</toStringStyle>
		<showOnAnimals>false</showOnAnimals>
		<alwaysHide>false</alwaysHide>
		<minValue>0</minValue>
		<displayPriorityInCategory>3492</displayPriorityInCategory>
		<scenarioRandomizable>true</scenarioRandomizable>
	</StatDef>
```

#### damageDefs 
A list of DamageDefs. When null or empty, all damage types give energy; wWhen populated with DamageDefs, only damage with a types within the list give energy.

By default, this list is empty.

#### baseEnergy
The base amount of energy given per kill. By default this is equal to 0.

## Example(s)
```XML
			<li Class = "ItsSorceryFramework.EnergyTrackerCompProperties_OnKill">
				<compClass>ItsSorceryFramework.EnergyTrackerComp_OnKill</compClass>
				<scalingStatDef>ISF_ScalingStat</scalingStatDef>
				<baseEnergy>20</baseEnergy>
				<damageDefs>
					<li>Bullet</li>
					<li>Arrow</li>
				</damageDefs>
			</li>
```