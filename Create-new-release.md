Note: You may need to set your SVN `http-timeout` servers setting to something like 10800 (3 hours) as otherwise SVN commit may time out.

## Creating a new release of our plugin on the WP marketplace with code changes

* Add changelog entries if not done yet to `CHANGELOG.md`
* Make sure to adjust changelog for the most recent version in `readme.txt`
* Adjust the version number in `matomo.php` where it says eg `Version: 1.0.0`
* Set the same version number in `readme.txt` where it says eg `Stable tag: 1.0.0` (there is a test making sure both look the same)
* Create a PR to merge `develop` into `master`
* You will be only able to merge into `master` if tests pass
* Once you merge it will automatically update the assets dir in the WordPress SVN and therefore update our Marketplace page
* Create a new release (either through github.com or if you have [hub](https://github.com/github/hub) installed using this command) `cd scripts &&  ./create_tag.sh $VERSION_NUMBER` eg `cd scripts && ./create_tag.sh 1.0.0` 
* Execute the deploy script: `cd scripts &&  ./deploy.sh $VERSION $SVN_USERNAME $SVN_PASSWORD`. This will deploy the latest `master` to WordPress.

## Updating only the WordPress Marketplace page without code changes

Not tested yet this flow: I reckon in case we want to update our Marketplace appearance without any new release we would create a branch from `master` where we tweak the readme or assets, then we create a PR to merge this into `master`. The `Stable tag` information in the readme should NOT be updated. Once we merge into `master` the Marketplace is supposed to be updated. We then need to merge these changes likely into `develop` as well and hopefully it won't be an issue to merge `develop` into `master` next time.

It is important that basically no other code changes besides the readme.txt and/or the assets in the `.wordpress-org` folder. The below script usually checks that no other changes were made. To deploy the changes execute this script:

```
cd scripts &&  ./deploy_marketplace_only.sh $SVN_USERNAME $SVN_PASSWORD 
```

This will deploy the latest `master` to WordPress.
