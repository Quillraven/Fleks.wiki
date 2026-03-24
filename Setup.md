To use Fleks add it as a dependency to your project. In the snippets below you will see how to add the `2.13` version. Adjust it to the [release](https://github.com/Quillraven/Fleks/releases) version that you want to use, ideally the latest:

#### Apache Maven

```kotlin
<dependency>
  <groupId>io.github.quillraven.fleks</groupId>
  <artifactId>Fleks-jvm</artifactId>
  <version>2.13</version>
</dependency>
```

#### Gradle (Groovy)

```kotlin
implementation 'io.github.quillraven.fleks:Fleks:2.13'
```

#### Gradle (Kotlin)

```kotlin
implementation("io.github.quillraven.fleks:Fleks:2.13")
```

#### KorGE

```kotlin
dependencyMulti("io.github.quillraven.fleks:Fleks:2.13", registerPlugin = false)
```