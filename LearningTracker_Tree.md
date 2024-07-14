<p align="center">
  <img width="1024" src="https://imgur.com/4gvAsfw.png">
</p>

## Summary

This specific LearningTracker allows creators to build a skill tree, providing players an avenue for giving pawns passives, abilities, and hediffs.

The LearningTrackerDef should be used within a node's def to link the two together.

## Example
```XML
	<ItsSorceryFramework.LearningTrackerDef ParentName = "LearningTrackerTree">
		<learningTrackerClass>ItsSorceryFramework.LearningTracker_Tree</learningTrackerClass>
		<defName>ISFE_Logos_LearningTrackerTree</defName>
		<label>First Studies</label>
	</ItsSorceryFramework.LearningTrackerDef>
	
	<ItsSorceryFramework.LearningTrackerDef ParentName = "LearningTrackerTree">
		<learningTrackerClass>ItsSorceryFramework.LearningTracker_Tree</learningTrackerClass>
		<defName>ISFE_Logos_LearningTrackerTree_Two</defName>
		<label>Experimentation</label>
	</ItsSorceryFramework.LearningTrackerDef>
```