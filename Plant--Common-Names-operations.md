### Common Names for Plants

#### Definitions
A Common Name is an alternate, language-specific name for a plant (for example, `Snake plant` in `en`, `Espada-de-São-Jorge` in `pt`).

---

### At a glance
- Public plants:
  - You can add Common Names via a dedicated Add Common Name page.
  - You cannot edit or delete existing Public plant Common Names via the standard UI (admin/moderated only).
- User-plants:
  - Manage your own Common Names inline on the Edit User-plant page (add, edit, delete rows).
- Copying a Public plant:
  - All Common Names on the Public plant are copied to your new User-plant at the time of copying.
  - After copying, the User-plant’s Common Names are independent; later changes on the Public plant do not sync to your copy (and vice versa).
- API `?lang=<code>` behavior:
  - Public plants: the API can override `alias` with the first Common Name in that language.
  - User-plants: the API can override `alias` with your User-plant’s Common Name in that language.
  - There is no fallback from a User-plant to the Public plant; the User-plant uses its own (copied or subsequently edited) Common Names.
- Validation rules:
  - Unique per plant and language (case-insensitive), whitespace normalized automatically.

---

### Prerequisites
- You are logged in to Open Plantbook.
- For editing User-plant Common Names: you own the plant.
- For adding Public plant Common Names: you are browsing Public plants.

---

### Managing Common Names for Public plants

#### Where to add
- Go to `Menu → Browse Plants`.
- Search for the plant.
- In the results, click the `+` button in the `Other Common Names` column to open the Add Common Name page for that plant.

#### Add a Common Name (Public plant)
1. On the Add Common Name page, review the Existing Common Names table (if any).
2. Fill in the form:
   - `Name`: the common name text (e.g., `Spider plant`).
   - `Language`: select the language code (e.g., `English`, `Spanish`).
3. Optional autocomplete: as you typed at least 3 letters, suggestions may appear; selecting one fills `Name` and `Language`.
4. Click `Save`.

What happens on save:
- Leading/trailing spaces are stripped; multiple internal spaces are collapsed.
- If a duplicate exists (same language, case-insensitive), you’ll see: `This common name already exists for this plant in this language.`

Permissions: You can only add; editing/deleting existing Public plant Common Names is not available in the standard UI.

---

### Managing Common Names for your User-plants

#### Where to edit
- Go to `Menu → My Plants`.
- Find your plant and click `Edit`.
- Scroll to the `Common Names` section. You’ll manage rows inline (an inline formset).

Note: The `+` button in Browse Plants is for Public plants. Editing of User-plant Common Names happens on the User-plant Edit page.

#### Add Common Names (User-plant)
1. Click `Add another` (or use the provided blank rows).
2. For each new row, enter:
   - `Name`: the common name text.
   - `Language`: choose a code like `English`, `Spanish` from the dropdown.
3. Click `Save` at the bottom.

On save:
- Empty rows are ignored/removed.
- Whitespace in names is normalized automatically.

#### Edit an existing Common Name (User-plant)
1. Update the `Name` and/or `Language` on the row.
2. Click `Save`.

#### Delete a Common Name (User-plant)
1. Tick the `Delete` checkbox on the row.
2. Click `Save`.

Tip: Clearing the `Name` field entirely also removes the row when saved.

---

### Copying a Public plant — what happens to Common Names
- When you copy a Public plant to `My Plants` (creating a User-plant):
  - All Common Names from the Public plant are copied to your new User-plant.
  - Your User-plant then owns these Common Names; you can edit or delete them independently on the User-plant Edit page.
  - Future edits to the Public plant’s Common Names do not affect your User-plant, and your changes do not affect the Public plant.
- API behavior for User-plants: Because the Common Names are copied, the `?lang=<code>` alias override will work for your User-plant using the copied names (and any you add later). There is no fallback to the Public plant needed.

How to proceed after copying:
1. Go to `My Plants → Edit` your copied plant.
2. Review the Common Names that were copied. Adjust, add, or delete as needed in the inline `Common Names` section.
3. `Save` to store your changes.

