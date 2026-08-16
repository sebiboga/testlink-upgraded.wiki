# Inventory Management - Test Data Management 📦

## Ce este Inventory?

**Inventory** este sistemul de gestiune al **datelor de test** pe care le folosești la execuție.

```
Inventory = Repository de Test Data

Exemple:
├─ Test Accounts (user@test.com / pass123)
├─ Test Credit Cards (4111-1111-1111-1111)
├─ Test Data Sets (customers, products, orders)
├─ Test Environments (URLs, API endpoints)
├─ Test Credentials (admin/admin)
└─ Sample Files (PDFs, CSVs pentru upload)
```

## De ce E Important Inventory?

```
Fără Inventory:
├─ Testerii creează ad-hoc test data
├─ Inconsistență între teste
├─ Forget ce accounts au fost folosite
├─ Data corruption risk
└─ Duplicate/conflicting test data

Cu Inventory:
├─ Centralized test data management
├─ Consistent across all testers
├─ Reusable data sets
├─ Clean, organized, documented
└─ Easy to refresh between test runs
```

## Tipuri de Test Data în Inventory

### 1. Test Accounts

```
Test Account: Banking App

Username: testuser@example.com
Password: SecureTest123!
Account Type: Checking
Balance: $10,000
Status: Active
Notes: "Use for login, transfers, payments tests"
```

### 2. API Test Credentials

```
API Endpoint: https://api.banking.app
API Key: test_key_abc123def456
API Secret: test_secret_xyz789
Rate Limit: 1000 requests/hour
Sandbox Mode: Yes
Notes: "For integration testing"
```

### 3. Test Data Sets

```
Dataset: Customer Data

Customers:
├─ ID: CUST-001
│  ├─ Name: John Doe
│  ├─ Email: john@test.com
│  └─ Address: 123 Main St
│
├─ ID: CUST-002
│  ├─ Name: Jane Smith
│  ├─ Email: jane@test.com
│  └─ Address: 456 Oak Ave
│
└─ ID: CUST-003
   ├─ Name: Bob Wilson
   ├─ Email: bob@test.com
   └─ Address: 789 Pine Rd
```

### 4. Test Files

```
Test Files for Upload:

PDF Files:
├─ invoice_sample.pdf (500KB)
├─ contract_sample.pdf (1MB)
└─ report_sample.pdf (2MB)

CSV Files:
├─ customers_import.csv (100 rows)
├─ products_import.csv (500 rows)
└─ transactions_import.csv (1000 rows)

Images:
├─ logo_test.png (100x100)
├─ banner_test.jpg (1920x1080)
└─ avatar_test.gif (200x200)
```

## Creare Inventory Item

**Cine poate:** Administrator, Project Manager

### Pași:

1. Mergi la **Proiect → Inventory**
2. Apasă **Adaugă Nou**
3. Selectează tip:
   - Test Account
   - API Credentials
   - Test Data Set
   - Test File
   - Other

4. Completează detalii:

| Camp | Descriere |
|------|-----------|
| **Nume** | Identificator clar |
| **Tip** | Account, API, Data, File |
| **Descriere** | Context și folosire |
| **Valoare** | Data actual (account, password, etc) |
| **Status** | Active / Inactive |
| **Notes** | Observații, precauții |

5. Apasă **Salvează**

### Exemplu: Creare Test Account

```
Nume: BankingApp_TestUser_001
Tip: Test Account
Descriere: Basic user for login and transfer tests
Status: Active

Details:
├─ Username: testuser.001@banking.app
├─ Password: SecurePass123!
├─ Account Balance: $5,000
├─ Account Type: Checking
├─ Permissions: Standard User
└─ Notes: "Created 2024-02-10. Do not modify."
```

## Organizare Inventory

Structura logică:

```
Inventory/

Banking App:
├─ Accounts
│  ├─ Admin Account
│  ├─ Regular User Account
│  └─ Limited User Account
│
├─ API Credentials
│  ├─ Production (disabled)
│  ├─ Staging
│  └─ Development
│
└─ Test Data
   ├─ Customers (100)
   ├─ Products (50)
   └─ Transactions (1000)

E-Commerce:
├─ Accounts
│  ├─ Buyer Accounts (10)
│  └─ Seller Accounts (5)
│
├─ Test Data
│  ├─ Products (500)
│  ├─ Categories (20)
│  └─ Orders (100)
│
└─ Test Files
   ├─ Product Images
   └─ Import CSVs
```

## Refresh Test Data

Periodically, trebuie să refreshezi data (reset):

```
Inventory Refresh Procedure:

1. BACKUP current data
2. DELETE used/corrupted data
3. RECREATE fresh test accounts
4. VERIFY all data is valid
5. DOCUMENT changes

Schedule:
├─ Monthly: Full refresh
├─ Weekly: Account reset
├─ Daily: Cleanup after test runs
```

## Version Control

Track changes pe Inventory:

```
Inventory Item: TestUser_001

Version 1 (2024-01-10):
├─ Created
├─ Username: testuser001@test.com
└─ Balance: $10,000

Version 2 (2024-01-20):
├─ Updated password
├─ Password: NewSecure123!
└─ Balance: $10,000 (reset)

Version 3 (2024-02-05):
├─ Updated balance
└─ Balance: $15,000 (new test data)

Current: Version 3
```

## Access Control

Chi poate accesa care test data?

```
Inventory Item: AdminCredentials

Access:
├─ Admin: Read/Write
├─ Manager: Read/Write
├─ Tester: Read Only
└─ Guest: No Access

Sensitive Data:
├─ Password: Encrypted
├─ API Key: Masked display
└─ Secret: Hidden
```

## Security Best Practices

✅ **DO:**
- **Encrypt** sensitive data (passwords, keys)
- **Mask** display (show only last 4 digits)
- **Version** track all changes
- **Rotate** test credentials regularly
- **Audit** who accessed what
- **Isolate** test data from production

❌ **DON'T:**
- Nu folosi production data în inventory
- Nu share passwords în plain text
- Nu lăsa credentials în files
- Nu hardcode data în tests
- Nu uita să refresh între runs

## Backup & Disaster Recovery

```
Inventory Backup Schedule:

Daily:
├─ Backup all test data
├─ Time: 2 AM
└─ Retention: 7 days

Weekly:
├─ Full backup
├─ Time: Sunday midnight
└─ Retention: 4 weeks

Monthly:
├─ Archive backup
├─ Time: 1st of month
└─ Retention: 12 months

Recovery:
├─ Time to restore: < 1 hour
├─ RTO: < 2 hours (Recovery Time Objective)
└─ RPO: < 1 day (Recovery Point Objective)
```

---

**Inventory: ESSENTIAL pentru consistent test data! 🎯**
