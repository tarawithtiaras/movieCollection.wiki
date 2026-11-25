Welcome to the movieCollection wiki!

This will document decisions, structures, and useful information for anyone wanting to duplicate efforts for their own media collections.

Movie Database: MVP Scope
## 1. Application and access
- Hosted web application.
- Accessible through TaraWithTiaras, likely via a subdomain.
- Usable across devices, including mobile.
- Relational database behind the application.
- Initial focus on search, retrieval, and basic collection management.
The Google Drive spreadsheet remains available as a portable backup and import/export format.

## 2. Core functionality
### Inventory
- Import existing owned collection.
- Browse owned media.
- Search by title.
- Filter by:
  - Release year
  - Director
  - Genre
  - Format
  - Collection
- View individual media details.
- Distinguish movies with identical titles using release year.
- Identify owned seasons and box sets.
### Wishlist
- Add items you want to acquire.
- Search and filter Wishlist items.
- Identify whether something is owned or still wanted.
- Support gift searches.
- Associate Wishlist items with Collections.
- Transfer acquired items into Inventory.
### Collections
- Create named Collections.
- Associate Inventory and Wishlist records with a Collection.
- See what's owned and what's missing.
- Identify missing TV seasons.
- Track franchises and actor collections.
- Manually assign all Collection membership.
### Genres
- Maintain a defined Genre lookup table.
- Associate multiple genres with Inventory records.
- Store GenreIDs as a list on Wishlist records.
- Transfer Genre associations when Wishlist items become Inventory items.

## 3. Data and metadata
The established model includes:
- Application-generated InventoryID and WishlistID.
- Required IMDbID as an external reference.
- DisplayTitle and AlphaTitle.
- ReleaseYear.
- ContentRating.
- Runtime.
- Director.
- Starring.
- Synopsis.
- CollectionID.
- Format on Inventory records.

### Additional decisions:
- One Inventory record represents one physical package.
- Multiple formats can be represented in one Format field.
- Individual TV seasons are separate records.
- Complete box sets are represented as one record with combined runtime.
- No Tags.
- No Shopping links.
- No separate Person table at this time (to accomodate my sister's collection).

## 4. Acquisition workflow

When an item is acquire from the Wishlist:
1. Retrieve the Wishlist record.
2. Create the Inventory record.
3. Copy the metadata.
4. Preserve CollectionID.
5. Create Inventory-Genre relationships.
6. Confirm successful creation.
7. Delete the Wishlist record.
8. Commit the transaction.
If anything fails, the original Wishlist record remains.

Direct additions to Inventory must also be supported.

## 5. Import and export
- Import the existing spreadsheet into the database.
- Preserve application IDs when available.
- Keep IMDb IDs separate from application IDs.
- Export collection data back into a portable spreadsheet.
- Maintain the spreadsheet as an independent representation of the collection.