# Troubleshooting Guide

Vanliga problem och lösningar under övningen.

## Git-problem

### Problem: Merge-konflikt är för komplicerad att lösa

**Symptom:**
- För många konfliktmarkörer
- Osäker på vilken version som är korrekt
- Konflikt i flera filer samtidigt

**Lösningar:**
```bash
# Alternativ 1: Avbryt merge och försök igen
git merge --abort

# Alternativ 2: Använd merge-verktyg
git mergetool

# Alternativ 3: Acceptera en sida helt
git checkout --ours <fil>    # Behåll vår version
git checkout --theirs <fil>  # Använd deras version
git add <fil>
```

**Prevention:**
- Merge oftare för att undvika stora konflikter
- Kommunicera vilka filer ni arbetar i
- Gör små, fokuserade ändringar

---

### Problem: Behöver ångra senaste commit (inte pushad än)

**Lösning:**
```bash
# Behåll ändringar i working directory
git reset --soft HEAD~1

# Ta bort ändringar helt
git reset --hard HEAD~1
```

**Varning:** Använd endast på commits som INTE är pushade!

---

### Problem: Behöver ångra commit som redan är pushad

**Lösning:**
```bash
# Använd revert istället för reset
git revert <commit-hash>
git push
```

**Förklaring:** Revert skapar en ny commit som ångrar ändringar, vilket är säkert för delad historik.

---

### Problem: Force-push nekades

**Symptom:**
```
! [rejected]        feature/branch -> feature/branch (non-fast-forward)
```

**Lösningar:**
```bash
# Alternativ 1: Säkrare force-push
git push --force-with-lease

# Alternativ 2: Pull först och rebase
git pull --rebase
git push

# Alternativ 3: Kontrollera branch-skydd
# Kolla GitHub settings om main/master är skyddad
```

**Varning:** Force-pusha ALDRIG till `main` eller delade branches utan överenskommelse!

---

### Problem: "Lost commits" efter rebase

**Symptom:**
- Commits verkar försvunna efter rebase
- `git log` visar inte förväntade commits

**Lösning:**
```bash
# Visa reflog (alla Git-operationer)
git reflog

# Hitta commit-hash för förlorad commit
# Återställ till den punkten
git reset --hard <commit-hash>

# Eller skapa ny branch från den punkten
git branch recovery-branch <commit-hash>
```

**Prevention:** Skapa alltid en backup-branch innan komplicerad rebase.

---

### Problem: Rebase pågår men vill avbryta

**Lösning:**
```bash
git rebase --abort
```

---

### Problem: Konflikt under rebase

**Lösning:**
```bash
# 1. Lös konflikten manuellt i filen
# 2. Stage filen
git add <fil>

# 3. Fortsätt rebase
git rebase --continue

# Om för komplicerat: avbryt
git rebase --abort
```

---

### Problem: Fel branch checkad ut

**Lösning:**
```bash
# Spara ändringar tillfälligt
git stash

# Byt branch
git checkout <rätt-branch>

# Återställ ändringar
git stash pop
```

---

### Problem: Gjort ändringar på main istället för feature-branch

**Lösning:**
```bash
# 1. Skapa ny branch från nuvarande position
git branch feature/my-feature

# 2. Byt till den nya branchen
git checkout feature/my-feature

# 3. Återställ main till remote version
git checkout main
git reset --hard origin/main
```

---

## JavaScript-problem

### Problem: LocalStorage fungerar inte

**Symptom:**
- Data försvinner vid reload
- Console error: "localStorage is not defined"

**Lösningar:**

**Alternativ 1:** Använd lokal webbserver
```bash
# Python 3
python -m http.server 8000

# Node.js (om http-server installerad)
npx http-server

# VS Code: Install "Live Server" extension
```

**Alternativ 2:** Kontrollera browser settings
- localStorage kan vara blockerad av privacy settings
- Öppna Developer Tools → Application → Local Storage

