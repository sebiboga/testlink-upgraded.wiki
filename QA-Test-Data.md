# QA Test Data & Sample Datasets

Comprehensive test datasets for development, testing, demonstrations, and training.

## Available Datasets

### Enterprise Crew Project
**File:** `enterprise_crew.sql`
- 3 test projects
- 8 users with different roles
- Complex test hierarchies
- 20+ test cases with steps
- Multiple builds and platforms
- Test execution history
- **Size:** ~500KB

**Best for:**
- Enterprise feature testing
- Multi-project scenarios
- User role testing
- Complex workflow validation

### Formula One Project (Recommended)
**Files:** 
- `formula_one.sql` - Standard format
- `formula_one_mysql.sql` - MySQL optimized

- Complete Formula One testing project
- 5 test suites with 50+ test cases
- Multiple test plans with execution data
- Platform configurations (Windows, Linux, macOS, Browsers)
- Custom fields and keywords
- Bug associations and traceability
- **Size:** ~2MB

**Best for:**
- Comprehensive demonstrations
- Full feature testing
- Performance/load testing
- Training and onboarding

### Simple Projects

#### With Platforms
- 1 project, 2 suites, 10 test cases
- 3 platforms (Windows, Linux, macOS)
- Basic execution results
- **Size:** ~100KB

#### Without Platforms
- 1 project, 1 suite, 5 test cases
- Minimal configuration
- Simplest setup
- **Size:** ~50KB

**Best for:** Quick setup, learning, minimal testing

## XML Test Data Examples

| File | Content | Use Case |
|------|---------|----------|
| `t1_empty_suites.xml` | Suites with no cases | Suite import testing |
| `t2_suites_tcase_no_steps.xml` | Cases with no steps | Test case structure |
| `testproject-2ts-16tc.xml` | 2 suites, 16 cases | Medium complexity |
| `testproject-35-testcases.xml` | 35 test cases | Large dataset import |

## Quick Start

### SQL Import (Fastest)

```bash
# 1. Create database
mysql -u root -p -e "CREATE DATABASE testlink;"

# 2. Load schema
mysql -u root -p testlink < install/sql/mysql/testlink_create_tables.sql

# 3. Load default data
mysql -u root -p testlink < install/sql/mysql/testlink_create_default_data.sql

# 4. Load QA dataset
mysql -u root -p testlink < docs/qa_data/formula_one_mysql.sql

# 5. Access TestLink
# http://localhost/testlink
# Login: admin / admin
```

### Docker Compose

```yaml
services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: testlink
    volumes:
      - ./install/sql/mysql/testlink_create_tables.sql:/docker-entrypoint-initdb.d/01-schema.sql
      - ./install/sql/mysql/testlink_create_default_data.sql:/docker-entrypoint-initdb.d/02-default.sql
      - ./docs/qa_data/formula_one_mysql.sql:/docker-entrypoint-initdb.d/03-data.sql
    ports:
      - "3306:3306"
```

### XML Import

1. Navigate: Project → Test Specification → Import
2. Select: `testproject-35-testcases.xml`
3. Configure: Field mapping
4. Execute: Import

## Default Credentials

- **Admin:** admin / admin
- **Manager:** manager / manager
- **Tester:** tester1 / tester1, tester2 / tester2
- **Senior:** senior / senior
- **Designer:** designer / designer

## Dataset Comparison

| Feature | Enterprise | Formula One | Simple+ | Simple |
|---------|-----------|------------|---------|--------|
| Projects | 3 | 1 | 1 | 1 |
| Test Cases | 20+ | 50+ | 10 | 5 |
| Users | 8 | 5 | 3 | 2 |
| Setup Time | 5 min | 5 min | 2 min | 1 min |
| Complexity | High | Very High | Medium | Low |

## Use Cases

### Development
**→ Use:** Formula One Dataset
- Complete feature coverage
- Realistic complexity
- All features present

### Training
**→ Use:** Simple with Platforms
- Easy to understand
- Quick setup
- Main features included

### Enterprise Demo
**→ Use:** Enterprise Crew Dataset
- Multiple projects
- Complex hierarchies
- Team collaboration

### Import Testing
**→ Use:** XML Examples
- Various complexity levels
- Format validation
- Error scenario testing

## Performance Data

### Import Time
- Simple: 30 seconds
- Enterprise: 2-3 minutes
- Formula One: 3-5 minutes

### Database Size
- Simple: ~20MB
- Enterprise: ~100MB
- Formula One: ~150MB

## Verification

### Count Records
```sql
SELECT 'Projects', COUNT(*) FROM testprojects
UNION
SELECT 'Test Cases', COUNT(*) FROM testcases
UNION
SELECT 'Executions', COUNT(*) FROM executions
UNION
SELECT 'Users', COUNT(*) FROM users;
```

### List Projects
```sql
SELECT id, name, prefix FROM testprojects;
```

### Check Executions
```sql
SELECT COUNT(*) as execution_count FROM executions;
```

## Related Documentation

- [[Sample-Database]] - Basic sample database
- [[File-Import-Export]] - Import/export guide
- [[Developer-Guide]] - Development reference
- [[API-Documentation]] - API guide

---

**Version:** TestLink 1.9.20  
**Last Updated:** August 2026
