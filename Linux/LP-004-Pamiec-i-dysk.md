# LP-004 – Pamięć i dysk

## Cel

Sprawdzić, czy problem wynika z braku pamięci RAM lub miejsca na dysku.

## Pamięć RAM

```bash
free -h
```

Pokazuje wykorzystanie pamięci RAM i SWAP.

---

## Monitorowanie procesów

```bash
top
```

lub

```bash
htop
```

Pokazuje, które procesy najbardziej obciążają system.

---

## Miejsce na dysku

```bash
df -h
```

Pokazuje wykorzystanie systemów plików.

---

## Największe pliki i katalogi

```bash
du -ah | sort -rh | head -n 10
```

Pozwala szybko znaleźć elementy zajmujące najwięcej miejsca.

---

## Zapamiętaj

- Duże użycie RAM nie zawsze oznacza problem.
- Nie usuwaj plików, dopóki nie wiesz, do czego służą.
- Backup przed usuwaniem ważnych danych.
