# It's Sorcery!

This framework provides the building blocks for modders to define their magic systems in XML, as well as allow them expand upon the framework for custom magic systems via C#.

## Core Components

```XML Property List
	<ItsSorceryFramework.SorcerySchemaDef Abstract = "True" Name = "SorcerySchemaBase">
		<energyTrackerDefs/>
		<learningTrackerDefs/>
		<progressTrackerDef/>
	</ItsSorceryFramework.SorcerySchemaDef>
```

_Example 1: SorcerySchema Base._

The framework enables magic systems to be somewhat modular, using three core components that define every **SorcerySchema**.

* A list of **EnergyTrackers**, which handles the energy portion of a magic system. Changing this alters how the **SorcerySchema** handles energy: the rate it is regained over time, the limitations it has on casting abilities, and even the method to regain it.
* A list of **LearningTrackers**, which handles the question “How will a pawn learn **Sorceries** and other magical components of a system?” This can emulate aspects such as purchasing passives to differing magic types and even proficiency.
* A **ProgressTracker**, which is used for magic system progression. When you think of experience, stat gains on leveling up, etc., you want a **ProgressTracker**.

```XML Property List
	<ItsSorceryFramework.SorcerySchemaDef ParentName = "SorcerySchemaBase">
		<defName>SorcerySchema_Base</defName>
		<label>Logos Experimentia</label>
		<description>A magic system meant to do magic things magically or something- no wait, logically.</description>
	
		<energyTrackerDefs>
			<li>EnergyTrackerRPG_Test</li>
			<li>EnergyTrackerRPGTurnBasedTest</li>
			<li>EnergyTrackerConsumableTest</li>
			<li>EnergyTrackerVancianTest</li>
		</energyTrackerDefs>
		<!--<energyTrackerDef>EnergyTrackerRPG_Test</energyTrackerDef>-->
		<learningTrackerDefs>
			<li>LearningTrackerProgress_Test</li>
			<li>LearningTrackerTree_Test</li>
		</learningTrackerDefs>
		<progressTrackerDef>ProgressTrackerRPG_Test</progressTrackerDef>
	</ItsSorceryFramework.SorcerySchemaDef>
```
_Example 1: Sample SorcerySchema (see the example mod)._

These modular magic systems are then stored in a List within a pawn's **Pawn_SorcerySchemaTracker**, which is linked to a special comp present in all pawns.

## In-Game Appearance

Pawns do not start with magic systems, but can begin to learn them. When they pick up their first **SorcerySchema**, they will have a "Schema" interactive tab. Clicking on this will show all the magic systems a pawns has, which can be looked through via a "page" system.

This ITab will allow players to see all their magic systems and their energy levels. If a player is curious about some of the stats of their magic system, they can always click on the information button.


What if they want a summary of the magic system, or if they want to view the swanky abilities/passives they can gain? Never fear, the **LearningTracker** button is here!