<p align="center">
  <img width="512" src="https://i.imgur.com/aRHIc2U.png">
</p>

## Summary
The EnergyTrackerDef is used to define what "resource" is used to cast an ability. To aid in this, there are a variety of fields used. Below is a quick summary of all the fields.

## General
#### energyTrackerClass
Used to define the type of EnergyTracker the EnergyTrackerDef will create. By default, it is set to the base EnergyTracker class.

#### energyUnitStatDef
The StatDef that defines what "resource" is represented by the EnergyTracker. A Sorcery, in order to properly "use" the resource in this EnergyTracker, should include this StatDef in their stat bases within its XML def. 

By default, the StatDef is ISF_Sorcery_EnergyCost.
```XML
	<StatDef>
		<defName>ISF_Sorcery_EnergyCost</defName>
		<label>energy cost</label>
		<category>ISF_Sorcery</category>
		<description>The amount of energy a technique requires to cast.</description>
		<defaultBaseValue>10</defaultBaseValue>
		<showIfUndefined>false</showIfUndefined>
		<displayPriorityInCategory>1</displayPriorityInCategory>
	</StatDef>
```

#### inverse
A true or false value that determines if the EnergyTracker is inverted or not. In an inverted system, an ability that costs 25 energy will increase the current energy by 25; in a normal system, it would decrease current energy by 25.

By default, inverse is set to false.

```XML
	<inverse>false</inverse>
```

#### energyMaxStatDef
StatDef that defines the normal maximum boundary of the EnergyTracker. In a normal scenario, the energy unit does not go above this value, but can if there is an energyAbsMaxStatDef defined.

By default the energyMaxStatDef is ISF_MaxEnergy.

```XML
	<StatDef>
		<defName>ISF_MaxEnergy</defName>
		<label>maximum energy</label>
		<description>The maximum energy normally available to a pawn.</description>
		<category>BasicsPawn</category>
		<defaultBaseValue>50</defaultBaseValue>
		<minValue>0</minValue>
		<toStringStyle>FloatTwo</toStringStyle>
		<showOnAnimals>false</showOnAnimals>
		<alwaysHide>true</alwaysHide>
		<displayPriorityInCategory>3499</displayPriorityInCategory>
		<scenarioRandomizable>true</scenarioRandomizable>
		<statFactors>
			<li>ISF_EnergyCostFactor</li>
		</statFactors>
	</StatDef>
```

#### energyMinStatDef
StatDef that defines the normal minimum boundary of the EnergyTracker. In a normal scenario, the energy unit does not go below this value, but can if there is an energyAbsMinStatDef defined.

By default the energyMinStatDef is ISF_MinEnergy.

```XML
	<StatDef>
		<defName>ISF_MinEnergy</defName>
		<label>minimum energy</label>
		<description>The minimum energy a pawn can have.</description>
		<category>BasicsPawn</category>
		<defaultBaseValue>0</defaultBaseValue>
		<toStringStyle>FloatTwo</toStringStyle>
		<showOnAnimals>false</showOnAnimals>
		<alwaysHide>true</alwaysHide>
		<displayPriorityInCategory>3498</displayPriorityInCategory>
		<scenarioRandomizable>true</scenarioRandomizable>
		<statFactors>
			<li>ISF_EnergyCostFactor</li>
		</statFactors>
	</StatDef>
```

#### energyAbsMaxStatDef
StatDef that defines the absolute maximum possible boundary of the EnergyTracker. 

If the value of this statDef is above that of the energyMaxStatDef, it creates an additional energy zone. For normal systems, this becomes an overcharge zone for storing surplus energy; for inverted systems, this is a deficit zone representing an overload.

By default the energyAbsMaxStatDef is null, but the framework's example StatDef is ISF_AbsMaxEnergy. 

```XML
	<StatDef>
		<defName>ISF_AbsMaxEnergy</defName>
		<label>absolute max energy</label>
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
			<li>ISF_EnergyCostFactor</li>
		</statFactors>
	</StatDef>
```

#### energyAbsMinStatDef
StatDef that defines the absolute minimum possible boundary of the EnergyTracker. 

If the value of this statDef is below that of the energyMinStatDef, it creates an additional energy zone. For normal systems, this becomes an deficit zone for representing energy depletion; for inverted systems, this is a overcharge zone that can describe energy underutilization.

By default the energyAbsMinStatDef is null, but the framework's example StatDef is ISF_AbsMinEnergy. 

