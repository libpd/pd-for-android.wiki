### How to release on JCenter

This page is for the project contributors and for documentation purposes.

In order to release a new version of the [library on JCenter](https://bintray.com/pd-for-android/maven/pd-for-android/view):

- If you have not yet done it, add you Bintray username and API Key to your ```~/.gradle/gradle.properties``` file as follows:
```
bintray.user=myUser
bintray.apikey=myApiKey
```

- Update the version in the [PdCore build.gradle](https://github.com/tkirshboim/pd-for-android/blob/master/PdCore/build.gradle)
- In the repository folder run ```./gradlew clean PdCore:bintrayUpload```

At this point you could almost be done, however it seems that currently [the Bintray gradle plugin uses the project name to upload the pom file](https://github.com/bintray/gradle-bintray-plugin/issues/81) which in our case is a problem because the gradle module is called 'PdCore' but the maven artifact is 'pd-core'..

This is what the output then looks like:
```
Uploading to https://api.bintray.com/content/pd-for-android/maven/pd-for-android/1.0.0-rc2/org/puredata/android/pd-core/1.0.0-rc2/pd-core-1.0.0-rc2-javadoc.jar...
Uploaded to 'https://api.bintray.com/content/pd-for-android/maven/pd-for-android/1.0.0-rc2/org/puredata/android/pd-core/1.0.0-rc2/pd-core-1.0.0-rc2-javadoc.jar'.
Uploading to https://api.bintray.com/content/pd-for-android/maven/pd-for-android/1.0.0-rc2/org/puredata/android/pd-core/1.0.0-rc2/pd-core-1.0.0-rc2-sources.jar...
Uploaded to 'https://api.bintray.com/content/pd-for-android/maven/pd-for-android/1.0.0-rc2/org/puredata/android/pd-core/1.0.0-rc2/pd-core-1.0.0-rc2-sources.jar'.
Uploading to https://api.bintray.com/content/pd-for-android/maven/pd-for-android/1.0.0-rc2/org/puredata/android/pd-core/1.0.0-rc2/pd-core-1.0.0-rc2.aar...
Uploaded to 'https://api.bintray.com/content/pd-for-android/maven/pd-for-android/1.0.0-rc2/org/puredata/android/pd-core/1.0.0-rc2/pd-core-1.0.0-rc2.aar'.
Uploading to https://api.bintray.com/content/pd-for-android/maven/pd-for-android/1.0.0-rc2/org/puredata/android/PdCore/1.0.0-rc2/PdCore-1.0.0-rc2.pom...
:PdCore:bintrayUpload FAILED
:PdCore:bintrayUpload (Thread[Daemon worker Thread 13,5,main]) completed. Took 21.177 secs.

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':PdCore:bintrayUpload'.
> Could not upload to 'https://api.bintray.com/content/pd-for-android/maven/pd-for-android/1.0.0-rc2/org/puredata/android/PdCore/1.0.0-rc2/PdCore-1.0.0-rc2.pom': HTTP/1.1 400 Bad Request [message:Unable to upload files: Maven group, artifact or version defined in the pom file do not match the file path 'org/puredata/android/PdCore/1.0.0-rc2/PdCore-1.0.0-rc2.pom']
```

Right... It should be 'pd-core' not 'PdCore' :disappointed: 

So until this is fixed the work around I used is to:
- Rename the pom file you find at ```PdCore/build/poms/pom-default.xml``` to ```pd-core-[Enter artifactId here].pom```
- Go to the [maven repository](https://bintray.com/pd-for-android/maven/pd-for-android/view) on Bintray and upload this file. Bintray will suggest the right path and you should take it.
- Publish the new version on Bintray.
- Update the documentation.

Hurra! You've just released a new version! :tada: 