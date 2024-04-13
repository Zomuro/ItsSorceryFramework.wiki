## Summary
This EnergyTrackerCompProperties handles energy changes as a result of using or "consuming" items. 

The energy change is defined by the item itself.

## Fields
#### consumables
A list of items with an associated energy value. Adding items to this list will add a option to these items when right-clicked.

This is empty by default.

## Example(s)
```XML
			<li Class = "ItsSorceryFramework.EnergyTrackerCompProperties_OnConsume">
				<consumables>
					<li><thingDef>Milk</thingDef><energy>5</energy></li>
					<li><thingDef>Chocolate</thingDef><energy>10</energy></li>
				</consumables>
			</li>
```