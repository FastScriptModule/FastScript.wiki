### 简介
FastScript 是个强大的跨平台脚本解析插件.

### 关于开发者
> Maven usage
```
<repositories>
    <repository>
        <id>roselle-repo</id>
        <url>http://repo.iroselle.com/snapshots/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>me.scoretwo</groupId>
        <artifactId>FastScript</artifactId>
        <version>1.0.1-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```
> Gradle
```
repositories {
    maven {url 'http://repo.iroselle.com/snapshots/'}
}
dependencies {
    implementation 'me.scoretwo:FastScript:1.0.1-SNAPSHOT'
}
```
> Gradle Kotlin DSL
```
repositories {
    maven("http://repo.iroselle.com/snapshots/")
}
dependencies {
    implementation("me.scoretwo:FastScript-common:1.0.1-SNAPSHOT")
}
```b 