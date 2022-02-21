Τα παρακάτω responses προκύπτουν ύστερα από επιτυχείς/ολοκληρωμένες κλήσεις του ***loginNameValidator***:

### Example 1.
*Αίτηση δημιουργίας λογαριασμού η οποία δεν επιστρέφει **κανένα conflict** βάσει αναζήτησης με το loginName. Επιπλέον ισχύει το 1 απο τα 2 ενδεχόμενα για τον αιτούμενο με αυτό το **Α.Μ.Κ.Α.**:*

- Είναι ο πρώτος λογαριασμός που δημιουργεί.
```json
{
  "ssn": "12312312313",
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
  "Response code" : 110,
  "message" : "No Conflicts Found, 12312312313-GR combination not found in any Database"
}
```

- Θέλει να ξαναχρησιμοποιήσει το συγκεκριμένο loginName που του έχει ήδη αποδωθεί.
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
  "Response code" : 100,
  "message" : "No Conflicts Found"
}
```


### Example 2.
*Αίτηση δημιουργίας λογαριασμού η οποία δεν επιστρέφει **κανένα conflict** βάσει αναζήτησης με το loginName. **Όμως** για τον αιτούμενο με αυτά τα προσωπικά στοιχεία έχει καταχωρηθεί **ήδη διαφορετικό** userName.*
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
  "Response code" : 100,
  "message" : "No Conflicts Found, 12312312312-GR is already paired with at least 1 loginName",
  "personPairedWith": [
    "gunetdemo"
  ]
}
```

### Example 3. 
*Αίτηση δημιουργίας λογαριασμού η οποία **επιστρέφει conflict** βάσει αναζήτησης με το loginName. Επιπλέον η παράμετρος **verbose** είναι **false**.*
```json
{
  "ssn": "12312312312",
  "ssnCountry": "GR",
  "birthDate": "19770825",
  "birthYear": "1973",
  "loginName": "gunetdemo",
  "institution": "uoa"
}
```
*To response που θα επιστραφεί:*
```json
{
  "Response code" : 200,
  "message" : "Conflicts Found, 12312312312-GR is already paired with at least 1 loginName",
  "personPairedWith": [
    "gunetdemo.p"
  ]
}
```

### Example 4. 
*Αίτηση δημιουργίας λογαριασμού η οποία **επιστρέφει conflict** βάσει αναζήτησης με το loginName. Επιπλέον η παράμετρος **verbose** είναι **true**.*
```json
{
  "ssn": "12312312312",
  "ssnCountry": "GR",
  "birthDate": "19770825",
  "birthYear": "1973",
  "loginName": "gunetdemo",
  "institution": "uoa",
  "verbose": true
}
```
*To response που θα επιστραφεί:*
```json
{
  "Response code" : 200,
  "message" : "Conflicts Found, 12312312312-GR is already paired with at least 1 loginName",
  "conflicts": [
    {
      "type":"existing-login",
      "description":"A record exists in 'DS' with the same loginName, but a different year of birth",
      "conflictingData":"birthYear",
      "conflictingRecordKey":"academicID=E2Q4KXGLNSPLB25T8TLLT5",
      "conflictSource":"ds",
      "requestValue":"1973",
      "conflictingValue":"1977"
    },
    {
      "type":"existing-login",
      "description":"A record exists in 'SIS DB View' with the same loginName, but a different year of birth",
      "conflictingData":"birthYear",
      "conflictingRecordKey":"registrationID=0001-05-003000,systemID=003000",
      "conflictSource":"sis",
      "requestValue":"1973",
      "conflictingValue":"1977"
    },
    {
      "type":"existing-login",
      "description":"A record exists in 'Associates DB View' with the same loginName, but a different year of birth",
      "conflictingData":"birthYear",
      "conflictingRecordKey":"registrationID=1,systemID=1",
      "conflictSource":"associates",
      "requestValue":"1973",
      "conflictingValue":"1977"
    },
    {
      "type":"existing-login",
      "description":"A record exists in 'HRMS DB View' with the same loginName, but a different year of birth",
      "conflictingData":"birthYear",
      "conflictingRecordKey":"registrationID=ΔΠ-9128,systemID=1802",
      "conflictSource":"hrms",
      "requestValue":"1973",
      "conflictingValue":"1977"
    }
  ],
  "personPairedWith": [
    "gunetdemo.p"
  ]
}
```

### Example 5.
*Αίτηση δημιουργίας λογαριασμού με ολοκληρωμένα στοιχεία, του οποίου όμως το **loginName** εντοπίστηκε ότι έχει ήδη καταχωρηθεί στον Data Server χωρίς να έχει ακολουθηθεί η τυπική διαδικασία δημιουργίας λογαριασμού.*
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
  "Response code" : 300, 
  "message" : "gunetdemo already exists while not following the typical DS Account generation procedure"
}
```
### Example 6.
*Αίτηση δημιουργίας λογαριασμού με ολοκληρωμένα στοιχεία, του οποίου όμως για το **loginName** ενω υπάρχει τουλάχιστον μία εγγραφή σε κάποιο source, δεν βρέθηκαν επαρκή στοιχεία ώστε να μπορούμε να πούμε με σιγουριά ότι πρόκειται για το ίδιο άτομο (_1 ή περισσότερα απο τα πεδία **SSN**, **SSNCountry**, **birthDate**, **birthYear** είναι **NULL παντού**_).*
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
  "Response code" : 310, 
  "message" : "Some key attributes were found to be NULL across every View for 'gunetdemo'", 
  "nullAttrs": [
    "ssn",
    "birthDate",
    "birthYear",
    "ssnCountry"
  ]
}
```
