* `git checkout -b matomo_core_$VERSION develop`
* `cd scripts`
* `./update-core.sh $matomoVersion`
* Follow the steps described in output.
* git add & git commit & git push
* Create a PR
* Check the tests are green
* Do some manual testing (check reporting UI, works etc)