* Try to reproduce the issue
  * Make sure to try and reproduce the issue in MultiSite if needed. Might need to ask user whether MultiSite is used if not specifically mentioned
* Ask user for [system report](https://matomo.org/faq/wordpress/how-do-i-find-and-copy-the-system-report-in-matomo-for-wordpress/). If they are not comfortable sharing it publicly then they could email it to us to wordpress@matomo.org
* check for any relevant errors/warnings
* To reproduce the issue you may need to enable the same plugins, to do this follow these steps:
  * Install WP CLI see https://wp-cli.org/
  * Install the same plugins using WP CLI. You can get the activated plugins from the "Active Plugins" row in the system report.
    `wp plugin install --activate $pluginname1 $pluginname2 ...`
    
    Example:
    `wp plugin install --activate gravityforms advanced-custom-fields-nav-menu-field advanced-custom-fields-pro classic-editor`

    You can use `wp plugin deactivate` and `wp plugin deactivate --uninstall` to deactivate/uninstall these plugins afterwards. Make sure you don't uninstall Matomo plugin otherwise all unpushed code changes will be lost!
* Try to reproduce again

Some plugins won't be possible to be installed if they aren't on the WordPress plugins directory. If the plugin is not available on the WP plugins directory then we might not be able to reproduce the issue. For some plugins we may download a version from an official plugin website but only if the source is trusted. We never install plugins that we receive by email from users or customers.

If we still cannot reproduce the issue, we can ask the user to add a user for us on their WordPress for the email wordpress@matomo.org using the Matomo Super User role. Then we will only have access to the Matomo part in their WordPress but not anything else.

## Helpful links

* https://bethgsanders.com/basic-wordpress-troubleshooting/