**Alternativ 3:** Lägg till error handling
```javascript
try {
    localStorage.setItem('test', 'test');
    localStorage.removeItem('test');
} catch (e) {
    console.error('LocalStorage inte tillgängligt:', e);
    // Använd fallback (in-memory storage)
}
```

---

### Problem: Tasks renderas inte i DOM

**Debugging-steg:**
```javascript
// 1. Kontrollera att data finns
console.log('Tasks:', tasks);

// 2. Kontrollera att funktionen körs
console.log('renderTasks called');

// 3. Kontrollera DOM-selektor
const container = document.querySelector('#task-list');
console.log('Container:', container);

// 4. Kontrollera HTML-genereringen
console.log('HTML:', taskHTML);
```

**Vanliga orsaker:**
- Fel CSS-selektor (# vs .)
- Skript körs innan DOM är redo (lägg till DOMContentLoaded)
- Tasks-array är tom eller undefined

---

### Problem: Event listeners fungerar inte på dynamiskt skapade element

**Symptom:**
- Klick på "Delete" eller "Complete" gör ingenting
- Fungerar på initial load men inte efter nya tasks läggs till

**Lösning: Event delegation**
```javascript
// Fel approach (fungerar inte på nya element)
document.querySelectorAll('.delete-btn').forEach(btn => {
    btn.addEventListener('click', deleteTask);
});

// Rätt approach (event delegation)
document.querySelector('#task-list').addEventListener('click', (e) => {
    if (e.target.classList.contains('delete-btn')) {
        const taskId = e.target.dataset.id;
        deleteTask(taskId);
    }
});
```

---

## CSS-problem

### Problem: Media queries fungerar inte

**Kontrollera:**
```html
<!-- Viewport meta tag måste finnas i <head> -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**Syntax:**
```css
/* Mobile first: börja med bas-styling, lägg till breakpoints för större skärmar */
.container {
    width: 100%;
}

/* Tablet */
@media (min-width: 768px) {
    .container {
        width: 80%;
    }
}

/* Desktop */
@media (min-width: 1024px) {
    .container {
        max-width: 1200px;
    }
}
```

---

### Problem: Layout ser trasig ut i vissa browsers

**Lösning: CSS Reset/Normalize**
```css
/* Minimal reset */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Eller använd normalize.css */
```

---

## Samarbetsproblem

### Problem: Osäker kommunikation mellan driver och navigator

**Tips:**
- **Navigator:** Ställ öppna frågor ("Vad händer om vi...?")
- **Driver:** Förklara vad du gör högt ("Nu lägger jag till en event listener för...")
- Pausa regelbundet för diskussion
- Byt roll när energi tryter

---

### Problem: En person dominerar, den andra är passiv

**Lösning:**
- Sätt timer för rollbyten (20 min)
- Navigator har "veto-rätt" att stoppa och diskutera
- Identifiera styrkor och dela upp efter kompetens temporärt

---

### Problem: Oenighet om approach

**Lösning:**
- Testa båda approaches i separata branches
- Använd "spike" (tidsbegränsad investigation)
- Dokumentera pros/cons för varje approach
- Flippa mynt om lika bra lösningar

---

## Allmänna tips

### Debug-workflow
1. **Reproducera problemet** konsekvent
2. **Isolera problemet** (kommentera ut kod steg för steg)
3. **Formulera hypotes** om orsak
4. **Testa hypotes** systematiskt
5. **Dokumentera lösning** för framtiden

### Git best practices
- Commit ofta (varje logisk enhet)
- Pull innan du pushar
- Testa att kod fungerar innan commit
- Skriv beskrivande commit-meddelanden
- Kommunicera innan force-push

### När ni kör fast
1. Ta paus (5-10 min)
2. Förklara problemet högt för varandra
3. Läs dokumentation (git-scm.com, MDN)
4. Kolla `git status` och `git log` för kontext
5. Använd `git reflog` för att hitta "förlorade" commits

---

**Kom ihåg:** Alla stöter på problem! Det viktiga är att lära sig troubleshooting-processen.
