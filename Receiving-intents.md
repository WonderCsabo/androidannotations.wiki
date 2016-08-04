> Since AndroidAnnotations **3.1**

The `@Receiver` annotation notifies your code about intents without having to manually declare and register a [`BroadcastReceiver`](http://developer.android.com/reference/android/content/BroadcastReceiver.html). 

````java
@EActivity
public class MyActivity extends Activity {

  @Receiver(actions = "org.androidannotations.ACTION_1")
  protected void onAction1() {
    // Will be called when an org.androidannotations.ACTION_1 intent is sent.
  }

}
````

The `@Receiver` annotation supports [activities](Enhance-activities), [fragments](Enhance-Fragments), [services](Enhance-services) and [views](Enhance-custom-views) (and [intent services](Enhance-IntentServices)).

## Parameters
> Before AndroidAnnotations **3.2**

You may have only one `android.content.Intent` or no Parameter at all.


> Since AndroidAnnotations **3.2**

Method annotated with `@Receiver` may have the following parameters :
 - An `android.content.Context` which will be the context given in `void onReceive(Context context, Intent intent)`
 - An `android.content.Intent` which will be the intent given in `void onReceive(Context context, Intent intent)`
 - Any native, `android.os.Parcelable` or `java.io.Serializable` parameters annotated with `@Receiver.Extra` which will be the extra put in the intent. The key of this extra is the value of the annotation `@Receiver.Extra` if set or the name of the parameter.

````java
@EActivity
public class MyActivity extends Activity {

  @Receiver
  void myAction(@Receiver.Extra String valueString, Context context) {
    // ...
  }

  @Receiver
  void anotherAction(@Receiver.Extra("specialExtraName") String valueString, @Receiver.Extra long valueLong) {
    // ...
  }
}
````

## Data Schemes
> Since AndroidAnnotations **3.2**

With the `dataScheme` parameter you can set one or more dataSchemes that should be handled by the Receiver.

````java
@EActivity
public class MyActivity extends Activity {

  @Receiver(actions = android.content.Intent.VIEW, dataSchemes = "http")
  protected void onHttp() {
    // Will be called when an App wants to open a http website but not for https.
  }
  
  @Receiver(actions = android.content.Intent.VIEW, dataSchemes = {"http", "https"})
  protected void onHttps() {
    // Will be called when an App wants to open a http or https website.
  }

}
````

## Registration
The annotation registers and unregisters programmatically a `BroadcastReceiver` during the lifecycle of the parent class (Activity, Fragment or Service).

The `registerAt` optional parameter specifies when the registration/unregistration occur.
The default value is **OnCreateOnDestroy**. 

The following table lists the values for `registerAt`, when the registration/deregisration take place and indicates when the value can be used.
<table>
    <tr>
        <th></th>
        <th>Register</th>
        <th>Unregister</th>
        <th>Activity</th>
        <th>Fragment</th>
        <th>Service</th>
        <th>View</th>
    </tr>
    <tr>
        <th>OnCreateOnDestroy</th>
        <td>onCreate</td>
        <td>onDestroy</td>
        <td>x</td>
        <td>x</td>
        <td>x</td>
        <td></td>
    </tr>	
    <tr>
        <th>OnStartOnStop</th>
        <td>onStart</td>
        <td>onStop</td>
        <td>x</td>
        <td>x</td>
        <td></td>
        <td></td>
    </tr>		
    <tr>
        <th>OnResumeOnPause</th>
        <td>onResume</td>
        <td>onPause</td>
        <td>x</td>
        <td>x</td>
        <td></td>
        <td></td>
    </tr>	
    <tr>
        <th>OnAttachOnDetach</th>
        <td>onAttach*</td>
        <td>onDetach*</td>
        <td></td>
        <td>x</td>
        <td></td>
        <td>x</div></td>
    </tr>
</table>
*: If you use `@Receiver` in `@EView` or in `@EViewGroup` it will register in `onAttachedToWindow` and unregister in `onDetachedFromWindow` method. 

Here an example of code.

````java
@EFragment
public class MyFragment extends Fragment {

  @Receiver(actions = "org.androidannotations.ACTION_1")
  protected void onAction1RegisteredOnCreateOnDestroy() {
  }

  @Receiver(actions = "org.androidannotations.ACTION_2", registerAt = Receiver.RegisterAt.OnAttachOnDetach)
  protected void onAction2RegisteredOnAttachOnDetach(Intent intent) {
  }

  @Receiver(actions = "org.androidannotations.ACTION_3", registerAt = Receiver.RegisterAt.OnStartOnStop)
  protected void action3RegisteredOnStartOnStop() {
  }

  @Receiver(actions = "org.androidannotations.ACTION_4", registerAt = Receiver.RegisterAt.OnResumeOnPause)
  protected void action4RegisteredOnResumeOnPause(Intent intent) {
  }

}
````
## Local broadcasting
The optional parameter `local` registers the BroadcastReceiver [locally](http://developer.android.com/reference/android/content/BroadcastReceiver.html#Security) using [`LocalBroadcastManager`](http://developer.android.com/reference/android/support/v4/content/LocalBroadcastManager.html) instead of the parent context (Activity, Fragment or Service).

The default value for `local` is **false**.
````java
@EService
public class MyService extends Service {

  @Receiver(actions = "org.androidannotations.ACTION_1", local = true)
  protected void onAction1OnCreate() {  
  }

  @Override
  public IBinder onBind(Intent intent) {
    return null;
  }

}
````
