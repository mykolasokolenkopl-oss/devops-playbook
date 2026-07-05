# GIT-002 – git restore

## Cel

Przywracanie plików bez zmiany historii Git.

---

## Przywrócenie pliku do ostatniego commita

```bash
git restore app.txt
```

Przywraca plik do stanu z ostatniego commita (HEAD).

---

## Przywrócenie pliku z konkretnego commita

```bash
git restore --source <HASH> app.txt
```

Przykład:

```bash
git restore --source 36895ee app.txt
```

---

## Usunięcie pliku ze staging area

```bash
git restore --staged app.txt
```

Usuwa plik ze staging area, ale pozostawia zmiany w pliku.

---

## Zapamiętaj

- `git restore` nie zmienia historii commitów.
- `git restore --source` pobiera plik z wybranego commita.
- `git restore --staged` cofa tylko `git add`.
