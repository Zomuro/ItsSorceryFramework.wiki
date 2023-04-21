## Summary
The **EnergyTrackerDef** is used to define how abilities "cost" something to cast. To aid in this, there are a variety of fields used. Below is a quick summary of all the fields- the most relevant fields for each type of **EnergyTracker** will be outlined in their specific classes.

## General
#### energyTrackerClass
Used to define the type of **EnergyTracker** the **EnergyTrackerDef** will create. There are seven base classes (see below), but a custom **EnergyTracker** class can also be used.

<div align="center">

| RPG | RPGTurnBased | Inverted | InvertedTurnBased | Vancian | VancianLifetime | Consumable |
| --- | --- | --- | --- | --- | --- | --- |
</div>

#### energyLabelKey

A translation key that will be used to correctly display the "energy" used by the system in the ITab and info button.

By default, the key is "ISF_EnergyTrackerUnitLabel".

```XML
<ISF_EnergyTrackerUnitLabel>energy</ISF_EnergyTrackerUnitLabel>
```

#### energyDescKey

A translation key that will be used to correctly display the description of the energy used by the system in the info button.

By default, the key is "ISF_EnergyStatDesc".

```XML
<ISF_EnergyStatDesc>The resource that pawns require to cast sorceries, upon which it is depleted (or in rare cases, gained).</ISF_EnergyStatDesc>
```

#### energyUnitStatDef

The statDef that defines the "energy" used by the **EnergyTracker**. 

When an ability is cast, the magic system will check if its statBases contains the energyUnitStatDef. If it does, the "energy" will be changed accordingly.

For most energyTrackerDefs, the default energyUnitStatDef is Sorcery_EnergyCost.

```XML
	<StatDef>
		<defName>Sorcery_EnergyCost</defName>
		<label>energy cost</label>
		<category>Sorcery_ISF</category>
		<description>The amount of energy a technique requires to cast.</description>
		<defaultBaseValue>10</defaultBaseValue>
		<showIfUndefined>false</showIfUndefined>
		<displayPriorityInCategory>1</displayPriorityInCategory>
	</StatDef>
```

#### energyMaxStatDef
StatDef that defines the maximum energy a pawn can normally have to cast spells.

By default the energyMaxStatDef is MaxEnergy_ItsSorcery.

```XML
	<StatDef>
		<defName>MaxEnergy_ItsSorcery</defName>
		<label>maximum energy</label>
		<description>The maximum energy normally availible to a pawn.</description>
		<category>BasicsPawn</category>
		<defaultBaseValue>50</defaultBaseValue>
		<minValue>0</minValue>
		<toStringStyle>FloatTwo</toStringStyle>
		<showOnAnimals>false</showOnAnimals>
		<alwaysHide>true</alwaysHide>
		<displayPriorityInCategory>3499</displayPriorityInCategory>
		<scenarioRandomizable>true</scenarioRandomizable>
		<statFactors>
			<li>EnergyFactor_ItsSorcery</li>
		</statFactors>
	</StatDef>
```

#### energyMinStatDef
StatDef that defines the minimum possible energy a pawn can have. 

For the RPG and RPGTurnBased classes, if this is below 0, it creates an additional zone where pawns can overuse energy.

By default the energyMinStatDef is MinEnergy_ItsSorcery.

```XML
	<StatDef>
		<defName>MinEnergy_ItsSorcery</defName>
		<label>minimum energy</label>
		<description>The minimum energy a pawn can have.</description>
		<category>BasicsPawn</category>
		<maxValue>0</maxValue>
		<defaultBaseValue>-50</defaultBaseValue>
		<toStringStyle>FloatTwo</toStringStyle>
		<showOnAnimals>false</showOnAnimals>
		<alwaysHide>true</alwaysHide>
		<displayPriorityInCategory>3498</displayPriorityInCategory>
		<scenarioRandomizable>true</scenarioRandomizable>
		<statFactors>
			<li>EnergyFactor_ItsSorcery</li>
		</statFactors>
	</StatDef>
```

#### energyOverMaxStatDef
StatDef that defines the absolute maximum possible energy a pawn can have. 

For the Inverted and InvertedTurnBased classes, if the value of this statDef is above that of the energyMaxStatDef, it creates an additional zone where pawns can overload on energy.

By default the energyOverMaxStatDef is OverMaxEnergy_ItsSorcery.

```XML
	<StatDef>
		<defName>OverMaxEnergy_ItsSorcery</defName>
		<label>overmax energy</label>
		<description>The absolute maximum amount of energy availible to a pawn.</description>
		<category>BasicsPawn</category>
		<minValue>0</minValue>
		<defaultBaseValue>100</defaultBaseValue>
		<toStringStyle>FloatTwo</toStringStyle>
		<showOnAnimals>false</showOnAnimals>
		<alwaysHide>true</alwaysHide>
		<displayPriorityInCategory>3497</displayPriorityInCategory>
		<scenarioRandomizable>true</scenarioRandomizable>
		<statFactors>
			<li>EnergyFactor_ItsSorcery</li>
		</statFactors>
	</StatDef>
```

#### energyRecoveryStatDef

StatDef that defines the rate at which a pawn regains/loses energy per second.

By default the energyRecoveryStatDef is EnergyRecovery_ItsSorcery.

```XML
	<StatDef>
		<defName>EnergyRecovery_ItsSorcery</defName>
		<label>energy recovery rate</label>
		<description>The rate at which a pawn recovers energy per second.</description>
		<category>BasicsPawn</category>
		<defaultBaseValue>5</defaultBaseValue>
		<toStringStyle>FloatTwo</toStringStyle>
		<showOnAnimals>false</showOnAnimals>
		<alwaysHide>true</alwaysHide>
		<displayPriorityInCategory>3496</displayPriorityInCategory>
		<scenarioRandomizable>true</scenarioRandomizable>
		<statFactors>
			<li>EnergyFactor_ItsSorcery</li>
		</statFactors>
	</StatDef>
```

