# ⚡ Commands Reference - TurboMaker V2.1.0

Complete reference for all Laravel TurboMaker V2.1.0 commands powered by **Fragment Architecture** and **Laravel ModelSchema**.

## 🧩 Fragment Architecture Commands

### `turbo:fragments {name}`

Generate a complete Laravel module using the revolutionary Fragment Architecture for 95% performance improvement.

**Signature:**
```bash
php artisan turbo:fragments {name} [options]
```

**Arguments:**
- `name` - The name of the module to generate (required)

**V2.1.0 Options:**
- `--only=*` - Generate specific components only (model,migration,factory,seeder,controllers,requests,resources,tests,policies,observers,services,actions,rules)
- `--analyze` - Show performance analysis during generation
- `--export=path` - Export fragments to directory for later injection
- `--no-cache` - Disable fragment caching for this generation
- `--schema=path` - Use specific ModelSchema YAML file
- `--enterprise` - Enable enterprise field types and features

**Performance Example:**
```bash
php artisan turbo:fragments Product --analyze

Generating Product fragments...
✅ Schema parsed: 12ms
✅ Fragments generated: 45ms  
✅ Components injected: 18ms
📊 Total time: 75ms (95% faster than traditional)
```
- `--has-many=*` - Add has-many relationships
- `--has-one=*` - Add has-one relationships
- `--force` - Overwrite existing files

**Examples:**
```bash
# Basic fragment generation
php artisan turbo:fragments Post

# Generate specific components only
php artisan turbo:fragments Product --only=model,migration,factory

# Enterprise components
php artisan turbo:fragments Order --only=observers,services,actions,rules

# With performance analysis
php artisan turbo:fragments User --analyze

# Export fragments for later use
php artisan turbo:fragments Blog --export=storage/fragments/

# Use custom ModelSchema file
php artisan turbo:fragments Product --schema=custom/product.yaml

# Enterprise features enabled
php artisan turbo:fragments Financial --enterprise
```

### `turbo:inject {path} {target}`

Inject previously exported fragments into target directory.

**Signature:**
```bash
php artisan turbo:inject {fragmentPath} {targetPath} [options]
```

**Arguments:**
- `fragmentPath` - Path to exported fragments directory
- `targetPath` - Target directory for injection (app/, database/, etc.)

**Options:**
- `--only=*` - Inject only specific component types
- `--force` - Overwrite existing files
- `--dry-run` - Show what would be injected without doing it

**Examples:**
```bash
# Inject all exported fragments
php artisan turbo:inject storage/fragments/user/ app/

# Inject only models and migrations
php artisan turbo:inject storage/fragments/product/ app/ --only=model,migration

# Dry run to see what would be done
php artisan turbo:inject storage/fragments/order/ app/ --dry-run
```

### `turbo:benchmark`

Performance benchmarking and comparison tools.

**Signature:**
```bash
php artisan turbo:benchmark [options]
```

**Options:**
- `--compare` - Compare V2.0 vs V2.1.0 performance
- `--module=name` - Benchmark specific module generation
- `--iterations=N` - Number of benchmark iterations (default: 10)

**Examples:**
```bash
# Compare performance between versions
php artisan turbo:benchmark --compare

# Benchmark specific module
php artisan turbo:benchmark --module=Product --iterations=20
```
- `--belongs-to=*` - Add belongs-to relationships
- `--has-many=*` - Add has-many relationships
- `--has-one=*` - Add has-one relationships
- `--force` - Overwrite existing files

**Generated Files:**
- Model
- Migration
- API Controller
- API Resource
- Form Requests (Store/Update)
- Tests (if requested)

**Examples:**
```bash
# Basic API module
php artisan turbo:api Product

# API module with relationships
php artisan turbo:api Order --belongs-to=User --has-many=OrderItem

# API module with all features
php artisan turbo:api Invoice --factory --seeder --tests --actions --services
```

### `turbo:view {name}`

Generate only the views for a Laravel module.

**Signature:**
```bash
php artisan turbo:view {name} [options]
```

**Arguments:**
- `name` - The name of the module to generate views for (required)

**Options:**
- `--relationships=` - Define relationships (format: "user:belongsTo,posts:hasMany")
- `--force` - Overwrite existing files

**Generated Files:**
- `resources/views/{name}/index.blade.php`
- `resources/views/{name}/create.blade.php`
- `resources/views/{name}/edit.blade.php`
- `resources/views/{name}/show.blade.php`