---

### Autocomplete
- On either the Public plant Add Common Name page or inline User plant Common Names section, typing at least 3 letters in `Name` may show autocomplete suggestions. Selecting a suggestion also sets the `Language` for you (you can change it if needed).

---

### API behavior with `?lang=<code>`
- Endpoint: `GET /api/v1/plant/detail/<pid>/` supports optional query parameter `lang`.
- `lang` must be exactly two letters (ISO 639-1), case-insensitive (e.g., `en`, `ES`). Invalid values (e.g., `english`, `e`, `pt-BR`) return `400`.
- For Public plants:
  - If a Common Name exists for `lang`, the response `alias` is overridden by the first matching Common Name.
- For User-plants:
  - If a User-plant Common Name exists for `lang` (including those copied from the Public plant), the response `alias` is overridden by the first matching Common Name.
  - There is no fallback to the Public plant’s Common Names; the User-plant uses its own set.
- Without `?lang`, the original `alias` remains unchanged.

Example:
- Public plant has `Name="Espada-de-São-Jorge"`, `Language=pt`.
  - `GET /api/v1/plant/detail/<pid>/?lang=pt` returns that Portuguese name as `alias`.
- You copy that plant; your new User-plant now also has `pt: Espada-de-São-Jorge`.
  - `GET /api/v1/plant/detail/<pid>/?lang=pt` on your User-plant returns the Portuguese name as `alias` using the copied Common Name.


---

### Validation rules and duplicates
- Uniqueness:
  - Public plants: Each plant, language, name must be unique.
  - User-plants: Each user_plant, language, name must be unique.
- Case-insensitive comparison: `"Aloe Vera"`, `"aloe vera"`, and `"Aloe   Vera"` are treated the same after normalization.
- Whitespace normalization: Leading/trailing spaces are removed; internal multiple spaces collapse to a single space.

Note on copying:
- During the copy operation, the system creates separate Common Name records on your User-plant using the normalized values from the Public plant. Since this is a new plant instance, uniqueness within the User-plant is preserved. Later, you can freely modify or delete these names.

You may see this error when a duplicate is detected: `This common name already exists for this plant in this language.`

---

### How Common Names are used
- Search: Searching by alias also considers Common Names, improving discoverability in multiple languages.
- UI: After copying, your User-plant displays and manages its own Common Names (originally copied from Public, plus any you add). Public plant Common Names are not shown as a separate, read-only list for User-plants, because the copies belong to your User-plant.
- API: With `?lang=<code>`, the returned `alias` can be language-specific as described above, using the plant’s own Common Names.

---

### Troubleshooting
- I can’t find the `+` button to add a Common Name.
  - Make sure you’re in `Browse Plants` (Public plants). The `+` is not shown in `My Plants`.
- I don’t see the Common Names section on the edit page.
  - Ensure you’re editing a User-plant you own.
- I get a duplicate error but the text looks different.
  - The system trims extra spaces and ignores letter case. Try a different variant or language, or remove the duplicate row.
- `?lang=<code>` didn’t change my User-plant alias after copying.
  - Ensure the requested language exists in your User-plant’s Common Names. Although names are copied from the Public plant, you may have removed or changed them.

---

### FAQ
- Does changing Common Names change the `Default Common Name or Alias` field?
  - No. The Alias is your default name. `?lang` only affects API responses for that request.
- Can I bulk import Common Names?
  - Not in bulk via the UI. For User-plants, add multiple rows in the inline formset and save.
- Can different users use the same Common Name for their own User-plants?
  - Yes. Uniqueness is per plant instance, not global across all users.
- Can I edit or delete Public plant Common Names?
  - Not via the standard UI on the Public plant. Once copied to your User-plant, you can edit/delete your copies freely. Contact us if you see a mistake in Public common names.
- If the Public plant later adds new Common Names, will my User-plant receive them automatically?
  - No, if User plant has at least one Common name. The copy happens once at creation. Subsequent changes are not synced. However, if your User plant has no own Common names then new Public plant's common names will be visible in UI.

---