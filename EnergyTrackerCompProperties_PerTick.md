## Summary
This EnergyTrackerCompProperties handles energy changes over time. The gain over time is defined by a StatDef, and can be further modified when in an overcharge of deficit zone.

## Fields
#### energyRecoveryStatDef
StatDef whose value is used to define the energy regain/loss over time. 

If left empty, it defaults to ISF_EnergyRecovery.

```XML
	<StatDef>
		<defName>ISF_EnergyRecovery</defName>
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
			<li>ISF_EnergyCostFactor</li>
		</statFactors>
	</StatDef>
```

### overchargeRecoveryFactor 
Float multiplier on the energy recovery rate when the current energy is in an overcharge zone. 

By default, this is equal to -0.5.

```XML
<overchargeRecoveryFactor>-0.5</overchargeRecoveryFactor>
```

### deficitRecoveryFactor 
Float multiplier on the energy recovery rate when the current energy is in adeficit zone. 

By default, this is equal to 0.5.

```XML
<deficitRecoveryFactor>0.5</deficitRecoveryFactor>
```

## Example(s)
```XML
			<li Class = "ItsSorceryFramework.EnergyTrackerCompProperties_PerTick">
				<energyRecoveryStatDef>ISF_EnergyRecovery</energyRecoveryStatDef>
				<overchargeRecoveryFactor>-0.5</overchargeRecoveryFactor>
				<deficitRecoveryFactor>0.5</deficitRecoveryFactor>
			</li>
```