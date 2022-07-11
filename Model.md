<!-- # S4D︱Marketplace - Frontend︱Model -->

_Due to the recent functioning change with GitHub-Managed Projects, this model could be deprecated_

## Marketplace Projects

Stored and Managed in GitHub (using PR, and custom checks)

## Content Category

- **Toolbox Category (blocks)**
- **Template _(pre-mades)_**
- **Language _(not sure)_**
- **Theme**

## Marketplace Permissions

- **Marketplace Director** _(Account which its respective discord account have [the official S4D discord server "CEO" role](<@932651844457607221>))_
- **Marketplace Administrator** _(Account which its respective discord account have [the official S4D discord server "Lead Developer" role](<@932655225075011614>) or [the official S4D discord server "Community Leader" role](<@932651844457607220>))_
- **Marketplace Moderator** _(Account which its respective discord account have [the official S4D discord server "Staff Developer" role](<@932656106562547783>) or [the official S4D discord server "Community Staff" role](<@932655079402655784>))_
- **Marketplace Public**

## Search

### Account

**Sorting**

sort by
- **Popular** (greatest total project vote ratio)
- **Bookmarked** (greatest total project bookmark count)
- **Downloaded** (greatest total project download count)
- **New** (closest registeration date)
- **Old** (furthest registeration date)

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

## Strike

Moderating Entity Condemning an Account.

### Possible Reasons

- #### Low Gravity

  - Inappropriate
    - Naming
    - Description
  - Abusively Non-working Content
  - Corrupted file

- #### Medium Gravity

  - Incorect Filter _(NSFW instead of SFW and vice-versa)_
  - Spam blocks
  - Leading users to abnormal activity (saying it will do something different)
  - Self promoting

