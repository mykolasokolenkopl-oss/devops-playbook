# LP-002 – Nginx

## Cel

Diagnostyka problemów z serwerem WWW Nginx.

## Procedura

### 1. Sprawdź status

```bash
systemctl status nginx
```

Sprawdzamy, czy usługa działa.

---

### 2. Sprawdź konfigurację

```bash
nginx -t
```

Sprawdzamy poprawność konfiguracji przed jej zastosowaniem.

---

### 3. Przeładuj konfigurację

```bash
systemctl reload nginx
```

Reload nie zatrzymuje działających połączeń.

---

### 4. Sprawdź odpowiedź HTTP

```bash
curl -I http://localhost
```

Pozwala sprawdzić odpowiedź serwera HTTP.

---

### 5. Sprawdź logi

```bash
journalctl -u nginx --since today
```

Logi pokazują przyczynę problemu.

## Zapamiętaj

- Backup przed każdą zmianą konfiguracji.
- Najpierw `nginx -t`, dopiero potem `reload`.
- Nie wykonuj `restart`, jeżeli wystarczy `reload`.
- Kod **502** oznacza, że Nginx działa, ale backend nie odpowiada.
