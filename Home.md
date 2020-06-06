# Valkyrie Descent Campaign Template
This is a campaign template for creating [Descent: Journeys in the Dark (Second Edition)](https://descent2e.fandom.com) campaigns in the [Valkyrie](https://github.com/NPBruce/valkyrie/wiki) mission creation tool.

A lot of the campaign logic is based on the [Community Shadow Rune Project](https://descent-community.org/index.php/fan-projects-fan-content/the-shadow-rune-project/). A big thank you to the creators of the campaign.

If you only want to create single missions without any campaign overhead check out the [Valkyrie Descent Mission Template](https://github.com/Quantumrunner/ValkyrieDescentMissionTemplate) project.

## Table of contents
- [Valkyrie Descent Campaign Template](#valkyrie-descent-campaign-template)
  - [Table of contents](#table-of-contents)
  - [Template Content](#template-content)
  - [How to use this Template](#how-to-use-this-template)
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
    - [Template Advanced Logic](#template-advanced-logic)
      - [Changing travel events](#changing-travel-events)
      - [Adding more missions](#adding-more-missions)
      - [Act 1 and Act 2 quests](#act-1-and-act-2-quests)
      - [Changing shop logic](#changing-shop-logic)
  - [Translations](#translations)

## Template Content
The template contains logic for creating a Descent: Journeys in the Dark (Second Edition) campaign with 6 (or less) missions with the following content:

- A campaign start screen (for flavor text and images)
- A campaign phase whith travel and city events
- 6 pre defined mission templates (including a finale)
- An campaign end (for flavor text and images)
- English and german texts for all events

## How to use this Template

There are two different approaches to use this template:

1. If you want to concentrate on creating missions content for a campaign everything is ready to go. In this case you only need to set some start parameters (see the [Template Basics](#template-basics) section below).
2. If you want to change parts of the template (e.g. Travel events, Shop Items etc.) the [Template Advanced Logic](#template-advanced-logic) describes the parts of the template you have to edit.