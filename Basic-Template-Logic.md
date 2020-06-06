# Template Basics
This section describes which settings you need to change to make your campaign ready.

- [Template Basics](#template-basics)
  - [eventssettings.ini](#eventssettingsini)
  - [Fame](#fame)
    - [Gold, XP and restock](#gold-xp-and-restock)
      - [Number of quests](#number-of-quests)
        - [Quest logic](#quest-logic)
      - [Campaign phase start](#campaign-phase-start)
      - [Transition](#transition)
    - [Images](#images)
        - [Campaign Map Image](#campaign-map-image)
    - [Mission rewards](#mission-rewards)

## eventssettings.ini
All important settings for campain can be set in the `eventssettings.ini` file:

## Fame
Valkyrie uses a system called <i>fame</i> to determine which items appear in the shop menus. There are different fame levels.

Every descent item in Valkyrie has a minimum and maximum fame level. The following fame levels exist:

1. insignifent (default level)
2. impressive
3. celebrated
4. heroic
5. legendary

See the following example for details:

```
[ItemCrossbow]
name={ffg:ITEM_CROSSBOW}
image="{import}/img/Item_Crossbow"
traits=ranged one_handed bow exotic act1
minfame=impressive
maxfame=celebrated
price=175
```

This item only appears if the heroes have reached the fame level `impressive` and will not appear anymore if the have reached higher level than `celebrated`. Therefore the heroes would not to have at least 2 and maximum 12 fame to see this item in the shop.

The `[EventInitializeCampaignFame]`-event contains variables which you need to set to make better items appear in the shop menu:

`operations=$%fameimpressive,=,2 $%famecelebrated,=,12 $%fameheroic,=,22 $%famelegendary,=,32`

This example values mean that the hero need to have at least **2** fame to reach the **impressive** level, **12** fame to reach the **celebrated** level etc..

Furthermore the event contains the `$%fame` variable you which you need to set for the start fame value.

### Gold, XP and restock
The next important event is the `[EventInitializeGoldRestockAndAct]`-event. In this event you have to set the start gold (`$%gold`) and xp (`$%xp`) for the heroes. Furthermore you can set how often the heroes are able to restock (get new random items in the shop without waiting for the next mission, `%RestockAmount`). On top of that you can set the start act (only change this if you already want the heroes to start in act 2 with stronger monster, `%CurrentAct`).

#### Number of quests
In the `[EventInitializeNumberOfQuests]`-event you can set how many missions your campaign contains (`%NumberOfQuests`). If your campaign contains less than 6 missions you can delete the missions folders you don't need (Folders `02_Quest-05_Quest`).

##### Quest logic
For details on the single quests and the finale (`01_Quest`-`06_Finale`) check the [Valkyrie Descent Mission Template](https://github.com/Quantumrunner/ValkyrieDescentMissionTemplate) project.

#### Campaign phase start
In the `[EventCampaignPhaseStartValue]` set the `%CampaignPhaseStart`-variable to 1 (use 0 to disable this) to start on the campaign map (e.g. because the heroes can go shopping first) instead of directly starting with the first mission.

#### Transition
If you want to show an event text that says that the will switch from act 1 to act 2 (see image below) the variables in the `EventInitializeTransition]`-event. This event will also change the shop items so that only act 2 shop items appear.

[[Images/Transition.png]]

To enable the transition set `%TransitionEnabled` to 1. Furthermore set the `%TransitionAfterQuest`-variable to 1-5 to let the text appear **after** the specified mission.

### Images
The template contains two image which are used in the campaign start screen (`[UIbg]` in `ui.ini`) and the campaign end screen (`[UIImage]` in `\CampaignEnd\ui.ini`). You have to replace the image with a custom image.

If you don't want to use the images you have to delete the images, remove the ui objects (`[UIbg]` in `ui.ini` and `[UIImage]` in `\CampaignEnd\ui.ini` ) and remove their usage in the events that add them to the screen. To do this replace the following code:

Replace `[EventStart]` code in `events.ini` with the following code:

```
[EventStart]
display=false
buttons=1
event1=EventOutroWon EventOutroLost
add=UIBackground UIButtonEndCampaign UICredits
trigger=EventStart
```

and `[EventTitle]` code in `\CampaignEnd\events.ini` with the following code:

```
[EventTitle]
display=false
buttons=0
add=UIbg UIIntro UIStart
```

##### Campaign Map Image

Another image used in the template is the campaign map (`CP\map.jpg`). This image is directly placed in the campaign phase folder (`CP`). The reason for this is that the map image can be replaced per langauge. For this another image with the same filename needs to be placed in a subfolder with the language name (see german language example `CP\German\map.jpg`). This will automatically replace the image when switching the language.

If you don't want to use a map replace the event `[EventMap]` in `CP\events.ini` with the following code:

```
[EventMap]
display=false
buttons=1
event1=EventIcons
music=AudioWorldMap AudioWorldMap
```


### Mission rewards
Each mission except for the finale contains rewards (e.g. Gold and XP) for the heroes. Check out the `[EventVictory]`- and `[EventDefeat]` events in the `event.ini` files in the `01_Quest`-`05_Quest` folders and change the variable set there to increase or decrease hero rewards.