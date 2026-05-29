# super-board-install globális skill implementációs terv

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Létrehozni egy globális Claude Code skillt (`~/.claude/skills/super-board-install/SKILL.md`), amely `install`, `update` és `status` verbekkel kezeli a super-board plugin telepítését bármely helyi projektbe.

**Architecture:** A skill vékony wrapper az existing `install.sh` felett. A SKILL.md instruálja Claude-ot bash Tool hívások végrehajtására: `install`/`update` esetén meghívja az `install.sh`-t, `status` esetén `diff --brief` + `git log` kombinációval összehasonlítja a telepített fájlokat a forrás repóval.

**Tech Stack:** Bash (a skill maga Claude-promptban fut), hardkódolt forrás repo: `D:/Development/AI/super-board`

---

### Task 1: A SKILL.md fájl elkészítése

**Files:**
- Create: `C:/Users/ozadori.OZADORI-DTP/.claude/skills/super-board-install/SKILL.md`

- [ ] **Step 1: Könyvtár létrehozása**

```bash
mkdir -p "C:/Users/ozadori.OZADORI-DTP/.claude/skills/super-board-install"
```

- [ ] **Step 2: SKILL.md megírása**

Hozd létre az alábbi tartalommal — minden verb pontos bash-lépésekkel:

```markdown
---
name: super-board-install
version: 1.0.0
description: |
  Telepíti vagy frissíti a super-board plugin-t az aktuális projektbe a helyi
  D:/Development/AI/super-board forrás repóból fájl másolással.
  Verbs: install, update, status.
  Használat: /super-board-install install | update | status
triggers:
  - super-board-install
  - install super-board
  - update super-board
allowed-tools:
  - Bash
  - Read
---

# super-board-install

Forrás repo: `D:/Development/AI/super-board`
Cél: az aktuális Claude Code munkakönyvtár.

## Verb: install

1. Ellenőrizd, hogy a forrás repo létezik:
   ```bash
   test -d "D:/Development/AI/super-board" && echo "OK" || echo "HIBA: forrás repo nem található: D:/Development/AI/super-board"
   ```
   Ha nem létezik, állj meg és közöld a hibát.

2. Ellenőrizd, hogy az aktuális dir valóban project root (van-e `.claude/` mappa):
   ```bash
   test -d ".claude" && echo "OK" || echo "FIGYELEM: nincs .claude/ mappa — lehet hogy nem a projekt gyökerében vagy"
   ```
   Ha nincs `.claude/`, kérdezz rá hogy folytatja-e.

3. Futtasd az installert:
   ```bash
   bash "D:/Development/AI/super-board/install.sh" "$PWD"
   ```

4. Írd ki az eredményt és emlékeztesd a felhasználót:
   - Konfig fájl szükséges: `.claude/super-board/configs/<slug>.json`
   - Használat: `/super-board run <slug>`

## Verb: update

1. Ellenőrizd, hogy már van-e telepítve:
   ```bash
   test -d ".claude/skills/super-board" && echo "OK" || echo "NINCS_TELEPITVE"
   ```
   Ha `NINCS_TELEPITVE`, közöld: "Nem találok telepített super-board-ot ebben a projektben. Futtasd az `install` verbet."

2. Futtasd a status-t (lásd lent) hogy megmutasd mi változott.

3. Kérdezd meg: "Folytatod a frissítést?" — ha igen:
   ```bash
   bash "D:/Development/AI/super-board/install.sh" "$PWD"
   ```
   A konfig fájlok (`.claude/super-board/configs/`) érintetlenek maradnak, az installer nem írja felül őket.

4. Közöld a sikeres frissítést.

## Verb: status

1. Kérd le a forrás repo aktuális commitját:
   ```bash
   git -C "D:/Development/AI/super-board" log -1 --format="%h %s (%ad)" --date=short
   ```

2. Ellenőrizd minden skill-t és script-et:
   ```bash
   for skill in super-board super-build super-qa super-review; do
     src="D:/Development/AI/super-board/skills/$skill"
     dst=".claude/skills/$skill"
     if [ ! -d "$dst" ]; then
       echo "  skills/$skill/    – hiányzik"
     elif diff -rq --brief "$src" "$dst" > /dev/null 2>&1; then
       echo "  skills/$skill/    ✓ naprakész"
     else
       echo "  skills/$skill/    ✗ elavult"
     fi
   done
   ```

3. Ellenőrizd a scripts-et:
   ```bash
   stale=0; total=0
   for script in super-board-run.sh super-board-gh-guard.sh super-board-status.py super-board-stop.sh; do
     src="D:/Development/AI/super-board/scripts/$script"
     dst=".claude/scripts/$script"
     total=$((total+1))
     if [ ! -f "$dst" ]; then
       echo "  scripts/$script    – hiányzik"
       stale=$((stale+1))
     elif diff -q "$src" "$dst" > /dev/null 2>&1; then
       : # naprakész
     else
       stale=$((stale+1))
     fi
   done
   if [ $stale -eq 0 ]; then
     echo "  scripts/           ✓ naprakész ($total/$total fájl)"
   else
     echo "  scripts/           ✗ elavult ($stale/$total fájl)"
   fi
   ```

4. Jelenítsd meg az összefoglalót:
   ```
   super-board-install status
   repo: <commit hash> <commit msg> (<dátum>)

   skills/super-board/    ✓ / ✗ / –
   skills/super-build/    ✓ / ✗ / –
   skills/super-qa/       ✓ / ✗ / –
   skills/super-review/   ✓ / ✗ / –
   scripts/               ✓ / ✗
   ```

   Ha minden naprakész: "Minden komponens naprakész."
   Ha van elavult: "Futtasd az `update` verbet a frissítéshez."
```

