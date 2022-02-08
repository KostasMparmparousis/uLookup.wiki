Τα παρακάτω responses προκύπτουν ύστερα από μη επιτυχείς/ολοκληρωμένες κλήσεις του ***roleFinder***, στις οποίες είναι αδύνατον να προχωρήσουμε σε αναζήτηση συγκρούσεων μεταξύ των requests και των βάσεων δεδομένων. 

Ενδεικτικά ανεπιτυχείς responses καθώς και η πιθανή αιτία για την μή πραγμάτωση τους ακολουθούν παρακάτω:

### Example 1.
*Κλήση του endpoint χωρίς να έχει προσδιοριστεί το ίδρυμα ή το loginName.*
```json
{
  "loginName": "gunetdemo"
}
```
*To response που θα επιστραφεί:*
```json
{
  "Response code" : 400,
  "message" : "No institution provided"
}
```

### Example 2.
*Κλήση του endpoint για το οποίο δεν διαθέτουμε τα connection details των View του (ή πιθανώς έχει γίνει typo στο πεδιο "institution").*
```json
{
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
*Λάθος/μη έγκυρα connection details σε κάποιο View του ιδρύματος.*
```json
{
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
