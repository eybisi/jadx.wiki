From version `1.3.1` jadx artifacts available on maven central repository ([list](https://search.maven.org/search?q=jadx)).  

### Include in project
1. Add main `jadx-core` dependency (`io.github.skylot:jadx-core`). Latest release version: ![Maven Central](https://img.shields.io/maven-central/v/io.github.skylot/jadx-core). To use the latest unstable build, see [Using the latest unstable build](#using-the-latest-unstable-build)
2. Add `google()` repository to load `aapt` dependency (will be fixed in the future)
3. Add one or several input plugins:
- `jadx-dex-input` - allows reading dex files and all wrappers (apk, etc)
- `jadx-java-input` - support java bytecode loading
- `jadx-java-convert` - support java bytecode through conversion using dx/d8 tools (conflicts with `jadx-java-input`)
- `jadx-smali-input` - [Smali](https://github.com/JesusFreke/smali) input support
- `jadx-raung-input` - [Raung](https://github.com/skylot/raung) input support
- `jadx-plugins-tools` - useful classes for handling plugins

4. (Optional) As soon as jadx uses `slf4j-api` ([manual](http://www.slf4j.org/manual.html)), you will need to add and configure implementation library as `ch.qos.logback:logback-classic` ([manual](http://logback.qos.ch/manual/index.html))

### Code
Complete example of simple code dump from dex input:
```java
import java.io.File;
import jadx.api.JadxArgs;
import jadx.api.JadxDecompiler;

public class App {
    public static void main(String[] args) {
        JadxArgs jadxArgs = new JadxArgs();
        jadxArgs.setInputFile(new File("classes.dex"));
        jadxArgs.setOutDir(new File("output"));
        try (JadxDecompiler jadx = new JadxDecompiler(jadxArgs)) {
            jadx.load();
            jadx.save();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
Complete example of simple code dump from apk input:
```java
import java.io.File;
import jadx.api.JadxArgs;
import jadx.api.JadxDecompiler;
import jadx.plugins.tools.JadxExternalPluginsLoader;

public class App {
    public static void main(String[] args) {
        JadxArgs jadxArgs = new JadxArgs();
        jadxArgs.setInputFile(new File("app.apk"));
        jadxArgs.setOutDir(new File("output"));
        jadxArgs.setPluginLoader(new JadxExternalPluginsLoader());
        try (JadxDecompiler jadx = new JadxDecompiler(jadxArgs)) {
            jadx.load();
            jadx.save();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
Instead `jadx.save()` you can iterate over classes to access necessary info:
```java
for (JavaClass cls : jadx.getClasses()) {
    for (JavaMethod mth : cls.getMethods()) {
        System.out.println(mth.getName());
    }
}
```

### Possible optimizations
1. If code attributes not needed, it is possible to switch to simple code writer:
```java
jadxArgs.setCodeWriterProvider(SimpleCodeWriter::new);
```
2. To reduce memory usage if simple dump  is used (class info accessed only once):
```java
jadxArgs.setCodeCache(new NoOpCodeCache());
```

### Use on Android

Please note that jadx library not really suited for use on Android, and it may not work on Android API < 26, check [discussion](https://github.com/skylot/jadx/pull/1255#issuecomment-1138169103).

### Using the latest unstable build

To use the latest unstable build, as requested in [issue #2106](https://github.com/skylot/jadx/issues/2106), addd the following dependencies:
```kotlin
// build.gradle.kts

repositories {
    maven("https://s01.oss.sonatype.org/content/repositories/snapshots/")
}

dependencies {
    implementation("io.github.skylot:jadx-core:1.5.0-SNAPSHOT") {
        isChanging = true
    }
    implementation("io.github.skylot:jadx-dex-input:1.5.0-SNAPSHOT") {
        isChanging = true
    }
    implementation("io.github.skylot:jadx-java-input:1.5.0-SNAPSHOT") {
        isChanging = true
    }
    implementation("io.github.skylot:jadx-java-convert:1.5.0-SNAPSHOT") {
        isChanging = true
    }
    implementation("io.github.skylot:jadx-smali-input:1.5.0-SNAPSHOT") {
        isChanging = true
    }
    implementation("io.github.skylot:jadx-raung-input:1.5.0-SNAPSHOT") {
        isChanging = true
    }
    implementation("io.github.skylot:jadx-plugins-tools:1.5.0-SNAPSHOT") {
        isChanging = true
    }
}
```

### Additional information

Now jadx API allows access to internal nodes like: `ClassNode`, `MethodNode`, `FieldNode`, if possible don't use these classes as they can be changed without notice.

If you really need access to internal data, check issue [#1482](https://github.com/skylot/jadx/issues/1482) for a possible workaround.


