## Summary
This EnergyTrackerCompProperties handles energy changes as a result of dealing or recieving damage. 

The change in energy is defined by the damage amount multiplied by a StatDef's value.

## Fields
#### compClass 
EnergyTrackerComp class. 

If recieving energy when dealing damage, set to EnergyTrackerComp_OnDamage. For receiving damage, set to EnergyTrackerComp_OnDamaged.

```XML
<compClass>ItsSorceryFramework.EnergyTrackerComp_OnDamage</compClass>

<compClass>ItsSorceryFramework.EnergyTrackerComp_OnDamaged</compClass>
```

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

## Example(s)
```XML
			<li Class = "ItsSorceryFramework.EnergyTrackerCompProperties_DamageBase">
				<compClass>ItsSorceryFramework.EnergyTrackerComp_OnDamage</compClass>
				<scalingStatDef>ISF_ScalingStat</scalingStatDef>
				<damageDefs>
					<li>Bullet</li>
					<li>Arrow</li>
				</damageDefs>
			</li>
			<li Class = "ItsSorceryFramework.EnergyTrackerCompProperties_DamageBase">
				<compClass>ItsSorceryFramework.EnergyTrackerComp_OnDamaged</compClass>
				<scalingStatDef>ISF_ScalingStat</scalingStatDef>
				<damageDefs>
					<li>Bullet</li>
					<li>Arrow</li>
				</damageDefs>
			</li>
```