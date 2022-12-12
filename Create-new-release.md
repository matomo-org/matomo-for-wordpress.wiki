Note: You may need to set your SVN `http-timeout` servers setting to something like 10800 (3 hours) as otherwise SVN commit may time out.

## Creating a new release of our plugin on the WP marketplace with code changes

* Bump the version number in [readme.txt (Stable tag:...)](https://github.com/matomo-org/matomo-for-wordpress/blob/4.3.0/readme.txt#L7) and [matomo.php (Version:...)](https://github.com/matomo-org/matomo-for-wordpress/blob/4.3.0/matomo.php#L7). Both version numbers have to match / be the same version number. There should be also a test verifying this.
  * We always use the same major and minor version number as Matomo core. On occasion the patch number might defer. Eg if core is `4.3.0` then Matomo for WordPress version number is also `4.3.0`. If we then release meanwhile a new version of Matomo for WordPress then we make this `4.3.1`. If then Matomo core releases a `4.3.1` release then the next version number in Matomo for WordPress would be `4.3.2` and be slightly different to core. 
  * Adjust the version number in `matomo.php` where it says eg `Version: 1.0.0`
  * Set the same version number in `readme.txt` where it says eg `Stable tag: 1.0.0`
* Add any missing changelog entries if not done yet to `CHANGELOG.md`.
  * Go through the [recent commits](https://github.com/matomo-org/matomo-for-wordpress/commits) and check if any useful bug fix or new feature is mentioned in the changelog and if not, add it.
  * For example:
```
= 4.3.0 =
* Update core to 4.3.1
* Improve system report to show if there were visits in the last 5 days
```
* We don't update the changelog section in the `readme.txt` as we manage all in the `CHANGELOG.md` file. Otherwise we would need to get the changelog translated every time etc and if our coverage for translation is too low the translated plugin pages on the WP plugins directory won't appear anymore.
* Push the changes
  * `git add app matomo.php readme.txt CHANGELOG.md`
  * `git commit -m 'Update version number and changelog'`
  * `git push origin $BRANCH_NAME`
* Create a PR
* Add a reviewer and have changes reviewed
* Check the tests are green
* Merge the PR to the develop branch
* [Create a PR](https://github.com/matomo-org/matomo-for-wordpress/compare/live...develop) to merge `develop` into `live`. As name we use eg `Update live for upcoming $VERSION_NUMBER release`.

### Patching the polyfills

See https://meta.trac.wordpress.org/ticket/3791 because WordPress has some linting when committing/releasing we temporarily need to adjust polyfills until WordPress upgraded the linting to PHP 8. 

This commit shows what needs to be done 

* [commit](https://github.com/matomo-org/matomo-for-wordpress/commit/33647ad0268556260f1039a3d14e42258c4f0873) and [diff](https://github.com/matomo-org/matomo-for-wordpress/commit/33647ad0268556260f1039a3d14e42258c4f0873.diff)

```
wget https://github.com/matomo-org/matomo-for-wordpress/commit/33647ad0268556260f1039a3d14e42258c4f0873.diff
git apply 33647ad0268556260f1039a3d14e42258c4f0873.diff
rm 33647ad0268556260f1039a3d14e42258c4f0873.diff
git add app/vendor/symfony/
git diff --cached # check only these changes are included
git commit -m 'patch polyfills so we can release a new version and it passes WordPress file check'
git push origin develop
```

This will prevent an error like this:

> svn: E165001: Commit failed (details follow):
> svn: E165001: Commit blocked by pre-commit hook (exit code 1) with output:
> ***********************************
> PHP error in: matomo/tags/4.5.0/app/vendor/symfony/polyfill-mbstring/bootstrap80.php:
> Parse error: syntax error, unexpected '|', expecting variable (T_VARIABLE) in Standard input code on line 15

### Steps to be completed by the release manager

* Quick check if the release works nicely. Things are covered by test but we want to also very quickly verify manually that everything loads fine.
  * Check out the `live` branch (eg `git checkout live && git pull origin live`). 
  * Open your WordPress (this will trigger a plugin update under circumstances)
  * Run `wp matomo uninstall --force` to remove all data from the WordPress table and the config file
  * Open your local WordPress again which should now install a fresh Matomo successfully 
  * Click on every "Matomo Analytics" menu item in the WordPress Admin Dashboard and check it loads fine
  * Also open a few basic pages in the Matomo reporting user interface, the Matomo Tag Manager and the Matomo Admin.
* Create a new release by running the action https://github.com/matomo-org/matomo-for-wordpress/actions/workflows/release.yml:
  * Click on "Run workflow"
  * Choose "develop" as branch
  * Enter the optional parameter version. If not specified, it will be fetched from the readme.txt file.
  * Enter the release password which is in the development websites keypass
  * Run the action
* We'll know it worked by viewing https://wordpress.org/plugins/matomo/ and checking for the version number to see if it's updated and also by looking into the action details.
* Mention in our `wordpress-and-websites` slack that we have released a new version.

## Updating only the WordPress Plugins Directory page without code changes

In this case we want to update our WordPress Plugins Directory appearance without any new release we would create a branch from `live` where we tweak the readme or assets, then we create a PR to merge this into `live`. The `Stable tag` information in the readme should NOT be updated. Once we merge into `live` the Marketplace is supposed to be updated. We then need to merge these changes likely into `develop` as well and hopefully it won't be an issue to merge `develop` into `live` next time.

* Update supported WordPress version in `readme.txt` in `develop` branch (eg through a PR or directly)
* `git checkout live`
* `git pull origin live`
* `git cherry-pick $commitHash` where `$commitHash` is the hash of the commit that changed the `readme.txt`
* `git push origin live`

It is important that basically no other code changes besides the readme.txt and/or the assets in the `.wordpress-org` folder. The below script usually checks that no other changes were made. To deploy the changes execute this script (requires linux, doesn't work in Mac so far. If you are a Mac user execute it on one of our servers):

```
cd scripts &&  ./deploy_marketplace_only.sh $SVN_USERNAME $SVN_PASSWORD 
```

This will deploy the latest `live` to WordPress.