- #### High Gravity
  
  - Harrassement
  - Racism
  - Promoting Violence
  - Intentional [Discord ToS](https://discord.com/terms) Breaking
  - Intentional [Discord Developer ToS](https://discord.com/developers/docs/policies-and-agreements/terms-of-service) Breaking

- #### Extreme Gravity
 
  - Illegal Activity _(Lawbreaking, Drugs, Weapons Promotion)_
  - Malicious Content _(Virus, Trojan, Token-grabber, Etc...)_

### Activeness

An active strike is a strike that is accounted in strike points system.

- **Duration** : 3 Months

### Gravity Points Given

- **Low** : 1
- **Medium** : 2
- **High** : 3
- **Extreme** : Instant Ban
- **Recidivism** : +1 from the previous same reason strike given

### Penalty

- **Trigger** : ≥ 6 Active Strikes Points
- **Sentence** : Ban

## Objects

### Account

#### Proprieties

- **Registration Date** (UNIX)
- **Discord**
  - **ID**
  - **Nickname** _(official S4D discord server account "Nickname")_
  - **Avatar** _(official S4D discord server account "Avatar")_
  - **Banner** _(official S4D discord server account "Banner")_
  - **Role** _(official S4D discord server highest role)_
- **Marketplace Permission** _(except "public")_
- **Marketplace About Me** _([Markdown -> HTML](https://www.npmjs.com/package/showdown))_
- **Strikes**
  - **Active Strikes Points**
  - **Active Strikes**
  - **Inactive Strikes**
- **Github OAuth2**
  - **Username**
  - **Avatar**

#### Interactions

**Marketplace Director**

- Assign
  - Strike
- Unassign
  - Strike
- Edit
  - Marketplace About Me
- Delete
  - Account
  - Marketplace About Me
  - GitHub

**Marketplace Administrator**

- Assign
  - Strike
- Unassign
  - Strike
- Edit
  - Marketplace About Me
- Delete
  - Account
  - Marketplace About Me
  - GitHub

**Marketplace Moderator**

- Assign
  - Strike
- Unassign
  - Strike
- Edit
  - Marketplace About Me
- Delete
  - Marketplace About Me

**Marketplace Public**

- Register
- Edit
  - Marketplace About Me
  - GitHub
- Delete
  - Account
  - Marketplace About Me
  - GitHub

### Project

Object congregating content and their developers disposed in the marketplace.

#### Proprieties

- **ID** (Starting with "`p-`")
- **Name** ([RegEx: `^\S.{0,62}\S$` `/g`](https://regex101.com/r/Gelp2s/1))
- **Description** _([Markdown -> HTML](https://www.npmjs.com/package/showdown))_
- **Icon** (image link) _(optional)_
- **Creation Date** (UNIX)
- **Members** _(plural)_
  - Owner _(plural)_
  - Administrator _(plural)_
  - Writer _(plural)_
  - Reader _(plural)_
- **Privacy** ([Public / Unlisted / Private])
- **Filter** ([SFW / NSFW])
- **Officiality** ([Official / Unofficial]) _(only set by Marketplace Administrators and Marketplace Director)_
- **Content Category** ([Toolbox / Template / Language / Theme])
- **Content** _(plural)_
- **Votes**  
  - **Upvote Count**
  - **Downvote Count**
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

- Download
- Bookmark
- Vote
  - Upvote
  - Downvote
- Add
  - Description
  - Icon
  - Member
    - Project Owner
    - Project Administrator
    - Project Moderator
    - Project Writer
    - Project Reader
- Edit
  - Name
  - Description
  - Icon
  - Members
    - Project Owner _(demote only if an owner remains)_
    - Project Administrator
    - Project Moderator
    - Project Writer
    - Project Reader
  - Filter
  - Privacy
  - Officiality
  - Content
- Delete
  - Project
  - Description
  - Icon
  - Member
    - Project Owner _(only if an owner remains)_
    - Project Administrator
    - Project Moderator
    - Project Writer
    - Project Reader
  - Content

**Marketplace Administrator**

- Download
- Bookmark
- Vote
  - Upvote
  - Downvote
- Add
  - Description
  - Icon
  - Member
    - Project Owner
    - Project Administrator
    - Project Moderator
    - Project Writer
    - Project Reader
- Edit
  - Name
  - Description
  - Icon
  - Members
    - Project Owner _(demote only if an owner remains)_
    - Project Administrator
    - Project Moderator
    - Project Writer
    - Project Reader
  - Filter
  - Privacy
  - Officiality
  - Content
- Delete
  - Project
  - Description
  - Icon
  - Member
    - Project Owner _(only if an owner remains)_
    - Project Administrator
    - Project Moderator
    - Project Writer
    - Project Reader
  - Content

**Marketplace Moderator**

- Download
- Bookmark
- Vote
  - Upvote
  - Downvote
- Add
  - Description
  - Icon
  - Member
    - Project Owner
    - Project Administrator
    - Project Moderator
    - Project Writer
    - Project Reader
- Edit
  - Name
  - Description
  - Icon
  - Members
    - Project Owner _(demote only if an owner remains)_
    - Project Administrator
    - Project Moderator
    - Project Writer
    - Project Reader
  - Filter
  - Privacy
  - Content
- Delete
  - Description
  - Icon
  - Member
    - Project Owner _(only if an owner remains)_
    - Project Administrator
    - Project Moderator
    - Project Writer
    - Project Reader
  - Content

**Project Owner**

- Download
- Bookmark
- Vote
  - Upvote
  - Downvote
- Add
  - Description
  - Icon
  - Members
    - Project Owner
    - Project Administrator
    - Project Moderator
    - Project Writer
    - Project Reader
  - Content
- Edit
  - Name
  - Description
  - Icon
  - Members
    - Project Owner _(only grant)_
    - Project Administrator
    - Project Moderator
    - Project Writer
    - Project Reader
  - Filter
  - Privacy
  - Content
- Delete
  - Project
  - Description
  - Icon
  - Member
    - Project Administrator
    - Project Moderator
    - Project Writer
    - Project Reader
  - Content
- Leave
- Report

**Project Administrator**

- Download
- Bookmark
- Vote
  - Upvote
  - Downvote
- Add
  - Description
  - Icon
  - Members
    - Project Moderator
    - Project Writer
    - Project Reader
  - Content
- Edit
  - Name
  - Description
  - Icon
  - Member
    - Project Moderator
    - Project Writer
    - Project Reader
  - Filter
  - Privacy
  - Content
- Delete
  - Description
  - Icon
  - Members
    - Project Moderator
    - Project Writer
    - Project Reader
  - Content
- Leave
- Report

**Project Moderator**

- Download
- Bookmark
- Vote
  - Upvote
  - Downvote
- Add
  - Description
  - Icon
  - Content
- Edit
  - Name
  - Description
  - Icon
  - Filter
  - Privacy
  - Content
- Delete
  - Description
  - Icon
  - Content
- Leave
- Report

**Project Writer**

- Download
- Bookmark
- Vote
  - Upvote
  - Downvote
- Add
  - Content
- Edit
  - Content
- Delete
  - Content
- Leave
- Report

**Project Reader**

- Download
- Bookmark
- Vote
  - Upvote
  - Downvote
- Leave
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

### Content

#### Proprieties

- **Name** ([RegEx: `^\S.{0,62}\S$` `/g`](https://regex101.com/r/Gelp2s/1))
- **Description** _([Markdown -> HTML](https://www.npmjs.com/package/showdown))_
- **Last Update Date** (UNIX)
- **File**

#### Interactions

Managed by its bound marketplace project

### Report

#### Proprieties

- **Reason** ([RegEx: `^\S.{0,62}\S$` `/g`](https://regex101.com/r/Gelp2s/1))
- **Gravity** ([Low / Medium / High / Extreme])
- **Description** _([Markdown -> HTML](https://www.npmjs.com/package/showdown))_
- **Creation Date** (UNIX)
- **Target** _(Discord Account ID)_
- **Reporter** _(Discord Account ID)_

#### Interactions

Managed by its bound object

### Strike

#### Prorieties

- **Reason** _([Markdown -> HTML](https://www.npmjs.com/package/showdown))_
- **Gravity** ([Low / Medium / High / Extreme])
- **Description** _([Markdown -> HTML](https://www.npmjs.com/package/showdown))_
- **Date** (UNIX)
- **Target** _(Discord Account ID)_
- **Moderator** _(Discord Account ID)_

#### Interactions

Managed by its bound account

## _Dependencies_

_Marketplace projects perhaps should induce a dependency file management system_

<!-- ## Annotations (footnotes) -->
