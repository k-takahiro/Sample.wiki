Maven チートシート

mvn -help
usage: mvn [options] [<goal(s)>] [<phase(s)>]<br>
mvn _[<goal(s)>] [<phase(s)>]_ -Dkey=value<br>
以下と等価
```xml
<project>
  <properties>
    <name>value</name>
  </properties>
</project>
```

mvn help:describe -Dcmd=compile