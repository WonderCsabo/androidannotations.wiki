> Since AndroidAnnotations **1.0**

## @EActivity

The `@EActivity` annotation indicates that an activity will be enhanced by **AndroidAnnotations**. Its value parameter must be a valid **layout id**, that will be used as the [Content View](http://developer.android.com/reference/android/app/Activity.html#setContentView%28int%29) for the activity.

You can leave the value parameter empty, which means that no content view will be set. You will probably want to set the content view yourself in the `onCreate()` method, before the binding is done.

Usage example:

```java
@EActivity(R.layout.main)
public class MyActivity extends Activity {

}
```
And without any layout id:

```java
@EActivity
public class MyListActivity extends ListActivity {

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.main);
    }

}
```

Also see how to [start an annotated activity](https://github.com/androidannotations/androidannotations/wiki/HowItWorks#starting-an-annotated-activity).