```XML
	<StatDef>
		<defName>ISF_AbsMinEnergy</defName>
		<label>absolute min energy</label>
		<description>The absolute maximum amount of energy availible to a pawn.</description>
		<category>BasicsPawn</category>
		<minValue>-100</minValue>
		<defaultBaseValue>-50</defaultBaseValue>
		<toStringStyle>FloatTwo</toStringStyle>
		<showOnAnimals>false</showOnAnimals>
		<alwaysHide>true</alwaysHide>
		<displayPriorityInCategory>3497</displayPriorityInCategory>
		<scenarioRandomizable>true</scenarioRandomizable>
		<statFactors>
			<li>ISF_EnergyCostFactor</li>
		</statFactors>
	</StatDef>
```

#### energyCostFactorStatDef

StatDef whose value is multiplied with the "energy cost" of an ability to get the final "energy cost", as defined by the presence of the energyUnitStatDef in a SorceryDef.

By default the energyCostFactorStatDef is ISF_EnergyCostFactor.

```XML
	<StatDef>
		<defName>ISF_EnergyCostFactor</defName>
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

#### sideEffect
HediffDef that defines what happens to the caster if their current energy goes into the deficit zone. This deficit zone only exists in two scenarios:
- For normal systems, when the energyAbsMinStatDef < energyMinStatDef
- For inverted systems, when the energyAbsMaxStatDef > energyMaxStatDef

By default, there is no side effect.

#### disableReasonKey
Translation key used to explain to players why they can't cast a Sorcery, if it is because of the EnergyTracker.

By default, the key depends on whether or not if the EnergyTracker is inverted.

```XML
	<ISF_CommandDisableReasonBase>{0} does not possess enough energy to cast this.</ISF_CommandDisableReasonBase>
	<ISF_CommandDisableReasonInvert>{0} will start overloading to cast this.</ISF_CommandDisableReasonInvert>
```

#### hitLimitKey 
Translation key used to notify the play when a pawn hits the energy limit.

By default, the key is ISF_MessagePastLimit.

```XML
	<ISF_MessagePastLimit>{PAWN} has exceeded {PAWN_possessive} limits.</ISF_MessagePastLimit>
