## Summary

It's Sorcery! is a framework that provides the building blocks for modders to define their magic systems in XML. It also provides a foundation for them to expand upon the framework and make their own custom magic systems via C#.

This wiki is intended to guide new users through the basics of the framework by showcasing the XML required to build a full magic system (SorcerySchema). It is broken down into various sections to provide a baseline understanding of the system, and has examples on how to code it properly.

For users that want to see how this framework can be used in an example mod, [look no further](https://github.com/Zomuro/ItsSorceryExample).

**WARNING - the information within this wiki is outdated. There have been significant changes to the way that EnergyTrackers are built and the design of UI elements.**

## Core Components

```XML Property List
	<ItsSorceryFramework.SorcerySchemaDef Abstract = "True" Name = "SorcerySchemaBase">
		<energyTrackerDefs/>
		<learningTrackerDefs/>
		<progressTrackerDef/>
	</ItsSorceryFramework.SorcerySchemaDef>
```

The framework enables magic systems to be somewhat modular, using three core components that define every SorcerySchema.

* A list of EnergyTrackers, which handles the energy portion of a magic system. Changing this alters how the SorcerySchema handles energy: the rate it is regained over time, the limitations it has on casting abilities, and even the method to regain it.
* A list of LearningTrackers, which handles the question “How will a pawn learn Sorceries and other magical components of a system?” This can emulate aspects such as purchasing passives to differing magic types and even proficiency.
* A ProgressTracker, which is used for magic system progression. When you think of experience, stat gains on leveling up, etc., you want a ProgressTracker.

These modular magic systems are then stored in a List within a pawn's Pawn_SorcerySchemaTracker, which is linked to a special comp present in all human pawns. They can also be linked to a Sorcery, a new Ability class.

## In-Game Appearance

<p align="center">
  <img width="512" src="https://imgur.com/7wevINr.png">
</p>

Pawns do not start with magic systems, but can begin to learn them. When they pick up their first SorcerySchema, they will have a "Schema" interactive tab. Clicking on this will show all the magic systems a pawns has, which can be looked through via a "page" system. This ITab will allow players to see all of their magic systems and their energy levels. 

<p align="center">
  <img width="512" src="https://imgur.com/aY2PdYv.png">
</p>

This also allows them to quickly gather energy-related information about their system, along with access to settings on the ITab for each SorcerySchema such as:
* Favoriting a magic system (star)
* Allow the pawn to use more than a safe amount of energy (check mark).

<p align="center">
  <img width="512" src="https://imgur.com/hMD7HBF.png">
</p>

If a player is curious about some of the stats of their magic system, they can always click on the information button, which will show them a general summary of the system's energy.

<p align="center">
  <img width="512" src="https://imgur.com/xaHWq2d.png">
</p>

<p align="center">
  <img width="512" src="https://imgur.com/aRHIc2U.png">
</p>

Alternatively, they can hover over the bars themselves to get an idea of the energy "range".

<p align="center">
  <img width="1024" src="https://imgur.com/JsFdLMs.png">
</p>

<p align="center">
  <img width="1024" src="https://imgur.com/j1Wbkt3.png">
</p>

What if they want a summary of the magic system, or if they want to view the swanky abilities/passives they can gain? Never fear, the LearningTracker button (book) is here!