Τα παρακάτω responses προκύπτουν ύστερα από επιτυχείς/ολοκληρωμένες κλήσεις του ***roleFinder***:

### Example 1.
*Ο χρήστης gunetdemo δεν βρέθηκε στις βάσεις δεδομένων.*

```json
{
  "loginName": "gunetdemo",
  "institution": "uoa"
}
```
*To response που θα επιστραφεί:*
```json
{
  "Response code" : 3000,
  "message": "barbarousisk not found in any Database"
}
```

### Example 2.
*Ο χρήστης gunetdemo είναι μόνο φοιτητής.*

```json
{
  "loginName": "gunetdemo",
  "institution": "uoa"
}
```
*To response που θα επιστραφεί:*
```json
{
  "Response code" : 3100,
  "message": "gunetdemo found",
  "Roles" : [
    "Student"
  ]
}
```

### Example 3.
*Ο χρήστης gunetdemo έχει και τις 3 πανεπιστημιακές ιδιότητες*

```json
{
  "loginName": "gunetdemo",
  "institution": "uoa"
}
```
*To response που θα επιστραφεί:*
```json
{
  "Response code" : 3111,
  "message": "gunetdemo found",
  "Roles" : [
    "Student",
    "Member of the Teaching Staff",
    "Associate"
  ]
}

```

