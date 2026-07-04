# LP-001 – Diagnostyka usług Linux

## Cel

Sprawdzić, dlaczego usługa nie działa.

## Procedura

### 1. Sprawdź usługi w stanie failed

```bash
systemctl --failed
```

Dlaczego?

Sprawdzamy, czy problem dotyczy tylko jednej usługi czy całego systemu.

---

### 2. Sprawdź status usługi

```bash
systemctl status <service>
```

Dlaczego?

Sprawdzamy, czy usługa działa.

---

### 3. Sprawdź logi

```bash
journalctl -u <service> --since today
```

Dlaczego?

Logi pokazują przyczynę problemu.

---

## Wnioski

- Nie restartuj usługi przed przeczytaniem logów.
- `systemctl status` mówi **czy** usługa działa.
- `journalctl` mówi **dlaczego** nie działa.
