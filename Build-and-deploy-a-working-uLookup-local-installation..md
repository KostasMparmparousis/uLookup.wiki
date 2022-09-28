1. Install required packages
```
sudo apt-get install openjdk-11-jdk git tar 
```

2. Download a IDE of your choice ( **NetBeans** thus far has been the most reliable ).
3. Clone the uLookup repository.
```
git clone https://github.com/KostasMparmparousis/uLookup.git && cd uLookup
```

4. Create the directories where uLookup is meant to look for _connectors_, _authentication tokens_, and _persistence_ files.
```
mkdir -p /etc/v_vd/
mkdir -p /etc/v_vd/conn
mkdir -p /etc/v_vd/tokens
mkdir -p src/main/resources/META-INF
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

├── tokens
│   ├── webAccessKey 
│   ├── apiAccessKey 

~/uLookup/src/main/resources/META-INF
├── persistence.xml


```

