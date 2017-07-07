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

    void injectBinding2(@Binding ObjectMainActivityBinding binding) {
        // assign binding
    }

}
```