```

## UI
#### emptyBarColor 
The color used for the EnergyTracker's bar's background. 

By default, the color is set to (0.03, 0.035, 0.05).

#### underBarColor 
The color used for the EnergyTracker's bar's deficit zone (below the minimum energy for normal systems, or above the max for inverted). 

By default, the color is set to (0.6, 0, 0).

#### normalBarColor 
The color used for the EnergyTracker's bar's normal zone (between the minimum and maximum energy values). 

By default, the color is set to (.518, .427, .239).

#### overBarColor 
The color used for the EnergyTracker's bar's overcharge zone (above the max energy for normal systems, or below the min for inverted). 

By default, the color is set to (0, .659, .42).

## EnergyTrackerComps
#### comps
List of EnergyTrackerCompProperties, which define how the EnergyTracker gains or loses energy. Refer to the EnergyComp section for the XML.

## Example(s)
```XML
<Defs>
	
	<!-- Example EnergyTrackers - Logos Experimentia -->
	<ItsSorceryFramework.EnergyTrackerDef ParentName = "ISF_EnergyTrackerBase">
		<energyTrackerClass>ItsSorceryFramework.EnergyTracker</energyTrackerClass>
		<defName>ISFE_Logos_Brainpower</defName>
		<label>brainpower</label>
		
		<energyUnitStatDef>ISFE_Brainpower</energyUnitStatDef>
		<energyMaxStatDef>ISF_MaxEnergy</energyMaxStatDef>
		<energyMinStatDef>ISF_MinEnergy</energyMinStatDef>
		<energyAbsMaxStatDef>ISF_AbsMaxEnergy</energyAbsMaxStatDef>
		<energyAbsMinStatDef>ISF_AbsMinEnergy</energyAbsMinStatDef>
		<disableReasonKey>ISFE_DisableReason_Logos_Brainpower</disableReasonKey>
		
		<sideEffect>ISFE_Logos_MentalStrain</sideEffect>
		<hitLimitKey>ISFE_Logos_Brainpower_Message_HitLimit</hitLimitKey>
		
		<comps>
			<li Class = "ItsSorceryFramework.EnergyTrackerCompProperties_PerTick">
				<energyRecoveryStatDef>ISF_EnergyRecovery</energyRecoveryStatDef>
				<overchargeRecoveryFactor>-0.5</overchargeRecoveryFactor>
				<deficitRecoveryFactor>0.5</deficitRecoveryFactor>
			</li>
			<li Class = "ItsSorceryFramework.EnergyTrackerCompProperties_OnConsume">
				<consumables>
					<li><thingDef>Milk</thingDef><energy>5</energy></li>
					<li><thingDef>Chocolate</thingDef><energy>10</energy></li>
				</consumables>
			</li>
		</comps>
	</ItsSorceryFramework.EnergyTrackerDef>
	
	<ItsSorceryFramework.EnergyTrackerDef ParentName = "ISF_EnergyTrackerBase">
		<energyTrackerClass>ItsSorceryFramework.EnergyTracker</energyTrackerClass>
		<defName>ISFE_Logos_Theory</defName>
		<label>theory</label>
		
		<energyUnitStatDef>ISFE_Theory</energyUnitStatDef>
		<energyMaxStatDef>ISF_MaxEnergy</energyMaxStatDef>
		<energyMinStatDef>ISF_MinEnergy</energyMinStatDef>
		<disableReasonKey>ISFE_DisableReason_Logos_Theory</disableReasonKey>
		<inverse>True</inverse>
		
		<comps>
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
			<li Class = "ItsSorceryFramework.EnergyTrackerCompProperties_OnKill">
				<compClass>ItsSorceryFramework.EnergyTrackerComp_OnKill</compClass>
				<scalingStatDef>ISF_ScalingStat</scalingStatDef>
				<baseEnergy>20</baseEnergy>
				<damageDefs>
					<li>Bullet</li>
					<li>Arrow</li>
				</damageDefs>
			</li>
		</comps>
	</ItsSorceryFramework.EnergyTrackerDef>
	
	<!-- Example EnergyTrackers - Coomsumerism -->
	<ItsSorceryFramework.EnergyTrackerDef ParentName = "ISF_EnergyTrackerBase">
		<defName>ISFE_Coomsumerism_Stamina</defName>
		<label>stamina</label>
		
		<energyUnitStatDef>ISFE_Stamina</energyUnitStatDef>
		<energyMaxStatDef>ISFE_Coomsumerism_MaxEndurance</energyMaxStatDef>
		<energyMinStatDef>ISFE_Coomsumerism_MinEndurance</energyMinStatDef>
		<disableReasonKey>ISFE_DisableReason_Coomsumerism_Stamina</disableReasonKey>

		<comps>
			<li Class = "ItsSorceryFramework.EnergyTrackerCompProperties_PerTick">
				<energyRecoveryStatDef>ISFE_Coomsumerism_StaminaRecovery</energyRecoveryStatDef>
				<overchargeRecoveryFactor>-0.5</overchargeRecoveryFactor>
				<deficitRecoveryFactor>0.5</deficitRecoveryFactor>
			</li>
			<li Class = "ItsSorceryFramework.EnergyTrackerCompProperties_OnConsume">
				<consumables>
					<li><thingDef>Milk</thingDef><energy>5</energy></li>
					<li><thingDef>Chocolate</thingDef><energy>10</energy></li>
				</consumables>
			</li>
		</comps>
	</ItsSorceryFramework.EnergyTrackerDef>
	
	<ItsSorceryFramework.EnergyTrackerDef ParentName = "ISF_EnergyTrackerBase">
		<energyTrackerClass>ItsSorceryFramework.EnergyTracker</energyTrackerClass>
		<defName>ISFE_Coomsumerism_Ecstasy</defName>
		<label>ecstasy</label>
		
		<energyUnitStatDef>ISFE_Ecstasy</energyUnitStatDef>
		<energyAbsMaxStatDef>ISFE_Coomsumerism_AbsMaxEcstasy</energyAbsMaxStatDef>
		<energyMaxStatDef>ISFE_Coomsumerism_MaxEcstasy</energyMaxStatDef>
		<energyMinStatDef>ISFE_Coomsumerism_MinEcstasy</energyMinStatDef>
		<disableReasonKey>ISFE_DisableReason_Coomsumerism_Ecstasy</disableReasonKey>
		<inverse>True</inverse>
		
		<sideEffect>ISFE_Coomsumerism_CoomerPleasure</sideEffect>
		<hitLimitKey>ISFE_Coomsumerism_Ecstasy_Message_HitLimit</hitLimitKey>
		
		<comps>
			<li Class = "ItsSorceryFramework.EnergyTrackerCompProperties_PerTick">
				<energyRecoveryStatDef>ISFE_Coomsumerism_EcstasyRecovery</energyRecoveryStatDef>
				<overchargeRecoveryFactor>-0.5</overchargeRecoveryFactor>
				<deficitRecoveryFactor>1.5</deficitRecoveryFactor>
			</li>
		</comps>
	</ItsSorceryFramework.EnergyTrackerDef>

</Defs>
```