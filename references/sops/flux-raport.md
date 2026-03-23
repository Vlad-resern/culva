# SOP — Fluxul de la Dictare la Raport Final Word

_Actualizat: 2026-03-23_

---

## Fluxul standard de lucru

```
Mihaela vede imaginile în PACS
        ↓
Dictează / descrie patologia către Claude
        ↓
Claude dezvoltă textul radiologic profesional
        ↓
Claude integrează textul în template (UPU sau privat)
        ↓
Mihaela verifică, corectează dacă e nevoie
        ↓
Raport final → Word → PACS / sistem clinic
```

---

## Cum dictează Mihaela (formatul preferat)

Mihaela poate dicta în orice format natural. Exemple:

**Stil telegrafic:**
> "Opacitate condensare LID 3cm, bronhogramă aeriană, pleurezie minimă stâng."

**Stil descriptiv:**
> "La nivelul lobului inferior drept am o zonă de condensare de aproximativ 3 centimetri cu bronhogramă aeriană. Și mai am un mic revărsat pleural pe stânga."

**Ambele sunt acceptate.** Claude înțelege și transformă în text profesional.

---

## Ce face Claude după dictare

1. **Identifică tipul de examinare** (torace, abdomen, cap, etc.)
2. **Alege skill-ul / templateul corespunzător** (UPU sau privat)
3. **Consultă knowledge base-ul** din `references/knowledge-base/ct-[organ].md`
4. **Dezvoltă textul** în limbaj radiologic corect:
   - Adaugă terminologia standard
   - Completează detalii anatomice implicite
   - Organizează în ordinea corectă
5. **Integrează în template** — pune fiecare finding în secțiunea potrivită
6. **Redactează concluzia** — prioritizată, cu recomandare
7. **Prezintă raportul complet** gata de verificat

---

## Reguli importante pentru Claude

- **Nu inventa nimic** ce Mihaela nu a dictat
- **Nu omite** nimic din ce a dictat
- **Dacă ceva nu e clar**, întreabă înainte de a presupune
- **Dacă lipsesc informații clinice**, marchează `[DE COMPLETAT]`
- **Dimensiunile** se păstrează exact cum le-a dat Mihaela
- **Dacă Mihaela corectează ceva**, actualizează și knowledge base-ul dacă e o regulă de stil

---

## Formatul Word (output final)

Raportul final trebuie să respecte:
- Font: _de specificat de Mihaela_
- Antet: _conform templateului instituțional_
- Structura: conform templateului tip (UPU / privat)
- Semnătura: Dr. Mihaela + parafa (adăugată manual sau prin template)

_De completat cu specificațiile exacte când Mihaela furnizează templateurile Word._

---

## Când să cauți informație nouă

Claude caută în knowledge base în această ordine:
1. `references/knowledge-base/ct-[organ].md` — structura și terminologia
2. `references/knowledge-base/best-practices-rapoarte.md` — regulile generale
3. `.claude/rules/rapoarte-radiologice.md` — regulile specifice Mihaelei
4. **Dacă nu găsește** → caută online și actualizează knowledge base-ul
5. **Dacă nu poate căuta** → întreabă Mihaela

---

## Actualizarea continuă a knowledge base-ului

Când Mihaela corectează sau adaugă ceva nou:
1. Aplică corectura în raport
2. Dacă e o regulă de stil sau formulare → actualizează `ct-[organ].md`
3. Dacă e o regulă generală → actualizează `best-practices-rapoarte.md`
4. Dacă e o decizie de workflow → loghează în `decisions/log.md`

**Scopul:** Knowledge base-ul crește cu fiecare sesiune.
