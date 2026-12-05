# WoT CT AutoResearch and AutoTrain Crew

Mod for WoT Common Test.

Provides an easy way to research any tech-tree tank in a single click.
Enables user to give various skills to crews in a single click. You can now test any tank in a matter of seconds!

Targeted for the EU Update 2.4.1 Common Test. The 2.4.1 test notes report changes to vehicle roles/positions and a fix for freezing in Crew Operations; they do not document a change to the tech-tree or crew APIs used here. The mod keeps its data-driven research flow and queues crew skill actions. Runtime compatibility still needs confirmation in the actual Common Test client.

Source: [Wargaming EU Updates](https://worldoftanks.eu/en/news/updates/) - "Update 2.4.1 Common Test" (September 18, 2026).

## Dependencies and building

- Runtime: the World of Tanks Common Test client. The mod has no third-party runtime packages.
- Build: Python 2.7 (to produce bytecode compatible with the WoT client) and 7-Zip.
- Build from the repository root with `.\createArchive.ps1 -Python2 C:\Python27\python.exe`. The script reads the package version from `meta.xml` and writes the `.wotmod` to `wotmod/`.

## Installation:

- Download mod file from this repository from _/wotmod/_ folder.
- Place the downloaded file into _World_of_Tanks_CT/mods/[latest version]/_

## Usage:

- ### Researching a tank
  - Find your desired tank in the tech tree and click on it
  - Press the **Research** button
  - Upon buying the tank, top modules will be mounted automatically
- ### Training the crew
  - While in garage, press **C** to train your crew
    - Wait for the completion message before switching vehicles or editing the crew.

For more info and screenshots, as well as for bug reporting, see the official [EU Forum page of this mod](http://forum.worldoftanks.eu/index.php?/topic/698703-).
