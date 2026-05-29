---
title: super-board-install globális skill
date: 2026-05-29
status: approved
---

# super-board-install globális skill

## Cél

Globális Claude Code skill, amely lehetővé teszi a super-board plugin telepítését vagy frissítését bármely helyi git repo-ba fájl másolással — az aktuális munkakönyvtárból meghívva.

## Scope

- Három verb: `install`, `update`, `status`
- Forrás repo: hardkódolt `D:\Development\AI\super-board`
- Cél: az aktuális Claude Code munkakönyvtár (ahol a parancsot futtatják)
- A meglévő `install.sh` felhasználása — a skill vékony wrapper

## Struktúra

```
~/.claude/skills/super-board-install/
└── SKILL.md
```

Nincs segéd-script — a skill bash Tool hívásokkal dolgozik, az `install.sh`-t hívja meg.

## Verb definíciók

### `install`

1. Ellenőrzi, hogy `D:\Development\AI\super-board` létezik-e
2. Ellenőrzi, hogy az aktuális dir `.claude/` mappája megvan-e — ha nem, figyelmezteti a felhasználót (nem project root)
3. Futtatja: `bash "D:/Development/AI/super-board/install.sh" "<aktuális dir>"`
4. Kiírja az `install.sh` kimenetét

### `update`

1. Ellenőrzi, hogy `.claude/skills/super-board/` létezik-e a célban
2. Ha nem létezik → `install`-ra irányít
3. Ha létezik → `status`-t futtat először (megmutatja mi változott)
4. Jóváhagyás után futtatja az `install.sh`-t (felülír mindent)
5. A `.claude/super-board/configs/` könyvtár érintetlen marad — az `install.sh` nem írja felül

### `status`

1. Lekéri a repo aktuális commitját: `git -C <repo> log -1 --format="%h %s"`
2. Minden telepített fájlhoz (`skills/` + `scripts/`) összehasonlítja a tartalmat a repo-beli verzióval (`diff --brief`)
3. Kimeneti formátum:
   ```
   super-board-install status
   repo: abc1234 feat: xyz (2026-05-29)

   skills/super-board/    ✓ naprakész
   skills/super-build/    ✗ elavult
   skills/super-qa/       ✓ naprakész
   skills/super-review/   – hiányzik
   scripts/               ✓ naprakész (4/4 fájl)
   ```

## Hibakezelés

- Forrás repo nem található → hibaüzenet + elérési út javítási javaslat
- Cél nem project root (nincs `.claude/`) → figyelmeztető kérdés: folytatja-e
- `install.sh` sikertelen → az `install.sh` saját hibaüzenete megjelenik

## Amit a skill NEM csinál

- Nem kezeli a git commit/push műveletet a célban
- Nem frissíti a `.claude/super-board/configs/` konfig fájlokat
- Nem támogat remote (nem helyi) repo telepítést

## Telepítési hely

A skill a globális `~/.claude/skills/super-board-install/SKILL.md` fájlba kerül, így minden Claude Code session-ben elérhető lesz `/super-board-install` parancsként.
