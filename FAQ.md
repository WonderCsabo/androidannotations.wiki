## General Questions <a href="#wiki-general-questions" name="general-questions">#</a>

  * [Does AndroidAnnotations have any perf impact?](#wiki-perf-impact)

  * [Generating code ? Yuk! C'mon man, it's 2016!](#wiki-generating-code-why)

  * [How do you compare to RoboGuice](#wiki-compare-roboguice)

  * [Why generate subclasses instead of directly modifying the activities ?](#wiki-why-subclasses)

## Technical Questions <a href="#wiki-tech-questions" name="tech-questions">#</a>

**AndroidAnnotations** not working? See the [Troubleshooting](Troubleshooting) guide.

  * ["The import XX_ cannot be resolved" after a "Project > Clean" in Eclipse](#wiki-import)

  * [Warning / error related to AndroidManifest.xml, won't disappear?](#wiki-androidmanifest-persistent-error)

  * ["XXX cannot be resolved or is not a field" error in the generated code](#wiki-cannot-be-resolved-error)

  * [Nothing gets generated](#wiki-nothing-generated)

  * [Can I use AndroidAnnotations in a Scala Android Project?](#wiki-androidannotations-and-scala)
  
  * [I added AspectJ to my project and AA doesn't work anymore](#wiki-aspectj)

  * [I updated to ADT 22 and my classes aren't found at runtime](#wiki-adt22)

  * [I updated to AA 3.0+ and I now have an "Invalid Package File" error](#wiki-invalidPackageFile)

  * [When using Instant Run, AA adds EApplication error](#wiki-instantrun)

## General Answers

### <a href="#wiki-perf-impact" name="perf-impact">Q</a> Does **AndroidAnnotations** have any perf impact?

Short answer: _**no**_. **AndroidAnnotations** has a little compilation overhead (see [how it works](HowItWorks)), but the generated classes are good old classic Android code. No **reflection**. No **startup** time, and no runtime impact.

### <a href="#wiki-generating-code-why" name="generating-code-why">Q</a> Generating code ? Yuk! C'mon man, it's 2016!
Some people will argue that generating code should be avoided as much as possible. Here are the reasons why I think it can still be a good idea:

  * Thanks to Java6's Annotation Processing Tool, the code is automatically generated each time you compile. Which means the generated code is **always up to date**.
  * Android does not (yet) provide quick reflection and dynamic code generation. Which means that we currently have the choice with either **slow reflection/Java dynamic proxies** (limited to implementing interfaces), or **generating code**.
  * Most tools and IDEs **integrate seamlessly** with Java's Annotation Processing Tool : Maven, Ant, Eclipse, Netbeans...

↑[Back to top](#wiki-general-questions)

### <a href="#wiki-compare-roboguice" name="compare-roboguice">Q</a>  How do you compare to [RoboGuice](https://github.com/roboguice/roboguice/) ?

[RoboGuice](https://github.com/roboguice/roboguice/) is a great project that enables dependency injection on Android, using Guice. It also provides specific annotations that are very similar to **AndroidAnnotations** ones (injection of views, etc).

However, **RoboGuice** read those annotations at **runtime**, and injects the fields using reflection, which may impact the runtime **performances**.

**AndroidAnnotations** generates the boilerplate code in subclasses at **compile time**, which obviously leads to **no runtime impact** on performances.

**AndroidAnnotations** and **RoboGuice** do not compete, but are rather complementary, depending on your needs. Actually, you can even use [both at the same time](RoboGuiceIntegration).

To be honest, I (@pyricau) have used and contributed a [little bit](http://code.google.com/p/roboguice/people/list) to **RoboGuice**, which is why **AndroidAnnotations** usage looks similar.

↑[Back to top](#wiki-general-questions)

### <a href="#wiki-why-subclasses" name="why-subclasses">Q</a>  Why generate subclasses instead of directly modifying the activities ?

Because Java's Annotation Processing Tool does not allow code modification. The only exception to that rule is [project Lombok](http://projectlombok.org/), which is great but does not work with all Java compilers.

↑[Back to top](#wiki-general-questions)

## Technical Answers

### <a href="#wiki-androidmanifest-persistent-error" name="androidmanifest-persistent-error">Q</a>  Warning / error related to `AndroidManifest.xml` won't disappear.

**AndroidAnnotations** is activated when you compile your classes. If an activity is annotated with `@EActivity` but not registered in your `AndroidManifest.xml`, a warning is added to the activity. When you fix your `AndroidManifest.xml`, the warning won't disappear: you have to recompile the class. This can be done in eclipse either by modifying the class and saving it, or by doing a `Project > Clean...`.

↑[Back to top](#wiki-general-questions)

### <a href="#wiki-cannot-be-resolved-error" name="cannot-be-resolved-error">Q</a> "XXX cannot be resolved or is not a field" error in the generated code

The most probable cause to this error is the `R` class not being found by Eclipse, although **AndroidAnnotations** was able to access it at compile time. There seems to be a bug with the latest releases of the ADT plugin (especially on MacOS), related to the generation of the `R` class. 

To fix the error, try to do the following in Eclipse: `Project > Clean...` and clean your Android project. Ensure that `Build automatically` is activated in Eclipse. Then, right click on your project, and hit `Refresh`.

If you still have the error, there is a kind of magical trick which triggers a build without using `Project > Clean...` that usually works:

* Right click on the project, go to  `Properties` > `Java Compiler` > `Annotation Processing`
* Change the name of the `Generated source directory` from `.apt_generated` to something else.
* Click on `Apply`, accept the rebuild
* Then change the value back to `.apt_generated`, and `Apply` / rebuild again.

If it still does not work (doh!), please consider creating [an issue](https://github.com/excilys/androidannotations/issues).

↑[Back to top](#wiki-general-questions)

### <a href="#wiki-nothing-generated" name="nothing-generated">Q</a> Nothing gets generated

>I have followed the docs to configure Eclipse but nothing gets generated.

Be careful that you have used the good jar for annotation processing: `androidannotations-X.X.X.jar`, not `androidannotations-api-X.X.X.jar`.

See [old issue #89](http://code.google.com/p/androidannotations/issues/detail?id=89) for details. If that doesn't solve your issue, please [create one](https://github.com/excilys/androidannotations/issues).

↑[Back to top](#wiki-general-questions)

### <a href="#wiki-androidannotations-and-scala" name="androidannotations-and-scala">Q</a>  Can I use AndroidAnnotations in a Scala Android Project?

AndroidAnnotations is a Java annotation processor, and Scala does not seem to support the Java annotation processing tool. However, AndroidAnnotations may still be used in the Java source code of a Scala mixed-source project. See this [question](http://stackoverflow.com/questions/7454018/using-androidannotations-with-scala-and-gradle Stack Overflow) for more details.

↑[Back to top](#wiki-general-questions)

### <a href="#wiki-import" name="import">Q</a> "The import XX_ cannot be resolved" after a "Project > Clean" in Eclipse

> In Eclipse, when I open my project or when a do a "Project > Clean", I always get a "The import XX_ cannot be resolved" error in some classes.

This is a [known Eclipse bug](https://bugs.eclipse.org/bugs/show_bug.cgi?id=387956), and we hope it will be fixed at some point. It has also been reported in AndroidAnnotations issues ([#257](https://github.com/excilys/androidannotations/issues/257)).

The source of the problem lies in the import of the generated class. An error shows up if you use annotations with imported constants in the same class. E.g. `@EActivity(R.layout.someLayout)` or `@ViewById(R.id.someId)`.

The current way to avoid this bug is to find a way to remove the import. Let's say we have this :

```java
// ...
import com.company.MyPref_;

@EBean
public class MyBean {
  @ViewById(R.id.someId)
  View someView;

  @SharedPref
  MyPref_ myPref;
}
```

You'll get a compile time error on `import com.company.MyPref_;`.

You can fix it by :

* Importing the whole package: `import com.company.*;`
* Using a fully qualified name : `@SharedPref com.company.MyPref_ myPref;`
* Having `MyBean` and `MyPref_` in the same package.

↑[Back to top](#wiki-general-questions)

### <a href="#wiki-aspectj" name="aspectj">Q</a> I added AspectJ to my project and AA doesn't work anymore

In Eclipse if you add AspectJ to your Android project, it may change a builder in the project configuration.

As explained in issue [#507](https://github.com/excilys/androidannotations/issues/507), please check your `.project` file in the project's root folder and check the list of builders.
Replace the build command `org.eclipse.ajdt.core.ajbuilder` to `org.eclipse.jdt.core.javabuilder` and remove the nature `org.eclipse.ajdt.ui.ajnature`. Refresh your project and it should work.

↑[Back to top](#wiki-tech-questions)

### <a href="#wiki-adt22" name="adt22">Q</a> I updated to ADT 22 and my classes aren't found at runtime

Since ADT 22, there are some [important changes](http://developer.android.com/tools/sdk/tools-notes.html) like a new "Android Private Librairies" in the build path which is unchecked by default. So AA-API appeared to be missing. Just check this case and everything should works.
See issue [#592](https://github.com/excilys/androidannotations/issues/592) for more details.

↑[Back to top](#wiki-tech-questions)

### <a href="#wiki-invalidPackageFile" name="invalidPackageFile">Q</a> I updated to AA 3.0+ and I now have an "Invalid Package File" error

This is a known issue of Dalvik due to the way it manage multiple interfaces inheritance. [An issue has been opened](https://code.google.com/p/android/issues/detail?id=22586) about this. You may have a class which implements too many interfaces. As said in the issue [#903](https://github.com/excilys/androidannotations/issues/903), AA 3.0+ add two extra interfaces on the generated class this bug may be thrown with no visible reason because of this. Sadly, we can't do much about this as we need theses extra interfaces to properly handle layout injection.

↑[Back to top](#wiki-tech-questions)

### <a href="#wiki-instantrun" name="instantrun">Q</a> When using Instant Run, AA adds EApplication error

When using Instant Run, the Android Gradle Plugin changes the application in the full manifest to be a special application class which instruments the app to be able to use Instant Run. However this results in AA does not find the user defined application class and adds a compilation error. As a workaround, you can add the `library 'true'` processing option, so AA does not check declared components in the manifest, like [here](https://github.com/excilys/androidannotations/issues/1639#issuecomment-165477743).

↑[Back to top](#wiki-tech-questions)