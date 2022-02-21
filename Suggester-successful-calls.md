Τα παρακάτω responses προκύπτουν ύστερα από επιτυχείς/ολοκληρωμένες κλήσεις του ***loginNameSuggester***:

### Example 1.
*Αναζήτηση βάσει ΑΜΚΑ για προηγούμενα loginNames στις βάσεις δεδομένων. Προκύπτουν 2 ενδεχόμενα:*

- Δεν υπάρχει εγγραφή με αυτό το ΑΜΚΑ.
```json
{
  "ssn": "12312312313",
  "ssnCountry": "GR",
  "institution": "uoa"
}
```
*To response που θα επιστραφεί:*
```json
{
  "Response code" : 2210,
  "message": "12312312313-GR combination not found in any Database, Generator did not manage to create suggested names"
}
```
- Υπάρχει εγγραφή με αυτό το ΑΜΚΑ (αν υπάρχουν και τα firstNameEn, lastNameEn  ο generator θα παράξει και άλλα πιθανά loginName).
```json
{
  "ssn": "12312312312",
  "ssnCountry": "GR",
  "institution": "uoa"
}
```
*To response που θα επιστραφεί:*
```json
{
  "Response code" : 2100,
  "message": "12312312312-GR is already paired with at least 1 loginName, Generator managed to create suggested names",
  "personPairedWith": [
    "gunetdemo"
  ],
  "suggestions":  [
    "dokim_xri",
    "xri_dokim",
    "imasti_sto",
    "sto_imasti",
    "dokimast",
    "xristodok"
  ]
}
```

### Example 2.
*Μόνο δημιουργία αποδεκτών loginName απο τον generator βάσει firstName, lastName.*
```json
{
  "firstName": "Kostas",
  "lastName": "Mparmparousis",
  "institution": "uoa"
}
```
*To response που θα επιστραφεί:*
```json
{
  "Response code" : 2300,
  "message":"SSN not given, SSNCountry not given, Generator managed to create suggested names",
  "suggestions":  [
    "kos_mparm",
    "mparm_kos",
    "armpar_tas",
    "tas_armpar",
    "kosmparmparousi",
    "kostmparmparou"
  ]
}
```

### Example 3.
*Εύρεση προηγούμενων loginNames που έχουν αποδωθεί για αυτό το ΑΜΚΑ και δημιουργία αποδεκτών loginName απο τον generator βάσει firstName, lastName.*
```json
{
  "ssn": "12312312312",
  "ssnCountry": "GR",
  "firstName": "Kostas",
  "birthYear": "Mparmparousis",
  "institution": "uoa"
}
```
*To response που θα επιστραφεί:*
```json
{
  "Response code" : 2100,
  "message": "12312312312-GR is already paired with at least 1 loginName, Generator managed to create suggested names",
  "personPairedWith": [
    "gunetdemo"
  ],
  "suggestions":  [
    "kos_mparm",
    "mparm_kos",
    "kos_parous",
    "parous_kos",
    "komparmpar",
    "kosmpa"
  ]
}
```

