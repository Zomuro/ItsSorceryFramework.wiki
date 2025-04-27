## Summary
This worker, when attacked to a tag, allows ProgressTrackers to gain EXP when the pawn is leveling skills (Melee, Animals, Social, etc).

The experience gained is calculated by: EXP = skill experience * scalingStatDef value.

If the ProgressEXPTagDef's skillDefs is empty, all skill exp provide experience. Otherwise, only the skills defined in the tag provide experience.

## Example
```XML
	<ItsSorceryFramework.ProgressEXPTagDef ParentName = "EXPTag_OnSkillEXP">
		<workerClass>ItsSorceryFramework.ProgressEXPWorker_OnSkillEXP</workerClass>
		<defName>ISFE_Logos_EXPTag_OnSkillEXP</defName>
		<skillDefs>
			<li>Melee</li>
			<li>Shooting</li>
		</skillDefs>
	</ItsSorceryFramework.ProgressEXPTagDef>
```