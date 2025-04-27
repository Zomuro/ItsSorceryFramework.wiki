## Summary
This EnergyTrackerCompProperties handles energy changes as a result of social interactions.

The change in energy is defined by a base amount multiplied by a StatDef's value.

## Fields
#### scalingStatDef
StatDef whose value multiplies the base energy amount to give energy gain or loss. 

If left empty, it defaults to ISF_ScalingStat.

#### interactionDefs
A list of InteractionDefs. When null or empty, all interactions give energy; when populated with InteractionDefs, only interactions within the list give energy.

By default, this list is empty.

#### baseEnergy
The base amount of energy given per kill. By default this is equal to 0.

## Example(s)
```XML
			<li Class = "ItsSorceryFramework.EnergyTrackerCompProperties_OnInteraction">
				<compClass>ItsSorceryFramework.EnergyTrackerComp_OnInteraction</compClass>
				<scalingStatDef>ISF_ScalingStat</scalingStatDef>
				<baseEnergy>-50</baseEnergy>
				<interactionDefs>
					<li>Chitchat</li>
					<li>DeepTalk</li>
				</interactionDefs>
			</li>
```