> Since AndroidAnnotations **1.0**

**AndroidAnnotations** fully integrates with [RoboGuice](http://code.google.com/p/roboguice/) **1.1.1**.

> Since AndroidAnnotations **3.1**

Since this release RoboGuice 1 support has been dropped in favor of RoboGuice 2.

> Since AndroidAnnotations **3.3**

Since this release RoboGuice 3 and newer is only supported.

> Since AndroidAnnotations **4.0.0**

The RoboGuice integration is now split into an AA plugin. To use this functionality, you must [add the `roboguice` plugin](https://github.com/androidannotations/androidannotations/wiki/Building-Project-Gradle#adding-more-aa-plugins) to your project.

[![Android Annotations Logo](https://github.com/androidannotations/androidannotations/wiki/img/aa-logo.png)](https://github.com/androidannotations/androidannotations/wiki/GettingStarted) | [![Roboguice Logo](http://roboguice.googlecode.com/files/roboguice.png)](http://code.google.com/p/roboguice) |
---|---------------|

## Integrating RoboGuice and AndroidAnnotations

  1. [Add AndroidAnnotations](GettingStarted) to your project.
  2. [Add RoboGuice](https://github.com/roboguice/roboguice/wiki) to your project.
  3. Instead of having activities that inherit from `RoboActivity`, simply annotate them with `@RoboGuice`.
  4. Looking for a working example ? Have a look [RoboGuiceExample](https://github.com/androidannotations/androidannotations/tree/develop/examples/RoboGuiceExample)!
```java
@EActivity(R.layout.main)
@RoboGuice({AstroListener.class, AnotherListener.class})
public class AstroGirl extends Activity {
	
	@ViewById
	EditText edit;
	
	@Inject
	GreetingService greetingService;
	
	@Click
	void button() {
		String name = edit.getText().toString();
		greetingService.greet(name);
	}
}
```
```java
public class AstroListener {

        @Inject
        Context context;

        public void doSomethingOnResume(@Observes OnResumeEvent onResume) {
                Toast.makeText(context, "Activity has been resumed", Toast.LENGTH_LONG).show();
        }
}
```

## What are the advantages of using RoboGuice?
[RoboGuice](https://github.com/roboguice/roboguice/) brings the power of the [Guice framework](https://github.com/google/guice) to your Android application. It means that you can benefit from dependency injection advantages : low coupling, higher maintainability.

## What are the advantages of using AndroidAnnotations?
  * Compile time injection of Android components (=> no perf impact)
  * Extending `RoboActivity` is not needed any more. This basically mean that you can inherit from any activity class, even those not supported by `RoboGuice`. Think about it if you want to use other frameworks that require you to extends their own base activity class.
  * Support for `@Click`, `@Background`, `@UiThread`, `@ItemSelect`, etc.
