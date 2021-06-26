When there is a new release of Matomo core then we need to update the core version within Matomo for WordPress. Matomo core is embedded in the `app` directory of the plugin. By executing below command and following its instructions we expect files in the `app` directory to change as well as an assets JS file.

In below script replace:

 * `$VERSION` with eg `4_3_1` where the numbers represent the core version you want to update to so the branch reads eg `matomo_core_4_3_1`.
 * `$matomoVersion` with the actual Matomo version number you want to update to. This can also be for example an RC or beta release.

Follow these steps:

* `git checkout -b matomo_core_$VERSION develop`
* `cd scripts`
* `./update-core.sh $matomoVersion`
* Follow the steps described in output. There are a few more commands to execute which are printed in the output of the update-core command
* Bump the version number in [readme.txt (Stable tag:...)](https://github.com/matomo-org/matomo-for-wordpress/blob/4.3.0/readme.txt#L7) and [matomo.php (Version:...)](https://github.com/matomo-org/matomo-for-wordpress/blob/4.3.0/matomo.php#L7). Both version numbers have to match / be the same version number. There should be also a test verifying this.
  * We always use the same major and minor version number as Matomo core. On occasion the patch number might defer. Eg if core is `4.3.0` then Matomo for WordPress version number is also `4.3.0`. If we then release meanwhile a new version of Matomo for WordPress then we make this `4.3.1`. If then Matomo core releases a `4.3.1` release then the next version number in Matomo for WordPress would be `4.3.2` and be slightly different to core. 
* Add a new entry to the `CHANGELOG.md` eg 
```
= 4.3.0 =
* Update core to 4.3.1
```
* Push the changes
  * `git add app & git add assets & git add CHANGELOG.md & git add matomo.php & git add readme.txt`
  * `git commit -m 'Update Matomo core to $matomoVersion'`
  * git push origin matomo_core_$VERSION 
* Create a PR
* Check the tests are green
* Do some manual testing (check reporting UI, works etc)