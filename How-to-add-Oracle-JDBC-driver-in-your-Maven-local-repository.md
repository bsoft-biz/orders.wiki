## 1. Get Oracle jdbc driver
Download it from oracle.com or get it from `{ORACLE_HOME}\jdbc\lib\`

## 2. Install Oracle driver
`mvn install:install-file -Dfile={Path/to/your/ojdbc.jar} -DgroupId=com.oracle -DartifactId=ojdbc7 -Dversion=12.1.0.2 -Dpackaging=jar`