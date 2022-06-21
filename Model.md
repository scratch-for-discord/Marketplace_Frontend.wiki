<!-- Model -->

_(In Development)_

***

## Definitions

- "**Marketplace Project**" : Object congregating content and their developers disposed in the marketplace.
- "**Content Category**" : Category of a defined content.

## Content Category

- **Toolbox Category (blocks)**
- **Template _(pre-mades)_** _(feasibility to be determined: Redo approval)_
- **Language** _(feasibility to be determined: Redo approval)_
- **Theme** _(feasibility to be determined: Redo approval)_

## Marketplace Permissions

- **Marketplace Director** _(Account which its respective discord account have [the official s4d discord server "CEO" role](<@932651844457607221>))_
- **Marketplace Administrator** _(Account which its respective discord account have [the official s4d discord server "Lead Developer" role](<@932655225075011614>) or [the official s4d discord server "Community Leader" role](<@932651844457607220>))_
- **Marketplace Moderator** _(Account which its respective discord account have [the official s4d discord server "Staff Developer" role](<@932656106562547783>) or [the official s4d discord server "Community Staff" role](<@932655079402655784>))_
- **Marketplace Public**

## Search

### Project

**Sorting**

sort by
- **Popular** (greatest vote ratio)
- **Bookmarked** (greatest bookmark count)
- **Downloaded** (greatest download count)
- **New** (closest creation date)
- **Old** (furthest creation date)

**Filtering**

filter by
- **Content Category** ([Toolbox / Template / Language / Theme])
- **Content Filtering** ([SFW / NSFW])

### Account

**Sorting**

sort by
- **Popular** (greatest total project vote ratio)
- **Bookmarked** (greatest total project bookmark count)
- **Downloaded** (greatest total project download count)
- **New** (closest registeration date)
- **Old** (furthest registeration date)

## Objects

### Account

#### Proprieties

- **Registration Date** _(UNIX)_
- **Discord**
  - **ID**
  - **Nickname** _(official s4d discord server account "Nickname")_
  - **Avatar** _(official s4d discord server account "Avatar")_
  - **Banner** _(official s4d discord server account "Banner")_
  - **Role** _(official s4d discord server highest role)_
  - **About Me** _(official s4d discord server account "About Me")_
- **Marketplace Permission** _(except "public")_
- **Marketplace About Me** _(README.md)_
- **Active Strike** (counter)
- **Github OAuth2**
  - **Username**
  - **Avatar**

#### Interactions

**Marketplace Director**
- Edit
  - Discord
  - Marketplace About Me
- Strike
- Ban
- Delete
  - Account
  - Marketplace About Me
  - GitHub

**Marketplace Administrator**
- Edit
  - Discord
  - Marketplace About Me
- Strike
- Ban
- Delete
  - Account
  - Marketplace About Me
  - GitHub

**Marketplace Moderator**
- Edit
  - Marketplace About Me
- Strike

**Marketplace Public**
- Register
- Edit
  - Discord
  - Marketplace About Me
  - GitHub
- Delete
  - Account
  - Marketplace About Me
  - GitHub

### Project

#### Proprieties

- **Name** ([RegEx: `^\S.{0,62}\S$` `/g`](https://regex101.com/r/Gelp2s/1))
- **Description** _(README.md)_
- **Icon** (image link)
- **Creation Date** _(UNIX)_
- **Member** _(plural)_
  - Owner _(plural)_
  - Administrator _(plural)_
  - Writer _(plural)_
  - Reader _(plural)_
- **Privacy** ([Public / Unlisted / Private])
- **Filter** ([SFW / NSFW])
- **Content Category** ([Toolbox / Template / Language / Theme])
- **Content** _(plural)_
- **vote Ratio**
- **Bookmarked Count**
- **Download Count**

#### Project Permissions

- **Project Owner**
- **Project Administrator**
- **Project Moderator**
- **Project Writer**
- **Project Reader**

#### Interactions

**Marketplace Director**
- lorem ipsum

**Marketplace Administrator**
- lorem ipsum

**Marketplace Moderator**
- lorem ipsum

**Project Owner**
- lorem ipsum

**Project Administrator**
- lorem ipsum

**Project Moderator**
- lorem ipsum

**Project Writer**
- Add
  - Content
- Edit
  - Content
- Delete
  - Content

**Project Reader**
- Download
- Bookmark
- Vote
  - Upvote
  - Downvote
- Report

**Marketplace Public**
- Create
  - Project
- Download
- Bookmark
- Vote
  - Upvote
  - Downvote
- Report

## _Dependencies_

_Marketplace projects perhaps should induce a dependency file management system_

<!-- ## Annotations (footnotes) -->

