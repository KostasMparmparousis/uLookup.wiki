# Eπιτυχημένες κλήσεις.
Τα παρακάτω responses προκύπτουν ύστερα από επιτυχείς/ολοκληρωμένες κλήσεις του ***loginNameValidator***:


### Example 1.
*Αίτηση δημιουργίας λογαριασμού η οποία δεν επιστρέφει **κανένα conflict** βάσει αναζήτησης με το loginName. Επιπλέον ισχύει το 1 απο τα 2 ενδεχόμενα για τον αιτούμενο με αυτό το **Α.Μ.Κ.Α.**:*
- Είναι ο πρώτος λογαριασμός που δημιουργεί σε οποιοδήποτε ίδρυμα.
- Έχει ξαναχρησιμοποιήσει το συγκεκριμένο loginName σε κάποια άλλη βάση δεδομένων.
```json
{
  "ssn": "12312312312",
  "ssnCountry": "GR",
  "birthDate": "19770823",
  "birthYear": "1977",
  "loginName": "gunetdemo",
  "institution": "uoa"
}
```
*To response που θα επιστραφεί:*
```json
{
  
}
```

### Example 2.
*Αίτηση δημιουργίας λογαριασμού η οποία δεν επιστρέφει **κανένα conflict** βάσει αναζήτησης με το loginName. **Όμως** για τον αιτούμενο με αυτά τα προσωπικά στοιχεία έχει καταχωρηθεί ήδη ένα userName σε κάποια βάση δεδομένων.*
```json
{
  "ssn": "12312312312",
  "ssnCountry": "GR",
  "birthDate": "19770823",
  "birthYear": "1977",
  "loginName": "test",
  "institution": "uoa"
}
```
*To response που θα επιστραφεί:*
```json
{

}
```

### Example 3.
*Ίδιο με το προηγούμενο παράδειγμα όμως αυτήν την φορά το **findExisting** είναι **false**.*
```json
{
  "ssn": "12312312312",
  "ssnCountry": "GR",
  "birthDate": "19770823",
  "birthYear": "1977",
  "loginName": "test",
  "findExisting": false,
  "institution": "uoa"
}
```
*To response που θα επιστραφεί:*
```json
{

}
```

### Example 4. 
*Αίτηση δημιουργίας λογαριασμού η οποία **επιστρέφει conflict** βάσει αναζήτησης με το loginName. Επιπλέον η παράμετρος **verbose** είναι **false**.*
```json
{
  "ssn": "12312312312",
  "ssnCountry": "GR",
  "birthDate": "19770825",
  "birthYear": "1977",
  "loginName": "gunetdemo",
  "institution": "uoa"
}
```
*To response που θα επιστραφεί:*
```json
{

}
```

### Example 5. 
*Αίτηση δημιουργίας λογαριασμού η οποία **επιστρέφει conflict** βάσει αναζήτησης με το loginName. Επιπλέον η παράμετρος **verbose** είναι **true**.*
```json
{
  "ssn": "12312312312",
  "ssnCountry": "GR",
  "birthDate": "19770825",
  "birthYear": "1977",
  "loginName": "gunetdemo",
  "institution": "uoa",
  "verbose": true
}
```
*To response που θα επιστραφεί:*
```json
{

}
```

### Example 6.
*Αίτηση δημιουργίας λογαριασμού με ολοκληρωμένα στοιχεία, του οποίου όμως το **loginName** εντοπίστηκε ότι έχει ηδη καταχωρηθεί σε κάποιον απο τους Data Servers χωρίς να έχει ακολουθηθεί η τυπική διαδικασία δημιουργίας λογαριασμού.*
```json
{
  "ssn": "12312312312",
  "ssnCountry": "GR",
  "birthDate": "19770823",
  "birthYear": "1977",
  "loginName": "gunetdemo",
  "institution": "uoa"
}
```
*To response που θα επιστραφεί:*
```json
{

}
```
