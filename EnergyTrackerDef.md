## Summary
The **EnergyTrackerDef** is used to define how abilities "cost" something to cast. To aid in this, there are a variety of fields used. Below is a quick summary of all the fields- the most relevant fields for each type of **EnergyTracker** will be outlined in their specific classes.

## Fields
### General
#### energyTrackerClass
Used to define the type of **EnergyTracker** the **EnergyTrackerDef** will create. There are seven base classes (see below), but a custom **EnergyTracker** class can also be used.

<div align="center">

| RPG | RPGTurnBased | Inverted | InvertedTurnBased | Vancian | VancianLifetime | Consumable |
| --- | --- | --- | --- | --- | --- | --- |
</div>

#### energyLabelKey

A translation key that will be used to correctly display the "energy" used by the system in the ITab and info button.

#### energyDescKey

A translation key that will be used to correctly display the description of the energy used by the system in the info button.

#### energyUnitStatDef

The statDef that defines the "energy" used by the **EnergyTracker**. 

When an ability is cast, the magic system will check if its statBases contains the energyUnitStatDef. If it does, the "energy" will be changed accordingly.

#### energyMaxStatDef
StatDef that defines the maximum energy a pawn can normally have to cast spells.

#### energyMinStatDef
StatDef that defines the minimum possible energy a pawn can have. 

If this is below 0, it creates an additional zone where pawns can overuse energy.

#### energyOverMaxStatDef
StatDef that defines the absolute maximum possible energy a pawn can have. 

If the value of this statDef is above that of the energyMaxStatDef, it creates an additional zone where pawns can overload on energy.

#### energyRecoveryStatDef

StatDef that defines the rate at which a pawn regains/loses energy per second.

#### energyCostFactorStatDef

StatDef whose value is multiplied with the "energy cost" of an ability to get the final "energy cost", as defined by the presence of energyUnitStatDef in a **SorceryDef**.

#### overBarRecoveryFactor
If the current "energy" level is above the maximum value (only possible if energyOverMaxStatDef > energyMaxStatDef), energyRecoveryStatDef is multiplied by this value.

#### underBarRecoveryFactor
If the current "energy" level is below 0 (only possible if energyMinStatDef< 0), energyRecoveryStatDef is multiplied by this value.

#### sideEffect
HediffDef that defines what happens to the caster if they either goe in a overload or overuse state (above energyMaxStatDef or below 0).

#### disableReasonKey
Translated key used to explain to players why they can't cast a **Sorcery**, if it is because of the **EnergyTracker**.


### Turn-Based Specific
* turnInfoKey
* turnInfoDescKey
* turnTicks

### Refresh Specific
* refreshNotifKey
* refreshInfoKey
* refreshInfoDescKey
* refreshTicks

### Vancian Specific
#### castFactorStatDef
* energyMaxCastStatDef
* castCountKey

### Consumable Specific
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
Example: List of consumable items from Coomsumerism.
