To use Fleks add it as a dependency to your project. In the snippets below you will see how to add the `2.11` version. Adjust it to the [release](https://github.com/Quillraven/Fleks/releases) version that you want to use, ideally the latest:

#### Apache Maven

```kotlin
<dependency>
  <groupId>io.github.quillraven.fleks</groupId>
  <artifactId>Fleks-jvm</artifactId>
  <version>2.11</version>
</dependency>
```

#### Gradle (Groovy)

```kotlin
implementation 'io.github.quillraven.fleks:Fleks:2.11'
```

#### Gradle (Kotlin)

```kotlin
implementation("io.github.quillraven.fleks:Fleks:2.11")
```

#### KorGE

```kotlin
dependencyMulti("io.github.quillraven.fleks:Fleks:2.11", registerPlugin = false)
```