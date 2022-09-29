Τα παρακάτω responses προκύπτουν ύστερα από επιτυχείς/ολοκληρωμένες κλήσεις του ***Proposer***:

### Example 1: Only SSN-SSNCountry included in the request.
*Αναζήτηση βάσει δωσμένου **ΑΜΚΑ** για **προηγούμενα loginNames** στις βάσεις δεδομένων. Προκύπτουν 2 ενδεχόμενα:*

- **Υπάρχει εγγραφή** με αυτό το ΑΜΚΑ (αν είναι διαθέσιμα στα Views ή στον DS τα ***firstNameEn***, ***lastNameEn***  ο generator θα παράξει και άλλα πιθανά loginName)(***100***). 
```json
{
  "Response code": 100,
  "Message": "Person already owns a loginName. Also the following loginNames are available.",
  "personPairedWith": [
    "gunetdemo"
  ],
  "suggestions": [
    "dokimastikos.xristos",
    "xristos.dokimastikos",
    "dokimastikos.x",
    "dokimastikos.xr",
    "dokimastikos.xri",
    "x.dokimastikos"
  ]
}
```

- **Δεν υπάρχει** εγγραφή με αυτό το ΑΜΚΑ (***210***).
```json
{
  "Response code": 210,
  "Message": "No suggestions available."
}
```

### Example 2: Only firstName-lastName included in the request.
*Μόνο δημιουργία αποδεκτών loginName απο τον generator βάσει firstName, lastName.*(***300***)
```json
{
  "Response code": 300,
  "Message": "The following loginNames are available.",
  "suggestions": [
    "kostas.mparmparousis",
    "mparmparousis.kostas",
    "k.mparmparousis",
    "ko.mparmparousis",
    "kos.mparmparousis",
    "mparmparousis.k"
  ]
}
```

### Example 3: Both  SSN-SSNCountry & firstName-lastName were included in the request.
*Εύρεση προηγούμενων loginNames που έχουν αποδωθεί για αυτό το ΑΜΚΑ και δημιουργία αποδεκτών loginName απο τον generator βάσει firstName, lastName.*(***100***)
```json
{
  "Response code": 100,
  "Message": "Person already owns a loginName. Also the following loginNames are available.",
  "personPairedWith": [
    "gunetdemo"
  ],
  "suggestions": [
    "kostas.mparmparousis",
    "mparmparousis.kostas",
    "k.mparmparousis",
    "ko.mparmparousis",
    "kos.mparmparousis",
    "mparmparousis.k"
  ]
}
```

