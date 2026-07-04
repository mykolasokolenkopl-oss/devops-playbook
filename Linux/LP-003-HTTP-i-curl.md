# LP-003 – HTTP i curl

## Cel

Sprawdzić, czy serwer WWW odpowiada poprawnie.

## Procedura

### Sprawdzenie odpowiedzi HTTP

```bash
curl -I http://localhost
```

Pokazuje nagłówki odpowiedzi HTTP.

---

## Najważniejsze kody HTTP

| Kod | Znaczenie |
|------|-----------|
| 200 | OK |
| 301 | Przekierowanie |
| 403 | Brak dostępu |
| 404 | Nie znaleziono |
| 502 | Nginx działa, ale backend nie odpowiada |
| 503 | Usługa niedostępna |
| 504 | Timeout |

---

## Zapamiętaj

- `curl -I` sprawdza odpowiedź serwera bez pobierania całej strony.
- 502 najczęściej oznacza problem z backendem (np. PHP-FPM), a nie z samym Nginx.
- Sam status usługi `nginx` nie gwarantuje, że aplikacja działa poprawnie.
