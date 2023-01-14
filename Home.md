# It's Sorcery!

This framework provides the building blocks for modders to define their magic systems in XML, as well as allow them expand upon the framework for custom magic systems via C#.

## Core Components

The framework enables magic systems to be somewhat modular, using three core components that define every **SorcerySchema**.

* A **EnergyTracker**, which handles the energy portion of a magic system. Changing this alters how the **SorcerySchema** handles energy: the rate it is regained over time, the limitations it has on casting abilities, and even the method to regain it.
* A list of **LearningTrackers**, which handles the question “How will a pawn learn **Sorceries** and other magical components of a system?” This can emulate aspects such as purchasing passives to differing magic types and even proficiency.
* A **ProgressTracker**, which is used for magic system progression. When you think of experience, stat gains on leveling up, etc., you want a **ProgressTracker**.