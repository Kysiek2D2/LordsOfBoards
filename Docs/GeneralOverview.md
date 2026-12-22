# 'LORDS OF BOARDS' APPLICATION GENERAL OVERVIEW

---
## Introduction
'Lord of Boards' (LoB for short) is an application designed to plan, manage, 
explore and learn new topics, skills, develop applications and in general used
to plan and execute step by step plans.

It sources many ideas from existing _to-do applications_ and boards like Jira or Azure Devops.

General view of main application screen comes as a ___board___, divided into columns under which 
a ___cards___ can be grouped.
---
## Basic functional features
* ___Users___ can share ___boards___. Only 'admin' ___user___ for that board can share board to another ___user___.
* Creator of a ___board___ is always set initially as a ___admin user___.
* ___User___ can have access to many different ___boards___
* ___Card___ can have status changed by dragging it to different ___card group___.
* ___Card___ can be related to another ___card___, or be made a ___child card___ by dragging
it to another card. In that case, application should ask it card should be related, made child card etc.
* 

---
## Non-functional features
* user can log into application using username+password and see only boards related to him

---
## Elements and phrases
Application elements and key-words crucial to understand.
### Card
A card is a basic element of the board. 

It's a task or a note.

It can contain:
* name
* type
* free text
* other cards
* references to other ___cards___
* ...more

#### Card status
Just a status of a card. Can be for example: _not started_, _blocked_, _in progress_, _finished_ etc.

#### Parent card / Child card
___Cards___ can hold other cards, as a parent/child hierarchy.

#### Card group
It's a set of ___cards___ that share a common feature, for example a status.

Card group is usually presented on a ___board___ in a form of a column which
contains many ___cards___.

### Board
Equivalent to a _project_. Consists of ___card groups___ which are usually presented in
a form of a column.

#### Board permissions
Each ___user___ that have access to a ___board___, can have different set of permissions.

___Board permissions___ can be:
* admin
* edit elements
* view only

### User
A single user that have access to different ___boards___.

Users can share ___boards___ and word on tasks together.

#### Admin user
A ___user___ that can change settings of a board or can manage access to that ___board___.

For example, ___admin user___ can share a ___board___ with another ___user___, and give 
___board permissions___ to edit, or restrict that user to only view that ___board___.


---