**Examples:**
```bash
# Generate views for existing model
php artisan turbo:view Product

# Generate views with relationship context
php artisan turbo:view Post --relationships="user:belongsTo,comments:hasMany"
```

### `turbo:test {name}`

Generate Pest tests for an existing Laravel module.

**Signature:**
```bash
php artisan turbo:test {name} [options]
```

**Arguments:**
- `name` - The name of the module to generate tests for (required)

**Options:**
- `--relationships=` - Define relationships (format: "user:belongsTo,posts:hasMany")
- `--unit` - Generate only unit tests
- `--feature` - Generate only feature tests
- `--belongs-to=*` - Add belongs-to relationships for test context
- `--has-many=*` - Add has-many relationships for test context
- `--has-one=*` - Add has-one relationships for test context
- `--force` - Overwrite existing files

**Generated Files:**
- `tests/Feature/{Name}Test.php` (unless --unit only)
- `tests/Unit/{Name}Test.php` (unless --feature only)

**Examples:**
```bash
# Generate all tests
php artisan turbo:test Product

# Generate only feature tests
php artisan turbo:test Order --feature

# Generate only unit tests
php artisan turbo:test Invoice --unit

# Generate tests with relationship context
php artisan turbo:test Post --belongs-to=User --has-many=Comment
```

## 📋 Schema Commands

### `turbo:schema create {name}`

Create a new schema file with optional template.

**Signature:**
```bash
php artisan turbo:schema create {name} [options]
```

**Arguments:**
- `name` - The name of the schema to create (required)

**Options:**
- `--template=` - Use a predefined template (blog, ecommerce, user)
- `--force` - Overwrite existing schema file

**Generated Files:**
- `resources/schemas/{name}.schema.yml`

**Examples:**
```bash
# Create basic schema
php artisan turbo:schema create Product

# Create with blog template
php artisan turbo:schema create Post --template=blog

# Create with e-commerce template
php artisan turbo:schema create Product --template=ecommerce

# Overwrite existing schema
php artisan turbo:schema create User --force
```

### `turbo:schema validate {name?}`

Validate schema files for syntax and structure errors.

**Signature:**
```bash
php artisan turbo:schema validate [name] [options]
```

**Arguments:**
- `name` - The name of the schema to validate (optional)

**Options:**
- `--all` - Validate all schema files
- `--verbose` - Show detailed validation information

**Examples:**
```bash
# Validate specific schema
php artisan turbo:schema validate Product

# Validate all schemas
php artisan turbo:schema validate --all

# Detailed validation output
php artisan turbo:schema validate Product --verbose
```

### `turbo:schema list`

List all available schema files with basic information.

**Signature:**
```bash
php artisan turbo:schema list [options]
```

**Options:**
- `--verbose` - Show detailed schema information

**Examples:**
```bash
# List all schemas
php artisan turbo:schema list

# Detailed schema list
php artisan turbo:schema list --verbose
```

### `turbo:schema show {name}`

Show detailed information about a specific schema.

**Signature:**
```bash
php artisan turbo:schema show {name} [options]
```

**Arguments:**
- `name` - The name of the schema to show (required)

**Options:**
- `--fields` - Show only field definitions
- `--relationships` - Show only relationships
- `--json` - Output in JSON format

**Examples:**
```bash
# Show complete schema
php artisan turbo:schema show Product

# Show only fields
php artisan turbo:schema show Product --fields

# Show only relationships
php artisan turbo:schema show Product --relationships

# JSON output
php artisan turbo:schema show Product --json
```

### `turbo:schema clear-cache`

Clear the schema cache for better performance.

**Signature:**
```bash
php artisan turbo:schema clear-cache
```

**Examples:**
```bash
# Clear schema cache
php artisan turbo:schema clear-cache
```

### `turbo:from-schema {name}`

Generate complete Laravel module from schema file.

**Signature:**
```bash
php artisan turbo:from-schema {name} [options]
```

**Arguments:**
- `name` - The name of the schema file to use (required)

**Options:**
- `--api` - Generate API resources only
- `--views` - Generate views
- `--policies` - Generate policies
- `--factory` - Generate model factory
- `--seeder` - Generate database seeder
- `--tests` - Generate Pest tests
- `--actions` - Generate action classes
- `--services` - Generate service classes
- `--rules` - Generate validation rules
- `--observers` - Generate model observers
- `--force` - Overwrite existing files

