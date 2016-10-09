## Overview

**AndroidAnnotations** works in a very simple way. It automatically adds an extra compilation step that generates source code, using the standard [Java Annotation Processing Tool](http://download.oracle.com/javase/6/docs/technotes/guides/apt/index.html).

What source code ? For each enhanced class, for example each `@EActivity` annotated activity, a subclass of this activity is generated, with the same name plus an underscore appended at the end.

For instance, the following class:
```java
package com.some.company;
@EActivity
public class MyActivity extends Activity {
  // ...
}
```

Will generate the following subclass, in the same package but in another source folder:

```java
package com.some.company;
public final class MyActivity_ extends MyActivity {
  // ...
}
```

This subclass adds behavior to your activity by overriding some methods (for instance `onCreate()`), yet delegating the calls to super.

That is the reason why you must add `_` to your activity names in `AndroidManifest.xml`: 
```xml
<activity android:name=".MyListActivity_" />
```

<a id="StartingAnAnnotatedActivity"></a>
## Starting an annotated activity

In Android, you usually start an activity this way:
```java
startActivity(this, MyListActivity.class);
```

However, with **AndroidAnnotations**, the real activity that must be started is `MyListActivity_`:
```java
startActivity(this, MyListActivity_.class);
```

### Intent Builder

> Since AndroidAnnotations **2.4**

We provide a static helper to let you start the generated activity:

```java
// Starting the activity
MyListActivity_.intent(context).start();

// Building an intent from the activity
Intent intent = MyListActivity_.intent(context).get();

// You can provide flags
MyListActivity_.intent(context).flags(FLAG_ACTIVITY_CLEAR_TOP).start();

// You can even provide extras defined with @Extra in the activity
MyListActivity_.intent(context).myDateExtra(someDate).start();
```

> Since AndroidAnnotations **2.7**

You can also use the `startActivityForResult()` equivalent:

```java
MyListActivity_.intent(context).startForResult(REQUEST_CODE);
```
Note that you can use the [@OnActivityResult](https://github.com/androidannotations/androidannotations/wiki/OnActivityResult) annotation to get result code and extra value.

```java
@OnActivityResult(REQUEST_CODE)
void onResult(int resultCode) {
}
```
> Since AndroidAnnotations **3.3**

You can easily pass [options](http://developer.android.com/reference/android/app/ActivityOptions.html) `Bundle` parameter using the intent builder:
```java
MyListActivity_.intent(context).withOptions(bundle).start();
```
> Since AndroidAnnotations **4.0.0**

Activity [transition animations](http://developer.android.com/reference/android/app/Activity.html#overridePendingTransition(int, int)) can be added using the fluent intent builder.
```java
MyListActivity_.intent(context).start().withAnimation(enterAnimRes, exitAnimRes));
```
## Starting an annotated Service

In Android, you usually start a service this way:
```java
startService(this, MyService.class);
```

However, with **AndroidAnnotations**, the real Service that must be started is `MyService_`:
```java
startService(this, MyService_.class);
```

### Intent Builder

> Since AndroidAnnotations **2.7**

We provide a static helper to let you start the generated service:

```java
// Starting the service
MyService_.intent(context).start();

// Building an intent from the activity
Intent intent = MyService_.intent(context).build();

// You can provide flags
MyService_.intent(context).flags(Intent.FLAG_GRANT_READ_URI_PERMISSION).start();
```

## Is there any performance impact?
The short answer is **no**. More on this subject in the [FAQ](FAQ#wiki-perf-impact).

Now that you get the basics, let's see how to [enhance Activities](Enhance%20Activities).