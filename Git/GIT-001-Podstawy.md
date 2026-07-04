# GIT-001 – Podstawy Gita

## Cel

Śledzenie zmian w projekcie i możliwość powrotu do wcześniejszych wersji.

---

## Sprawdzenie stanu repozytorium

```bash
git status
```

Pokazuje aktualny stan repozytorium.

---

## Sprawdzenie zmian

```bash
git diff
```

Pokazuje zmiany, które nie zostały dodane do staging area.

---

## Dodanie zmian

```bash
git add .
```

Dodaje wszystkie zmiany do staging area.

---

## Sprawdzenie zmian przygotowanych do commita

```bash
git diff --cached
```

Pokazuje zmiany dodane przez `git add`, ale jeszcze niezapisane w historii.

---

## Zapisanie zmian

```bash
git commit -m "Opis zmian"
```

Tworzy nowy commit.

---

## Historia commitów

```bash
git log --oneline
```

Wyświetla historię commitów w skróconej formie.

---

## Workflow

```
Edycja pliku
      ↓
git diff
      ↓
git add .
      ↓
git diff --cached
      ↓
git commit
      ↓
git push
```

---

## Zapamiętaj

- `git status` odpowiada na pytanie: **Co dzieje się z repozytorium?**
- `git diff` pokazuje zmiany przed `git add`.
- `git diff --cached` pokazuje zmiany po `git add`.
- Commit zapisuje historię zmian.
- `git push` wysyła zmiany na GitHub.
