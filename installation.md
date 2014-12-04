DL-Learner uses [Maven](http://maven.apache.org/). You can easily include it in your Maven project by adding the following to your pom.xml.

Include our AKSW group repository:
```XML
<repository>
   <id>snapshot.maven.aksw</id>
   <url>http://maven.aksw.org/archiva/repository/snapshots/</url>
</repository>
```

Specify DL-Learner as dependency, most likely the components-core module:
```XML
<dependency>
   <groupId>org.dllearner</groupId>
   <artifactId>components-core</artifactId>
   <version>insert version number here</version>
</dependency>
```