- [ ] **Step 3: Ellenőrzés**

Olvasd vissza a létrehozott fájlt és ellenőrizd, hogy minden verb jelen van:

```bash
grep -c "## Verb:" "C:/Users/ozadori.OZADORI-DTP/.claude/skills/super-board-install/SKILL.md"
```

Elvárt kimenet: `3`

---

### Task 2: Manuális tesztelés — install verb

**Files:**
- Nincs fájlmódosítás, csak futtatás

- [ ] **Step 1: Teszteld a forrás repo ellenőrzést**

Egy meglévő projektkönyvtárból (pl. ahol van `.claude/`):

```bash
bash "D:/Development/AI/super-board/install.sh" "$PWD"
```

Elvárt: a skill kimenetéhez hasonló telepítési összefoglaló `✓` jelekkel.

- [ ] **Step 2: Teszteld a hiányzó `.claude/` eset szimulációját**

```bash
cd /tmp && mkdir test-no-claude && cd test-no-claude
test -d ".claude" && echo "OK" || echo "FIGYELEM: nincs .claude/ mappa"
```

Elvárt kimenet: `FIGYELEM: nincs .claude/ mappa`

```bash
cd /tmp && rm -rf test-no-claude
```

---

### Task 3: Manuális tesztelés — status verb

**Files:**
- Nincs fájlmódosítás

- [ ] **Step 1: Futtasd a status bash blokkot egy projektben ahol telepítve van**

```bash
git -C "D:/Development/AI/super-board" log -1 --format="%h %s (%ad)" --date=short
```

Elvárt: valami ilyesmi: `abc1234 feat: xyz (2026-05-29)`

- [ ] **Step 2: Diff ellenőrzés egy telepített projektben**

```bash
for skill in super-board super-build super-qa super-review; do
  src="D:/Development/AI/super-board/skills/$skill"
  dst=".claude/skills/$skill"
  if [ ! -d "$dst" ]; then
    echo "  skills/$skill/    – hiányzik"
  elif diff -rq --brief "$src" "$dst" > /dev/null 2>&1; then
    echo "  skills/$skill/    ✓ naprakész"
  else
    echo "  skills/$skill/    ✗ elavult"
  fi
done
```

Elvárt: minden sor `✓ naprakész` (ha frissen telepített) vagy `✗ elavult` (ha régebbi verzió van).

---

### Task 4: Commit

**Files:**
- `C:/Users/ozadori.OZADORI-DTP/.claude/skills/super-board-install/SKILL.md` (globális, nem git-tracked)
- `D:/Development/AI/super-board/docs/superpowers/plans/2026-05-29-01-super-board-install-skill.md`

- [ ] **Step 1: Commitold a plan fájlt a super-board repóban**

```bash
cd "D:/Development/AI/super-board"
git add docs/superpowers/plans/2026-05-29-01-super-board-install-skill.md
git commit -m "docs: super-board-install skill implementációs terv"
```

- [ ] **Step 2: Ellenőrzés**

```bash
git log --oneline -3
```

Elvárt: az új commit látszik a lista tetején.
