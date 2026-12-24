# SC2 Neuro Wings of Liberty Integration
A custom Wings of Liberty Campaign using the [SC2 Neuro API Integration](https://github.com/ArthurWiese/SC2-Neuro-API-Integration) that offers a unique co-op experience for Neuro and a player

For easy installation, [download the modded game files](https://drive.google.com/file/d/19bsTgp9FB5Y_Tfpe2CnxGvK-a75oxmHZ/view?usp=sharing) and use the [SC2 Custom Campaign Manager](https://github.com/7thAce/SC2CCM) to set the Neuro WoL Integration as the active WoL campaign

Please DM me to report any issues and give feedback

## Main Features
 - Responsibilities get split between Neuro and the player. Neuro can initiate the production of units and research upgrades, while the player commands the army and constructs buildings
 - An ability system specially created for this integration. At the start of every mission Neuro can choose to permanently upgrade a powerful ability that Neuro then has access to for the rest of the campaign
 - During intermissions Neuro has full control over what to do and can buy upgrades, chooses what to research and what mercenaries to hire for the next missions

## How to contribute
Even if you just have an idea or want to give feedback, you can use the [SC2 Neuro WoL Integration Plan](https://docs.google.com/spreadsheets/d/1aMBb_p_7_Iz50ajwpbP28pfU4uuB_lrLls13Mwx0Uxs/edit?usp=sharing)!

### Working on the integration
If you want to contribute to the SC2 Neuro WoL Integration, DM me and I will add you to the repo

Getting started:
1. Download a tool to test the integration, like [Gary](https://github.com/Govorunb/gary)
2. Download and set up the [SC2 Neuro API Integration](https://github.com/ArthurWiese/SC2-Neuro-API-Integration) (You can first test the integration with the demo map if you want) and read the documentation to learn how to mod StarCraft 2 to work with the Neuro API
3. Clone this repo into your StarCraft 2 installation:
```
...\StarCraft II\<Here the SC2 Neuro WoL Integration repo>
```
This way the integration works when launching the WoL campaign in-game and can easily be updated

4. You can now mod the campaign with the SC2 Editor

### Guidelines
Any changes made to the game need to be documented in the [SC2 Neuro WoL Integration Plan](https://docs.google.com/spreadsheets/d/1aMBb_p_7_Iz50ajwpbP28pfU4uuB_lrLls13Mwx0Uxs/edit?usp=sharing), so everyone knows what the current state of the integration is and what has changed

Overall the integration should not interfere with the story and important characters of the game and should work more like an addition to the game and not a replacement

The game should not become unreasonably hard or too easy

Effects in the game triggered by Neuro that are not obvious should be made clear to the player with a chat message or a UI element. (Use the create_standard_dialog function)

## Licensing
- Original maps are owned by Blizzard®
- This repo contains original Blizzard® assets. These are part of the base game and licensed by their terms

Blizzard, Wings of Liberty and StarCraft are registered trademarks of Blizzard Entertainment, Inc., in the U.S. and/or other countries
