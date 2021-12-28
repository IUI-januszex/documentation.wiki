Pierwszy rodzaj odpowiedzi:\
```json
{
  "timestamp": "2021-12-28T16:02:49.2728377+01:00",
  "message": "Unauthorized"
}
```

Drugi:\
```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "traceId": "00-d107f91bf20865419a173b035ae8bade-4ac92054e502d949-00",
  "errors": {
    "Email": [
      "The Email field is not a valid e-mail address."
    ],
    "UserName": [
      "UserName is required"
    ]
  }
}
```
\
Drugi rodzaj odpowiedzi jest otrzymywany przy przesyłaniu żądania, w którym pola są wymagane. Są to wszystkie rejestracje, logowanie i dodawanie wpisu do książki adresowej.