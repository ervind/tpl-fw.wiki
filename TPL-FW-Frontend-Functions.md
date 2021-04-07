## TPL_FW()->register_settings_page( array $params );

Creates a settings page in your WP-Admin. $params is an array with the following attributes:
* **(string) name:** Slug of your menu page (lowercase letters and underscores only)
* **(string) page_title:** The page title of the settings page
* **(string) menu_title:** The title of the settings page displayed in the WP-Admin menu
* **(string) capability:** What capability the user needs to access this settings page
* **(string) menu_slug:** A sanitize_key() compatible slug that's used in generating the setting page's unique URL (so it needs to be unique as well)
* **(callable) function:** The function's name that will populate the contents of the settings page
* **(string) menu_func:** Which one of WP's menu generator function to be used to create the page (e.g. add_menu_page, add_submenu_page, add_options_page, etc.)
* **(string) icon_url:** Same as the add_menu_page() function's $icon_url parameter in WordPress
