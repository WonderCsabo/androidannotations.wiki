> Since AndroidAnnotations **4.0**

## @PageScrollStateChanged

This annotation is intended to be used on methods to receive events defined by 
`android.support.v4.view.ViewPager.OnPageChangeListener.onPageScrollStateChanged(int state)` when the scroll state changes. The annotation value should be one or several R.id.* fields that refers to a subclass of `android.support.v4.view.ViewPager`. If not set, the [[method name|InferringIDFromMethodName]] will be used as the R.id.* field name. The method may have multiple parameters:

* A `android.support.v4.view.ViewPager` parameter to know which ViewPager has targeted this event.
* An int parameter is to get new scroll state.

All of those parameters are parameter are optional.

Some usage examples of `@PageScrollStateChanged` annotation:

```java
@PageScrollStateChanged(R.id.viewpager)
void onPageScrollStateChanged(ViewPager view, int state) {
   // Something Here
}

@PageScrollStateChanged
void viewPager(ViewPager view) {
   // Something Here
}

@PageScrollStateChanged({R.id.viewPager1, R.id.viewPager2})
void onPageScrollStateChangedOnMultipleViewPager(ViewPager v, int anything) {
   // Something Here
}

@PageScrollStateChanged(R.id.viewpager)
void onPageScrollStateChangedNoParam() {
   // Something Here
}
```
