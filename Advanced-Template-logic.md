# Template Advanced Logic
The page describes how to extend or replace the templates base logic. These steps are optional.

- [Template Advanced Logic](#template-advanced-logic)
  - [Changing Icons](#changing-icons)
    - [City Icon](#city-icon)
    - [Quest Icon](#quest-icon)
  - [Shop background image](#shop-background-image)
  - [Changing travel events](#changing-travel-events)
  - [Adding more missions](#adding-more-missions)
  - [Act 1 and Act 2 quests](#act-1-and-act-2-quests)
  - [Changing shop logic](#changing-shop-logic)

## Changing Icons
The template uses multiple icons (e.g. for quests and travel).

### City Icon

For changing the icon used for the city change the line ``image`` for the ``[UICity]`` and ``[UICityStartGame]`` objects in the ``CP\ui.ini``-file. 

### Quest Icon

For changing the icon used for the city change the line ``image=ImageQuestsVynelvale`` for the ``[UIQuest1]``-``[UIQuest1]`` objects in the ``CP\ui.ini``-file. 

## Shop background image

For changing the background image in the city/shop change line ``image=ImageRiverWatchBackground`` in the ``[UICityBg]``-object in the ``CP\ui.ini``-file. See example below using another image (e.g. ``Images\NewCityBackgroundImage.png``):

```
[UICityBg]
xposition=0
yposition=0
display=false
buttons=0
image=/Images/NewCityBackgroundImage.png
size=1
```

If you want to use internal images from Road to legend it is easier to use the Valkyrie editor. Click at the image name in the image section to open an overview with all available build in images:

[[Images/ChangeCityBackground.png]]


## Changing travel events
Each quest currently has three travel steps. These travel steps are defined in the `CP\travel.ini` file. See the following example for details:

```
[EventTravelStep1Quest1]
operations=TravelStep1Quest1,=,1 TravelStepAmount,+,1
vartests=VarOperation:TravelStep1Quest1,==,0 VarTestsLogicalOperator:AND VarOperation:TravelStepAmount,==,0 
display=false
buttons=1
event1=EventTravelEventForest

[EventTravelStep2Quest1]
operations=TravelStep2Quest1,=,1 TravelStepAmount,+,1
vartests=VarOperation:TravelStep2Quest1,==,0 VarTestsLogicalOperator:AND VarOperation:TravelStepAmount,==,1 
display=false
buttons=1
event1=EventTravelEventWater

[EventTravelStep3Quest1]
operations=TravelStep3Quest1,=,1 TravelStepAmount,+,1
vartests=VarOperation:TravelStep3Quest1,==,0 VarTestsLogicalOperator:AND VarOperation:TravelStepAmount,==,2 
display=false
buttons=1
event1=EventTravelEventWater
```

The quests use different travel event types which deal with different areas (e.g. water, forest...). The following travel event types can be used:

- EventTravelEventRoad
- EventTravelEventPlains
- EventTravelEventForest
- EventTravelEventWater
- EventTravelEventMountains

You can change the type of travel event that a quest uses be changing the `event1=EventTravelEventForest` command to a different travel type. See the following example for details:

```
[EventTravelStep1Quest1]
operations=TravelStep1Quest1,=,1 TravelStepAmount,+,1
vartests=VarOperation:TravelStep1Quest1,==,0 VarTestsLogicalOperator:AND VarOperation:TravelStepAmount,==,0 
display=false
buttons=1
event1=EventTravelEventWater
```

## Adding more missions
If you plan to add more than 10 missions to your campaign you need to change multiple events in the `CP\events.ini` and the `CP\travel.ini` file.

The following events would be needed to add an additional 7th quest (which will be called quest 10 because the finale would be quest 11 in this example):
```
[EventQuest11]
vartests=VarOperation:%QuestAmountPlayed,==,%AmountQuest11
display=false
buttons=1
event1=EventAddAct1Quests

[EventQuestFinale]
vartests=VarOperation:%QuestAmountPlayed,==,%AmountQuestFinale 
display=false
buttons=1
event1=EventAddFinaleQuest

[EventAddAct1Quests]
display=false
buttons=1
event1=EventAddQuest1 EventAddQuest2 EventAddQuest3 EventAddQuest4 EventAddQuest5 EventAddQuest6 EventAddQuest7 EventAddQuest8 EventAddQuest9 EventAddQuest10

[EventAddQuest11]
operations=PlacedQuest11,=,1
vartests=VarOperation:%PlayedQuest11,==,0 VarTestsLogicalOperator:AND VarOperation:PlacedQuest11,==,0 VarTestsLogicalOperator:AND VarOperation:%QuestAmountPlayed,==,%AmountQuest11 
display=false
buttons=1
event1=
add=UIQuest11

[EventStartQuest11]
vartests=VarOperation:TravelStepAmount,>=,3 
display=false
buttons=1
event1=/11_Quest/quest.ini
audio=AudioQuestBegin

[EventTravelQuest11]
operations=TravelStepAmount,=,0 QuestSelectedQuest11,=,1
display=false
buttons=1
event1=EventTravelEventLoop
audio=AudioButton1
```

Furthermore you would need to add travel events in the `CP\travel.ini`:

```
[EventTravelEventLoopQuest11]
vartests=VarOperation:QuestSelectedQuest11,==,1 VarTestsLogicalOperator:AND VarOperation:AdditionalTravelEvents,==,0 
display=false
buttons=1
event1=EventTravelStep1Quest11 EventTravelStep2Quest11 EventTravelStep3Quest11 EventStartQuest11

[EventTravelStep1Quest11]
operations=TravelStep1Quest11,=,1 TravelStepAmount,+,1
vartests=VarOperation:TravelStep1Quest11,==,0 VarTestsLogicalOperator:AND VarOperation:TravelStepAmount,==,0 
display=false
buttons=1
event1=EventTravelEventRoad

[EventTravelStep2Quest11]
operations=TravelStep2Quest11,=,1 TravelStepAmount,+,1
vartests=VarOperation:TravelStep2Quest11,==,0 VarTestsLogicalOperator:AND VarOperation:TravelStepAmount,==,1 
display=false
buttons=1
event1=EventTravelEventRoad

[EventTravelStep3Quest11]
operations=TravelStep3Quest11,=,1 TravelStepAmount,+,1
vartests=VarOperation:TravelStep3Quest11,==,0 VarTestsLogicalOperator:AND VarOperation:TravelStepAmount,==,2 
display=false
buttons=1
event1=EventTravelEventWater
```

## Act 1 and Act 2 quests
The template currently makes no differences between act 1 and act 2 quests. If you plan do create custom logic for the different acts you should use the two events prepared for this:

````
[EventAddInterludeQuest]
display=false
buttons=1
event1=

[EventAddAct2Quests]
display=false
buttons=1
event1=
````

Furthermore you need to call these events from the `[EventQuest1]-[EventQuest5]`-events (or any additional events).

## Changing shop logic
The shop is called from the following events in the `CP\events.ini` file:

- `[EventCity]`
- `[EventCityAct2]`
- `[EventCityEL]`
- `[EventCityELAct2]`

If you want to add more or less items to the Shop you need to change the items added in these events: