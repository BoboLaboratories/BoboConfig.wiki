### BoboLabs

We write code, you enjoy it :D

<big><pre>
&nbsp;wonders =&nbsp;[**BoboLabs**](https://www.bobolabs.net)
&nbsp;&nbsp;&nbsp;.add([**glowy**](https://www.fabionebbia.com))
&nbsp;&nbsp;&nbsp;.add([**stami**](https://stami.bobolabs.net))
&nbsp;&nbsp;&nbsp;.code();
&nbsp;
&nbsp;you.enjoy(wonders);
</pre></big>

<br>

## BoboConfig

A thread-safe YAML 1.1 configuration library which provides reload and auto-save capabilities. Also very ✨professional✨.

#### Main characteristics
- finely tuned for *Minecraft* development (Bukkit, Spigot, Paper, Folia, Bungee, Velocity, etc.), but also compatible with any sort of Java project
- flexible and _customizable_ usage in both simple and complex projects (see the examples below)
- _thread-safe_ (especially useful for Folia projects due to its multithreaded nature)
- easily handles _multiple_ configuration files
- both manual and _auto save_ support
- fully _reloadable_ configurations

<br>

### Usage

#### Gradle
```gradle
repositories {
    maven { url = 'https://repo.bobolabs.net/repository/maven-public/' }
}

dependencies {
    implementation 'net.bobolabs.config:config:2.0.0'
}
```

#### Maven
```xml
<repositories>
    <repository>
        <id>BoboLabs</id>
        <url>https://repo.bobolabs.net/maven-public/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>net.bobolabs.config</groupId>
        <artifactId>config</artifactId>
        <version>2.0.0</version>
    </dependency>
</dependencies>
```

|    Spigot/Paper    |     BungeeCord     |      Velocity      |    Vanilla Java    | Folia |
:------------------:|:------------------:|:------------------:|:------------------:|:-----:|
| :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  💡   |