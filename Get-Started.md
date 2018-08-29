Latest version is [![Maven Central](https://img.shields.io/maven-central/v/jp.nephy/penicillin.svg)](https://search.maven.org/#search%7Cga%7C1%7Cg%3A%22jp.nephy%22).  

## Gradle (build.gradle)
```groovy
repositories {
    mavenCentral()
    jcenter()
    maven("http://kotlin.bintray.com/ktor")
}

dependencies {
    compile "jp.nephy:penicillin:{penicillin_version}"
}
```

## Gradle (build.gradle.kts)
```groovy
repositories {
    mavenCentral()
    jcenter()
    maven(url = "http://kotlin.bintray.com/ktor")
}

dependencies {
    compile("jp.nephy:penicillin:{penicillin_version}")
}
```

## Maven
```xml
<dependency>
    <groupId>jp.nephy</groupId>
    <artifactId>penicillin</artifactId>
    <version>{penicillin-version}</version>
</dependency>
```