## Creating a new release of our plugin on the WP marketplace with code changes

* Adjust the version number in `matomo.php` where it says eg `Version: 1.0.0`
* Set the same version number in `readme.txt` where it says eg `Stable tag: 1.0.0` (there is a test making sure both look the same)
* Create a PR to merge `develop` into `master`
* You will be only able to merge into `master` if tests pass
* Once you merge it will automatically update the assets dir in the WordPress SVN and therefore update our Marketplace page
* Create a new release (either through github.com or if you have hub installed using this command) `cd scripts &&  ./create_tag.sh $VERSION_NUMBER` eg `cd scripts && ./create_tag.sh 1.0.0` 

The GitHub action [WordPress Plugin Deploy](https://github.com/marketplace/actions/wordpress-plugin-deploy) will push the plugin to WordPress Marketplace on every tag.

## Updating only the WordPress Marketplace page without code changes

We are using the [WordPress Plugin Readme/Assets Update](https://github.com/marketplace/actions/wordpress-plugin-readme-assets-update) GitHub action to be able to make changes on the Marketplace without needing to release a new version of our plugin and without our users needing to download an update.

I'm not fully sure how this works. I reckon in case we want to update the Marketplace without any new release we would create a branch from `master` where we tweak the readme or assets, then we create a PR to merge this into `master`. The `Stable tag` information in the readme should NOT be updated. Once we merge into `master` the Marketplace is supposed to be updated. We then need to merge these changes likely into `develop` as well and hopefully it won't be an issue to merge `develop` into `master` next time.

As they mention in the GitHub action it is important that basically no other code changes besides the readme.txt and/or the assets in the `.wordpress-org` folder.
