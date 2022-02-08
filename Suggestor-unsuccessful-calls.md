Τα παρακάτω responses προκύπτουν ύστερα από μη επιτυχείς/ολοκληρωμένες κλήσεις του ***loginNameSuggestor***, στις οποίες είναι αδύνατον να προχωρήσουμε σε αναζήτηση συγκρούσεων μεταξύ των requests και των βάσεων δεδομένων. 

Ενδεικτικά ανεπιτυχείς responses καθώς και η πιθανή αιτία για την μή πραγμάτωση τους ακολουθούν παρακάτω:

### Example 2.
*Κλήση του endpoint χωρίς να έχει προσδιοριστεί το ίδρυμα.*
```json
{
  "ssn": "12312312312",
  "ssnCountry": "GR",
  "firstName": "Κostas",
  "lastName": "Mparmparousis"
}
```
*To response που θα επιστραφεί:*
```json
{
  "Response code" : 40,
  "message" : "No institution provided"
}
```

### Example 2.
*Κλήση του endpoint για το οποίο δεν διαθέτουμε τα connection details των View του (ή πιθανώς έχει γίνει typo στο πεδιο "institution").*
```json
{
  "ssn": "12312312312",
  "ssnCountry": "GR",
  "firstName": "Κostas",
  "lastName": "Mparmparousis",
  "institution": "uoaaa"
}
```
*To response που θα επιστραφεί:*
```json
{
  "Response code" : 50,
  "message" : "Could not connect to 'uoaaa' DB View"
}
```

### Example 3.
*Λάθος/μη έγκυρα connection details σε κάποιο View του ιδρύματος.*
```json
{
  "ssn": "12312312312",
  "ssnCountry": "GR",
  "firstName": "Κostas",
  "lastName": "Mparmparousis",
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
