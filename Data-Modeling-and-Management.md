# Media Collection Application
## Data Modeling: Initial Decisions & Requirements

**Status:** Preliminary design  
**Purpose:** Document the existing collection structure, established requirements, and initial database design decisions before implementation.

---
## 1. Goals and Constraints

The model needs to:
- Represent the physical media actually owned, including partial TV series and mini-series.
- Support search and filtering by title, release year, director, genre, format, and tags.
- Distinguish same-name titles, such as *Passengers* (2008) and *Passengers* (2016).
- Maintain separate wish list and owned-inventory workflows, including items acquired opportunistically.
- Support searches through both inventory and wish list items
- Preserve an application-owned identifier independently of IMDb or another external metadata provider.
-- Future work may consider including these links for additional information
- Import from, and export back to, a portable spreadsheet format.
- Avoid unnecessary complexity for a single-user, single-collection first release.

## 2. Modeling Principles

For the first version, Wishlist and Inventory will be independent tables. Each stores its own movie metadata, with mostly matching descriptive columns and a small number of workflow-specific fields. This intentionally accepts some duplicated fields in exchange for straightforward records and workflows. The API will handle transfers between the tables.

There are two supported ways to create an Inventory record:

1. **Wishlist transfer:** The API copies the movie metadata into a new Inventory record, then removes or archives the Wishlist record.
2. **Direct addition:** The user adds an opportunistically acquired item straight to Inventory without creating a Wishlist record first.

The transfer should be atomic: if creating the Inventory record fails, the Wishlist record must remain unchanged.

## 3. Proposed Entities

### Inventory
Tracks media that is physically owned. This is a distinct table from Wishlist because owned items and wished-for items support different workflows and have different operational fields.
- An item found and purchased opportunistically can be added directly to Inventory. 
- An item purchased from the Wishlist can be transferred by the API.
- Formats are stored directly on the inventory item as they are only used as a filter value and not a search value.

| Field | Purpose | Notes|
|---|---|---|
| InventoryID | Primary Key |  |
| AlphaTitle | Title adjusted for alphabetical issues | eg: (Road Warrior, Mad Max 2), (The Lorax, Lorax) | 
| DisplayTitle | Display/search title | Required |
| ReleaseYear | Distinguishes similarly named works | |
| ContentRating | Film/TV content rating | Source/rating system may need recording |
| Runtime | Runtime in minutes | Includes total runtime for media entry |
| Director | Director name(s) |	Text, Match current source data |
| Synopsis | Short descriptive summary | Text, match current data |
| Starring | Actor name(s) | Match current source data |
| CollectionID | Foreign Key | Optional; Association to a group of media |
| IMDbID | External reference | IMDb ID or URL |
| Format | Inventory-specific| DVD, Blu-ray, etc. (may contain more than one) 


### Wishlist
Tracks items I wants to acquire. It should have many of the same metadata fields to support transfer from the Wishlist to the Inventory. 

Wishlist is a separate table because it supports use cases that owned inventory does not:
- Gift searches: identify items someone could buy as a gift.
- Shopping checks: quickly check whether an item is already owned or still missing.

Transfers from Wishlist to Inventory should also populate genres to the Inventory-Genre junction table.

| Field | Purpose | Notes|
|---|---|---|
| WishlistID | Primary Key |  |
| AlphaTitle | Title adjusted for alphabetical issues | eg (Road Warrior, Mad Max 2), (The Lorax, Lorax) | 
| DisplayTitle | Display/search title | Required |
| ReleaseYear | Distinguishes similarly named works | |
| Rating | Film/TV content rating | Source/rating system may need recording |
| Runtime | Runtime in minutes	Meaning for multi-season sets needs a decision |
| Director | Director name(s) |	Match current source data |
| Genres | GenreID list | Multiple values may apply |
| Synopsis | Short descriptive summary | Optional |
| Starring | Actor name(s) | Match current source data |
| CollectionID | Foreign Key | Association to a group of media |
| IMDbID | External reference | IMDb ID or URL |


### Collections
Represents a named grouping of related Items, particularly TV series, franchises, or other sets that may be only partially owned. 
- One Collection can have many Inventory records.
- One Collection can have many Wishlist records.
- An Inventory or Wishlist record can belong to zero or one Collection.

| Field | Purpose | Notes|
|---|---|---|
| CollectionID | Primary Key | Required |
| Name | Collection name | Television series, franchise, or other grouping |


### Genres
A defined list of Genres and what they mean, used repeatedly to describe, filter, and report on media in the Inventory and Wishlist tables.

| Field | Purpose | Notes|
|---|---|---|
| GenreID | Primary Key | Required |
| Name | Full name |  |
| Description | Definition  |  |

### Inventory-Genre Junction
Creates a relationship between the actively owned media and its genres. 
- Does not include items on the Wishlist. The Wishlist will list genres on the row. 
-the combination of InventoryID and GenreID should be the composite primary key.

| Field | Purpose | Notes|
|---|---|---|
| GenreID | Foreign Key | |
| InventoryID | Foreign Key |  |

## 4. Data Management
Wishlist records are deleted only after the Inventory record and all associated relationships have been successfully created and confirmed.
1. Read the Wishlist record.
2. Create the Inventory record.
3. Copy the CollectionID.
4. Create the Inventory-Genre relationships.
5. Confirm all records were successfully created.
6. Delete the original Wishlist record.
7. Commit the transaction.
If anything fails, roll back the operation and retain the Wishlist record.