> Since AndroidAnnotations 4.4

You can use [data bound layouts](https://developer.android.com/topic/libraries/data-binding/index.html) in [`@EActivity`](https://github.com/androidannotations/androidannotations/wiki/Enhance-activities), [`@EFragment`](https://github.com/androidannotations/androidannotations/wiki/Enhance-Fragments) and [`@EViewGroup`](https://github.com/androidannotations/androidannotations/wiki/Enhance-custom-views) annotated classes.
To achieve this, you must annotated these classes with the additional `@DataBound` annotation.

You have to access the data binding object to bind your data to the UI. To inject the binding object, annotate a non-private field with `@BindingObject`. The type of the field must extend ViewDataBinding.
You can first access this field in an [`@AfterViews`](https://github.com/androidannotations/androidannotations/wiki/Injecting-Views) annotated method.

Example:
```java
@DataBound
@EActivity(R.layout.main_activity)
public class MainActivity extends Activity {

    @BindingObject
    MainActivityBinding binding;

    @AfterViews
    void bindData() {
        binding.setTitle("Your title"); // example binding
    }
}
```

### Method based injection
You can use method injection as well for `@BindingObject`.

```java
@DataBound
@EActivity(R.layout.main_activity)
public class MainActivity extends Activity {

    @BindingObject
    void injectBinding(MainActivityBinding binding) {
        // assign binding
    }

    void injectBinding2(@BindingObject MainActivityBinding binding) {
        // assign binding
    }

}
```

### Errors with generated views and binding adapters

Since data binding V2, you cannot pass generated `View` classes in your binding adapters, but you still have to use your generated views to let AndroidAnnotations work.

There is a workaround: you can have a parent `Activit`y which inflates the generated views automatically using a little reflection. Subclass [that](https://github.com/androidannotations/androidannotations/issues/2074#issuecomment-341470413) `Activity`, and then you can reference the normal (not generated) `Views` in your XML layouts and binding adapters.