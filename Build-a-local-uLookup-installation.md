1. Install the required packages.
```
sudo apt-get install openjdk-11-jdk git tar maven
```

2. Download a IDE of your choice ( **NetBeans** thus far has been the most reliable ).
3. Clone the uLookup repository.
```
git clone https://github.com/KostasMparmparousis/uLookup.git
```

4. Create the directories where uLookup is meant to look for _connectors_, _authentication tokens_, and _persistence_ files.
```
sudo mkdir -p /etc/v_vd/
sudo mkdir -p /etc/v_vd/conn
sudo mkdir -p /etc/v_vd/tokens
sudo mkdir -p /opt/uLookup/
mkdir -p uLookup/source_code/
mkdir -p uLookup/deployment/
mkdir -p uLookup/testing/
mkdir -p uLookup/source_code/src/main/resources/META-INF
mkdir -p uLookup/source_code/logs/
```


5. Untar the compressed folder you were given.
``` 
tar xvzf uLookupFiles.tar.gz
```

6. Copy and paste the files to their corresponding directory in your filesystem. When its all said and done, your filesystem should look something like this.

```
/etc/v_vd/

├── conn
│   ├── institution_name.properties (SIS connection file)
│   ├── institution_name_hrms.properties (HRMS connection file)
│   ├── institution_name_hrms2.properties (ELKE connection file)
│   ├── institution_name_ds.properties (DS connection file)

/opt/uLookup/
├── log4j.properties

├── tokens
│   ├── webAccessKey 
│   ├── apiAccessKey 

~/uLookup/souce_code/src/main/resources/META-INF
├── persistence.xml
```

7. Open your IDE and load the project.
8. Right click your project and select the Properties tab.

<a href="https://ibb.co/DV0PXL9"><img src="https://i.ibb.co/YRH49bc/Screenshot-11.png" alt="Screenshot-11" border="0"></a>

9. Make sure that **JDK 11** is the Java Platform used for **compiling**. If it's not already selected, add the jdk that you installed earlier, which will most probably be available at the _/usr/lib/jvm/_ directory in your filesystem.

10. You must also include the following parameters to your run.
```
java -jar uLookup.jar -i institution_name -m local
```

11. Before running the application, you should:
- ***Clean*** (deletes the "target" directory, if it has been generated)
- ***Build with Dependencies*** (downloads all the jars necessary for the application to operate. The dependencies/jars needed are defined in the **pom.xml** file)


12. Run uLookup. The service will be available to access via its UI with the browser of your choice (http://localhost:4567/) and via the API. The following are some example calls of the API
```
----------------------------------VALIDATOR---------------------------------------------

No conflicts

curl -H "Content-Type:application/json" -H "Authorization: Basic apiAccessKey" -X POST --data '{"ssn":"12312312312", "ssnCountry":"GR", "tin":"011111111", "tinCountry":"GR", "birthDate":"19770823", "loginName":"gunetdemo", "verbose":true }' "http://localhost:4567/validator/"

Conflicts found

curl  -H "Content-Type:application/json" -H "Authorization: Basic apiAccessKey" -X POST --data '{"ssn":"12312312313", "ssnCountry":"GR", "tin":"011111111", "tinCountry":"GR", "birthDate":"19770823", "loginName":"gunetdemo", "verbose":true }' "http://localhost:4567/validator/"


----------------------------------PROPOSER---------------------------------------------

curl  -H "Content-Type:application/json" -H "Authorization: Basic apiAcessKey" -X POST --data '{ "ssn":"12312312312", "ssnCountry":"GR",  "firstName":"kostas", "lastName":"mparmparousis"  }' "http://localhost:4567/proposer/"


----------------------------------FINDER---------------------------------------------
curl  -H "Content-Type:application/json" -H "Authorization: Basic apiAccessKey" -X POST --data '{ "loginName": "gunetdemo"  }' "http://localhost:4567/finder/"
```

