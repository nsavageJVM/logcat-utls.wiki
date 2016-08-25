## set up and configuration  

[properties file](https://github.com/nsavageJVM/logcat-utls/blob/master/display/src/main/resources/application.properties)
 
### ANDROID_HOME
* set as environment variable
* set in properties file for the 'adb.exe.location' key, the code will find the adb exe  

### FILTER
set a default filter set in properties file for the 'lcat.default.filter' key

## BUILD
`gradle(w) clean build -x test`   
`gradle(w) deployArtifact`  
`java -jar artifacts/adb-utils-0.0.1.jar` 