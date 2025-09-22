## Definitions

* Public-Plant - a plant in Public Database which cannot be directly modified by a user.
* User-Plant - a plant in User's Database. A user can find own User-Plants in "My Plants". 
* Plant-ID (PID) - a unique identifier of a plant in the database. It is generated based on "Scientific name" of the plant.

**NOTE:** Only unique Plant-IDs for a user (in "My Plants") are allowed. If you try
  to create/copy a plant with existing Plant-ID (in "My Plants") then you will see an error message.

* Users can create a new User-Plant by either:
  + Creating brand-new plant
  + Editing or Copying Public-Plant
  + Copying other user's plant
  
Both Public-Plants and User-Plants are searchable in "Browse DB" menu item and visible to all users.

## Operations

### Public-Plant operations

You can find Public-Plants in "Browse DB" menu item by selecting "Public" radio button. Then use corresponding to a
plant
operation button on the right side of the list of found plants.
You can edit or copy (use as template) a Public-Plant. The new/modified plant will be saved in "My Plants".

#### Edit

**NOTE:** Edit operation does not allow modification of "Scientific name" of the plant.

Use this operation when:
* You found a mistake in a Public-Plant. E.g.: You would like to change environmental thresholds for the same plant. 
* (**NOT IMPLEMENTED**) You would like to add new alias or name in your local language.
* You would like to add new information or a new image for the plant.

#### Copy
   Use this operation when:

* You wish to create a new plant based on existing Public-Plant (use as template)
  In this case, you typically modify "Scientific name" of the plant and because of that the new Plant-ID (PID) will be
  generated.

### User-Plant operations

There are two types of User-Plant: your own and other users' User-Plants. You can copy, edit and delete your own
User-Plants. Also, you can Copy (use as templates) own and someone else's User-Plants for new plants.
You can find own User-Plants in "My Plants" menu item. You can find other users' User-Plants in "Browse DB" menu item by
selecting "User" radio button. Then use corresponding to a plant operation button on the right side of the list of found
plants.

### Own User-Plant operations

Own plant operations are available in "My Plants" menu item. You can copy, edit and delete your own plant by using
corresponding button on the right side of the list of your plant. To create a new User-Plant use "Add Plant" menu item.

#### Create
   Use this operation when you would like to create a new
   User-Plant. [You can create by using "Add Plant" menu item.](/How-to-add-a-new-Plant.md)

#### Copy
   Use this operation when would like to use your own plant as template for a new one.
   You have to modify "Scientific name" of the plant because only unique Plant-IDs (for a user) are allowed in the
   database.

#### Link

This is special operation is available only when you are copying someone else's User-Plant. This operation is to address
a limitation in the Home-Assistant integration which only allow to add Public-Plants or own User-Plants to the HASS. So,
if you need to add someone else's User-Plant to the HASS you have to use Copy operation (in Open Plantbook UI) in
"Browse DB" and then Link (radio button) operation in the "Copy User-Plant" UI form.
This operation creates a link to the User-Plant in "My Plants" and allows to add it to the HASS. All modifications of
the original linked plant will be reflected in the HASS and in My Plants. The linked plants cannot be edited and read
only.

**P.S.** You can also simply Copy someone else's User-Plant, but you have to modify any field of the plant (simple
duplicates are not allowed to keep database in order). If you have no intention to modify the plant then please use Link
operation.

#### Edit
   Use this operation when you would like to modify your own User-Plant. You can change any field of the plant except
   "Scientific name".

#### Delete
   Use this operation when you would like to remove your own User-Plant from the database.

#### Managing Common Names

For Public plants:
- Navigate to:
  - Browse plants: /browse-db/
- Add a common name to a public plant:
  - From the search results table, click the “+” button (Add a new common name) next to the plant.
  - You will be taken to the Add Common Name page for that plant.
  - Enter the Common Name.
  - Choose the Language from the dropdown (supports many languages).
  - Suggestions will appear under the Common Name field as you type (3+ characters). Clicking a suggestion will auto-fill the name and language.
  - Click Save. If the common name already exists in that language for this plant, you will see an error message.
  - On success, you will be redirected back to the plant details page and see a success message.
- Viewing existing common names:
  - On the Add Common Name page, you can see a table of Existing Common Names for that plant.
  - In Browse Plants results:
    - For public plants: Other Common Names column lists the attached common names.
    - For user plants (or My Plants): If no direct common names exist on the user plant, the UI shows the public plant’s common names (with an indicator “from Public plant”).

For User-Plants:


### Other users' User-Plant operations

You can find other users' User-Plants in "Browse DB" menu item by
selecting "User" radio button. Then use corresponding to a plant operation button on the right side of the list of found
plants.

#### Copy
   Use this operation when you would like to correct or add information to someone else's plant or use the plant as
   template for a new plant.


