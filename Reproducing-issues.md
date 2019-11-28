* Try to reproduce the issue
  * Make sure to try and reproduce the issue in MultiSite if needed. Might need to ask user whether MultiSite is used if not specifically mentioned
* Ask user for system report
* check for any relevant errors/warnings
* To reproduce the issue you may need to enable the same plugins
* Install WP CLI see https://wp-cli.org/
* Install the same plugins using WP CLI. You can get the activated plugins from the "Active Plugins" row in the system report.
    `wp plugin install --activate $pluginname1 $pluginname2 ...`
    
    Example:
    `wp plugin install --activate gravityforms advanced-custom-fields-nav-menu-field advanced-custom-fields-pro classic-editor`

    See below for more information about generate above command
* Try to reproduce again

### Generating install, deactivate and uninstall command from system report

The system report shows plugins comma separated and it includes the full name of the plugin like `add-admin-css/add-admin-css.php, admin-menu-editor-pro/menu-editor.php`. However, `wp plugin` expects a space separated formate like this `add-admin-css admin-menu-editor-pro`. You can easily generate the WP command by using the script in `scripts/generate_wp_plugins_command.php` like this:

    `php scripts/generate_wp_plugins_command.php add-admin-css/add-admin-css.php, admin-menu-editor-pro/menu-editor.php`

This will generate the command `wp plugin install add-admin-css admin-menu-editor-pro`.

If you want to later deactivate these plugins again or even uninstall them, then you can add `uninstall` or `deactivate` as the first parameter:

    `php scripts/generate_wp_plugins_command.php uninstall add-admin-css/add-admin-css.php, admin-menu-editor-pro/menu-editor.php`

    `php scripts/generate_wp_plugins_command.php deactivate add-admin-css/add-admin-css.php, admin-menu-editor-pro/menu-editor.php`