## Summary

ProgressLinkedClassMaps defines the class to change to and how to handle the class change.

## General
#### classDef
The target ProgressTrackerClassDef to change to. Prerequisites to change to this class are based on the relevant fields within the ProgressTrackerClassDef .

#### levelReset
Boolean that determines if the ProgressTracker's level is altered by the class change.
If True, upon class change the ProgressTracker's level is set to the minimum level defined by the classDef.
Else the ProgressTracker will attempt to maintain the current level within the new classDef.

#### benefitReset
Boolean that determines if any benefits that came from the current ProgressTrackerClassDef are lost upon class change. This includes stat and capacity modifiers, hediffs, and abilities, but not unlocked LearningTrackers.

#### removePostClassChange
Boolean that determines what to do with this class change opportunity after class change.
If True, this class change is removed from the list of opportunities.
If False, this class change persists until selected and changed to.

## Example
```XML
					<li>
						<classDef>ISFE_Coomsumerism_Class_Adherent</classDef>
						<levelReset>False</levelReset>
						<benefitReset>False</benefitReset>
						<removePostClassChange>True</removePostClassChange>
					</li>
					<li>
						<classDef>ISFE_Coomsumerism_Class_Apostate</classDef>
						<levelReset>False</levelReset>
						<benefitReset>False</benefitReset>
						<removePostClassChange>True</removePostClassChange>
					</li>
```