## Summary
This EnergyTrackerCompProperties handles energy changes as a result of job-related EnergyComps.

The change in energy per second is defined by a base amount multiplied by a StatDef's value.

## Fields
#### compClass
EnergyComp related to jobs. Currently, only EnergyTrackerComp_DuringJob is allowed.

#### scalingStatDef
StatDef whose value multiplies the damage amount to give energy gain or loss. 

If left empty, it defaults to ISF_ScalingStat.

#### jobSetLabel
A string that is used to describe the jobs which provide energy.

#### jobDefs
A list of JobDefs. Only jobs within this list give energy while they are performed.

By default, this list is empty.

#### baseEnergy
The base amount of energy given per second. By default this is equal to 0.

## Example(s)
```XML
			<li Class = "ItsSorceryFramework.EnergyTrackerCompProperties_JobBase">
				<compClass>ItsSorceryFramework.EnergyTrackerComp_DuringJob</compClass>
				<scalingStatDef>ISF_ScalingStat</scalingStatDef>
				<baseEnergy>3</baseEnergy>
				<jobSetLabel>Hauling</jobSetLabel>
				<jobDefs>
					<li>HaulToCell</li>
					<li>HaulToContainer</li>
				</jobDefs>
			</li>
```