#### energyCostFactorStatDef

StatDef whose value is multiplied with the "energy cost" of an ability to get the final "energy cost", as defined by the presence of energyUnitStatDef in a **SorceryDef**.

By default the energyCostFactorStatDef is EnergyCostFactor_ItsSorcery.

```XML
	<StatDef>
		<defName>EnergyCostFactor_ItsSorcery</defName>
		<label>energy cost factor</label>
		<description>A multiplier on energy cost when using sorceries.</description>
		<category>BasicsPawn</category>
		<defaultBaseValue>1</defaultBaseValue>
		<toStringStyle>PercentZero</toStringStyle>
		<showOnAnimals>false</showOnAnimals>
		<alwaysHide>true</alwaysHide>
		<minValue>0</minValue>
		<displayPriorityInCategory>3494</displayPriorityInCategory>
		<scenarioRandomizable>true</scenarioRandomizable>
	</StatDef>
```

#### overBarRecoveryFactor
If the current "energy" level is above the maximum value (only possible if energyOverMaxStatDef > energyMaxStatDef), energyRecoveryStatDef is multiplied by this value.

By default, overBarRecoveryFactor is 1.

#### underBarRecoveryFactor
If the current "energy" level is below 0 (only possible if energyMinStatDef< 0), energyRecoveryStatDef is multiplied by this value.

By default, underBarRecoveryFactor is 1.

#### sideEffect
HediffDef that defines what happens to the caster if they either goe in a overload or overuse state (above energyMaxStatDef or below 0).

By default, there is no side effect.

#### disableReasonKey
Translated key used to explain to players why they can't cast a **Sorcery**, if it is because of the **EnergyTracker**.

By default, the key default depends on the **EnergyTracker** class.

```XML
<ISF_CommandDisableReasonBase>{0} does not possess enough energy to cast this.</ISF_CommandDisableReasonBase>
<ISF_CommandDisableReasonInvert>{0} will start overloading to cast this.</ISF_CommandDisableReasonInvert>
<ISF_CommandDisableReasonVancian>{0} has no more casts of this.</ISF_CommandDisableReasonVancian>

```

## Turn-Based Specific
#### turnInfoKey
Translation key used in the **EnergyTracker's** info button. Contextualizes turnTicks lorewise.

By default, the key is "ISF_EnergyTrackerTurnInfo".

```XML
<ISF_EnergyTrackerTurnInfo>Turn time (secs)</ISF_EnergyTrackerTurnInfo>
```

#### turnInfoDescKey
Translation key used in the **EnergyTracker's** info button. A description that contextualizes turnTicks lorewise.

By default, the key is "ISF_EnergyTrackerTurnInfoDesc".

```XML
<ISF_EnergyTrackerTurnInfoDesc>The amount of time a "turn" (the period of time between automatic game pauses when the pawn is drafted) takes in seconds.</ISF_EnergyTrackerTurnInfoDesc>
```

#### turnTicks
The amount of time (in ticks) a turn takes. Used in RPGTurnBased and InvertedTurnBased.

By default, turnTicks is 60.

```XML
<turnTicks>180</turnTicks>
```

## Vancian Specific
#### refreshNotifKey
Translation key used in the ITab to show when casts are refreshed.

By default, the key is "ISF_EnergyTrackerVancianRefresh".

```XML
<ISF_EnergyTrackerVancianRefresh>Refresh casts in: {0}</ISF_EnergyTrackerVancianRefresh>
```

#### refreshInfoKey
Translation key used in the **EnergyTracker's** info button. A label that contextualizes refreshTicks lorewise.

By default, the key is "ISF_EnergyTrackerRefreshInfo".

```XML
<ISF_EnergyTrackerRefreshInfo>Refresh time (secs)</ISF_EnergyTrackerRefreshInfo>
```

#### refreshInfoDescKey
Translation key used in the **EnergyTracker's** info button. A description that contextualizes refreshTicks lorewise.

By default, the key is "ISF_EnergyTrackerRefreshInfoDesc".

```XML
<ISF_EnergyTrackerRefreshInfoDesc>The amount of time it takes a sorcery schema to refresh various values, often discrete casts, in seconds.</ISF_EnergyTrackerRefreshInfoDesc>
```

#### refreshTicks
The amount of time (in ticks) it takes to refresh an **EnergyTracker**. Used in Vancian and VancianLifetime.

By default, refreshTicks is 60000.

```XML
<refreshTicks>1500</refreshTicks>
```

#### castFactorStatDef
StatDef multiplied with a "cast" price intended for Vancian sorceries.


#### energyMaxCastStatDef
StatDef used to define the maximum number of times a **Sorcery** can be cast in a Vancian system.

#### castCountKey
Translation key used in the ITab to show how many total casts left in an VancianLifetime system.

By default, the key is "ISF_EnergyTrackerVancianCastsLeft".

```XML
<ISF_EnergyTrackerVancianCastsLeft>Casts left: {0}/{1}</ISF_EnergyTrackerVancianCastsLeft>
```

## Consumable Specific
#### consumables 
A list of ThingDefs and their corresponding energy value, defining which items can be consumed and how much energy they give.

```XML
<consumables>
	<li>
		<thingDef>Milk</thingDef>
		<energy>5.0</energy>
	</li>
	<li>
		<thingDef>Chocolate</thingDef>
		<energy>10.0</energy>
	</li>
</consumables>
```