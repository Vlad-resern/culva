---
name: create-skill
description: Creează un skill nou pentru un tip de raport radiologic sau un flux de lucru recurent. Folosește când Mihaela introduce o patologie nouă, un organ nou, sau un workflow care se repetă.
argument-hint: [nume-skill] [tip: upu|privat|ambele]
disable-model-invocation: true
allowed-tools: Read, Write, Edit, Glob
---

# Skill: create-skill

Ești responsabil să construiești un skill nou în proiectul EA al Mihaelei.
Argumentele primite: $ARGUMENTS

## Ce trebuie să faci

### Pasul 1 — Înțelege ce skill se creează
Dacă $ARGUMENTS este gol sau neclar, întreabă Mihaela:
- Cum se va numi skill-ul? (ex: `torace-upu`, `abdomen-privat`, `oncologie-comparativ`)
- Este pentru UPU, privat, sau ambele?
- Are deja un template? Dacă da, cere-l.
- Care sunt câmpurile fixe din raport (antet, concluzie, secțiuni standard)?
- Ce dictează ea de obicei pentru acest tip de examinare?

### Pasul 2 — Creează structura folderului
Calea corectă pentru skills de proiect: `.claude/skills/<nume-skill>/`

```
.claude/skills/<nume-skill>/
├── SKILL.md          # Instrucțiunile principale (OBLIGATORIU)
├── template.md       # Templateul raportului pentru acest tip
└── examples.md       # Exemple de rapoarte finalizate (opțional, adăugat ulterior)
```

### Pasul 3 — Creează SKILL.md
Folosește structura de mai jos. Adaptează fiecare câmp la contextul specific.

```markdown
---
name: <nume-skill>
description: <Ce face skill-ul și când îl folosești. Ex: "Generează raport CT torace pentru UPU. Folosește când Mihaela dictează un CT torace de urgență.">
argument-hint: [observatii-dictate]
disable-model-invocation: true
allowed-tools: Read, Write, Edit
---

# Raport CT <Organ/Tip> — <UPU sau Privat>

Mihaela dictează observațiile. Tu le dezvolți profesional și le integrezi în template.

## Instrucțiuni de lucru

1. Citește templateul din [template.md](template.md)
2. Primești de la Mihaela: $ARGUMENTS (observații dictate)
3. Dezvoltă fiecare observație în limbaj radiologic profesional
4. Integrează textul în secțiunile corecte ale templateului
5. Prezintă raportul complet, gata de copiat

## Reguli de redactare
- Nu inventa nimic ce nu a fost dictat
- Descrie patologia precis, complet, în ordinea clinică
- Folosește terminologia radiologică standard
- Concluziile la final, după descrierea completă
- Stil <concis și direct / detaliat și complet> (alege în funcție de context: UPU = concis, Privat = detaliat)

## Structura raportului
Vezi [template.md](template.md) pentru structura exactă.
```

### Pasul 4 — Creează template.md
Acest fișier conține structura fixă a raportului. Dacă Mihaela a furnizat templateul, folosește-l exact.
Dacă nu, creează un schelet de bază și marchează cu `<!-- DE COMPLETAT -->` secțiunile necunoscute.

Structură tipică pentru un raport CT:

```markdown
# Raport CT <Organ> — <UPU/Privat>

**Data:**
**Pacient:**
**Indicație:**

## Tehnică
<!-- Descrierea tehnicii de examinare -->

## Descriere
### <Secțiune anatomică 1>
<!-- Findings dictate și dezvoltate -->

### <Secțiune anatomică 2>
<!-- Findings dictate și dezvoltate -->

## Concluzie
<!-- Concluzia radiologică -->

**Semnătură:** Dr. Mihaela
```

### Pasul 5 — Actualizează backlogul din CLAUDE.md
După ce skill-ul este creat, șterge-l din lista "Skills de construit" din CLAUDE.md
și adaugă-l în lista skills-urilor active dacă e necesar.

### Pasul 6 — Confirmă și raportează
Afișează:
1. Structura de foldere creată
2. Conținutul SKILL.md și template.md
3. Instrucțiunile de invocare: `/nume-skill <observatii dictate>`

---

## Referință rapidă: frontmatter skills

| Câmp | Când îl folosești |
|------|------------------|
| `disable-model-invocation: true` | Skills pe care le invoci tu manual (toate rapoartele) |
| `user-invocable: false` | Skills de background, invocate automat de Claude |
| `context: fork` | Skills complexe care rulează izolat (ex: oncologie comparativ) |
| `allowed-tools` | Limitează ce instrumente poate folosi Claude |
| `argument-hint` | Textul afișat la autocomplete când scrii `/skill-name` |
| `effort: high` | Pentru rapoarte complexe care necesită mai multă gândire |

## Tipare de skills în proiectul Mihaelei

| Tip skill | Exemplu nume | Context | Notă |
|-----------|-------------|---------|------|
| Raport UPU | `torace-upu` | inline | Concis, rapid |
| Raport privat | `torace-privat` | inline | Detaliat |
| Oncologie comparativ | `oncologie-comparativ` | `context: fork` | Complex, izolat |
| Workflow meta | `create-skill` | inline | Skill de creare skills |
