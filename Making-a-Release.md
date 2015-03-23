- import translations with `tx pull -a` and commit
- update `versionCode` and `versionName` fields in `src/main/AndroidManifest.xml`
- update syncthing with `cd ext/syncthing/src/github.com/syncthing/syncthing/`, `git pull`, `git checkout *latest-release*`
- run `gradle lint` and check for fatal errors
- test if the app starts, run unit tests
- commit, and tag with the version name
- push commit and tag to Github
- write changelog to Github releases and [Jenkins Configure](http://localhost:8081/job/Syncthing-Android-Release/configure)
- click Build Now in Jenkins

F-Droid automatically builds based on the tag.