NoCheatMinus is built on a layered architecture designed to offer comprehensive anti-cheat capabilities while maintaining the integrity and performance of Vanilla Minecraft. This architecture is divided into three main components: the Base layer, the Check layer, and the Evaluation layer. Each layer plays a pivotal role in the system's ability to detect and respond to cheating attempts effectively.

### Base Layer
The Base layer is the foundation of NoCheatMinus, providing essential mechanisms for configuration, installation, uninstallation, and integration with other datapacks. It ensures that NoCheatMinus operates smoothly within the Minecraft ecosystem, facilitating easy management for server administrators. Key functionalities include:

* **Configuration Management**: Allows administrators to set up and modify the operational parameters of NoCheatMinus directly within the game, without the need for external tools or editing files manually.
* **Installation and Uninstallation Processes**: Streamlined commands for easy deployment and removal of the datapack, ensuring that servers can quickly adapt to changing needs.
* **Dependency Management**: Ensures seamless integration with the VanillaEvents datapack and potentially other complementary systems, expanding the range of detectable cheats.

### Check Layer
At the heart of NoCheatMinus lies the Check layer, the system's core for monitoring and analyzing player behavior. Utilizing a variety of checks categorized by the type of potential cheat they address, this layer scrutinizes player actions server-side to identify cheating attempts. The checks are categorized as follows:

**Movement**: Includes checks for illegal movements such as SurvivalFly, TickStride, and NoFall, ensuring players cannot exploit movement mechanics.
**Fight**: Monitors combat interactions for irregularities, with checks like Criticals, Reach, and WrongTurn, to prevent unfair advantages in combat.
**Net**: Analyzes network packets for signs of tampering, with checks like UnfittingPacket and Appropriate, to catch cheats that manipulate data packets.
**Combined**: Targets cheats that involve a combination of behaviors, including BedLeave and Munchhausen.
**Blockplace and Blockinteract**: Ensures that interactions with blocks are legitimate, with checks for appropriate block placement and interaction.
Each check is designed to identify specific cheat modules, with some checks incorporating subchecks for finer analysis. This granular approach allows NoCheatMinus to cover a broad spectrum of cheating techniques.

### Evaluation Layer
The Evaluation layer is responsible for assessing the significance of detected cheats and managing the consequences for the involved players. It utilizes a sophisticated reputation system to track player behavior over time. Key aspects include:

* **Reputation Tracking**: Each player's actions and the results of checks are recorded, affecting their reputation score. This score reflects the player's trustworthiness and influences how the system responds to their actions.
* **Probability Levels**: Players are categorized into levels based on their reputation, ranging from Common to High. Higher levels indicate a greater likelihood of cheating, triggering notifications to administrators for further action.
* **Administrative Notification and Action**: Administrators are alerted to players at the High probability level, enabling them to take discretionary action based on the severity of the cheating behavior.

This architecture facilitates a proactive approach to cheat detection, focusing on deterrence and accurate identification rather than immediate and potentially disruptive interventions.

