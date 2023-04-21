## Summary
The **EnergyTrackerDef** is used to define how abilities "cost" something to cast. To aid in this, there are a variety of fields used. Below is a quick summary of all the fields- the most relevant fields for each type of **EnergyTracker** will be outlined in their specific classes.

### General
#### energyTrackerClass
Used to define the type of **EnergyTracker** the **EnergyTrackerDef** will create. The framework provides seven classes, but it can be replaced with a custom **EnergyTracker** class.
* RPG
* RPGTurnBased
* Inverted
* InvertedTurnBased
* Vancian
* VancianLifetime
* Consumable

#### energyLabelKey

A translation key that will be used to correctly display the "energy" used by the system in the ITab and info button.

#### energyDescKey

A translation key that will be used to correctly display the description of the energy used by the system in the info button.

#### energyUnitStatDef

The statDef that defines the "energy" used by the **EnergyTracker**. 

When an ability is casted, the magic system will check if its statBases contains the energyUnitStatDef. If it does, the "energy" will be changed accordingly.


* energyMaxStatDef
* energyMinStatDef
* energyOverMaxStatDef
* energyRecoveryStatDef
* energyCostFactorStatDef
* castFactorStatDef
* overBarRecoveryFactor
* underBarRecoveryFactor
* sideEffect
* disableReasonKey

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
* energyMaxCastStatDef
* castCountKey

### Consumable Specific
* consumables

## Fields