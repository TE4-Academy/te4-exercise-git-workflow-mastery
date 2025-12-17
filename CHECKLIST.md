# Git Workflow Mastery – Progress Checklist

Använd denna checklista för att hålla koll på framsteg under övningen.

## Förberedelser
- [ ] Repository skapat och klonat av båda
- [ ] Baseline-filer skapade (index.html, styles.css, app.js, README.md)
- [ ] Initial commit gjord
- [ ] Commit-policy överenskommet
- [ ] Roller diskuterade (driver/navigator)

## Del 1: Layout och struktur (45 min)
- [ ] Branch `feature/layout` skapad
- [ ] HTML-struktur implementerad
- [ ] Minst 3 separata commits gjorda
- [ ] Branch pushad till remote
- [ ] Mergad till `main`

## Del 2: Grundläggande styling (45 min)
- [ ] Branch `feature/base-styles` skapad
- [ ] CSS-styling implementerad
- [ ] Avsiktligt fel introducerat i sista commit
- [ ] Minst 4 commits gjorda
- [ ] Branch pushad och mergad till `main`

## Del 3: Responsiv design (40 min)
- [ ] Branch `feature/responsive` skapad
- [ ] Mobile-first styling implementerad
- [ ] Media queries tillagda
- [ ] 3–4 commits gjorda
- [ ] Branch pushad (EJ mergad än)

## Del 4: JavaScript-funktionalitet (50 min)
- [ ] Branch `feature/task-logic` skapad
- [ ] Task creation implementerad
- [ ] Task rendering implementerad
- [ ] Toggle complete implementerad
- [ ] Delete task implementerad
- [ ] LocalStorage implementerad
- [ ] Minst 5 commits gjorda
- [ ] Branch pushad (EJ mergad än)

## Del 5: Rollback-övning (30 min)
- [ ] Problem identifierat i `main`
- [ ] Commit-hash för felaktig commit hittad
- [ ] `git revert` utförd framgångsrikt
- [ ] Fel åtgärdat och testat
- [ ] Test-branch skapad för `git reset` demonstration
- [ ] Skillnad mellan revert och reset diskuterad
- [ ] Slutsatser dokumenterade

## Del 6: Merge med konflikt (45 min)
- [ ] Konflikt förberedd (ändrat samma rad i två branches)
- [ ] `feature/responsive` mergad till `main`
- [ ] Merge-konflikt uppstått vid merge av `feature/task-logic`
- [ ] `git status` använt för att identifiera konfliktfiler
- [ ] Konfliktmarkörer hittade och förstådda
- [ ] Konflikt löst manuellt
- [ ] Testat i browser efter lösning
- [ ] Commit och push genomförd
- [ ] Båda branches nu mergade i `main`

## Del 7: Filtrering och förfining (40 min)
- [ ] Branch `feature/filter` skapad
- [ ] Filtrering implementerad (alla/aktiva/klara)
- [ ] UI för filtrering tillagd
- [ ] 3 commits gjorda
- [ ] Branch pushad och mergad

## Del 8: Commit-hygien (30 min)
- [ ] Branch `feature/polish` skapad
- [ ] 4–5 små "work in progress" commits gjorda
- [ ] Interaktiv rebase utförd (`git rebase -i`)
- [ ] Commits squashade till 2 meningsfulla commits
- [ ] Force-push genomförd (`--force-with-lease`)
- [ ] Diskussion om force-push dokumenterad

## Del 9: Pull Request och review (20 min)
- [ ] Branch `feature/final-touches` skapad
- [ ] Förbättringar gjorda
- [ ] Pull Request skapad på GitHub
- [ ] PR-beskrivning skriven (titel, beskrivning, checklist)
- [ ] Code review genomförd av partner
- [ ] Kommentarer lämnade/besvarade
- [ ] PR mergad

## Del 10: Release och tagging (15 min)
- [ ] `main` uppdaterad med senaste ändringar
- [ ] Release-tag skapad (`v1.0.0`)
- [ ] Tag pushad till remote
- [ ] Release skapad på GitHub med notes

## Retrospektiv (15 min)
- [ ] "Vad fungerade bra?" diskuterat
- [ ] "Vad var utmanande?" diskuterat
- [ ] "Nästa steg" identifierade
- [ ] Retrospektiv dokumenterat

## Teknisk verifiering
- [ ] Task Manager fungerar i browser
- [ ] Add task fungerar
- [ ] Toggle complete fungerar
- [ ] Delete task fungerar
- [ ] Filtrering fungerar
- [ ] LocalStorage persisterar data
- [ ] Responsiv design fungerar på mobil/desktop
- [ ] HTML validerar
- [ ] CSS är strukturerad och läsbar
- [ ] JavaScript är modulärt uppdelad

## Git-verifiering
- [ ] Minst 15 meningsfulla commits i historiken
- [ ] Commit-messages följer överenskommet policy
- [ ] Använt `git branch` för features
- [ ] Använt `git merge` för att integrera ändringar
- [ ] Använt `git revert` för rollback
- [ ] Använt `git rebase -i` för att städa historik
- [ ] Använt `git tag` för release
- [ ] Löst minst en merge-konflikt manuellt

## Acceptance-kriterier
- [ ] Alla tekniska krav uppfyllda
- [ ] Alla Git-kommandon testade
- [ ] Dokumentation komplett
- [ ] Retrospektiv genomfört

---

**Färdigställd:** ☐ Ja ☐ Nej

**Datum:** ________________

**Deltagare:**
- Namn 1: ________________
- Namn 2: ________________
