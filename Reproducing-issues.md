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

    You can use `wp plugin deactivate` and `wp plugin deactivate --uninstall` to deactivate/uninstall these plugins afterwards. Make sure you don't uninstall Matomo plugin otherwise all unpushed code changes will be lost!
* Try to reproduce again

## Helpful links

* https://bethgsanders.com/basic-wordpress-troubleshooting/
