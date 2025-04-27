## Summary
This worker allows ProgressTrackers to gain EXP when the pawn is performing a job.

The experience per second is equal to fixedEXP * scalingStatDef value.

If the ProgressEXPTagDef's jobSets is empty, no experience is provided. Otherwise, only the jobSets defined in the tag provide experience.

## Example
```XML
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_DuringJob">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_DuringJob</workerClass>
		<defName>ISFE_Sin_EXPTag_DuringJob</defName>
		<fixedEXP>5</fixedEXP>
		<jobSets>
			<li>
				<label>Hauling</label>
				<jobDefs>
					<li>HaulToCell</li>
					<li>HaulToContainer</li>
				</jobDefs>
			</li>
		</jobSets>
	</ItsSorceryFramework.ProgressEXPTagDef>
```