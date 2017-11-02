# Cookbook

You'll find some AndroidAnnotations recipes here!

You can also check the list of all [[available annotations|AvailableAnnotations]].

## General recipes

* [How AndroidAnnotations works](HowItWorks)
* How to [troubleshoot](Troubleshooting) your AndroidAnnotation project

## Annotation recipes

### Enhanced components

* How to enhance [[Activities|Enhance Activities]]
* How to enhance [[Fragments|Enhance Fragments]]
* How to enhance [[custom classes|Enhance custom classes]]
* How to enhance [[custom views|Enhance custom views]]
* How to enhance your [Application class](Enhancing-the-Application-class)
* How to enhance [[Services|Enhance Services]]
* How to enhance [[IntentServices|Enhance IntentServices]]
* How to enhance [[BroadcastReceivers|Enhance BroadcastReceivers]]
* How to enhance [[ContentProviders|Enhance ContentProviders]]

### Injecting stuff

* How to inject [Views](Injecting-Views)
* How to inject your project [resources](Resources)
* How to inject [intent extras](Extras) 
* How to inject [Android System Services](SystemServices)
* How to inject [[Html text|Injecting Html]] in TextViews
* How to reinject [[NonConfiguration instances|NonConfigurationInstance]]
* [[Simple HTTPS|Simple-HTTPS]] with HttpClient
* How to inject [[Fragment arguments|FragmentArg]]

### Clear event handling

* Listening to [click, touch & long click](ClickEvents) events
* Listening to [AdapterView](AdapterViewEvents) events
* Listening to [SeekBar events](SeekBarEvents) 
* Listening to [text changes](TextChangeEvents) 
* How to simplify handling of [[Options Menu|Handling Options Menu]]
* Handling [key events](KeyEvents)
* Listening to [page change events](PageChangeEvents) 

### Simple threading

* How to stop worrying about [threads](WorkingWithThreads)
* [[Fork / Join|Fork Join]] for the poor Android dev
* [[Publish progress|Publish Progress]] made easy
* [Background tasks](BackgroundTasksAndActivityBinding) and config changes (such as **screen rotations**)

### 3rd party framework integration

* How to combine [AndroidAnnotations with RoboGuice](RoboGuiceIntegration)
* How to get RoboGuice `@Inject` to [work in a `@EBean`](RoboGuice-in-@EBean)
* How to use AndroidAnnotations in [[Library Projects]]
* How to use [Data Binding with AndroidAnnotations](Data-binding-support)
* How to use [OrmLite daos](Ormlite)
* How to use [Otto event bus](OttoIntegration)
* How to use [AndroidAnnotations with Dagger](DaggerIntegration)
* How to use [AndroidAnnotations with Parceler](ParcelerIntegration)
* How to use [AndroidAnnotations with Kotlin](Kotlin-support)

### Other goodies

* [[Adapters and lists|adapters and lists]], the AA way
* How to add callbacks to execute code [[after injection]|After Injection]]
* How to save your activity [instance state](Save-instance-state)
* How to use the simple [[Rest API|Rest API]]
* [[Authenticated Rest Client]]
* How to [trace the execution of your code](Trace-Method-Execution)
* Easily setting your activity [[window features|WindowFeatureAndFullscreen]]
* How to [[unit test your application]]
* How to use typesafe [SharedPreferences](SharedPreferencesHelpers) 
* How to use [`PreferenceActivity`, `PreferenceFragment` and `Preference`s](PreferenceHelpers) 
* How to handle [SQLite Transactions](SQLiteTransactions)
* How to handle [Android backward compatibility](Android-Backward-Compatibility)
* How to handle [Activity results](OnActivityResult)
* How to make [HierarchyViewer](HierarchyViewerSupport) work on any device

## Build and IDE Recipes

* How to configure [Eclipse](Eclipse-Project-Configuration) for AndroidAnnotations
* How to configure [IntelliJ IDEA](IntelliJIDEA) for AndroidAnnotations
* How to configure [Netbeans](Netbeans) for AndroidAnnotations
* How to build an AndroidAnnotations project with [Maven and Eclipse](Building-Project-Maven-Eclipse)
* How to build an AndroidAnnotations project with [Ant](Building-Project-Ant)
* How to build an AndroidAnnotations project with [Gradle](Building-Project-Gradle)
* How to build an AndroidAnnotations project with [Gradle and Android Studio/IntelliJ](Gradle-IntelliJ)
* How to configure [Proguard](Proguard) for AndroidAnnotations