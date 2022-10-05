1. **Before you proceed with anything else**, you need to check if the service functions as expected in **localhost**, for that specific **institution**, i.e you need to ***Build with Dependencies*** and ***Run*** with the following command:
```
java -jar uLookup.jar -i institution_name -m local            (either from terminal or an IDE)
```

*** 


2. Then you need a production VM for that specific institution:
  * If one **does not exist**, standard procedure is we request one from [ViMa](https://vima.grnet.gr). 
  * If one **does exist** however, we can reuse the already existing one.

*** 

3. You need to create and send a ***Certificate Signing Request(CSR)*** to the institution, which they will approve.The sequence differs depending on the **Root CA** that specific institution uses:
  * _HARICA_: [Login](https://cm.harica.gr) using your account via ***Academic Login***, select ***Server Certificates->Request new certificate*** and fill the upcoming forms. Then the certificate will **automatically** be sent to the Institution's admin. **But, you need to keep the certificate's key!** **When the admin signs the certificate**, you will be notified to **login** again and **retrieve it**. **After the approval**, the certificate need to be **retrieved within a week**.
  * _TERENA_: Create the CSR via the following command   ```openssl req -new -key ulookup.key -out ulookup_cert.csr \
-subj "/C=GR/ST=Athens/O=GUnet/OU=GR/CN=ulookup.xxx.gr"```, and send the ***ulookup_cert.csr*** via email to the admin. **Again, you have to save the certificate's key!** Then the admin has to approve the request and **send you back the signed certificate**.

There is a possibility where you receive a **list of signed certificates**, and it's up to you to **determine which one to use**. In that case, you can use the following commands, in order to find out the **correct certificate**. This needs to be done, or else the service  **won't be able to start via Apache** when deployed.
  * ```openssl x509 -noout -modulus -in ulookup_xxx_yyy.zzz | openssl md5```
  * ```openssl rsa -noout -modulus -in ulookup.key | openssl md5```

**If the 2 values match**, save the certificate with the name ***"ulookup_cert.pem"***. When its all said and done, you should have the 2 following files stored in a directory for that institution:
  * ***ulookup.key*** (certificate key)
  * ***ulookup_cert.pem*** (signed certificate)

*** 

(The following steps can be followed concurrently and with no particular order, especially if you put the VM's IP in your /etc/hosts.)    
* Given your **VM's IP**, ask the institution to include a record that matches **the IP to ulookup.xxx.gr in the institution's DNS**. Meanwhile and **for testing purposes**,  you can temporarily match the IP to that name by adding a record in your */etc/hosts/*.


* balls.