# Google Sheets changes for the updated menu

## Site_Settings
Set:
- `entree_price` = `10`
- `combo_description` = `Choose any entree with a side and drink, or any entree with two sides.`

## Menu_Items
Add these two columns if they do not already exist:
- `vegetarian`
- `gluten_free`

Use `TRUE` or `FALSE`.

Recommended dietary flags:
- Vegetarian Dumplings: vegetarian `TRUE`, gluten_free `FALSE`
- Z's Wild Chips: vegetarian `TRUE`, gluten_free `TRUE`
- Irresistible Pickled Cucumber: vegetarian `TRUE`, gluten_free `TRUE`
- Gluten Free Fried Rice: vegetarian `FALSE`, gluten_free `TRUE`
- Rice Cake with Picked Vegetable and Sausage: vegetarian `FALSE`, gluten_free `TRUE`
- Pea with Mushroom: vegetarian `TRUE`, gluten_free `TRUE`

## Add these two side rows
Use `section = chip` because the site's existing internal section key for sides is still `chip`.

### Rice Cake with Picked Vegetable and Sausage
- item_id: `rice-cake-picked-vegetable-sausage`
- section: `chip`
- sort_order: `30`
- name: `Rice Cake with Picked Vegetable and Sausage`
- description: replace with your final description
- image_key: `rice-cake-picked-vegetable-sausage`
- image_url: leave blank
- badge: leave blank
- vegetarian: `FALSE`
- gluten_free: `TRUE`
- active: `TRUE`
- sold_out: `FALSE`

Image file:
`src/assets/images/menu/rice-cake-picked-vegetable-sausage.webp`

### Pea with Mushroom
- item_id: `pea-with-mushroom`
- section: `chip`
- sort_order: `40`
- name: `Pea with Mushroom`
- description: replace with your final description
- image_key: `pea-with-mushroom`
- image_url: leave blank
- badge: leave blank
- vegetarian: `TRUE`
- gluten_free: `TRUE`
- active: `TRUE`
- sold_out: `FALSE`

Image file:
`src/assets/images/menu/pea-with-mushroom.webp`

The site reads the item name and description from Google Sheets, so you can change either later without editing code.
