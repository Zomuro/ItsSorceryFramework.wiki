## Summary

It's Sorcery! provides debugging tools to facilitate mod development with the framework.

## Tools
#### Add SorcerySchema
Select a SorcerySchema, before adding it to a target pawn with the It's Sorcery! comp.

#### Remove SorcerySchema
Removes a selected SorcerySchema from a target pawn with the It's Sorcery! comp.

#### Remove all SorcerySchema
Removes all SorcerySchemas from the target pawn with the It's Sorcery! comp.

#### Refresh all ProgressTrackers
Recaches ProgressTracker modifiers in the hediff in case of inconsistencies.

#### Level up ProgressTracker
Select a SorcerySchema, and forcibly levels up a pawn to the next level (up to the maximum level defined in the relevant ProgressTrackerClassDef).

#### Max Level ProgressTracker
Select a SorcerySchema, and forcibly levels up a pawn to the max level defined in the relevant ProgressTrackerClassDef.

#### Get ProgressDiffLog Ledgers
Select a SorcerySchema, and print out its ProgressTracker's ProgressDiffLog info to track stat/capacity modifiers, hediff, and ability changes.

#### Get Overall ProgressDiffLog TotalDiff
Select a SorcerySchema, and print out the sum total of its stat/capacity modifiers, hediff, and ability changes- this should match with the current stat/capacity modifiers, hediff, and abilities on the pawn that are linked to the SorcerySchema.

#### Get Class ProgressDiffLog TotalDiff
Select a SorcerySchema and the ProgressTrackerClassDef, and print out the sum total of its stat/capacity modifiers, hediff, and ability changes for a specific ProgressTrackerClassDef.
