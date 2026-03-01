The Main UI page is broken down into smaller widgets built on panes that can be shifted around from their borders

<img width=180% alt="image" src="https://github.com/user-attachments/assets/cf3d093f-9a4d-4aba-a038-64baecb8e28f" />

* [Menus](#menus)
* [IDFP](#IDFP)
* [Atmosphere](#Atmosphere)
* [Friendly Position](#Friendly-Position)
* [Create Target](#Create-Target)
* [Fire Mission Selection](#Fire-Mission-Selection)
* [Clock](#Clock)
  
   ↳  [Clock Settings](#Clock-Settings)
* [Notes](#Notes)
* [Target List](#Target-List)
* [Fire Missions](#Fire-Missions)
* [Status Bar](#Status-Bar)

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

A selected checkbox will force the selected charge to be used for any caluclated fire missions using that IDFP

## Trajectory

Selected trajectory used for the IDFP's firemissions

* High - High angle attack > 800 mils
* Low - Low angle attack < 800 mils
* Direct - Maximum charge direct firing

> [!WARNING]
> If the artillery system has been changed, ensure the any forced selected charge or trajectroy is available to the system.

## Add/Update and Remove IDFP

The Add/Update button will either update the selected Named IDFP with the current settings or Add a new IDFP with the selected name and settings. This will then add a new entry to the IDFP selection listbox.

Remove will only remove the selected IDFP if it exists. This will also remove it's fire missions

## IDFP selection

<img width="382" height="126" alt="image" src="https://github.com/user-attachments/assets/c651e059-d020-4f8d-a3d5-20c2213e1174" />

Select IDFP(s) to be used to calculate fire missions from

Multiple IDFPs can be selected that will calculate a fire mission for each target in turn

<img width="376" height="130" alt="image" src="https://github.com/user-attachments/assets/9284baed-b5bd-4947-b862-2e9a4e03347f" />

# Atmosphere

<img width="381" height="264" alt="image" src="https://github.com/user-attachments/assets/45edee96-75ed-4c35-bf7a-c3e6b84dadf2" />

Input the settings from the Kestrel 5000

Each setting that's changed will bolden the label next to it. Pressing "Return" or "Tab" will save and apply the values.

> [!IMPORTANT]
> Atmosphere changes will change for all logged on users

The Dynamic wind checkbox will calculate fire missions with the set wind magnitude but return the corrections in caluclated fire missions for full crosswinds/head/tailwinds. Gunners can adjust as necessary for the direction of the wind at that time. Useful if the wind has no constant direction

# Friendly Position

<img width="382" height="144" alt="image" src="https://github.com/user-attachments/assets/e263a0d2-6522-4a96-9892-aba40d625590" />

Currently has not much functionality.

Similar to IDFPs, friendly positions can be made and updated using the Add/Update button. Height can be obtained from the terrain height map with "Return" or "Tab" on the position entry boxes.

Dispersion refers to the total radius of the Friendlies. When this is shown on the map it's shown as a grid square.

# Create Target

<img width="442" height="152" alt="image" src="https://github.com/user-attachments/assets/4091a075-27eb-44f2-b099-5b2bc2c5854b" />

Select that target prefix

* LR - Pre-planned
* XY - Target of opportunity
* FPF - Final protective fire

The box next to the prefix can take 3 characters but it's meant to correspond to the target series and index. IE 00-ZZ which decends from 0-9,A-Z. Each added target will decend the index to the next target

Position is set to run either with 8 figure or 10 figure grids "Return" and "Tab" will add the height to the height field of a height map is loaded.

The Add button will send the designated target with the current fire mission selection settings to the target list

# Fire Mission Selection

<img width="441" height="198" alt="image" src="https://github.com/user-attachments/assets/c0b410a9-56f5-4d12-ab7c-e11f10c62e6e" />

## Effect

Desired effect of the fire mission, only used to highlight the type of mission required, only used for display purposes.

## Dispersion

Width and depth of fire mission. This is in the form of a diameter/total span of the mission. IE from right to left, far to near.

## Length

How long should the fire mission last, only used for display purposes.

## Condition

When should the fire mission begin, Fire when ready, a callsigns call to fire or "Time". This will open another box with the current time, select a time to display in the fire missions.

Selecting a target to edit will add an update button to change the selection fire missions it will also change the fields to the current settings attached to the target

<img width="644" height="245" alt="image" src="https://github.com/user-attachments/assets/e0b96ccb-9000-44a9-8fcc-ebd8b9b3d590" />

Selection two targets will display the grouped fire mission display

<img width="620" height="404" alt="image" src="https://github.com/user-attachments/assets/62c39d34-236d-4172-a7b4-89ea76f4a624" />

> [!TIP]
> Right clicking target 1 and target 2 will also let you reverse targets

Grouped fire missions have their own effects and a spacing which specifies how spread rounds should be, a creeping barrage also has a width field which specifies how wide the barrage mission should be

<img width="313" height="162" alt="image" src="https://github.com/user-attachments/assets/7677b78a-4c44-4a76-ba68-baf1d3df61c5" />

Selecting more than two fire missions hides the grouped fire missions again. Pressing Update will update all selected fire missions.

<img width="443" height="313" alt="image" src="https://github.com/user-attachments/assets/6d4a4636-64ba-401c-bc4c-73914cb7441e" />

# Clock

<img width="431" height="476" alt="image" src="https://github.com/user-attachments/assets/d5206efd-4c4d-41d8-b73f-e4b97dbc2c59" />

The clock is set to GMT for all users

Inserting a number into the Splash Offset and pressing "Return" will add an additional second hand that lags behind the actual second hand. When the offset second hand reaches the position of the main second hand when a mission starts, splash would occur.

If a target has been calculated, entering the desingated name of the target in the Splash Offset field with use it's calculated Time of Flight as the offset.

<img width="425" height="473" alt="image" src="https://github.com/user-attachments/assets/2d9157bc-a699-4cb8-9b22-3611795fa7e1" />

the "Popout" button adds a clock overlay that will cover any screen including ArmA

<img width="836" height="918" alt="image" src="https://github.com/user-attachments/assets/cfde03f9-d036-4cc0-8724-1c3256061859" />

The clock can't be made semi transparent so the face appears as many concentric circles (sorry limitation of Tk)

Closing the clock can be done by "right clicking" on a solid part of the clock (you can click through the clock so don't shoot someone by accident) and pressing close

<img width="452" height="444" alt="image" src="https://github.com/user-attachments/assets/c46613b9-ddb9-48cc-8e18-f81038d9844c" />

# Clock Settings

<img width="171" height="215" alt="image" src="https://github.com/user-attachments/assets/980b5667-358d-44fe-a002-76426ed65b9d" />

Here you can change the settings of the clock, press "Return" to apply them. Settings are saved across sessions

> [!TIP]
> The popout button will display the settings next to the clock to observe your changes

# Notes

<img width="449" height="503" alt="image" src="https://github.com/user-attachments/assets/af629798-42cc-4f97-9cf3-026b3bbe77ba" />


Here you can write notes from incoming fire missions before filling out the targets and fire mission requested

pressing "Return" will save the current typed notes

# Target List

<img width="524" height="748" alt="image" src="https://github.com/user-attachments/assets/cb080d32-f993-467c-a4ab-60f46db9a199" />

Added targets are displayed in these lists for each fire mission prefix.

> [!TIP]
> If you forget where a target is pointed, hover over the number of the target and the target position and height will be displayed on the [Status Bar](#Status-Bar)

There are four columns of checkboxes that are shown in pairs. In each pair, the left one is the edit checkbox (greyed out unless Enable Target Edit is selected in the [Settings menu](#Settings)) and the right one queues up a target to be calculated if the "Calculate" button is pressed.

If you have a target series with more than one indexxed target, the right most columns will display checkboxes for those individual targets, the left most checkboxes with the indicated series number will select all indexxed targets with that specified series.

<img width="151" height="153" alt="image" src="https://github.com/user-attachments/assets/5c835889-e1c6-4ee6-bbd2-d132040e29a0" />

Right-Clicking a target will display the following options:

<img width="289" height="182" alt="image" src="https://github.com/user-attachments/assets/35064f5c-6928-4de0-9537-c806ca9b88d0" />

* Copy Grid - Copies the grid to be used in ArmA, Drone Slew to Grid.
* Clock Splash Offset - If calculated - Copies the target designation to the clock splash offset and sets it to the time of flight
* Delete Fire Mission - Deletes the target and the fire mission

The Calculate button will begin to calculate the fire missions one after the other if one of the IDFPs are selected from the [IDFP selection](#IDFP-selection)

# Fire Missions

<img width="502" height="892" alt="image" src="https://github.com/user-attachments/assets/a57920ea-ec85-4f79-9141-02377ac9d0d8" />

Displays the calculated fire missions for each IDFP.

Right click on the IDFP's tab to have the option of popping out the IDFP

<img width="507" height="99" alt="image" src="https://github.com/user-attachments/assets/8b5cae13-e875-4b5a-8102-45914ab1f889" />

# Status Bar

<img width="948" height="46" alt="image" src="https://github.com/user-attachments/assets/6ac50776-02dc-4a17-805b-230a7f2b3a01" />

The Status bar is used to know what CAST is doing. The leftmost side has the status messages. The right most side has a progress bar. In the centre right is a readback for target readbacks.

Double clikcing the status messages will open the status log. This displays the status messages from all users and is mainly used for debugging

<img width="949" height="178" alt="image" src="https://github.com/user-attachments/assets/00855df8-5490-4cee-a07e-3316d42fb14b" />
