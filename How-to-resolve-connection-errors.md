# DS Connection Errors

**Propable cause:** Wrong/Old credentials    
**Log:**
```
Caused by: javax.naming.AuthenticationException: [LDAP: error code 49 - Invalid Credentials]
```
**Solution:** Look in identity shared folder for a email by the institution in question, regarding the DS, or ask Stef.
    
    
**Propable cause:** DS Firewall blocking your request    
**Log:**
```
Caused by: javax.naming.CommunicationException: ds.xxx.gr:636 [Root exception is java.net.ConnectException: Connection timed out (Connection timed out)]
```
**Solution:** The problem will **resolve itself**, when you **ask the institution** to allow requests from the production VM address. However, if you are desperate to make it work from your **localhost**, you can do the following:
```
(connect via ssh to access)
ssh -p 65432 -NTf -L 1636:ds.xxx.gr:636 access.noc.uoa.gr
(add ds.xxx.gr to your /etc/hosts)
127.0.0.1	localhost ds.xxx.gr
(retry the connection attempt)
```