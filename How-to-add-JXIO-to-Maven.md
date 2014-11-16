##### 1. Download and build jxio
[Build instructions](https://github.com/accelio/JXIO/wiki/Getting-Started)

##### 2. Install jxio.jar
    mvn install:install-file -Dfile=jxio.jar -DgroupId=org.accelio -DartifactId=jxio -Dversion=<version> -Dpackaging=jar  

##### 3. Add jxio dependency to Application's pom.xml
    <dependency>  
      <groupId>org.accelio</groupId>  
      <artifactId>jxio</artifactId>  
      <version>${jxio.version}</version>  
    </dependency>  
