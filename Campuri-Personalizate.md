# Câmpuri Personalizate - Metadate Flexibile 📝

## Ce sunt Câmpuri Personalizate?

**Câmpurile Personalizate** permit adăugarea de metadate custom la diverse entități:

```
Standard Fields (Built-in):
├─ Test Case ID
├─ Titlu
├─ Descriere
├─ Priority
├─ Type
└─ Status

Custom Fields (Configurabile):
├─ Browser Type (pentru ce browser?)
├─ Environment (Dev/Stage/Prod?)
├─ Automation Status (Manual/Automated/Partial?)
├─ Risk Level (Low/Medium/High?)
├─ Expected Duration (ore?)
└─ Custom Value (ce vrei tu)
```

## Tipuri de Câmpuri Personalizate

| Tip | Exemplu | Valori |
|-----|---------|--------|
| **Text** | Browser Type | "Chrome", "Firefox", etc |
| **Number** | Duration Minutes | 10, 15, 30 |
| **Date** | Test Date | 2024-02-10 |
| **Dropdown** | Environment | Dev, Stage, Prod |
| **Checkbox** | Is Automated | Yes/No |
| **Text Area** | Custom Notes | Multi-line text |
| **Custom Type** | Priority Level | (defined) |

## Creare Câmp Personalizat

**Cine poate:** Administrator

### Pași:

1. Mergi la **Administrare → Câmpuri Personalizate**
2. Apasă **Adaugă Câmp Nou**
3. Completează:

| Camp | Descriere |
|------|-----------|
| **Nume Câmp** | browser_type |
| **Label** | Browser Type |
| **Descriere** | Which browser for testing |
| **Tip** | Dropdown / Text / Number |
| **Obligatoriu** | Yes / No |
| **Valori** | Chrome, Firefox, Safari, Edge |

4. Apasă **Salvează**

### Exemplu Complet:

```
Nume: automation_status
Label: Automation Status
Descriere: Is this test automated or manual?
Tip: Dropdown
Obligatoriu: Yes
Valori:
├─ Manual (human only)
├─ Automated (fully automated)
├─ Partial (some steps auto)
└─ Not Applicable
```

## Utilizare Câmpuri Personalizate

### În Test Cases:

```
Test Case: TC-050 (Transfer Bani)

Custom Fields:
├─ Browser Type: Chrome, Firefox, Safari
├─ Environment: Stage
├─ Automation Status: Partial
├─ Risk Level: High
├─ Duration Minutes: 15
└─ Notes: "Needs OTP verification"
```

### În Test Plans:

```
Plan: v1.5 Testing

Adaugă Câmp: Priority_For_Plan
Valori:
├─ Must Test (10 cases)
├─ Should Test (20 cases)
├─ Nice To Test (5 cases)
└─ Can Skip (15 cases)
```

### În Requirements:

```
Requirement: REQ-201

Custom Fields:
├─ Epic: Payments
├─ Status: Approved
├─ Effort Hours: 20
└─ Stakeholder: Finance Team
```

## Filtrare cu Câmpuri Personalizate

Poți filtra pe custom fields:

```
Test Cases Filter:
├─ Automation Status = Automated
├─ Browser Type = Mobile
├─ Risk Level = Critical
└─ [Search]

Rezultat: Automated mobile critical tests
```

## Rapoarte cu Câmpuri Personalizate

Generează rapoarte pe custom fields:

```
Report: Test Cases by Automation Status

Manual: 50 (20%)
├─ Duration: 500 minutes
├─ Effort: High

Automated: 180 (72%)
├─ Duration: 100 minutes
├─ Effort: Low

Partial: 20 (8%)
├─ Duration: 150 minutes
└─ Effort: Medium
```

## Custom Fields per Entity

Poți defini diferite campos pentru diferite entități:

```
For Test Cases:
├─ Browser Type
├─ Automation Status
├─ Environment
└─ Duration

For Requirements:
├─ Epic
├─ Effort Hours
├─ Risk Level
└─ Stakeholder

For Test Plans:
├─ Test Phase
├─ Testing Type
├─ Priority
└─ Coverage Level
```

## Mandatory vs Optional

```
Mandatory Custom Fields:
- Must completează înainte de salvare
- Exemplu: "Browser Type" (always needed)

Optional Custom Fields:
- Poți lăsa gol
- Exemplu: "Notes" (nice to have)
```

## Dynamic Custom Fields

Unele câmpuri se pot condiționat:

```
If Type = "Integration Test"
  Then Show: "API Endpoint" field
  
If Environment = "Production"
  Then Show: "Approval Required" field

If Automation Status = "Manual"
  Then Hide: "Automation Framework" field
```

## Custom Field Values Management

Gestionează valori disponibile:

```
Custom Field: Browser Type
Valori Actuală:
├─ Chrome
├─ Firefox
├─ Safari
└─ Edge

Adaugă: IE 11 (legacy support)
Modifică: "Safari" → "Safari (all versions)"
Șterge: "Opera" (deprecated)
```

## Best Practices

✅ **DO:**
- **Meaningful fields:** Clear purpose
- **Limited options:** Dropdown cu 3-7 valori
- **Consistent naming:** kebab-case
- **Document:** Ce înseamnă?
- **Review:** Audit periodic

❌ **DON'T:**
- Nu crezi 20+ câmpuri (clutter)
- Nu folosi pentru alte uses (use tags)
- Nu ștergi în folosință
- Nu schimba tip (text → number)

## Migration: Adaugă Câmp Existent

Dacă adaugi câmp nou pe proiect cu 1000 test cases:

```
Before: 1000 cases fără "Browser Type"

Action: Adaugă custom field "Browser Type"

After: 1000 cases cu "Browser Type" (empty)

Next: Populeaza toate valorile (bulk update)
```

## Bulk Update Custom Fields

Actualizează rapid:

```
Select: 50 test cases
Custom Field: Automation Status
New Value: Automated
[Apply to All 50]

Rezultat: 50 cases updated instantly
```

---

**Custom Fields: Extensibility fără complexitate! 🎯**
