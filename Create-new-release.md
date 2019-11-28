* Create a new release (either through github.com or if you have hub installed using this command) `cd scripts &&  ./create_tag.sh $VERSION_NUMBER` eg `cd scripts && ./create_tag.sh 0.3.1` 
* Upload ZIP file to builds.matomo.org: `cd scripts && ./create_release.sh $VERSION_NUMBER` eg `cd scripts && ./create_release.sh 0.3.1` 
