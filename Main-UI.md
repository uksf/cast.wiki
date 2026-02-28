The Main UI page is broken down into smaller widgets built on panes that can be shifted around from their borders

<img width=180% alt="image" src="https://github.com/user-attachments/assets/cf3d093f-9a4d-4aba-a038-64baecb8e28f" />

* [Menus](#menus)
* [IDFP](#IDFP)
* Atmosphere
* Friendly Position
* Create Target
* Fire Mission Selection
* Clock
  
   ↳  Clock Settings
* Notes
* Target List
* Fire Missions
* Status Bar

***

# Menus
<img width=298 height=86 alt="image" src="https://github.com/user-attachments/assets/9cf34c33-8eaa-4568-9b6b-aaf30b67b383" style="height: auto; max-width: 100%;"/>

## System
<img width="91" height="127" alt="image" src="https://github.com/user-attachments/assets/2b91d4b5-cc70-48ca-968e-4481430c47e8" />

Pick which artillery system to use for CAST

> [!IMPORTANT]
> Changing the system will change the system for all logged on users

Current options:
 * M6 - Light mortar
 * L16 - Medium mortar
 * L119 - Light gun
 * Sholef - Tracked Self-propelled howitzer

The ticked option is the currently selected system
> [!NOTE]
> The system menu can also be accessed by right-clicking on the system label of the IDFP widget

## Terrain
<img width="224" height="166" alt="image" src="https://github.com/user-attachments/assets/96c3777a-f3f6-4351-b00f-c9c3e6655301" />

All settings regarding terrain height mapping and map images

### Add

**Install New Height Map (Keithenneu)**

Installs a height map after obtaining an exported terrain

To export a terrain:
* download [bate_x64.dll](https://github.com/Keithenneu/Beowulf.ArmaTerrainExport).
* Place the dll in your arma root folder.
* Start ArmA 3 and open the desired terrain in the editor
* Place down any unit and start the scenario
* Create new folders for C:/arma3/terrain
* Copy, Paste and run the following into the debug console

>     ([] spawn {if (!canSuspend) exitWith { "Must be spawned!" };
>  
>     "bate" callExtension ["new", []];
>
>     private _worldsize = worldSize;
>
>     startLoadingScreen ["Exporting..."];
>     for "_x" from 0 to _worldsize do {
>         for "_y" from 0 to _worldsize do { 
>             "bate" callExtension ["data", [_x, _y, getTerrainHeightASL [_x, _y]]];
>         };
>         progressLoadingScreen (_x / _worldsize);
>     };
>     "bate" callExtension ["end", []];
>     endLoadingScreen;})`

* Once the the script has finished running you should find a text file in C:/arma3/terrain/. This is the exported terrain

**Download New Image (Plan-ops)**

Downloads and packages images from [Plan-ops](https://atlas.plan-ops.fr/maps/arma3)

Requires unique numbers to identify which map images should be skimmed. To find these numbers:
* Select your desired map on the plan-ops atlas
* Open your developer tools (F12)
* Navigate to the following webp [image links](https://atlas.plan-ops.fr/data/1/maps/3/3/4/7/7.webp):
<img width="606" height="656" alt="image" src="https://github.com/user-attachments/assets/6248fcf8-2fa1-42c8-8bcb-d4249ad5f88b" />

This refers to /data/1/maps/**map**/**map**/scale/x/y.webp

It is the map number(s) we need to skim the images. In this case 3 and 3

Other options in Terrain open up parts of a terrain.

> [!Note]
> Reopening CAST will prompt you to load the last terrain, by default this is for both the heights and map images

## Settings
<img width="178" height="104" alt="image" src="https://github.com/user-attachments/assets/b3d6891e-a6d3-41b9-9bbe-c3acf36d9a34" />

Contains miscellaneous settings
* UKSF Login - Enables [uksf/api](https://github.com/uksf/api) for user coordination between other CAST users
* Enable Target Edit - Allows Fire Mission selection to edit from the target list when the edit checkboxes are selected.
* Flip Window Panes - Flips vertical panes so CAST is read from right to left. Useful if you have a secondary monitor on the right

### Clear
<img width="196" height="188" alt="image" src="https://github.com/user-attachments/assets/12c00cdb-3cbf-4f79-b5d2-856ba7a2c71f" />

Cleans up certain parts of CAST such as:
* Message Log
* IDFP positions (and any attached fire missions)
* Friendly positions
* Targets (and any attached fire missions)
* Fire missions
* Or all the above

> [!IMPORTANT]
> This clears for all logged on users

A toggle is used to prevent accidentally removing all.

### Style
<img width="113" height="145" alt="image" src="https://github.com/user-attachments/assets/ffe19d01-4e52-4671-a916-b77d957ad7dc" />

Changes CAST to use any of the default TKinter styles

### Help

<img width="87" height="66" alt="image" src="https://github.com/user-attachments/assets/f8878a5f-d08a-45f1-86fe-8fc5bd045f87" />

Displays your current version of CAST


***

# IDFP
<img width="389" height="350" alt="image" src="https://github.com/user-attachments/assets/e7d8c5f4-5ff5-42b3-825b-5d6c47d1dc4d" />

## IDFP Name

This refers to the name used for the positions of the guns. The name is referenced on the Fire missions widget and the map.

The dropdown allows you to select the different IDFPs. When "Name" is bold pressing *Return* or *Tab* will query the Name entry to the listed IDFPs, if it exist all IDFP settings will fill out with it's details

<img width="379" height="215" alt="image" src="https://github.com/user-attachments/assets/82bcd924-b08c-4605-be0b-030781690e9c" />
<img width="382" height="217" alt="image" src="https://github.com/user-attachments/assets/9616bb20-92c5-43e0-ae6c-6479286661d0" />

> [!NOTE]
> Any adjustments made to the IDFP needs to be updated by pressing the Add/Update button

## IDFP Position

10 Figure grid (5,5) of the IDFP.

> [!NOTE]
> If a terrain height map is [loaded](#Add), pressing *Return* or *Tab* will autofill the height field to the ground level of the position

## IDFP System

Refers the the [selected system](#System) from the menus.

> [!NOTE]
> The system menu can be accessed by right-clicking on the label

## Charge

#Atmosphere

