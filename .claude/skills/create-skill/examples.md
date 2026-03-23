# Exemple de skills create

## Exemplu 1 — Skill simplu pentru raport UPU

**Invocare:** `/create-skill torace-upu`

**Rezultat creat:**
```
.claude/skills/torace-upu/
├── SKILL.md
└── template.md
```

**SKILL.md rezultat:**
```yaml
---
name: torace-upu
description: Generează raport CT torace pentru UPU. Folosește când Mihaela dictează un CT torace de urgență.
argument-hint: [observatii-dictate]
disable-model-invocation: true
allowed-tools: Read, Write, Edit
---
```

---

## Exemplu 2 — Skill complex pentru oncologie comparativ

**Invocare:** `/create-skill oncologie-comparativ privat`

**Diferențe față de skill simplu:**
- `context: fork` — rulează izolat
- `effort: high` — mai multă gândire
- template.md include secțiune comparativă cu examinarea anterioară

---

## Cum invoci un skill creat

După creare, Mihaela dictează:
```
/torace-upu Opacitate de condensare în lobul inferior drept, 3 cm, cu bronhogramă aeriană. Pleurezie minimă ipsilateral.
```

Claude dezvoltă, formatează și livrează raportul complet.
