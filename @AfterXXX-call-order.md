## Calls for method with the same @AfterXXX annotation
The calling order of methods with the same annotation within a class cannot be guaranteed and you should NOT rely on it. If you want multiple methods be called in an ensured order, you should create one method that is annotated and use that to call the other methods in their desired order. If you have to deal with parent/child classes you could try [this](https://github.com/androidannotations/androidannotations/issues/810#issuecomment-31218529).

#### Example
```java
@AfterInject
protected void callInOrder() {
	methodA();
	methodB();
	methodC();
}

private void methodA() {
	// your code
}

private void methodB() {
	// your code
}

private void methodC() {
	// your code
}
```

## Initial calls (after creation)

1. [[@AfterExtras|Extras#executing-code-after-extras-injection]]
2. [[@AfterInject|Enhance-custom-classes#executing-code-after-dependency-injection]]
3. [[@AfterViews|Injecting-Views]]

**Note:** When `@AfterExtras` annotated methods are called, all injections that are not related to views are done. Therefore it is safe to use fields that are annotated with e.g. [[@Bean|Enhance custom classes]]. The views are only available when the [[@AfterViews|Injecting-Views]] annotated methods get called.

## Subsequent calls

* [[@AfterExtras|Extras#executing-code-after-extras-injection]] methods get called every time a new `Intent` reaches the `Activity`.
* [[@AfterViews|Injecting-Views]] will be called everytime `setContentView()` is called. (`Activity` only)