**Examples:**
```bash
# Generate from schema
php artisan turbo:from-schema Product

# Generate API only from schema
php artisan turbo:from-schema Product --api

# Generate complete module from schema
php artisan turbo:from-schema Product --views --tests --factory --seeder

# Force regeneration from schema
php artisan turbo:from-schema Product --force
```

## ⚙️ Options Reference

### 📦 Component Options

| Option | Description | Affects |
|--------|-------------|---------|
| `--api` | Generate API-only (no views) | Controllers, routes |
| `--views` | Include view generation | Blade templates |
| `--policies` | Generate authorization policies | Policy classes |
| `--factory` | Generate model factories | Database factories |
| `--seeder` | Generate database seeders | Database seeders |
| `--tests` | Generate Pest tests | Feature & unit tests |
| `--actions` | Generate action classes | Action pattern classes |
| `--services` | Generate service classes | Service layer classes |
| `--rules` | Generate validation rules | Custom validation rules |
| `--observers` | Generate model observers | Model event observers |

### 🔗 Relationship Options

| Option | Description | Example |
|--------|-------------|---------|
| `--belongs-to=Model` | Add belongsTo relationship | `--belongs-to=User` |
| `--has-many=Model` | Add hasMany relationship | `--has-many=Comment` |
| `--has-one=Model` | Add hasOne relationship | `--has-one=Profile` |
| `--relationships=` | Define multiple relationships | `--relationships="user:belongsTo,posts:hasMany"` |

### 🔧 Utility Options

| Option | Description |
|--------|-------------|
| `--force` | Overwrite existing files without confirmation |

## 📊 File Generation Matrix

This table shows which files are generated by each command and option combination:

| Component | `turbo:make` | `turbo:api` | `turbo:view` | `turbo:test` |
|-----------|--------------|-------------|--------------|--------------|
| Model | ✅ | ✅ | ❌ | ❌ |
| Migration | ✅ | ✅ | ❌ | ❌ |
| Web Controller | ✅ | ❌ | ❌ | ❌ |
| API Controller | ✅ | ✅ | ❌ | ❌ |
| Form Requests | ✅ | ✅ | ❌ | ❌ |
| API Resource | ✅ | ✅ | ❌ | ❌ |
| Views | ✅ (unless --api) | ❌ | ✅ | ❌ |
| Routes | ✅ | ✅ | ❌ | ❌ |
| Tests | ✅ (with --tests) | ✅ (with --tests) | ❌ | ✅ |
| Factory | ✅ (with --factory) | ✅ (with --factory) | ❌ | ❌ |
| Seeder | ✅ (with --seeder) | ✅ (with --seeder) | ❌ | ❌ |
| Policy | ✅ (with --policies) | ✅ (with --policies) | ❌ | ❌ |
| Actions | ✅ (with --actions) | ✅ (with --actions) | ❌ | ❌ |
| Services | ✅ (with --services) | ✅ (with --services) | ❌ | ❌ |
| Rules | ✅ (with --rules) | ✅ (with --rules) | ❌ | ❌ |
| Observers | ✅ (with --observers) | ✅ (with --observers) | ❌ | ❌ |

## 🚀 Common Patterns

### 🏗️ Full-Stack Development
```bash
# Complete CRUD with all features
php artisan turbo:make Product --policies --factory --seeder --tests --actions --services --rules
```

### 🌐 API Development
```bash
# API-first with testing
php artisan turbo:api Order --tests --factory --seeder --policies
```

### ⚡ Rapid Prototyping
```bash
# Quick model with basic features
php artisan turbo:make Post --factory --seeder
```

### 🧪 Testing Existing Code
```bash
# Add comprehensive tests to existing models
php artisan turbo:test User --belongs-to=Role --has-many=Post
```

### 🔄 Adding Views to API
```bash
# First create API
php artisan turbo:api Product

# Then add views
php artisan turbo:view Product
```

## 📋 Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | Invalid arguments |

## 💡 Tips

1. **Use `--force` carefully** - It overwrites existing files without backup
2. **Combine options** - Most options work together for comprehensive scaffolding
3. **Start with API** - Use `turbo:api` first, then add views if needed
4. **Test early** - Always include `--tests` for quality code
5. **Relationships matter** - Define them early for better code generation

---

**Laravel TurboMaker** - Commands Reference

[🏠 Home](Home) | [📖 Getting Started](Getting-Started) | [🔗 Relationships](Relationships) | [📋 Schema System](Schema-System) | [⚙️ Configuration](Configuration)
