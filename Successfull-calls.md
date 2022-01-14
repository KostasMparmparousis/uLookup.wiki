# Eπιτυχημένες κλήσεις.
Τα παρακάτω responses προκύπτουν ύστερα από επιτυχείς/ολοκληρωμένες κλήσεις του API:


### Example 1.
*Αίτηση δημιουργίας λογαριασμού η οποία δεν επιστρέφει **κανένα conflict** βάσει αναζήτησης με το loginName. Επιπλέον ισχύει το 1 απο τα 2 ενδεχόμενα για τον αιτούμενο με αυτό το **Α.Μ.Κ.Α.**:*
- Είναι ο πρώτος λογαριασμός που δημιουργεί σε οποιοδήποτε ίδρυμα.
- Έχει ξαναχρησιμοποιήσει το συγκεκριμένο loginName σε κάποια άλλη βάση δεδομένων.
```json
{"ssn":"14076400101",  "ssnCountry": "GR",  "birthDate": "19990706",  "birthYear": "1964",  "loginName":  "cp20060009"}
```
*To response που θα επιστραφεί:*
```json
{
  
}
```

### Example 2.
*Αίτηση δημιουργίας λογαριασμού η οποία δεν επιστρέφει **κανένα conflict** βάσει αναζήτησης με το loginName. **Όμως** για τον αιτούμενο με αυτά τα προσωπικά στοιχεία έχει καταχωρηθεί 
ήδη ένα userName σε κάποια βάση δεδομένων.*
```json
{"ssn":"14076400101",  "ssnCountry": "GR",  "birthDate": "19990706",  "birthYear": "1964",  "loginName":  "cp20060009"}
```
*To response που θα επιστραφεί:*
```json
{
  "personPairedWith":["userName1", "userName2"]
}
```

### Example 3. 
*Αίτηση δημιουργίας λογαριασμού η οποία **επιστρέφει conflict** βάσει αναζήτησης με το loginName. Επιπλέον η παράμετρος **verbose** είναι **false**.*
```json
{"ssn":"14076400101",  "ssnCountry": "GR",  "birthDate": "19990706",  "birthYear": "1964",  "loginName":  "cp20060009"}
```
*To response που θα επιστραφεί:*
```json
{
  "conflicts":{
    "teithe":{
      "sisConflicts":1,
      "dsConflicts":1
    }
  },
  "suggestions":["ale_kalat","kalat_ale","exand_latz","latz_exand","alexandrkal","alexkal"]
}
```

### Example 4. 
*Αίτηση δημιουργίας λογαριασμού η οποία **επιστρέφει conflict** βάσει αναζήτησης με το loginName. Επιπλέον η παράμετρος **verbose** είναι **true**.*
```json
{"ssn":"14076400101",  "ssnCountry": "GR",  "birthDate": "19990706",  "birthYear": "1964",  "loginName":  "cp20060009", "verbose": true}
```
*To response που θα επιστραφεί:*
```json
{
  "conflicts":{
    "teiemt":{
      [{
        "type":"existing-login",
        "description":"A record exists in 'DS' with the same loginName, but a different SSN",
        "conflictingData":"SSN",
        "conflictingRecordKey":"academicID=QKRB24RGSZV9G41ABIVVCK",
        "conflictSource":"ds"
      }]
    }
  },
  "suggestions":["ale_kalat","kalat_ale","exand_latz","latz_exand","alexandrkal","alexkal"]
}
```

### Example 5. 
*Αίτηση δημιουργίας λογαριασμού η οποία **επιστρέφει conflict** βάσει αναζήτησης με το loginName. Επιπλέον η παράμετρος **verbose** είναι **false**. Tέλος για το πρόσωπο με αυτά τα στοιχεία έχει βρεθεί ότι του έχει **ήδη αποδωθεί loginName** σε κάποια βάση.*
```json
{"ssn":"14076400101",  "ssnCountry": "GR",  "birthDate": "19990706",  "birthYear": "1964",  "loginName":  "cp20060009"}
```
*To response που θα επιστραφεί:*
```json
{
  "conflicts":{
	"teithe":{
	  "sisConflicts":1,
	  "dsConflicts":1
	}
  },
  "personPairedWith": ["drakaki"],
  "suggestions":["drakaki_maria","maria_drakaki","draka_mar","mar_draka","dra_ia","ia_dra"]
}
```

### Example 6. 
*Ίδιο παράδειγμα με πρίν, αυτήν την φορά με το **verbose** να είναι **true**.*
```json
{"ssn":"14076400101",  "ssnCountry": "GR",  "birthDate": "19990706",  "birthYear": "1964",  "loginName":  "cp20060009", "verbose": true}
```
*To response που θα επιστραφεί:*
```json
{
  "conflicts":{
    "teiemt":{
      [{
        "type":"existing-login",
        "description":"A record exists in 'DS' with the same loginName, but a different SSN",
        "conflictingData":"SSN",
        "conflictingRecordKey":"academicID=QKRB24RGSZV9G41ABIVVCK",
        "conflictSource":"ds"
      }]
    }
  },
  "personPairedWith": ["drakaki"],
  "suggestions":["drakaki_maria","maria_drakaki","draka_mar","mar_draka","dra_ia","ia_dra"]
}
```
