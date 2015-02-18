Append in `pom.xml` 

1\.  In `/project`
```xml
<pluginRepositories>
    <pluginRepository>
        <id>oss.sonatype.org</id>
        <name>OSS Sonatype Staging</name>
        <url>https://oss.sonatype.org/content/groups/staging</url>
    </pluginRepository>
</pluginRepositories>
```

2\.  In `/project/build/plugins/plugin[artifactId='maven-shade-plugin']/dependencies`
```xml
<dependency>
    <groupId>com.github.edwgiz</groupId>
    <artifactId>maven-shade-plugin.log4j2-cachefile-transformer</artifactId>
    <version>2.1</version>
</dependency>
```

3\.  In `/project/build/plugins/plugin[artifactId='maven-shade-plugin']/executions/execution/configuration/transformers`
```xml
<transformer implementation="com.github.edwgiz.mavenShadePlugin.log4j2CacheTransformer.PluginsCacheFileTransformer" />
```