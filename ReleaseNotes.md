Thanks a lot to all the [contributors](https://github.com/androidannotations/androidannotations/graphs/contributors)!

Releases are available via [Maven](Maven) or [Gradle](Building-Project-Gradle).

<h2>Latest stable release : 4.8.0 <a href="#wiki-4.8.0" name="4.8.0">#</a></h2>

Released on 19 November, 2020

### Main changes
* [#2285](https://github.com/androidannotations/androidannotations/pull/2285) Support Android Gradle Plugin 4.1

### Bug fixes
* [#2269](https://github.com/androidannotations/androidannotations/pull/2269) Fix finding project folder on Windows

### Contributors
* Csaba Kozák [@WonderCsabo](https://github.com/androidannotations/androidannotations/commits?author=WonderCsabo)

<h2>4.7.0 <a href="#wiki-4.7.0" name="4.7.0">#</a></h2>

Released on 30 March, 2020

### Main changes
* [#2202](https://github.com/androidannotations/androidannotations/pull/2202) Add @RootFragment annotation
* [#2231](https://github.com/androidannotations/androidannotations/pull/2231) Support Android Gradle Plugin 3.5.0 and 3.6.0
* [#2264](https://github.com/androidannotations/androidannotations/pull/2264) Support incremental annotation processing

### Minor changes
* [#2206](https://github.com/androidannotations/androidannotations/pull/2206) Provide Fragment and Activity scope for @EBean

### Bug fixes

* [#2204](https://github.com/androidannotations/androidannotations/pull/2204) Fix bug in generated code of @RootContext

### Contributors
* Adrián Rivero [@smaugho](https://github.com/androidannotations/androidannotations/commits?author=smaugho)
* Kay-Uwe Janssen [@dodgex](https://github.com/androidannotations/androidannotations/commits?author=dodgex)
* Csaba Kozák [@WonderCsabo](https://github.com/androidannotations/androidannotations/commits?author=WonderCsabo)

<h2>4.6.0 <a href="#wiki-4.6.0" name="4.6.0">#</a></h2>

Released on 28 January, 2019

### Main changes
* [#2175](https://github.com/androidannotations/androidannotations/pull/2175) Support Instant Apps
* [#2174](https://github.com/androidannotations/androidannotations/pull/2174) Support Android Gradle Plugin 3.3

### Contributors
* Kay-Uwe Janssen [@dodgex](https://github.com/androidannotations/androidannotations/commits?author=dodgex)

<h2>4.5.2 <a href="#wiki-4.5.2" name="4.5.2">#</a></h2>

Released on 21 October, 2018

### Bug fixes

* [#2172](https://github.com/androidannotations/androidannotations/pull/2172) Do not copy `kotlin.Metadata` to generated class

### Contributors
* Kay-Uwe Janssen [@dodgex](https://github.com/androidannotations/androidannotations/commits?author=dodgex)

<h2>4.5.1 <a href="#wiki-4.5.1" name="4.5.1">#</a></h2>

Released on 14 October, 2018

### Bug fixes

* [#2169](https://github.com/androidannotations/androidannotations/pull/2169) Fix Android X support
* [#2167](https://github.com/androidannotations/androidannotations/pull/2167) Fix build on JDK 10/11

### Contributors
* Kay-Uwe Janssen [@dodgex](https://github.com/androidannotations/androidannotations/commits?author=dodgex)

<h2>4.5.0 <a href="#wiki-4.5.0" name="4.5.0">#</a></h2>

Released on 13 October, 2018

### Main changes

* [#1978](https://github.com/androidannotations/androidannotations/pull/1978) Generate classes even after validation errors
* [#2149](https://github.com/androidannotations/androidannotations/pull/2149) Add support for AndroidX classes
* [#2147](https://github.com/androidannotations/androidannotations/pull/2147) Fix manifest finder for Android Studio 3.2

### Bug fixes

* [#2148](https://github.com/androidannotations/androidannotations/pull/2148) Fix logging issues
* [#2146](https://github.com/androidannotations/androidannotations/pull/2146) Fix potential infinite loop
* [#2089](https://github.com/androidannotations/androidannotations/pull/2089) Fix validation of rest converter

### Contributors
* Csaba Kozák [@WonderCsabo](https://github.com/androidannotations/androidannotations/commits?author=WonderCsabo)
* Kay-Uwe Janssen [@dodgex](https://github.com/androidannotations/androidannotations/commits?author=dodgex)
* Adrián Rivero [@smaugho](https://github.com/androidannotations/androidannotations/commits?author=smaugho)

<h2>4.4.0 <a href="#wiki-4.4.0" name="4.4.0">#</a></h2>

Released on 2 November, 2017

### Main changes

* [#2019](https://github.com/androidannotations/androidannotations/pull/2010) Add Data Binding support
* [#2022](https://github.com/androidannotations/androidannotations/pull/2022) Support `R2` class for resource values

### Minor changes

* [#2030](https://github.com/androidannotations/androidannotations/pull/2030) Update automatic manifest finder for Gradle builds with kapt
* [#2064](https://github.com/androidannotations/androidannotations/pull/2064) Clarify `@Rest` Javadoc
* [#2065](https://github.com/androidannotations/androidannotations/pull/2065) Update automatic manifest finder for APK splits
* [#2066](https://github.com/androidannotations/androidannotations/pull/2066) Do not import the `android.R` class
* [#2068](https://github.com/androidannotations/androidannotations/pull/2068) Add support for `kotlin-allopen` plugin
* [#2072](https://github.com/androidannotations/androidannotations/pull/2072) Validate injected field to be non-final

### Bug fixes

* [#2016](https://github.com/androidannotations/androidannotations/pull/2016) Fix NullPointerException in `@EIntentService` classes
* [#2023](https://github.com/androidannotations/androidannotations/pull/2023) Use normal `R` class even when validating with `R2`
* [#2061](https://github.com/androidannotations/androidannotations/pull/2061) Fix copying non-AA array of annotations
* [#2062](https://github.com/androidannotations/androidannotations/pull/2062) Fix invoking wrong super method from onDetachedFromWindow
* [#2069](https://github.com/androidannotations/androidannotations/pull/2069) Fix IllegalStateException for `@OrmLiteDao` in view

### Contributors
* Csaba Kozák [@WonderCsabo](https://github.com/androidannotations/androidannotations/commits?author=WonderCsabo)
* Kay-Uwe Janssen [@dodgex](https://github.com/androidannotations/androidannotations/commits?author=dodgex)

<h2>4.3.1 <a href="#wiki-4.3.1" name="4.3.1">#</a></h2>

Released on 10 June, 2017

### Minor changes

* [#2006](https://github.com/androidannotations/androidannotations/pull/2006) Fix finding AndroidManifest.xml in Kotlin projects
* [#2008](https://github.com/androidannotations/androidannotations/pull/2008) Fix compilation issue with Android O due to new signature `findViewById()` method

### Contributors
* Kay-Uwe Janssen [@dodgex](https://github.com/androidannotations/androidannotations/commits?author=dodgex)

<h2>4.3.0 <a href="#wiki-4.3.0" name="4.3.0">#</a></h2>

Released on 19 March, 2017

### Breaking changes
> As part of [#1971](https://github.com/androidannotations/androidannotations/issues/1971) and [#1982](https://github.com/androidannotations/androidannotations/issues/1982) we changed the builds to produce Java 8 artifacts. This means you need to use JDK8 for compiling your project with AndroidAnnotations

### Main changes
* [#1975](https://github.com/androidannotations/androidannotations/issues/1975) Fix lib manifest finding with Gradle plugin 2.3
* [#1918](https://github.com/androidannotations/androidannotations/issues/1918) Add `name` parameter to `@SharedPref`

### Minor changes
* [#1969](https://github.com/androidannotations/androidannotations/issues/1969) Use `elapsedRealtime` instead of `currentTimeMillis` for `@Background` delay
* [#1971](https://github.com/androidannotations/androidannotations/issues/1971) Update versions in example projects

### Bug fixes
* [#1945](https://github.com/androidannotations/androidannotations/issues/1945) `@IgnoreWhen(IgnoreWhen.State.VIEW_DESTROYED)` methods are no longer called before the `Fragment` has been created/recreated
* [#1968](https://github.com/androidannotations/androidannotations/issues/1968) Injected `@InstanceState` fields are now available in `onRestoreInstanceState()`
* [#1967](https://github.com/androidannotations/androidannotations/issues/1967) Fix `@ViewsById` resulted in empty list with method injection
* [#1962](https://github.com/androidannotations/androidannotations/issues/1962) Fix `@InjectMenu` injected a not-yet inflated `Menu`
* [#1956](https://github.com/androidannotations/androidannotations/issues/1956) Fix AndroidManifest meta-data parsing
* [#1916](https://github.com/androidannotations/androidannotations/issues/1916) Fix JavaDoc in generated classes

### Other
* [#1984](https://github.com/androidannotations/androidannotations/issues/1984) Run dex in process for example projects
* [#1983](https://github.com/androidannotations/androidannotations/issues/1983) Fix SNAPSHOT deployment
* [#1982](https://github.com/androidannotations/androidannotations/issues/1982) Trigger SNAPSHOT deployment for JDK8 builds
* [#1917](https://github.com/androidannotations/androidannotations/issues/1917) Update versions in sample projects
* [#1922](https://github.com/androidannotations/androidannotations/issues/1922) Update dependencies
* [#1920](https://github.com/androidannotations/androidannotations/issues/1920) Update developers in pom.xml
* [#1919](https://github.com/androidannotations/androidannotations/issues/1919) Add issue template


### Contributors
* Csaba Kozák [@WonderCsabo](https://github.com/androidannotations/androidannotations/commits?author=WonderCsabo)
* Kay-Uwe Janssen [@dodgex](https://github.com/androidannotations/androidannotations/commits?author=dodgex)
* Péter Simon [@simopete](https://github.com/androidannotations/androidannotations/commits?author=simopete)
* Adrián Rivero [@smaugho](https://github.com/androidannotations/androidannotations/commits?author=smaugho)
* Anders Tidbeck [@tidbeck](https://github.com/androidannotations/androidannotations/commits/develop?author=tidbeck)


<h2>4.2.0 <a href="#wiki-4.2.0" name="4.2.0">#</a></h2>

Released on 10 December, 2016

### Main changes
* [#1911](https://github.com/androidannotations/androidannotations/issues/1911) Support instance state for custom views
* [#1913](https://github.com/androidannotations/androidannotations/issues/1913) Support ShortcutManager with `@SystemService`

### Minor changes
* [#1861](https://github.com/androidannotations/androidannotations/issues/1861) Allow plugins to easily get `<meta-data />` from AndroidManifest.xml
* [#1878](https://github.com/androidannotations/androidannotations/issues/1878) Quote string values for `@DefaultString` methods in JavaDoc of generated shared preference classes
* [#1906](https://github.com/androidannotations/androidannotations/issues/1906) Add maven wrapper to main project and the maven sample

### Bug fixes
* [#1848](https://github.com/androidannotations/androidannotations/issues/1848) Fix an issue with method injection for resources
* [#1893](https://github.com/androidannotations/androidannotations/issues/1893) Rename variables used when processing `@Trace` to avoid name collisions
* [#1907](https://github.com/androidannotations/androidannotations/issues/1907) Do not attempt to clear a view injected with a method
* [#1908](https://github.com/androidannotations/androidannotations/issues/1908) Fix NPE when reading a byte array from an Intent when handling `@OnActivityResult`

### Contributors
* Csaba Kozák [@WonderCsabo](https://github.com/androidannotations/androidannotations/commits?author=WonderCsabo)
* Kay-Uwe Janssen [@dodgex](https://github.com/androidannotations/androidannotations/commits?author=dodgex)
* Péter Simon [@simopete](https://github.com/androidannotations/androidannotations/commits?author=simopete)
* Adrián Rivero [@smaugho](https://github.com/androidannotations/androidannotations/commits?author=smaugho)
* Jan Lippert [@ironjan](https://github.com/androidannotations/androidannotations/commits?author=ironjan)


<h2>4.1.0 <a href="#wiki-4.1.0" name="4.1.0">#</a></h2>

Released on 4 August, 2016

### Main changes
* [#1749](https://github.com/androidannotations/androidannotations/issues/1749) Add an option to specify the encoding that should be used for generated classes (defaults to UTF-8)
* [#1799](https://github.com/androidannotations/androidannotations/issues/1799) Add system services for Android API 23 and 24
* [#1830](https://github.com/androidannotations/androidannotations/issues/1830) `@Receiver` support for `@EView` and `@EViewGroup`

### Minor changes
* [#1822](https://github.com/androidannotations/androidannotations/issues/1822) Update JavaDoc of `@Get`
* [#1823](https://github.com/androidannotations/androidannotations/issues/1823) Update JavaDoc of `@Post`
* [#1824](https://github.com/androidannotations/androidannotations/issues/1824) Update JavaDoc of `@ItemSelect`

### Bug fixes
* [#1736](https://github.com/androidannotations/androidannotations/issues/1736) Fix generation when using ResponseEntity<T> as return type
* [#1782](https://github.com/androidannotations/androidannotations/issues/1782) Fix handling of options that enable/disable the processing of some annotations
* [#1784](https://github.com/androidannotations/androidannotations/issues/1784) Ensure that generated log tags do not exceed 23 characters
* [#1785](https://github.com/androidannotations/androidannotations/issues/1785) Cast views to the required type when adding callbacks
* [#1786](https://github.com/androidannotations/androidannotations/issues/1786) Fix detection of cookies when they have the same prefix
* [#1801](https://github.com/androidannotations/androidannotations/issues/1801) Fix validation for method injection when the annotation is used on a method with no parameters
* [#1803](https://github.com/androidannotations/androidannotations/issues/1803) Fix serial execution of `@Background` tasks
* [#1825](https://github.com/androidannotations/androidannotations/issues/1825) Fix view id inference for `@EditorAction`

### Contributors
* Csaba Kozák [@WonderCsabo](https://github.com/androidannotations/androidannotations/commits?author=WonderCsabo)
* Kay-Uwe Janssen [@dodgex](https://github.com/androidannotations/androidannotations/commits?author=dodgex)
* Péter Simon [@simopete](https://github.com/androidannotations/androidannotations/commits?author=simopete)
* Luke Sleeman [@lukesleeman](https://github.com/androidannotations/androidannotations/commits?author=lukesleeman)
* [@rom1v](https://github.com/androidannotations/androidannotations/commits?author=rom1v)


<h2>4.0.0 <a href="#wiki-4.0.0" name="4.0.0">#</a></h2>

Released on March 15, 2016

After updating, please consult the [**migration guide**](https://github.com/androidannotations/androidannotations/wiki/4.0.0-migration-guide).

### Breaking changes
* [#1480](https://github.com/androidannotations/androidannotations/issues/1480) Modularize library and enable writing plugins
* [#1165](https://github.com/androidannotations/androidannotations/issues/1165) Clean injected View fields in `Fragment#onDestroyView()`
* [#1170](https://github.com/androidannotations/androidannotations/issues/1170) Update to Android 2.3.1
* [#1226](https://github.com/androidannotations/androidannotations/issues/1226) Convert code to Java 7
* [#1236](https://github.com/androidannotations/androidannotations/issues/1236) Do not use method name as action name in `@ReveiverAction`
* [#1251](https://github.com/androidannotations/androidannotations/issues/1251) Remove `model` parameter of `@OrmLiteDao`
* [#1409](https://github.com/androidannotations/androidannotations/issues/1409) Remove `@NoTitle` annotation
* [#1410](https://github.com/androidannotations/androidannotations/issues/1410) Drop `ActionBarSherlock` support
* [#1607](https://github.com/androidannotations/androidannotations/issues/1607) Do not call `setIntent()` in `onNewIntent()` with `@Extra` and `@AfterExtras`
* [#1615](https://github.com/androidannotations/androidannotations/issues/1615) Add `@Body` annotation which is required for body parameters
* [#1631](https://github.com/androidannotations/androidannotations/issues/1631) `@Path` is required for path method parameters
* [#1555](https://github.com/androidannotations/androidannotations/issues/1555) Allow to provide a default value for `@DefaultStringSet`

### Main changes
* [#1280](https://github.com/androidannotations/androidannotations/issues/1280) Add an [option](s/wiki/CustomizeAnnotationProcessing#classsuffix) to change `CLASS_SUFFIX`
* [#1395](https://github.com/androidannotations/androidannotations/issues/1395) Ability to cancel `@UiThread` tasks
* [#1448](https://github.com/androidannotations/androidannotations/issues/1448) Add @Field, @Part and @Path
* [#1457](https://github.com/androidannotations/androidannotations/issues/1457) Allow method injection
* [#1459](https://github.com/androidannotations/androidannotations/issues/1459) Add `@InjectMenu` to inject a menu
* [#1470](https://github.com/androidannotations/androidannotations/issues/1470) Add `@Header` and `@Headers` to add static headers to request from annotations
* [#1539](https://github.com/androidannotations/androidannotations/issues/1539) Add new annotations to handle key events
* [#1559](https://github.com/androidannotations/androidannotations/issues/1559) Added Parceler `@Extra` and `@InstanceState` support
* [#1587](https://github.com/androidannotations/androidannotations/issues/1587) Add `@Patch` for `@Rest`
* [#1635](https://github.com/androidannotations/androidannotations/issues/1635) Add `@PageChange`
* [#1664](https://github.com/androidannotations/androidannotations/issues/1664) Add `@IgnoreWhen` and remove `@IgnoreWhenDetached`

### Minor changes

* [#1419](https://github.com/androidannotations/androidannotations/issues/1419) Do not add extra block in @Rest methods
* [#1424](https://github.com/androidannotations/androidannotations/issues/1424) [#1427](https://github.com/androidannotations/androidannotations/issues/1427) If ContextCompat is available, use it to resolve drawables
* [#1431](https://github.com/androidannotations/androidannotations/issues/1431) Nicer logging when processing enclosed elements
* [#1441](https://github.com/androidannotations/androidannotations/issues/1441) Allow subclasses as method parameters in several annotations
* [#1445](https://github.com/androidannotations/androidannotations/issues/1445) Support @FragmentArg on fields with type variable type
* [#1452](https://github.com/androidannotations/androidannotations/issues/1452) `@FragmentByXXX` inject child Fragments
* [#1458](https://github.com/androidannotations/androidannotations/issues/1458) Expand some `@Rest` JavaDoc
* [#1469](https://github.com/androidannotations/androidannotations/issues/1469) Add `withAnimations()` to `Activity` `Intent` builder
* [#1508](https://github.com/androidannotations/androidannotations/issues/1508) `@WindowFeature` uses correct method when using support library
* [#1526](https://github.com/androidannotations/androidannotations/issues/1526) Copy JavaDoc for `@Extra` and `@FragmentArg` to their `Builder`
* [#1529](https://github.com/androidannotations/androidannotations/issues/1529) Always call methods with `@AfterExtras` annotation
* [#1541](https://github.com/androidannotations/androidannotations/issues/1541) Add `@Rest` parameter to inject `ResponseErrorHandler`
* [#1543](https://github.com/androidannotations/androidannotations/issues/1543) Find `AndroidManifest.xml` automatically (not longer need to specify it in `build.gradle`)
* [#1545](https://github.com/androidannotations/androidannotations/issues/1545) Allow `android.support{v7,v14}` for @PreferenceXXX`
* [#1546](https://github.com/androidannotations/androidannotations/issues/1546) Use `ParameterizedTypeReference` in generic `@Rest` requests
* [#1552](https://github.com/androidannotations/androidannotations/issues/1552) Properly override varargs methods
* [#1553](https://github.com/androidannotations/androidannotations/issues/1553) Copy `@SharedPref` JavaDoc to generated class
* [#1581](https://github.com/androidannotations/androidannotations/issues/1581) Refining JavaDoc about `@OnActivityResult.Extra`
* [#1588](https://github.com/androidannotations/androidannotations/issues/1588) Change default log level to `WARN`
* [#1608](https://github.com/androidannotations/androidannotations/issues/1608) Add [option](https://github.com/androidannotations/androidannotations/wiki/CustomizeAnnotationProcessing#generatefinalclasses) to remove final modifier from generated classes
* [#1613](https://github.com/androidannotations/androidannotations/issues/1613) Warn when propagation reuse is used with delay in `@UiThread`
* [#1619](https://github.com/androidannotations/androidannotations/issues/1619) Use `ContextCompat.getColor()` if available with `@ColorRes`
* [#1621](https://github.com/androidannotations/androidannotations/issues/1621) Add [new processing option](https://github.com/androidannotations/androidannotations/wiki/CustomizeAnnotationProcessing#library) for library projects
* [#1623](https://github.com/androidannotations/androidannotations/issues/1623) Update `ViewServer` from upstream for `@HierarchyViewerSupport`
* [#1626](https://github.com/androidannotations/androidannotations/issues/1626) Support string array in `@DefaultRes`
* [#1629](https://github.com/androidannotations/androidannotations/issues/1620) Use application context to retrieve `WifiManager` with `@SystemService`
* [#1651](https://github.com/androidannotations/androidannotations/issues/1651) Support new types with bundle related annotations (`@Extra`, `@FragmentArg` etc.)
* [#1662](https://github.com/androidannotations/androidannotations/issues/1662) `@NonConfigurationInstance` code is generated before `@Bean` injection
* [#1666](https://github.com/androidannotations/androidannotations/issues/1666) Do not use `ContextCompat` if target method is not available
* [#1698](https://github.com/androidannotations/androidannotations/pull/1698) Add `type()`, `category()` and `data()` methods to `IntentBuilder`
* [#1718](https://github.com/androidannotations/androidannotations/pull/1718) Interpret `@Extra` annotated `Intent` parameters as extras with `@Receiver{Action}`
* [#1719](https://github.com/androidannotations/androidannotations/pull/1719) Deprecate `@HttpsClient`

### Bug fixes
* [#1405](https://github.com/androidannotations/androidannotations/issues/1405) Fix issues related to generics
* [#1408](https://github.com/androidannotations/androidannotations/issues/1408) Fix wrong `@SeekBarTouchStop` naming convention
* [#1431](https://github.com/androidannotations/androidannotations/issues/1431) Fix typo in log message
* [#1453](https://github.com/androidannotations/androidannotations/pull/1453) Fix `@OptionsMenuItem` field naming
* [#1491](https://github.com/androidannotations/androidannotations/pull/1491) Fix `AndroidManifest` `debug` field parsing
* [#1538](https://github.com/androidannotations/androidannotations/pull/1538) Fix `@EBean` validation error on interface
* [#1544](https://github.com/androidannotations/androidannotations/pull/1544) Remove duplicated findViewById() calls with @SeekBarXXX
* [#1563](https://github.com/androidannotations/androidannotations/pull/1563) Use visibility modifier from overridden method
* [#1583](https://github.com/androidannotations/androidannotations/pull/1583) Refining JavaDoc about `@Receiver`
* [#1585](https://github.com/androidannotations/androidannotations/pull/1585) Create blocks for injection and after injection
* [#1592](https://github.com/androidannotations/androidannotations/pull/1592) Fixed a problem with traversing ancestor classes
* [#1603](https://github.com/androidannotations/androidannotations/pull/1603) Fix in-order method parameter validation
* [#1622](https://github.com/androidannotations/androidannotations/pull/1622) Fix default log level
* [#1624](https://github.com/androidannotations/androidannotations/pull/1624) Fix generated code for empty value of `@DefaultStringSet`
* [#1658](https://github.com/androidannotations/androidannotations/pull/1658) Ignore `Otto` annotations on non-enhanced classes
* [#1661](https://github.com/androidannotations/androidannotations/pull/1651) Do not generate `rebind()` call for singleton beans
* [#1668](https://github.com/androidannotations/androidannotations/pull/1668) Fix automatic `AndroidManifest.xml` finding with Gradle library projects
* [#1690](https://github.com/androidannotations/androidannotations/pull/1690) Fix possible deadlock in serialized `@Background` tasks
* [#1704](https://github.com/androidannotations/androidannotations/pull/1704) Fix `@InstanceState` calling order
* [#1705](https://github.com/androidannotations/androidannotations/pull/1705) Fix missing varparam in super calls
* [#1709](https://github.com/androidannotations/androidannotations/pull/1709) Fix remaining delay calculation of `@Background` tasks

### Contributors
* Csaba Kozák [@WonderCsabo](https://github.com/androidannotations/androidannotations/commits?author=WonderCsabo)
* Yoann Delouis [@yDelouis](https://github.com/androidannotations/androidannotations/commits?author=yDelouis)
* Kay-Uwe Janssen [@dodgex](https://github.com/androidannotations/androidannotations/commits?author=dodgex)
* Yoshinori Isogai [@shiraji](https://github.com/androidannotations/androidannotations/commits?author=shiraji)
* Péter Simon [@simopete](https://github.com/androidannotations/androidannotations/commits?author=simopete)
* Sebastian Roth [@ened](https://github.com/androidannotations/androidannotations/commits?author=ened)
* Artyom Drozdov [@Artyomcool](https://github.com/androidannotations/androidannotations/commits?author=Artyomcool)
* John Ericksen [@johncarl81](https://github.com/androidannotations/androidannotations/commits?author=johncarl81)
* Nikolay Belikov [@nbelikov](https://github.com/androidannotations/androidannotations/commits?author=nbelikov)
* Francis Kim [@Francis0121](https://github.com/androidannotations/androidannotations/commits?author=Francis0121)
* Guilherme Torres Castro [@guitcastro](https://github.com/androidannotations/androidannotations/commits?author=guitcastro)
* Federico Iosue [@federicoiosue](https://github.com/androidannotations/androidannotations/commits?author=federicoiosue)
* Matsegor Arthur [@blackb00m](https://github.com/androidannotations/androidannotations/commits?author=blackb00m)

<h2>3.3.2 <a href="#wiki-3.3.2" name="3.3.2">#</a></h2>

Released on July 10, 2015

### Bug fixes
* [#1435](https://github.com/androidannotations/androidannotations/issues/1435) Fix compilation crash due to [broken Android Support library](http://b.android.com/175086)

### Contributors
* Csaba Kozák [@WonderCsabo](https://github.com/androidannotations/androidannotations/commits?author=WonderCsabo)

<h2>3.3.1 <a href="#wiki-3.3.1" name="3.3.1">#</a></h2>

Released on May 9, 2015

### Minor changes
* [#1399](https://github.com/androidannotations/androidannotations/pull/1399) Support more parameter types (`Float`, `Integer`, `Long`) in [`@PreferenceChange`](PreferenceHelpers#preferencechange) annotated methods, parse `String` `newValue` param into desired `Number`
* [#1397](https://github.com/androidannotations/androidannotations/pull/1397) Allow  `android.support.v4.preference.PreferenceFragment` with
[`@PreferenceScreen`](PreferenceHelpers#preferencescreen)

### Bug fixes
* [#1398](https://github.com/androidannotations/androidannotations/pull/1398) Fix `PreferenceActivity` `RuntimeException` with [`@PreferenceScreen`](PreferenceHelpers#preferencescreen)
* [#1399](https://github.com/androidannotations/androidannotations/pull/1399) Fix allowed parameters on [`@PreferenceChange`](PreferenceHelpers#preferencechange) annotated methods

### Contributors
* Csaba Kozák [@WonderCsabo](https://github.com/androidannotations/androidannotations/commits?author=WonderCsabo)

<h2>3.3 <a href="#wiki-3.3" name="3.3">#</a></h2>

Released on April 30, 2015

### Main changes
* [#1110](https://github.com/androidannotations/androidannotations/pull/1110) New [processing option](CustomizeAnnotationProcessing#logappenderfile) `logAppenderFile`, which can be used to turn off logging to file
* [#1162](https://github.com/androidannotations/androidannotations/pull/1162) [New set of annotations](PreferenceHelpers) for injecting `Preference` and co. : `@PreferenceScreen`, `@PreferenceByKey`, `@PreferenceChange`, `@PreferenceClick`, `@AfterPreferences`, `@PreferenceHeaders`
* [#1166](https://github.com/androidannotations/androidannotations/pull/1166) Support for *Spring for Android* (rest-template) 2.0 in the [Rest API](Rest API)
* [#1186](https://github.com/androidannotations/androidannotations/pull/1186) Add `forceLayoutInjection` parameter to [`@EFragment`](Enhance-Fragments#forcing-layout-injection), to override layout from super classes (useful for `ListFragment`)
* [#1195](https://github.com/androidannotations/androidannotations/pull/1195) New [processing option](CustomizeAnnotationProcessing#threadcontrol) `threadControl`, which can turn off [thread control](WorkingWithThreads#supposebackground) (`@SupposeBackground`, `@SupposeUi`)
* [#1234](https://github.com/androidannotations/androidannotations/pull/1234) Allow multiple actions for [`@ReceiverAction`](Enhance BroadcastReceivers#receiveraction)
* [#1252](https://github.com/androidannotations/androidannotations/pull/1252) Allow injection of custom `RuntimeExceptionDao` with [`@OrmLiteDao`](Ormlite)
* [#1292](https://github.com/androidannotations/androidannotations/pull/1292) *RoboGuice* 3 [integration](RoboGuiceIntegration)
* [#1297](https://github.com/androidannotations/androidannotations/pull/1297) Add support for `Bundle` [parameter](http://developer.android.com/reference/android/app/ActivityOptions.html) when starting `Activity` with the generated builder

### Minor changes
* [#1379](https://github.com/androidannotations/androidannotations/pull/1379) Add [`@SystemService`](SystemServices) support for new services in API 21 and 22
* [#1364](https://github.com/androidannotations/androidannotations/pull/1364) Allow abstract [`@EApplication`](Enhancing-the-Application-class) not registered in the manifest
* [#1330](https://github.com/androidannotations/androidannotations/pull/1330) Make injected [beans](Enhance-custom-classes) available in `Activity.onPrepareOptionsMenu`
* [#1361](https://github.com/androidannotations/androidannotations/pull/1361) Clarify license of generated code (there is absolutely no license)
* [#1296](https://github.com/androidannotations/androidannotations/pull/1296) Allow subclasses to override [`@OptionsItem`](Handling-options-menu) handling
* [#1281](https://github.com/androidannotations/androidannotations/pull/1281) Do not copy [`@Inherited`](https://docs.oracle.com/javase/7/docs/api/java/lang/annotation/Inherited.html) annotations to generated subclasses and overriden methods
* [#1255](https://github.com/androidannotations/androidannotations/pull/1255) Add abstract convenience classes, to remove the need of dummy override with [`@ReceiverAction`](Enhance-broadcastreceivers) and [`@ServiceAction`](Enhance-IntentServices)
* [#1272](https://github.com/androidannotations/androidannotations/pull/1272) Make `AbstractPrefField` class generic, which is used by [`SharedPreferences` helpers](SharedPreferencesHelpers)

### Bug fixes
* [#1224](https://github.com/androidannotations/androidannotations/pull/1224) Fix `BLUETOOTH_SERVICE` injection with [`@SystemService`](SystemServices)
* [#1245](https://github.com/androidannotations/androidannotations/pull/1245) Release `OpenHelperManager` with [`@OrmLiteDao`](Ormlite) to avoid unnecessary database lock
* [#1267](https://github.com/androidannotations/androidannotations/pull/1267) Fix possible repeated `@SuppressWarnings` with [`@EView`](Enhance-custom-views), which cause compilation error
* [#1275](https://github.com/androidannotations/androidannotations/pull/1275) Fix [`@AfterViews`](Injecting-Views) being called multiple times when same `Fragment` instance is re-added
* [#1282](https://github.com/androidannotations/androidannotations/pull/1282) Fix `camelCase` to `snake_case` conversion (used by a bunch of annotations)
* [#1283](https://github.com/androidannotations/androidannotations/pull/1283) Fix NPE when AA tries to inject into an already invalidated enhanced class
* [#1286](https://github.com/androidannotations/androidannotations/pull/1286) Fix [`@Receiver`](Receiving-intents) not being called with `OnAttachOndetach` and `LocalBroadcastManager`
* [#1289](https://github.com/androidannotations/androidannotations/pull/1289) Fix log file being resolved multiple times
* [#1293](https://github.com/androidannotations/androidannotations/pull/1293) Improve fix [#1289](https://github.com/androidannotations/androidannotations/pull/1289)
* [#1294](https://github.com/androidannotations/androidannotations/pull/1294) Fix for `Parcelable[]` `ClassCastException` when restoring from `Bundle` (used by a bunch of annotations)
* [#1325](https://github.com/androidannotations/androidannotations/pull/1325) Fix stackoverlow when [`@InstanceState`](Save-instance-state) is used on a `Bundle` field
* [#1328](https://github.com/androidannotations/androidannotations/pull/1328) Fix constructor validation with [`@EIntentService`](Enhance-IntentServices), no-arg constructor is required
* [#1342](https://github.com/androidannotations/androidannotations/pull/1342) Fix classpath of [`HelloWorldEclipse`](https://github.com/androidannotations/androidannotations/tree/master/examples/HelloWorldEclipse) example
* [#1353](https://github.com/androidannotations/androidannotations/pull/1353) Fix [`@ViewById`](Injecting-Views) with generic types
* [#1357](https://github.com/androidannotations/androidannotations/pull/1357) [`@DefaultStringSet`](SharedPreferenceHelpers) now returns an empty set by default
* [#1370](https://github.com/androidannotations/androidannotations/pull/1370) Fix [`@RoboGuice`](RoboGuiceIntegration) listener field injections
* [#1371](https://github.com/androidannotations/androidannotations/pull/1371) Fix infinite processing when a non-abstract enhanced inner class is present in an abstract class (this is not allowed since now)
* [#1380](https://github.com/androidannotations/androidannotations/pull/1380) Fix injecting `AppWidgetManager` with [`@SystemService`](SystemServices)
* [#1382](https://github.com/androidannotations/androidannotations/pull/1382) Fix `Serializable` `List` not working with [`@FragmentArg`](FragmentArg) and others, now only classes implementing `Serializable` can be used (like `ArrayList`)

### Contributors
* Csaba Kozák [@WonderCsabo](https://github.com/androidannotations/androidannotations/commits?author=WonderCsabo)
* Yoann Delouis [@yDelouis](https://github.com/androidannotations/androidannotations/commits?author=yDelouis)
* [@dodgex](https://github.com/androidannotations/androidannotations/commits?author=dodgex)
* Jiongxuan Zhang [@jiongxuan](https://github.com/androidannotations/androidannotations/commits?author=jiongxuan)
* Nils Andreas Svee [@Lochnair](https://github.com/androidannotations/androidannotations/commits?author=Lochnair)
* Roy Clarkson [@royclarkson](https://github.com/androidannotations/androidannotations/commits?author=royclarkson)
* Vincent Pizzo [@vincentjames501](https://github.com/androidannotations/androidannotations/commits?author=vincentjames501)
* [@chvndb](https://github.com/androidannotations/androidannotations/commits?author=chvndb)
* [@honghe](https://github.com/androidannotations/androidannotations/commits?author=honghe)
* Ar Ruf [@arnaudruffin](https://github.com/androidannotations/androidannotations/commits?author=arnaudruffin)

<h2>3.2 <a href="#wiki-3.2" name="3.2">#</a></h2>

Released on November 9, 2014

### Main changes
* [#1100](https://github.com/androidannotations/androidannotations/pull/1100) Remove *GreenDroid* support
* [#1099](https://github.com/androidannotations/androidannotations/pull/1099) Remove *HoloEverywhere* support
* [#1058](https://github.com/androidannotations/androidannotations/pull/1058) Add `@Result` annotation for `@OnActivityResult`
* [#1101](https://github.com/androidannotations/androidannotations/pull/1101) New `@Receiver` attribute: `scheme`
* [#1130](https://github.com/androidannotations/androidannotations/pull/1130) Add `@WakeLock` annotation
* [#1092](https://github.com/androidannotations/androidannotations/pull/1092) Add `@ReceiverAction` annotation
* [#1181](https://github.com/androidannotations/androidannotations/pull/1181) Add `@Extra` annotation for `@Receiver`
* [#1184](https://github.com/androidannotations/androidannotations/pull/1181) Add `dataSchemes` parameter for `@ReceiverAction`

### Minor changes
* [#1150](https://github.com/androidannotations/androidannotations/pull/1150) Improve JavaDoc on `@EditorAction`
* [#1151](https://github.com/androidannotations/androidannotations/pull/1151) Add missing system services for `@SystemService`
* [#1154](https://github.com/androidannotations/androidannotations/pull/1154) Update `@Receiver` JavaDoc
* [#1155](https://github.com/androidannotations/androidannotations/pull/1155) Update RoboGuice example for RoboGuice 2.0
* [#1159](https://github.com/androidannotations/androidannotations/pull/1159) `@AfterExtras` annotation also overrides the `onNewIntent` method
* [#1214](https://github.com/androidannotations/androidannotations/pull/1214) Don't add the extra methods in `IntentBuilder` with `@ServiceAction`

### Bug fixes
* [#1124](https://github.com/androidannotations/androidannotations/pull/1124) Fix validation of `@SupposeXXX`
* [#1134](https://github.com/androidannotations/androidannotations/pull/1134) Re-add *Otto* annotation handlers
* [#1075](https://github.com/androidannotations/androidannotations/pull/1075) Fix issues with generic `@EView` and `@EViewGroup`
* [#1117](https://github.com/androidannotations/androidannotations/pull/1117) Fix generic issues in `@EFragment`
* [#1158](https://github.com/androidannotations/androidannotations/pull/1158) Fix classpath issues with *RoboGuice*
* [#1171](https://github.com/androidannotations/androidannotations/pull/1171) Fix possible memory leaks with `@EFragment` and `setRetainsInstanceState(true)` (see details in the issue)
* [#1179](https://github.com/androidannotations/androidannotations/pull/1179) Fix compilation error on enhanced protected inner classes

### Contributors
* Csaba Kozák [@WonderCsabo](https://github.com/androidannotations/androidannotations/commits?author=WonderCsabo)
* Yoann Delouis [@yDelouis](https://github.com/androidannotations/androidannotations/commits?author=yDelouis)
* [@dodgex](https://github.com/androidannotations/androidannotations/commits?author=dodgex)
* Drozdov Artyom [@Artyomcool](https://github.com/androidannotations/androidannotations/commits?author=Artyomcool)
* Nikolay Belikov [@nbelikov](https://github.com/androidannotations/androidannotations/commits?author=nbelikov)
* [@simonz](https://github.com/androidannotations/androidannotations/commits?author=simonz)

<h2>3.1 <a href="#wiki-3.1" name="3.1">#</a></h2>

Released on September 7, 2014

### Main changes

* [#289](https://github.com/androidannotations/androidannotations/issues/289) The parameter `model` of the annotation `@OrmLiteDao` is now unnecessary (it is deprecated)
* [#791](https://github.com/androidannotations/androidannotations/pull/791) Add `@SupposeUiThread` and `@SupposeBackground`
* [#494](https://github.com/androidannotations/androidannotations/issues/494) Add `@EditorAction` to inject `OnEditorActionListener`
* [#832](https://github.com/androidannotations/androidannotations/pull/832) Inject a `RequestFactory` in `RestTemplate`
* [#872](https://github.com/androidannotations/androidannotations/pull/872) Add `setBearerAuth` method to `RestClientHeaders` interface
* [#852](https://github.com/androidannotations/androidannotations/issues/852) Add `@Receiver` to inject an anonymous `BroadcastReceiver` in an enhanced component
* [#264](https://github.com/androidannotations/androidannotations/issues/264) Add support for `Set<String>` to `@SharedPref`
* [#975](https://github.com/androidannotations/androidannotations/issues/975) Add `@ViewsById` to inject views in a list
* [#875](https://github.com/androidannotations/androidannotations/issues/875) Add `@IgnoredWhenDetached` to prevent a method of fragment from being called if detached from activity
* [#928](https://github.com/androidannotations/androidannotations/pull/928) Add `@AfterExtras`
* [#172](https://github.com/androidannotations/androidannotations/issues/172) Integrate with RoboGuice 2.0

### Minor changes

* [#746](https://github.com/androidannotations/androidannotations/issues/746) Allow any constructors for `@EBean`
* [#1081](https://github.com/androidannotations/androidannotations/issues/1081) Allow any constructors to abstract classes
* [#831](https://github.com/androidannotations/androidannotations/pull/831) Inject EBeans in Rest interceptors and converters
* [#503](https://github.com/androidannotations/androidannotations/issues/503) Automatically cast Strings in Shared preferences
* [#826](https://github.com/androidannotations/androidannotations/issues/826) Added `keyRes` parameter to `@DefaultXXX` annotations
* [#782](https://github.com/androidannotations/androidannotations/issues/782) Copy non AA annotations into generated class
* [#992](https://github.com/androidannotations/androidannotations/pull/992) Allow any order of parameters of method annotated with `@CheckedChange`, `@Touch` and `@FocusChange`
* [#990](https://github.com/androidannotations/androidannotations/issues/990) Factorize builders
* [#1002](https://github.com/androidannotations/androidannotations/issues/1002) `RestErrorHandler` catches `NestedRuntimeException`
* [#1016](https://github.com/androidannotations/androidannotations/issues/1016) Expose fragment args in fragment builder
* [#1028](https://github.com/androidannotations/androidannotations/issues/1028) Add `resName` param to `@HttpsClient` to support library projects
* [#797](https://github.com/androidannotations/androidannotations/issues/797) Add parameters and return value in trace

### Bug fixes

* [#552](https://github.com/androidannotations/androidannotations/issues/552) FindViewById is called only once
* [#248](https://github.com/androidannotations/androidannotations/issues/248) Enable to enhance inner classes
* [#892](https://github.com/androidannotations/androidannotations/pull/892) Fix typo in output
* [#894](https://github.com/androidannotations/androidannotations/pull/894) Remove unnecessary field restErrorHandler
* [#915](https://github.com/androidannotations/androidannotations/pull/915) Fix error not handled with `@SetsCookies`
* [#778](https://github.com/androidannotations/androidannotations/issues/778) Fix warning about java version
* [#957](https://github.com/androidannotations/androidannotations/issues/953) Fix tests with java 7
* [#956](https://github.com/androidannotations/androidannotations/issues/956) Add missing `@Override` in generated fragments
* [#991](https://github.com/androidannotations/androidannotations/pull/991) Fix parameterized param in method annotated with `@ItemLongClick`
* [#993](https://github.com/androidannotations/androidannotations/pull/993) Remove `Resolve log file` in logs if unwanted
* [#997](https://github.com/androidannotations/androidannotations/issues/997) Fix `@ItemSelect` called on bad reference
* [#1030](https://github.com/androidannotations/androidannotations/issues/1030) Remove unused `Context` field in `SharedPref`
* [#1033](https://github.com/androidannotations/androidannotations/pull/1033) Fix javadoc with java 8
* [#1051](https://github.com/androidannotations/androidannotations/pull/1051) Add support for proxy in `@HttpsClient`
* [#1084](https://github.com/androidannotations/androidannotations/pull/1084) Remove warning (`dummyXXXXX`) in logs

### Contributors

* Damien Villeneuve: [@DayS](https://github.com/androidannotations/androidannotations/commits?author=DayS)
* Yoann Delouis: [@yDelouis](https://github.com/androidannotations/androidannotations/commits?author=yDelouis)
* Csaba Kozák: [@WonderCsabo](https://github.com/androidannotations/androidannotations/commits?author=WonderCsabo)
* Drozdov Artyom: [@Artyomcool](https://github.com/androidannotations/androidannotations/commits?author=Artyomcool)
* [@dodgex](https://github.com/androidannotations/androidannotations/commits?author=dodgex)
* [@PerfectCarl](https://github.com/androidannotations/androidannotations/commits?author=PerfectCarl)
* Vincent Pizzo: [@vincentjames501](https://github.com/androidannotations/androidannotations/commits?author=vincentjames501)
* [@Bananeweizen](https://github.com/androidannotations/androidannotations/commits?author=Bananeweizen)
* Ryan Yee: [@Ryn830](https://github.com/androidannotations/androidannotations/commits?author=Ryn830)
* Matt Rein: [@vwmattr](https://github.com/androidannotations/androidannotations/commits?author=vwmattr)
* Tom Reay: [@tomreay](https://github.com/androidannotations/androidannotations/commits?author=tomreay)
* Maarten Mulders: [@mthmulders](https://github.com/androidannotations/androidannotations/commits?author=mthmulders)
* Jess Thrysoee: [@JessThrysoee](https://github.com/androidannotations/androidannotations/commits?author=JessThrysoee)

<h2>3.0.1 <a href="#wiki-3.0.1" name="3.0.1">#</a></h2>

Released on January 12, 2014

### Minor changes

* [#838](https://github.com/androidannotations/androidannotations/issues/838) Handle generic wildcards on method parameters
* [#848](https://github.com/androidannotations/androidannotations/issues/848) Remove generated Api classes to resolve “Multiple dex files” error in Eclipse
* [#853](https://github.com/androidannotations/androidannotations/issues/853) Clean error messages in IDE
* [#862](https://github.com/androidannotations/androidannotations/issues/862) Handle named generics on methods
* [#869](https://github.com/androidannotations/androidannotations/issues/869) [#871](https://github.com/androidannotations/androidannotations/issues/871) [#874](https://github.com/androidannotations/androidannotations/issues/874) Update wiki and javadocs

### Bug fixes

* [#837](https://github.com/androidannotations/androidannotations/issues/837) Bug: Some exceptions were logged in the log file but not shown in IDE
* [#840](https://github.com/androidannotations/androidannotations/issues/840) Bug: Fix default value for boolean AP option
* [#856](https://github.com/androidannotations/androidannotations/issues/856) Bug: NPE when @SetsCookie is used but cookie was not set by the server
* [#867](https://github.com/androidannotations/androidannotations/issues/867) Bug: Generics classes wasn't handled properly
* [#870](https://github.com/androidannotations/androidannotations/issues/870) Bug: ClassCastException when using the @Trace on onCreate()

### Contributors

* Damien Villeneuve: [@DayS](https://github.com/androidannotations/androidannotations/commits?author=DayS)
* Drozdov Artyom: [@Artyomcool](https://github.com/androidannotations/androidannotations/commits?author=Artyomcool)


<h2>3.0 <a href="#wiki-3.0" name="3.0">#</a></h2>

Released on December 27, 2013

### Important: Non backward compatible changes

* [#369](https://github.com/androidannotations/androidannotations/issues/369) Renamed groupId and packages from `com.googlecode.androidannotations` to `org.androidannotations`
* [#410](https://github.com/androidannotations/androidannotations/issues/410) The API helpers are generated at compile time if needed instead of being part of the API jar.

### Main changes and bug fixes

* [#330](https://github.com/androidannotations/androidannotations/issues/330) Add support of generics on RestTemplate methods
* [#376](https://github.com/androidannotations/androidannotations/issues/376) Add `@CustomTitle` annotation
* [#382](https://github.com/androidannotations/androidannotations/issues/382) `@OnActivityResult` can be used within fragments
* [#389](https://github.com/androidannotations/androidannotations/issues/389) Add `@CheckedChange` annotation
* [#417](https://github.com/androidannotations/androidannotations/issues/417) Handle missing manifest or R class
* [#442](https://github.com/androidannotations/androidannotations/issues/442) Generate public constant for handled extras
* [#459](https://github.com/androidannotations/androidannotations/issues/459) Add `@FocusChange` and `@CheckedChange` annotations
* [#469](https://github.com/androidannotations/androidannotations/issues/469) Extended `@OrmLiteDao` support for every enhanced components
* [#474](https://github.com/androidannotations/androidannotations/issues/474) Handle multiple `@OptionsMenu` in the class hierarchy
* [#477](https://github.com/androidannotations/androidannotations/issues/477) A parameter can be used twice in `@Rest` methods urls
* [#485](https://github.com/androidannotations/androidannotations/issues/485) Add an `interceptors` field in `@Rest` annotation
* [#489](https://github.com/androidannotations/androidannotations/issues/489) Make HierarchyViewer work on any device with `@HierarchyViewerSupport`
* [#490](https://github.com/androidannotations/androidannotations/issues/490) Check that AndroidManifest contains internet permission if `@Rest` is used
* [#499](https://github.com/androidannotations/androidannotations/issues/499) Add a `stop()` method for enhanced services
* [#515](https://github.com/androidannotations/androidannotations/issues/515) `@App` never injects null
* [#522](https://github.com/androidannotations/androidannotations/issues/522) GreenDroid support is deprecated and will be dropped on the next release.
* [#525](https://github.com/androidannotations/androidannotations/issues/525) Add delay field in `@Background`
* [#526](https://github.com/androidannotations/androidannotations/issues/526) Otto integration
* [#554](https://github.com/androidannotations/androidannotations/issues/554) Expose the shared pref key in `@SharedPreference` generated class
* [#567](https://github.com/androidannotations/androidannotations/issues/567) Add an `@OptionMenuItem` annotation to inject MenuItem
* [#569](https://github.com/androidannotations/androidannotations/issues/569) Handle background tasks cancellation
* [#581](https://github.com/androidannotations/androidannotations/issues/581) Resource injection for SharedPreferences
* [#601](https://github.com/androidannotations/androidannotations/issues/601) Handle enhanced IntentService. Add `@EIntentService` and `@ServiceAction` annotations
* [#602](https://github.com/androidannotations/androidannotations/issues/602) Handle `getRootUrl()` method in `Rest` interface
* [#605](https://github.com/androidannotations/androidannotations/issues/605) Add check in UIThread generated code to reuse current thread if possible
* [#609](https://github.com/androidannotations/androidannotations/issues/609) Add processor option to specify package of R class
* [#615](https://github.com/androidannotations/androidannotations/issues/615) Add `@WindowFeature` annotation
* [#617](https://github.com/androidannotations/androidannotations/issues/617) Fix NullPointerException thrown during refactoring
* [#629](https://github.com/androidannotations/androidannotations/issues/629) Handle RuntimeExceptionDao in `@OrmLiteDao`
* [#680](https://github.com/androidannotations/androidannotations/issues/680) Fix `IntentBuilder.startForResult()` for Fragment
* [#710](https://github.com/androidannotations/androidannotations/issues/710) Inject `android.content.ClipboardManage` instead of `android.text.ClipboardManager` with `@SystemService`
* [#579](https://github.com/androidannotations/androidannotations/issues/579) [#711](https://github.com/androidannotations/androidannotations/issues/711) [#748](https://github.com/androidannotations/androidannotations/issues/748) [#818](https://github.com/androidannotations/androidannotations/issues/818) Add annotations to manage cookies and headers in `@Rest` interface
* [#429](https://github.com/androidannotations/androidannotations/issues/429) [#786](https://github.com/androidannotations/androidannotations/issues/786) Integration with HoloEverywhere
* [#492](https://github.com/androidannotations/androidannotations/issues/492) [#496](https://github.com/androidannotations/androidannotations/issues/496) Fix code generation for `@Get` Http Method in the Rest API if params are generics

### Refactoring

* [#424](https://github.com/androidannotations/androidannotations/issues/424) Changing processing order: ancestors first
* [#453](https://github.com/androidannotations/androidannotations/issues/453) Use canonical names in AA core instead of harcoded class names
* [#495](https://github.com/androidannotations/androidannotations/issues/495) Added some tests around rest API
* [#497](https://github.com/androidannotations/androidannotations/issues/497) Optimize build time by updating the maven-javadoc-plugin
* [#511](https://github.com/androidannotations/androidannotations/issues/511) Check for `TypeKind.ERROR` in addition to ErrorType in case of errors
* [#521](https://github.com/androidannotations/androidannotations/issues/521) Declare supported options in `getSupportedOptions()`
* [#562](https://github.com/androidannotations/androidannotations/issues/562) Handle objects implementing both Serializable and Parcelable in extra
* [#593](https://github.com/androidannotations/androidannotations/issues/593) Fixed NPE when converters are not defined in the `@Rest` annotation
* [#597](https://github.com/androidannotations/androidannotations/issues/597) Use `DatabaseHelper.getDao()` instead of `DaoManager.createDao()` for `@OrmLiteDao` implementation
* [#618](https://github.com/androidannotations/androidannotations/issues/618) Enhanced crash report message
* [#619](https://github.com/androidannotations/androidannotations/issues/619) Refactor AndroidAnnotations core to handle validation and processing in same class
* [#627](https://github.com/androidannotations/androidannotations/issues/627) Fix `@ItemClick` generation code with parametrized types
* [#678](https://github.com/androidannotations/androidannotations/issues/678) Log a warning if `@RootContext` field isn't populated
* [#694](https://github.com/androidannotations/androidannotations/issues/694) Associate the `@UIThread` handler to the main thread
* [#733](https://github.com/androidannotations/androidannotations/issues/733) Fix extra injection generated code
* [#734](https://github.com/androidannotations/androidannotations/issues/734) Check that API and core version matches
* [#736](https://github.com/androidannotations/androidannotations/issues/736) Allow any order for params in a `@Touch` annotated method
* [#747](https://github.com/androidannotations/androidannotations/issues/747) Fix code generation for `@EFragment` in Froyo
* [#785](https://github.com/androidannotations/androidannotations/issues/785) Ignore Internet permission check in library project
* [#792](https://github.com/androidannotations/androidannotations/issues/792) Fix StackOverflowError with cyclic dependencies with singleton beans
* [#794](https://github.com/androidannotations/androidannotations/issues/794) Add custom logger
* [#677](https://github.com/androidannotations/androidannotations/issues/677) [#682](https://github.com/androidannotations/androidannotations/issues/682) Propagate exceptions on `@Background`/`@UIThread` annotated methods

### Contributors

* Damien Villeneuve: [@DayS](https://github.com/androidannotations/androidannotations/commits?author=DayS)
* Pierre-Yves Ricau: [@pyricau](https://github.com/androidannotations/androidannotations/commits?author=pyricau)
* Mathieu Boniface: [@matboniface](https://github.com/androidannotations/androidannotations/commits?author=matboniface)
* Illia Bershadskyi: [@Bersh](https://github.com/androidannotations/androidannotations/commits?author=Bersh)
* Thomas Fondrillon: [@ThomasFondrillon](https://github.com/androidannotations/androidannotations/commits?author=ThomasFondrillon)
* Colin Edwards: [@DDRBoxman](https://github.com/androidannotations/androidannotations/commits?author=DDRBoxman)
* Rostislav Chekan: [@naixx](https://github.com/androidannotations/androidannotations/commits?author=naixx)
* Yoann Delouis: [@yDelouis](https://github.com/androidannotations/androidannotations/commits?author=yDelouis)
* Michael Greifeneder: [@mikegr](https://github.com/androidannotations/androidannotations/commits?author=mikegr)
* Kolja Markwardt [@KoljaTM](https://github.com/androidannotations/androidannotations/commits?author=KoljaTM)
* Alexis THOMAS: [@ath0mas](https://github.com/androidannotations/androidannotations/commits?author=ath0mas)
* [@gebing](https://github.com/androidannotations/androidannotations/commits?author=gebing)
* Rocky D. Pulley: [@rockytriton](https://github.com/androidannotations/androidannotations/commits?author=rockytriton)
* Adrian Roos: [@adrianroos](https://github.com/androidannotations/androidannotations/commits?author=adrianroos)
* Romain Vimont: [@rom1v](https://github.com/androidannotations/androidannotations/commits?author=rom1v)
* [@simonz](https://github.com/androidannotations/androidannotations/commits?author=simonz)
* Thomas Bruyelle: [@tbruyelle](https://github.com/androidannotations/androidannotations/commits?author=tbruyelle)
* Lalith B: [@deathlord87](https://github.com/androidannotations/androidannotations/commits?author=deathlord87)
* Daniel Leong: [@dhleong](https://github.com/androidannotations/androidannotations/commits?author=dhleong)


<h2>2.7.1 <a href="#wiki-2.7.1" name="2.7.1">#</a></h2>

Released on March 04, 2013

### Bug fixes

* [#432](https://github.com/androidannotations/androidannotations/issues/432) `ListFragment` can't use `@ItemClick`
* [#381](https://github.com/androidannotations/androidannotations/issues/381) `@OnActivityResult` in fragment.
* [#427](https://github.com/androidannotations/androidannotations/issues/427) `@OnActivityResult(REQUEST_CODE)` creates fall-through switch-case-statements

You can browse the [closed issues](https://github.com/androidannotations/androidannotations/issues?milestone=8&state=closed) for the **2.7.1** release to see all the changes.

### Contributors
* Mathieu Boniface: [@mathieuboniface](https://github.com/androidannotations/androidannotations/commits?author=mathieuboniface)
* Colin Edwards: [@DDRBoxman](https://github.com/androidannotations/androidannotations/commits?author=DDRBoxman)

<h2>2.7 <a href="#wiki-2.7" name="2.7">#</a></h2>

Released on November 4, 2012

### Non backward compatible changes

* [#353](https://github.com/androidannotations/androidannotations/issues/353) **Maven users**: the API jar is now a separate artifact, `androidannotations-api`. We do not use the `api` classifier any more. If you are using Maven & Eclipse, you need to add two new dependencies to your eclipse factory path, as explained [[here|Building-Project-Maven-Eclipse]]. **Non Maven users**: you should now download the [zip bundle](http://search.maven.org/remotecontent?filepath=com/googlecode/androidannotations/androidannotations-bundle/2.7/androidannotations-bundle-2.7.zip), the processor jar on the repository doesn't contain its dependencies anymore
* [#25](https://github.com/androidannotations/androidannotations/issues/25) [#258](https://github.com/androidannotations/androidannotations/issues/258) [#278](https://github.com/androidannotations/androidannotations/issues/278) [#294](https://github.com/androidannotations/androidannotations/issues/294). The **generated classes are always final**, and you cannot extend from a generated class any more. That's because AndroidAnnotations now takes into account **annotations used in superclasses**. Also note that component annotations such as `@EFragment` can now be used on abstract classes.
* [#377](https://github.com/androidannotations/androidannotations/pull/377) [@Rest](https://github.com/androidannotations/androidannotations/wiki/Rest-API) now has a mandatory `converters()` parameter and its `value()` parameter has been renamed to `rootUrl`, to adapt to Spring Android RestTemplate `1.0.0.RELEASE`. Usage example:
```java
@Rest(rootUrl = "http://company.com/ajax/services", converters = { MappingJacksonHttpMessageConverter.class })
public interface MyService {
}
```
* [#239](https://github.com/androidannotations/androidannotations/issues/239) In previous releases, the generated rest clients had three constructors, two of which were never used. These two are not generated any more.

### Main changes

* [#270](https://github.com/androidannotations/androidannotations/issues/270) `startForResult()` was added to the activity [Intent Builders](https://github.com/androidannotations/androidannotations/wiki/HowItWorks).
* [#237](https://github.com/androidannotations/androidannotations/issues/237) [[Library projects|Library-projects]] can reference `R.*` fields using a `resName` annotation parameter.
* [#276](https://github.com/androidannotations/androidannotations/issues/276) [@InstanceState](https://github.com/androidannotations/androidannotations/wiki/Save-instance-state) can be used in fragments annotated with `@EFragment`.
* [#245](https://github.com/androidannotations/androidannotations/issues/245) [@OptionsMenu] (https://github.com/androidannotations/androidannotations/wiki/Handling-options-menu) and `@OptionsItem` support in fragments annotated with `@EFragment`
* [#303](https://github.com/androidannotations/androidannotations/issues/303) Improved incremental compilation support: renaming or removing an annotated file will now delete the corresponding generated file
* [#266](https://github.com/androidannotations/androidannotations/issues/266) [Intent builders](https://github.com/androidannotations/androidannotations/wiki/HowItWorks) can be used to start services
* [#210](https://github.com/androidannotations/androidannotations/issues/210) Fragment arguments with [[@FragmentArg|FragmentArg]]
* [#164](https://github.com/androidannotations/androidannotations/issues/164) & [#360](https://github.com/androidannotations/androidannotations/issues/360) [[androidManifestFile|FirstActivity]] processor parameter can be used to set the absolute path to the `AndroidManifest.xml`.
* [#348](https://github.com/androidannotations/androidannotations/pull/348) `@EBean` annotated classes can now have a constructor with a `Context` param
* [#183](https://github.com/androidannotations/androidannotations/issues/183) [[SeekBar events binding|SeekBarEvents]] with `@SeekBarProgressChange`, `@SeekBarTouchStart` and `@SeekBarTouchStop`
* [#28](https://github.com/androidannotations/androidannotations/issues/28) & [#349](https://github.com/androidannotations/androidannotations/issues/349) [[@OnActivityResult|OnActivityResult]] to handle activity results.
* [#246](https://github.com/androidannotations/androidannotations/issues/246) [@OptionsMenu](https://github.com/androidannotations/androidannotations/wiki/Handling-options-menu) can have multiple attributes.
* [#370](https://github.com/androidannotations/androidannotations/issues/370) AndroidAnnotations now works for turkish developers
* [#226](https://github.com/androidannotations/androidannotations/issues/226) Support for [[ORMLite DAOs|Ormlite]]
* [#221](https://github.com/androidannotations/androidannotations/issues/221) `@Accept` on Rest clients now takes a `String` instead of a `MediaType`

### Other changes

We fixed **42 issues** in this release.

You can browse the [closed issues](https://github.com/androidannotations/androidannotations/issues?milestone=5&state=closed) for the **2.7** release to see all the changes.

### Contributors

* Pierre-Yves Ricau: [@pyricau](https://github.com/androidannotations/androidannotations/commits?author=pyricau)
* Mathieu Boniface: [@matboniface](https://github.com/androidannotations/androidannotations/commits?author=matboniface)
* Rostislav Chekan: [@naixx](https://github.com/androidannotations/androidannotations/commits?author=naixx)
* Johan Poirier: [@johanpoirier](https://github.com/androidannotations/androidannotations/commits?author=johanpoirier)
* Pierre-Jean Vardanéga:[@pvardanega](https://github.com/androidannotations/androidannotations/commits?author=pvardanega)
* Alexandre Thomas: [@athomas](https://github.com/androidannotations/androidannotations/commits?author=athomas)

<h2>2.6 <a href="#wiki-2.6" name="2.6">#</a></h2>

Released on June 14, 2012

[Download it](Download) or update your [Maven configuration](Building-Project-Maven-Eclipse).

### Main changes

>Note: Items in **bold** are not backward compatible.

* [#110](https://github.com/androidannotations/androidannotations/issues/110) **`@UiThreadDelayed` has been removed, use `@UiThread(delay=2000)` instead.**
* [#3](https://github.com/androidannotations/androidannotations/issues/3) [Fragment](https://github.com/androidannotations/androidannotations/wiki/Enhance-Fragments) support, yeah!
* [#188](https://github.com/androidannotations/androidannotations/issues/188) In `@Extra`, the String parameter for the extra name is now [optional](https://github.com/androidannotations/androidannotations/wiki/Extras).
* [#177](https://github.com/androidannotations/androidannotations/issues/177) Integration with [ActionBarSherlock](https://github.com/androidannotations/androidannotations/wiki/ActionBarSherlockIntegration).
* [#120](https://github.com/androidannotations/androidannotations/issues/120) Support for [text change](https://github.com/androidannotations/androidannotations/wiki/TextChangeEvents) events.
* [#166](https://github.com/androidannotations/androidannotations/issues/166) `@Extra` fields are reinjected every time you call `setIntent()`
* [#171](https://github.com/androidannotations/androidannotations/issues/171) Set the root url of your `@Rest` interfaces at runtime with `setRootUrl(String rootUrl);`.
* [#219](https://github.com/androidannotations/androidannotations/issues/219) [Simple HTTPS](https://github.com/androidannotations/androidannotations/wiki/Simple-HTTPS).

By the way, have you noticed the new [androidannotations.org](http://androidannotations.org) website?

### Other changes

We fixed **29 issues** in this release.

You can browse the [closed issues](https://github.com/androidannotations/androidannotations/issues?milestone=3&state=closed) for the **2.6 Release** to see all the changes.

### Contributors
* Alexandre Thomas: [@athomas](https://github.com/androidannotations/androidannotations/commits?author=athomas)
* Eric Kok: [@erickok](https://github.com/androidannotations/androidannotations/commits?author=erickok)
* Joan Zapata: [@shuya-inc](https://github.com/androidannotations/androidannotations/commits?author=shuya-inc)
* Linus Brimstedt: [@Brimstedt](https://github.com/androidannotations/androidannotations/commits?author=Brimstedt)
* Mathieu Boniface: [@matboniface](https://github.com/androidannotations/androidannotations/commits?author=matboniface)
* Nabil Hachicha: [@nhachicha](https://github.com/androidannotations/androidannotations/commits?author=nhachicha)
* Nachiket Apte: [@nachowski](https://github.com/androidannotations/androidannotations/commits?author=nachowski)
* Pierre-Yves Ricau: [@pyricau](https://github.com/androidannotations/androidannotations/commits?author=pyricau)

<h2>2.5.1 <a href="#wiki-2.5.1" name="2.5.1">#</a></h2>

Released on March 30, 2012

### Bugfixes

* `@InstanceState` mades AA crash due to a wrong compile time Android dependency.

See the [closed issue](https://github.com/androidannotations/androidannotations/issues?milestone=4&state=closed) for the **2.5.1 Release** for details.

### Contributor
* Pierre-Yves Ricau: [@pyricau](https://github.com/androidannotations/androidannotations/commits?author=pyricau)

<h2>2.5 <a href="#wiki-2.5" name="2.5">#</a></h2>

Released on March 26, 2012 after a great skiing day :)

### Main changes

* Save your activity state with `@InstanceState` on fields
* Keep references to your costly objects on config changes in activities with `@NonConfigurationInstance` on fields
* Support for **Singleton** scope on `@EBean` classes: `@EBean(scope = Singleton) public class MySingleton {}`
* You can specify the implementation of an `@Bean` field: `@Bean(MyImpl.class) MyInterface field;`
* AndroidAnnotations fully integrate with [GreenDroid](https://github.com/cyrilmottier/GreenDroid)
* `@UiThread` has an optional `delay` parameter, and `@UiThreadDelayed` is deprecated.

### Other changes

We fixed **19 issues** in this release.

You can browse the [closed issues](https://github.com/androidannotations/androidannotations/issues?milestone=2&state=closed) for the **2.5 Release** to see all the changes.

### Contributors
* Alexandre Thomas: [@athomas](https://github.com/androidannotations/androidannotations/commits?author=athomas)
* Joan Zapata: [@shuya-inc](https://github.com/androidannotations/androidannotations/commits?author=shuya-inc)
* Nycholas de Oliveira e Oliveira: [@nycholas](https://github.com/androidannotations/androidannotations/commits?author=nycholas)
* Mathieu Boniface: [@matboniface](https://github.com/androidannotations/androidannotations/commits?author=matboniface)
* Pierre-Yves Ricau: [@pyricau](https://github.com/androidannotations/androidannotations/commits?author=pyricau)

## 2.4

Released on Feb 2, 2012

### Main changes

* New Android components : [Service](Enhance Services), [BroadcastReceiver](Enhance BroadcastReceivers), [ContentProvider](Enhance ContentProviders), [Application](Enhancing-the-Application-class)
* Annotating [custom classes](Enhance custom classes)
* Annotating [custom views](Enhance custom views)
* Executing code [after injection](After Injection)

### Other changes

We fixed **35 issues** in this release, added continuous integration with **automatic deployment** of snapshots, **moved to GitHub**, reorganized the documentation and **documented** many undocumented features.

You can browse the [closed issues](https://github.com/androidannotations/androidannotations/issues?milestone=1&state=closed) for the **2.4 Release** to see all the changes.

## 2.3

There was no 2.3 release, due to an error at release time. We jump from 2.2 to 2.4 :) .

## 2.2

Released on Dec 8, 2011

  * Issue 93: **View binding & `@AfterViews` are executed every time `setContentView` is called**
  * Issue 94: **Deploy AndroidAnnotations to Maven Central**
  * Issue 102: **Rename `pref.field().get(default)` to `getOr(default)`**
  * Issue 83: **`@Click` & friends with multiple id parameters**
  * Issue 125: **Dropped support for Eclipse 3.4.X**
  * Issue 55: Rest API using Spring Android.
  * Issue 95: `@HtmlRes` & `@FromHtml` annotations to inject spanned html strings
  * Issue 107: abstract annotated activities generate abstract activities instead of final activities
  * Issue 111: Convention over configuration can now do **camel case => snake case** conversion.
  * Issue 112: Adding Null checkers for view injection & binding
  * Issue 41: Setting the dev project as an eclipse plugin, to ease development (hotreplace & debug)
  * Issues 117 & 116 : More doc on how to develop AndroidAnnotations, and being able to run functional tests from eclipse
  * Issues 113 & 63: @EViewGroup (equivalent of @EActivity for ViewGroups)
  * Issue 118: Pref are sometimes not generated / injected
  * Issue 123: long not supported in prefs
  * Issues 109, 126 & 128: Support for dozens of new types of Android Managers injection with `@SystemService`, even for API level 14 and even hidden system services (useful for custom Android builds).
  * Issue 104: Support for `@OptionsMenu` and `@OptionsItems`
  * Issue 127: `@NoTitle` and `@Fullscreen` on activities
  * Issue 87: `@Trace` to trace methods and durations
  * Issue 134: Exception in `@Rest` when using `@Get` without value
  * Issue 137: Disable warning on `@EActivity` when the activity is abstract
  * Issue 136: New tests for `@ItemClick` Annotation
  * Issue 133: `@EActivity` on abstract classes generated errors when doing a clean build
  * Issue 135: Support for `setRestTemplate()` in `@Rest`
  * Issue 138: `onCreate()` visibility adapted in abstract activities

## 2.1.2

Released on Sep 17, 2011

_Bugfix release_

  * Issue 103: `@UiThread` & `@Background` didn't work with generic parameters

## 2.1.1

Released on Sep 8, 2011

_Bugfix release_

  * Issue 100: `@RoboGuice` doesn't work with `MapActivity`
  * Issue 97: **AndroidAnnotations** releases failed at perform goal.

## 2.1

Released on Aug 29, 2011

  * Issue 73: **View injection happens after `onCreate()` and before `@AfterViews` annotated methods**
  * Issue 64: **The generated classes are now final.**
  * Issue 91: **Switched Maven repository from Google Code to Excilys.** The new repository is [here](http://repository.excilys.com/content/repositories/releases/)
  * `BackgroundExecutor` is now part of the API package instead of being generated at compile time (r858).
  * Added a compile scoped dependency on Android for **AndroidAnnotations**, which allows Javadoc links as well as including some classes in the API Jar (r856 and r857).
  * Issue 46: handling of [Activity.onBackPressed](http://developer.android.com/reference/android/app/Activity.html#onBackPressed%28%29) for pre ECLAIR (2.0) Android versions.
  * Issue 47: Creating helpers for `SharedPreferences`
  * Issue 49: Create an assembly Zip for releases
  * Issue 51: Add automatic functional tests
  * Added NOTE messages at compile time to let the user know which files are generated. Can be viewed in Eclipse with the _Error log_ view. Done at r976.
  * Issue 55: Partial implementation of a Rest API using Spring Android. **Not officially supported** yet.
  * Issue 74: `InputMethodManager` service can not be injected
  * Issue 69: `SensorManager` service can not be injected
  * Issue 75: Using `@Extra` without value adds an additional unexpected compile error
  * Issue 68: `@Extra` does not work with Generics
  * Issue 70: `@Extra` does not work with Arrays
  * Added compiler notes when activities declared in the manifest are not found in the compile path. Done at r1139.
  * Issue 61: Inject Application with `@App`
  * Issue 79: Add a license checker
  * Issue 78: Switch source repository to Git
  * Issue 88: `@AnimationRes` can now be used to inject Animation fields

## 2.0.2

_Bugfix release_

Released on Apr 13, 2011

  * Issue 48: Unexpected warnings for registered activities that have a different package than the application package.

## 2.0.1

_Bugfix release_

Released on Apr 9, 2011

  * Issue 42: **AndroidAnnotations** could not find the `AndroidManifest.xml` file if there was a space in the project path.

## 2.0

Released on Apr 6, 2011

The version number went from **1.0.3** to **2.0** because we made some API changes that are not backward compatible (`@EActivity`, `startActivity*` methods), and because a whole part of the internals has been rewritten (i.e. code generation).

  * Issue 7: Code generation using [CodeModel](http://codemodel.java.net/) instead of Strings
  * Issue 37: Created a [sample project](https://github.com/androidannotations/androidannotations/tree/master/examples/maveneclipse) to show how to integrate Maven and **AndroidAnnotations**. Also created a dedicated [wiki page](Building-Project-Maven-Eclipse).
  * Issue 27: **Removed overriding of `startActivity`*()` methods. One cannot anymore start an enhanced activity without using the generated name (ie `MyActivity*_`).**
  * Better stack trace printing of compile time unexpected exceptions.
  * Issue 36: **Created a [snapshots](http://androidannotations.googlecode.com/svn/repository/snapshots/) and a [releases](http://androidannotations.googlecode.com/svn/repository/releases/) Maven repository, instead of a common repository. The old repository is still available for previous releases.**
  * Activities do not need any more to be in the same package as the R class (we read the `AndroidManifest.xml` to determine the R class package)
  * Issue 29: Added online [Javadoc](http://androidannotations.googlecode.com/svn/javadoc/2.0/index.html)
  * Issue 39: Removed compile errors on class members when `@EActivity` is available but has compile errors.
  * Issue 34: **Compile errors are issued when `@EActivity` annotated activities are not registered in the `AndroidManifest.xml` file.**
  * Issue 4: Using a shared executor service instead of creating a new thread each time an @Background method is called.
  * Issue 35: **Renamed @Enhance to @EActivity.**
  * Global improvements based on the Hibernate Metamodel Generator (which is an annotation processor).

Bug fixes:
  * Issue 26: RClassFinder returned null when the r class was not found, which led to NPE in CoumpoundRClass at compile time instead of a clear error message.
  * Compile time bug when an `@ItemSelect` method had no parameter (the generated code did not compile)
  * `@Transactional` overridden method did not call through super (Stack overflow)


_**Pre 2.0** releases are available on the old [Maven repository](http://androidannotations.googlecode.com/svn/repository/com/googlecode/androidannotations/androidannotations/)._

## 1.0.3

Released on Mar 17, 2011

  * Fixed issue 25: Missing View import when using `@RoboGuice` without some other annotations.
  * Removed an unused `@Inject` import in some cases

## 1.0.2

Released on Mar 13, 2011

  * Issue 22: **Support for `RoboGuice` 1.1.1, removed support for `RoboGuice` 1.0 and 1.1 (too much hassle). `RoboGuice` 1.1.1 bug fixes have been successfully backported to AndroidAnnotations.**
  * Issue 24: **synchronized keyword is not allowed anymore on `@UiThread` and `@Background` methods.**
  * Issue 21: Created a thin API JAR that should be included in the build path instead of the whole preprocessor JAR. **AndroidAnnotations** has a much smaller footprint !

## 1.0.1

Released on Jan 25, 2011

  * Retrofitted a bug fix from **RoboGuice** (r557)

## 1.0

Released on Jan 25, 2011

  * Issue 17: support for **RoboGuice** 1.0 and 1.1. Event listeners (**RoboGuice 1.1**) are supported as well.
  * Issue 18: **injection happens before `@BeforeCreate` method calls (except view injection of course)**
  * Issue 2: **`@Click` and other listener methods cannot be used twice for the same id**
  * Improved javadocs
  * Improved code generation, with support for imports
  * `@Enhance` annotated classes may now be abstract (useful with **RoboGuice** : you can let your activity implement `InjectorProvider` and call the `getInjector` method, which will be implemented in the generated subclass)

## 1.0-RC4

Released on Jan 17, 2011

  * Issue 11: overriding more `startActivity*()` methods
  * Issue 12: **`@Extra` throws NPE when extra not set**
  * Issue 13: Support for `@BeforeCreate`
  * **Renamed `@Layout` to `@Enhance`**
  * Issue 10: remove the need for `@Layout`

## 1.0-RC3

Released on Jan 9, 2011

  * Support for integrating with [RoboGuice](http://code.google.com/p/roboguice/)

## 1.0-RC2

Released on Jan 6, 2011
  * android.R support
  * `@Transactional`
  * Events : `@LongClick`, `@ItemClick`, `@ItemSelect`, `@LongItemClick`, `@Touch`
  * method names for events can have a specific suffix (myButtonClicked, myButtonSelected)
  * **constraints on event methods: no exception allowed**

## 1.0-RC1

Released on Jan 5, 2011

  * Support for `@UiThreadDelayed`
  * Enough wiki documentation to easily get started and discover all the use cases
  * Added exception handling to `@UiThread` and `@Background`

## 0.5

Released on Jan 4, 2011

 * Support for `@Extra`, `@SystemService`, all `@XXXRes` (replacing @XXXValue)
 * startActivity is now overriden to replace `MyActivity` with `MyActivity_` in Intents

## 0.4

Released on Jan 4, 2011

  * Support for `@Background` and `@UiThread`
  * @Value is replaced by `@StringArrayValue`, `@ColorValue` and `@StringResValue` (will be necessary to support more values)

## 0.3

Released on Dec 22, 2010

  * **Replaced `@UiView` with `@ViewById`**
  * **Added more constraints : private modifier not allowed**
  * Support for `@Value` on Strings, String arrays and colors
