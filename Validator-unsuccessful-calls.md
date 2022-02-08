# Μή-Ολοκληρωμένες κλήσεις.
Τα παρακάτω responses προκύπτουν ύστερα από μη επιτυχείς/ολοκληρωμένες κλήσεις του ***loginNameValidator***, στις οποίες είναι αδύνατον να προχωρήσουμε σε αναζήτηση συγκρούσεων μεταξύ των requests και των βάσεων δεδομένων. 

Ενδεικτικά ανεπιτυχείς responses καθώς και η πιθανή αιτία για την μή πραγμάτωση τους ακολουθούν παρακάτω:

### Example 1.
*Αίτηση δημιουργίας λογαριασμού δίχως να έχει συμπεριληφθεί κάποιο στοιχείο του αιτουμένου.*
```json
{
  "ssn": "",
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
  "Response code" : 400,
  "message" : "No ssn provided"
}
```

### Example 2.
*Αίτηση δημιουργίας λογαριασμού απο ένα ίδρυμα το οποίο δεν διαθέτουμε τα connection details των View του (ή πιθανώς έχει γίνει typo στο πεδιο "institution").*
```json
{
  "ssn": "12312312312",
  "ssnCountry": "GR",
  "birthDate": "19770823",
  "birthYear": "1977",
  "loginName": "gunetdemo",
  "institution": "uoaaa"
}
```
*To response που θα επιστραφεί:*
```json
{
  "Response code" : 500,
  "message" : "Could not connect to 'uoaaa' DB View"
}
```

### Example 3.
*Αδυναμία σύνδεσης στον Data Server του ιδρύματος.*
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
  "Response code" : 502,
  "message" : "Could not connect to 'uoa' DS"
}
```

### Example 4.
*Λάθος/μη έγκυρα connection details σε κάποιο View του ιδρύματος.*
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
  "Response code" : 501,
  "message" : "Could not connect to 'uoa' DB View, incorrect connection details"
}
```
