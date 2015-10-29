## Creating a library
1. Fork this repository, then clone the fork to your egeniq projects folder
2. Make sure that for each library libraryproject/../mvn-repo' is the correct path
     Alternatively, this path can be editted in the libraryproject/gradle-mvn.gradle file
3. In the libraryproject/gradle-mvn.gradle file, update the version number
4. From the libraryproject directory, run 'sh gradlew assembleRelease && sh gradlew uploadArchives'
5. confirm that the message 'Uploading: librarbyproject/version/name.aar to repository remote at file:////path/to/mvn-repo' is correct and the command finishes successfully.
6. From the mvn-repo directiroy, commit and push the changes, then create a PR