- update syncthing with `cd ext/syncthing/src/github.com/syncthing/syncthing/`, `git fetch`, `git checkout -f *latest-release*` and commit
- import translations with `tx pull -a` and commit
- run `gradle lint` and check for fatal errors
- run unit tests
- test if the app starts
- update `versionCode` and `versionName` fields in `src/main/AndroidManifest.xml`
- commit, and tag with the version name
- push commit and tag to Github
- write changelog to Github releases and [Jenkins Configure](http://android.syncthing.net/job/Syncthing-Android-Release/configure)
- click Build Now in Jenkins

F-Droid automatically builds based on the tag.