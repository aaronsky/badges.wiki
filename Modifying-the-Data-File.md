# Modifying the Data File
Finding a way to easily keep the badge guide up to date is part of the new guide's mission statement. Due to limitations regarding live backend data, the badge guide uses a flat text file with all the badge data. This data file is a large file formatted in JSON and can be found [here](https://github.com/aaronsky500/starmen-badge-guide/blob/master/src/data/badges.json).

## How to modify
1. Follow the link to the data file above.
2. Select the edit button in the upper-right corner (you must have an account with GitHub).
3. Make your changes using the existing data and the spec below as a guide.
4. Make a pull request to the master branch based on your changes.

## The Spec
There are three components to the structure:

* `badges` - an array of all the badges to be loaded
* `groups` - an object where the name of each group exposes an object of group metadata to act as general group information
* `filtered_badges` - a list of all badge IDs to be excluded from the guide

### Badge spec:

* `id` - A unique identifier for the badge. This is 
* `name` - The name of the badge. Many of these are currently internal names and need changing.
* `URL` - The source address for the badge image.
* `comment` - A description of the badge. Many of these are currently incorrect or unhelpful and need changing.
* `title_tag` - 
* `link` - 
* `created_at` - The date and time a badge was created. This must be in the format `YYYY-MM-dd HH:mm:ss` and can be estimated.
* `updated_at` - The date and time a badge was last updated behind the scenes. This must be in the format `YYYY-MM-dd HH:mm:ss` and can be estimated.
* `category_tags` - An array of all the tags a badge should be categorized under. This should not exceed 10 tags per badge.
* **[OPTIONAL]** `group_id` - a text identifier for the group a badge should be a part of. Must have appropriate group metadata in groups.

### Group spec:

The groups field is itself an object where the name of each child is the name of a group. Each group name must be the same as a group_id in badges. The value of each group name must be an object with fields describing the group. Currently, only the group `title` is used.