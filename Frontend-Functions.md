# Basics

In TPL-FW we use the following structure for creating settings:
1. **Settings Page:** the top level of this structure. A page inside your WP-Admin that can contain several Sections and Options
2. **Section:** a tab inside a Settings Page or a Post metabox (when used in posts instead of global settings pages). A Section can contain several Options.
3. **Option:** a setting that can store one piece or an array of data

## TPL_FW()->register_settings_page( array $params )

Creates a Settings Page in your WP-Admin. $params is an array with the following attributes:
* **(string) name:** Slug of your menu page (lowercase letters and underscores only)
* **(string) page_title:** The page title of the settings page
* **(string) menu_title:** The title of the settings page displayed in the WP-Admin menu
* **(string) capability:** What capability the user needs to access this settings page
* **(string) menu_slug:** A sanitize_key() compatible slug that's used in generating the setting page's unique URL (so it needs to be unique as well)
* **(callable) function:** The function's name that will populate the contents of the settings page
* **(string) menu_func:** Which one of WP's menu generator function to be used to create the page (e.g. add_menu_page, add_submenu_page, add_options_page, etc.)
* **(string) icon_url:** Same as the add_menu_page() function's $icon_url parameter in WordPress
* **(string) parent_slug:** menu_slug of the parent menu item if menu_func == add_submenu_page
* **(string) post_type:** slug used for matching with sections

## TPL_FW()->register_section( array $params )

Creates a Section inside a Settings Page or a Post Metabox. $params is an array with the following attributes:
* **(string) name:** Slug of your Section (lowercase letters and underscores only)
* **(string) tab:** Title on the section's tab
* **(string) title:** Title (first line) of the section tab content
* **(string) description:** (optional) A short description of what's inside the section tab
* **(array) post_type:** A Setting Page's post type param or a WP post type. It will determine where to display the settings. You can connect a Section to more than one post types.

## TPL_FW()->register_option( array $params )

Creates an Option inside a Section. $params is an array with the following attributes:
* **(string) name:** Slug of your Section (lowercase letters and underscores only)
* **(string) title:** Human readable name of your option (how it is presented in WP-Admin)
* **(string) description:** (optional) You can describe the option in 1-2 sentences using this
* **(string) section:** `name` parameter (slug) of the section this option belongs to
* **(string) type:** One of the supported [Data Types](https://github.com/ervind/tpl-fw/wiki/Data-Types)
* **(string) default:** (optional) Default value of the Option. Must match the acceptable values by the Data Type
* **(boolean) repeat:** (optional) Should it be a repeater option or not (Default: false)
* **(string) repeat_button_title:** (optional) What should be written on the Repeater button? Used only if repeat == true. (Default: "Add row")
* **(array) condition:** (optional) Conditional settings (see below)
* **(string) prefix:** (optional) A constant string that is put before the option when using front end functions.
* **(string) suffix:** (optional) A constant string that is put after the option when using front end functions.

### Conditional settings

With the `condition` parameter you can show/hide options in WP-Admin based on different settings. Condition is an array of arrays, so that you can set up multiple conditions for the same option.

```php
// Example: an option that is only displayed if foo (boolean) option is set to true
TPL_FW()->register_option( [
	"name"			=> 'bar',
	"title"			=> __( 'Bar', 'tpl-fw' ),
	"section"		=> 'some_section',
	"type"			=> 'text',
	"condition"		=> [
		[
			"type"			=> 'option',
			"name"			=> 'foo',
			"relation"		=> '=',
			"value"			=> true,
		]
	],
] );
```

Conditions can have the following parameters:
* **(string) type:** The type of the relation - what the appearance of this option is related to. Possible values: "option", "post", "page", "taxonomy"
* **(string) name:** The name of the entity this setting is related to. In case of "option" condition type it's the name of an option you registered before. In case of "post" it can be "type" (for post type-based conditions) or "id" (for post ID based conditions). In case of "page" it's always "template". In case of "taxonomy" it's always the taxonomy name, e.g. "category".
* **(string) relation:** Can be "=", "!=", "<", ">"
* **(string) value:** What value should we check for based on the type and name settings? E.g. if type is "option" and name is "foo", it will check against the value of a registered option with the name "foo". The value format depends on the Data Type of the related option.
