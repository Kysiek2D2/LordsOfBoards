# 'LORDS OF BOARDS' APPLICATION GENERAL OVERVIEW

---
Introduction
===
'Lords of Boards' (LoB for short) is an application designed to plan, manage, 
explore and learn new topics, skills, develop applications and in general used
to plan and execute step by step plans.

It sources many ideas from existing _to-do applications_ and boards like Jira or Azure Devops.

General view of main application screen comes as a ___board___, divided into columns under which 
a ___cards___ can be grouped.

Further upgrade will include MCP so it can be used to orchestrate AI Agents to develop the 
applications based on tasks from the ___boards___.

---

Basic functional features
===
* ___Users___ can share ___boards___. Only 'admin' ___user___ for that board can share board to another ___user___.
* Creator of a ___board___ is always set initially as a ___admin user___.
* ___User___ can have access to many different ___boards___
* ___Card___ can have status changed by dragging it to different ___card group___.
* ___Card___ can be related to another ___card___, or be made a ___child card___ by dragging
it to another card. In that case, application should ask it card should be related, made child card etc.
* ___User___ can tag another ___user___ in the ___card's___ ___comments section___.
* AI Agents can be ___users___ and can pick tasks from ___cards___ and develop described features,
create MR, merge to repo after the review.

---
Non-functional features
===
* ___user___ can log into application using username+password and see only boards related to him

---
Elements and phrases
===
Application elements and key-words crucial to understand.
## Card
A card is a basic element of the board. 

It's a task or a note.

It can contain:
* id
* name
* type
* free text
* comments section
* other cards
* references to other ___cards___
* ...more

### Card status
Just a status of a card. Can be for example: _not started_, _blocked_, _in progress_,
_in review_, _finished_ etc.

### Comments
It's a ___card's___ related comment. A ___card___ can have many ___comments___.

### Parent card / Child card
___Cards___ can hold other cards, as a parent/child hierarchy.

There can be maximum 2 levels of hierarchy, in other words, a ___child card___
is not allowed to have a ___child card___ of its own.

A ___card___ can have only one ___parent card___. A ___card___ can have many ___child cards___.

In the UI, ___card's children___ can be expanded/collapsed.

### Card group
It's a category given to a ___card___. Many ___cards___ that share the same
___card group___ create set of ___cards___.

___Card groups___ can be created, customized and ___cards___ can be assigned to them.

In the UI, ___card group___ can be expanded/collapsed.

In other words, ___card group___ is a so called 'epic'.

___Card___ can be part of only one ___card group___.

## Board
Equivalent to a _project_. Consists of ___card groups___ which are usually presented in
a form of a column.

### Board Views
TBC

### Board permissions
Each ___user___ that have access to a ___board___, can have different set of permissions.

___Board permissions___ can be:
* admin
* edit elements
* view only

## User
A single user that have access to different ___boards___.

Users can share ___boards___ and word on tasks together.

### Admin user
A ___user___ that can change settings of a board or can manage access to that ___board___.

For example, ___admin user___ can share a ___board___ with another ___user___, and give 
___board permissions___ to edit, or restrict that user to only view that ___board___.

## Notifications
A ___user___ can mention another ___user___ using @target_user_name (intelisense utilized)
in the ___card's___ ___comment section___ or ___free text___ section.

Mentioned ___user___ receives then ___notification___ which appears in ___notifications___ section 
in the ___left panel___.

---
The UI
===
## Board Panel (main screen)
* Shows a ___board___ and it's ___cards___.
* In right-top corner there is icon to manage ___board's___ settings.
  * Manage ___Board's___ access rights (if current user is admin).
  * View type - TBC

## Options Panel (left side)
Contains:
* Boards section - can be expanded/collapsed. TBC
* Notifications section - TBC
* User settings.

Can be collapsed/extended with << or >> button.

https://mermaid.ai/