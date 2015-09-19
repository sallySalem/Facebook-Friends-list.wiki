#Facebook-Friends-list
## Create a Facebook app
* Login to facebook developer page
[https://developers.facebook.com/apps/](https://developers.facebook.com/apps/)
* Under “My Apps” Click to “Add a New App”
* Then select your platform “Android”
* Then enter your valid app name
* Then click on “Create New Facebook App ID”
* Then select your app “Category”  for example I select “Books”
* Then click “Create App ID”
* Then It will move direct to “quickstarts” page. Have steps to help you to add facebook sdk to your project

As I am using “Android Studio” Add code dependencies 
``` Java      
repositories {
    mavenCentral()
}

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'com.android.support:appcompat-v7:21.0.3'
    compile 'com.facebook.android:facebook-android-sdk:4.0.0'
}
```
* Then click “Build” then “Rebuild” or  “Sync Project with Gradle file”
* Then move to “App Info” step and enter your packageName and your default Activity Name
* Then click “Next” in my case you will see this message because I used invalid packageName but I will click on “use this package name” because I just create a demo app 
* Then  create and add the “key Hashes” then click “Next”
* “Finished!” 
* Refresh developer page under “My Apps” you will find your app


## Login using “LoginButton”
## Login Using Login Manager
## Display Friends list