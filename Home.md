# mvn-repo documentation

## How to use

Simply add the repository to your build.gradle file:

    repositories {
        mavenCentral()
        maven {
            // Egeniq Maven Repository
            url 'https://raw.github.com/egeniq/mvn-repo/master'
        }
    }

Now you can use the artifacts like this:

    dependencies {
        compile 'com.egeniq:android-library:1.0.5'
    }

## Creating a library

1. Fork this repository, then clone the fork to your egeniq projects folder
2. Make sure that for each library __libraryproject/../mvn-repo__ is the correct path
     - Alternatively, this path can be editted in the __libraryproject/gradle-mvn.gradle__ file
3. In the __libraryproject/gradle-mvn.gradle__ file, update the version number
4. From the libraryproject directory, run __'sh gradlew assembleRelease && sh gradlew uploadArchives'__
5. confirm that the message __'Uploading: libraryproject/version/name.aar to repository remote at file:////path/to/mvn-repo'__ is correct and the command finishes successfully.
6. From the mvn-repo directiroy, commit and push the changes, then create a PR