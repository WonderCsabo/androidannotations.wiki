# Kotlin

## kotlin-allopen plugin (requires Kotlin 1.0.6+)
In AndroidAnnotations 4.4.0 we added a utility annotation that can be used to tell the kotlin compiler to not declare classes or methods as final if they are annotated with our annotations.

### How to:

1. Add `classpath "org.jetbrains.kotlin:kotlin-allopen:$kotlin_version"` to your `buildscript` dependencies block.
2. Apply the `kotlin-allopen` plugin
3. Configure the plugin to take care of our annotations.
```groovy
allOpen {
    annotation("org.androidannotations.api.KotlinOpen")
}
```

For more details about the `kotlin-allopen` plugin you can check the [Kotlin Compiler Plugins Documentation](https://kotlinlang.org/docs/reference/compiler-plugins.html)
