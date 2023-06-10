Maven チートシート

mvn -help<br/>
usage: mvn [options] [<goal(s)>] [<phase(s)>]<br/>
<br/>
mvn _[<goal(s)>] [<phase(s)>]_ -Dkey=value<br/>
以下と等価(両方指定した場合は、POMの定義が優先)
```xml
<project>
  <properties>
    <name>value</name>
  </properties>
</project>
```

mvn help:describe -Dcmd=compile