# ⚡ Commands Reference - TurboMaker V2.1.0

Complete reference for all Laravel TurboMaker V2.1.0 commands with **ModelSchema integration** and **65+ field types**.

## 🎯 Core Commands

### `turbo:make {name}`

Generate a complete Laravel module with all components using ModelSchema Enterprise features.

**Signature:**
```bash
php artisan turbo:make {name} [options]
```

**Arguments:**
- `name` - The name of the module to generate (required)

**V2.1.0 Options:**
- `--schema=path|name|inline` - Schema file path, name, or inline YAML definition
- `--fields="name:string,email:email"` - Quick field definition with modifiers
- `--api` - Generate API resources only (no views)
- `--views` - Generate views (default: true unless --api)
- `--form` - Generate a Blade form partial built from the schema fields (see [Form Generation](#form-generation))
- `--tests` - Generate Pest tests
- `--factory` - Generate model factory
- `--seeder` - Generate database seeder
- `--policies` - Generate policies for authorization
- `--actions` - Generate action classes (business logic)
- `--services` - Generate service classes (business layer)
- `--rules` - Generate custom validation rules
- `--observers` - Generate model observers (event handlers)
- `--belongs-to=Model` - Add belongs-to relationships (multiple)
- `--has-many=Model` - Add has-many relationships (multiple)
- `--has-one=Model` - Add has-one relationships (multiple)
- `--optimize` - Enable ModelSchema optimization (lazy loading, streaming)
- `--fragments` - Use fragment-based generation for performance
- `--force` - Overwrite existing files
- `--dry-run` - List the files that would be created or overwritten, without writing anything (see [Dry Run](#dry-run))

**Existing Files:**
Without `--force`, `turbo:make` checks every file it would write before writing anything. If one of them already exists, the command lists the existing files, writes nothing (not even a new migration) and exits with a failure code. With `--force`, the files are overwritten; set `turbomaker.schemas.backup_on_generate` (`TURBOMAKER_SCHEMA_BACKUP=true`) to keep a `<file>.<timestamp>.bak` copy of each overwritten file. Migrations get a new timestamped name on every run, so they never overwrite an existing migration.

#### Dry Run

`--dry-run` runs the same checks as a real generation, with the same options, and prints every file the command would write, grouped by type, with its status. Nothing is written: no file, no directory, no migration, no backup.

```bash
php artisan turbo:make Product --schema=Product --api --dry-run
php artisan turbo:make Product --schema=Product --api --force --dry-run
```

| Status | Meaning |
|--------|---------|
| `create` | The file does not exist yet and would be created |
| `overwrite` | The file exists and would be overwritten (only with `--force`) |
| `exists` | The file exists; without `--force` the generation would stop and write nothing |

A summary line follows (`Summary: 9 to create, 0 to overwrite, 1 already existing.`). When some files have the `exists` status, the command reminds you that the real run would stop and that `--force` overwrites them. Migrations always show `create`: their name is timestamped. The paths follow `turbomaker.paths` (see [Configuration](Configuration)).

The dry run exits with a success code, even when existing files are reported. It exits with a failure code when the generation itself is invalid (for instance an invalid module name or schema).

**What's Generated:**
- **Model**: `app/Models/{Name}.php` with relationships and optimizations
- **Controllers**: Web & API controllers with CRUD operations
- **Migrations**: Database table with proper columns, indexes, and constraints
- **Form Requests**: Validation for Store/Update operations with enterprise rules
- **API Resources**: JSON transformations for API responses
- **Views**: Complete CRUD views (index, create, edit, show) - unless --api
- **Form**: `resources/views/{name}/_form.blade.php`, one control per schema field (with --form)
- **Routes**: Both web and API routes with correct naming
- **Tests**: Feature and unit tests using Pest framework (optional)
- **Factory**: Model factory for testing and seeding (optional)
- **Seeder**: Database seeder with realistic data (optional)
- **Policies**: Authorization policies for actions (optional)
- **Actions**: Business logic action classes (optional)
- **Services**: Service layer classes (optional)
- **Rules**: Custom validation rules (optional)
- **Observers**: Model event observers (optional)

**Schema Resolution:**
The `--schema` option supports multiple formats:
- **File path**: `--schema=resources/schemas/product.schema.yml`
- **Schema name**: `--schema=Product` (searches in resources/schemas/)
- **Inline YAML**: `--schema="fields: {name: {type: string}}"`

**Field Definition with Modifiers:**
```bash
# Basic types with modifiers
--fields="name:string:nullable,email:email:unique,age:integer:index"

# String length specification
--fields="name:string:255:nullable,code:string:10:unique"

# Complex enterprise fields
--fields="price:money:nullable,location:point:index,data:encrypted"
```

**Examples:**

**Basic Generation:**
```bash
# Simple module
php artisan turbo:make Post

# API-only module
php artisan turbo:make Product --api

# Module with all components
php artisan turbo:make Order --tests --factory --seeder --policies
```

**Schema-Based Generation:**
```bash
# Using existing schema file
php artisan turbo:make Product --schema=Product

# Using schema with optimization
php artisan turbo:make Product --schema=Product --optimize --fragments

# Inline schema definition
php artisan turbo:make Product --schema="fields: {name: {type: string}, price: {type: money}}"
```

**Quick Field Definition:**
```bash
# Basic fields
php artisan turbo:make Product --fields="name:string,price:money,active:boolean"

# With modifiers and relationships
php artisan turbo:make Comment --fields="content:text:nullable,rating:integer:index" --belongs-to=Post --belongs-to=User

# Complex enterprise fields
php artisan turbo:make Store --fields="name:string:255,location:point:index,data:encrypted:nullable"
```

**Enterprise Components:**
```bash
# Full enterprise module
php artisan turbo:make Order \
  --schema=Order \
  --tests \
  --factory \
  --seeder \
  --policies \
  --actions \
  --services \
  --rules \
  --observers \
  --optimize \
  --fragments

# Service-oriented architecture
php artisan turbo:make Payment \
  --api \
  --services \
  --actions \
  --rules \
  --tests \
  --policies
```

**Relationship Management:**
```bash
# Multiple relationships
php artisan turbo:make OrderItem \
  --belongs-to=Order \
  --belongs-to=Product \
  --has-one=Invoice

# E-commerce example
php artisan turbo:make Product \
  --has-many=Review \
  --has-many=OrderItem \
  --belongs-to=Category
```

#### Form Generation

`--form` builds a Blade form from the fields of the schema (`--schema` or `--fields`):

```bash
# Form partial + create/edit views that include it
php artisan turbo:make Post --schema=Post --form

# Quick fields
php artisan turbo:make Product --fields="name:string,price:decimal,active:boolean" --form

# Only the partial, without the CRUD views
php artisan turbo:make Product --schema=Product --api --form
```

What is written:

- `resources/views/{name}/_form.blade.php` (for `Post`: `resources/views/post/_form.blade.php`): the form controls, without the `<form>` tag. It follows `turbomaker.paths.views` and `turbomaker.views.extension` like the other views.
- When the views are generated too, `create` and `edit` include the partial (`@include('post._form')`) instead of their hard-coded `name` input. Without `--form`, the views are unchanged.

The partial reads the record being edited from an optional `$model` variable, which is the variable the generated web controller passes to the `edit` view. On the `create` view the variable is absent and the controls are empty (or hold the schema default). Every control repopulates from `old()` and shows its validation error with `@error`.

| Field type | Control |
|------------|---------|
| `string`, `uuid` and any type not listed here | `<input type="text">` (`maxlength` from `length`) |
| `email`, `url`, `password` | `<input>` of the same type (a password is never pre-filled) |
| `text`, `mediumText`, `longText`, `json` | `<textarea>` (JSON values cast to arrays are shown as JSON text) |
| `integer`, `bigInteger`, `tinyInteger`, `smallInteger`, `unsigned*`, `foreignId` | `<input type="number" step="1">` |
| `decimal`, `float`, `double`, `money` | `<input type="number">` with a `step` matching `scale` (`0.01` for a scale of 2, `any` otherwise) |
| `boolean` | Checkbox, with a hidden `0` input so that unchecking is submitted |
| `date` / `dateTime`, `timestamp` / `time` | `<input type="date">` / `datetime-local` / `time` |
| `enum` with `values` | `<select>` with one option per value |
| `set` with `values` | `<select multiple>` named `field[]` |

Rules applied to every field:

- **Required**: a control gets the `required` attribute when the field is not `nullable` and has no `default`. Checkboxes are never required.
- **Defaults**: numeric and boolean defaults, and string defaults made of letters, digits, spaces, dots, dashes and underscores, pre-fill the control on the create view.
- **Enum values** are read from `values` (next to `type` or under `attributes`), or from an `in:` validation rule. An `enum`/`set` field without values gets a text input.
- **Foreign keys**: `belongsTo` relationships of the schema and `--belongs-to` models add a numeric `{relation}_id` input. Replace it with a `<select>` of the related records to suit your application.
- **Left out**: `id`, `created_at`, `updated_at`, `deleted_at`, binary, geometry (`point`, `polygon`, ...) and morph columns, and fields whose name is not a plain identifier (letters, digits and underscores).
- Without schema, the form holds the same single `name` field as the other generated files.

The markup uses the Bootstrap classes of the other generated views. To change it, publish the stubs and edit `view.form.stub`, `view.create.form.stub` and `view.edit.form.stub` (see [Custom Templates](Custom-Templates)). Set `turbomaker.defaults.generate_forms` (`TURBOMAKER_GENERATE_FORMS=true`) to generate the form on every `turbo:make` run.

Like any other generated file, an existing `_form` view is never overwritten without `--force`.

Only Blade forms are generated: there is no `--livewire` or `--filament` option.

**Performance Optimization:**
```bash
# Optimized generation with fragments
php artisan turbo:make LargeDataset --optimize --fragments

# API with streaming optimization
php artisan turbo:make Analytics --api --optimize --fragments
```

### `turbo:api {name}`

Generate API-only components (no views) with authentication and authorization for Laravel modules.

**Signature:**
```bash
php artisan turbo:api {name} [options]
```

**Arguments:**
- `name` - The name of the module to generate API for (required)

**V2.1.0 Options:**
- `--relationships="user:belongsTo,posts:hasMany"` - Define relationships in format notation
- `--factory` - Generate model factory
- `--seeder` - Generate database seeder
- `--tests` - Generate API tests
- `--actions` - Generate action classes (business logic)
- `--services` - Generate service classes (business layer)
- `--rules` - Generate custom validation rules
- `--observers` - Generate model observers (event handlers)
- `--policies` - Generate authorization policies
- `--belongs-to=Model` - Add belongs-to relationships (multiple)
- `--has-many=Model` - Add has-many relationships (multiple)
- `--has-one=Model` - Add has-one relationships (multiple)
- `--force` - Overwrite existing files
- `--dry-run` - List the files that would be created or overwritten, without writing anything (same output as [`turbo:make --dry-run`](#dry-run))

**What's Generated (API-Only):**
- **Model**: `app/Models/{Name}.php` with relationships
- **API Controller**: `app/Http/Controllers/{Name}Controller.php` with CRUD operations
- **Form Requests**: Store/Update validation requests for API endpoints
- **API Resources**: JSON transformations for API responses
- **Migration**: Database table with proper columns and indexes
- **Routes**: API routes in `routes/api.php` with RESTful endpoints
- **Tests**: API feature tests for endpoints (optional)
- **Factory**: Model factory for testing and seeding (optional)
- **Seeder**: Database seeder with realistic data (optional)
- **Policies**: Authorization policies for API actions (optional)
- **Actions**: Business logic action classes (optional)
- **Services**: Service layer classes (optional)
- **Rules**: Custom validation rules (optional)
- **Observers**: Model event observers (optional)

**Relationship Definition Formats:**

**Option 1: Inline relationships**
```bash
--relationships="user:belongsTo,posts:hasMany,profile:hasOne"
```

**Option 2: Individual relationship options**
```bash
--belongs-to=User --belongs-to=Category --has-many=Comment --has-one=Profile
```

**Examples:**

**Basic API Generation:**
```bash
# Simple API module
php artisan turbo:api Product

# API with tests and policies
php artisan turbo:api Product --tests --policies

# API with factory and seeder
php artisan turbo:api Product --factory --seeder
```

**Enterprise API Components:**
```bash
# Full API with enterprise components
php artisan turbo:api Order \
  --tests \
  --factory \
  --seeder \
  --policies \
  --actions \
  --services \
  --rules \
  --observers

# Service-oriented API
php artisan turbo:api Payment \
  --services \
  --actions \
  --rules \
  --tests \
  --policies
```

**Relationship Management:**
```bash
# E-commerce API with relationships
php artisan turbo:api Product \
  --belongs-to=Category \
  --has-many=Review \
  --has-many=OrderItem \
  --tests \
  --policies

# Blog API with inline relationships
php artisan turbo:api Post \
  --relationships="user:belongsTo,comments:hasMany,category:belongsTo" \
  --tests

# Complex business model
php artisan turbo:api OrderItem \
  --belongs-to=Order \
  --belongs-to=Product \
  --has-one=Invoice \
  --services \
  --actions
```

**Laravel 11 Compatibility:**
```bash
# API with Laravel 11 optimizations
php artisan turbo:api Analytics --tests --policies --services

# The command automatically handles Laravel 11 API route requirements
```

**Force Overwrite:**
```bash
# Overwrite existing API files
php artisan turbo:api Product --force --tests --policies
```

**Next Steps After Generation:**
1. **Run migrations**: `php artisan migrate`
2. **Add API routes**: Routes are automatically added to `routes/api.php`
3. **Check routes**: `php artisan route:list --path=api`
4. **Test API**: `GET /api/products` (example endpoint)
5. **Configure authentication**: Set up API authentication if needed
6. **Register observers**: Add to `AppServiceProvider` if using `--observers`
7. **Register policies**: Add to `AuthServiceProvider` if using `--policies`

### `turbo:schema {action}`

Manage YAML schemas for complex projects with ModelSchema Enterprise features.

**Signature:**
```bash
php artisan turbo:schema {action} [name] [target] [options]
```

**Actions:**
- `create` - Create a new YAML schema file
- `list` - List all available schemas
- `show` - Display schema contents with full details
- `validate` - Validate schema structure against ModelSchema
- `diff` - Compare two schemas and show differences
- `optimize` - Optimize schema for performance
- `export` - Export a schema as an OpenAPI document or as JSON
- `clear-cache` - Clear schema cache

**Arguments:**
- `name` - Schema name (required for create, show, validate, diff, export)
- `target` - Target schema for diff comparison

**Options:**
- `--fields="field:type,field2:type"` - Define fields directly
- `--template=basic|ecommerce|blog` - Use predefined template
- `--force` - Overwrite existing schema file (or, with `export`, the output file)
- `--strategy=standard|lazy|streaming` - Optimization strategy
- `--format=text|json|yaml` - Output format for diff
- `--format=openapi|json` - Output format for export (default: `openapi`)
- `--output=path` - File to write the export to (printed to the console when omitted)

**Templates Available:**
- `basic` - Simple schema with name, description, is_active
- `ecommerce` - E-commerce with name, slug, price, stock, etc.
- `blog` - Blog schema with title, slug, content, published_at

**Examples:**

**Create Operations:**
```bash
# Create basic schema
php artisan turbo:schema create Product --fields="name:string,price:money,category:enum"

# Create from template
php artisan turbo:schema create Store --template=ecommerce

# Create blog schema
php artisan turbo:schema create Article --template=blog

# Force overwrite existing
php artisan turbo:schema create Product --fields="name:string" --force
```

**Schema Management:**
```bash
# List all available schemas
php artisan turbo:schema list

# Show detailed schema information
php artisan turbo:schema show Product

# Validate schema structure
php artisan turbo:schema validate Product
```

**Schema Comparison:**
```bash
# Compare two schemas
php artisan turbo:schema diff Product Order

# Compare with custom target
php artisan turbo:schema diff Product BlogPost

# Compare with JSON output
php artisan turbo:schema diff Product Order --format=json
```

**Performance Optimization:**
```bash
# Standard optimization
php artisan turbo:schema optimize Product

# Lazy loading optimization
php artisan turbo:schema optimize Product --strategy=lazy

# Streaming optimization for large datasets
php artisan turbo:schema optimize Product --strategy=streaming

# Clear optimization cache
php artisan turbo:schema clear-cache
```

**Export:**
```bash
# Print the OpenAPI document of the Product API
php artisan turbo:schema export Product

# Write it to a file (relative paths are resolved from the project root)
php artisan turbo:schema export Product --format=openapi --output=docs/openapi/product.json

# Overwrite an existing export file
php artisan turbo:schema export Product --output=docs/openapi/product.json --force

# Export the schema file itself as JSON
php artisan turbo:schema export Product --format=json --output=storage/app/product.schema.json
```

The `openapi` format produces an OpenAPI 3.0.3 document (JSON) describing the REST API that `turbo:api` / `turbo:make` generate for the schema:

- **Paths**: the `Route::apiResource()` routes, e.g. for `Product`: `GET|POST /products` and `GET|PUT|PATCH|DELETE /products/{product}`. The server URL is `APP_URL` followed by `/api`.
- **Responses**: `200` with the resource wrapped in `data`, a paginated collection (`data`, `links`, `meta`) for the list, `201` on creation, `204` on deletion, `404` and `422` (Laravel validation error body).
- **Components**: `{Model}` (the API resource: `id`, the schema fields, `created_at`/`updated_at` unless `options.timestamps` is `false`, `deleted_at` when `options.soft_deletes` is `true`), `{Model}Collection`, `Store{Model}Request`, `Update{Model}Request` and `ValidationError`.
- **Fields**: each field type is mapped to an OpenAPI type and format (`integer`, `bigInteger`/`foreignId` → `integer` int64, `boolean`, `date`, `datetime`/`timestamp` → `date-time`, `email`, `uuid`, `url` → `uri`, `json` → `object`, `enum` → `string` with its `values`, `set` → array of strings...). Unknown types become `string`. `nullable`, `default`, `length` (as `maxLength` for strings) and `comment`/`description` are carried over. Decimals are typed `number` in request bodies and `string` (format `decimal`) in responses, since Laravel serializes the `decimal` cast as a string.
- **Required**: in the resource, every non-nullable field; in `Store{Model}Request`, every non-nullable field without a default. `Update{Model}Request` has no required fields.

Both the flat schema format (`fields:` at the root) and the `core:` format are supported; with `core:`, `core.model` gives the model name. Relationships are not part of the document since the generated API resources do not include them.

The formats that can be used are listed in the `export.formats` configuration key (see [Configuration](Configuration#-export)).

**Field Definition Syntax:**
```bash
# Basic field types
--fields="name:string,email:email,age:integer"

# With field modifiers
--fields="name:string:nullable,price:decimal:unique,active:boolean:index"

# Complex enterprise fields
--fields="location:point,data:encrypted,status:enum,amount:money"
```

## 🏷️ V2.1.0 Field Types in Commands

### Quick Field Definition Syntax

```bash
# Basic types
--fields="name:string,email:email,age:integer"

# V2.1.0 Enterprise types
--fields="price:money,location:point,status:enum,data:encrypted"

# With options
--fields="name:string:255,price:decimal:10,2,active:boolean:1"

# Relationships
--belongs-to=User --has-many=Comment
```

### Supported Field Types in Commands

**Basic Types:**
- `string`, `text`, `longText`, `mediumText`
- `integer`, `bigInteger`, `tinyInteger`, `smallInteger`
- `decimal`, `float`, `double`, `boolean`

**V2.1.0 Enterprise Types:**
- `money` - Multi-currency support
- `email` - Email with validation
- `uuid` - UUID primary keys
- `json` - JSON data storage
- `point`, `polygon` - Geographic types
- `enum`, `set` - Enumeration types
- `encrypted` - Encrypted data
- `foreignId` - Foreign key relationships

**Date/Time Types:**
- `date`, `dateTime`, `timestamp`, `time`

## 🛠️ Configuration Commands

### Publish Configuration

```bash
# Publish the configuration file
php artisan vendor:publish --tag=turbomaker-config

# Publish custom templates/stubs
php artisan vendor:publish --tag=turbomaker-stubs
```

### Schema Directory Setup

```bash
# Create schemas directory
mkdir -p resources/schemas

# Set permissions
chmod 755 resources/schemas
```

## 📊 V2.1.0 Performance

### Generation Times

```bash
# Traditional generation (what you'll see)
php artisan turbo:make Product
# ⏱️ Typical time: 0.8-2.1s depending on complexity

# With schema (optimized)
php artisan turbo:make Product --schema=Product  
# ⏱️ Optimized time: 0.4-1.2s (ModelSchema integration)
```

### Component Generation Matrix

| Component | turbo:make | turbo:api | turbo:schema |
|-----------|------------|-----------|--------------|
| Model | ✅ | ✅ | ❌ |
| Migration | ✅ | ✅ | ❌ |
| Controllers | ✅ (Web+API) | ✅ (API only) | ❌ |
| Requests | ✅ | ✅ | ❌ |
| Resources | ✅ | ✅ | ❌ |
| Views | ✅ (unless --api) | ❌ | ❌ |
| Form partial | ✅ (with --form) | ❌ | ❌ |
| Routes | ✅ | ✅ | ❌ |
| Tests | ✅ (with --tests) | ✅ (with --tests) | ❌ |
| Factory | ✅ (with --factory) | ✅ (with --factory) | ❌ |
| Seeder | ✅ (with --seeder) | ✅ (with --seeder) | ❌ |
| Policies | ✅ (with --policies) | ✅ (with --policies) | ❌ |
| Actions | ✅ (with --actions) | ✅ (with --actions) | ❌ |
| Services | ✅ (with --services) | ✅ (with --services) | ❌ |
| Rules | ✅ (with --rules) | ✅ (with --rules) | ❌ |
| Observers | ✅ (with --observers) | ✅ (with --observers) | ❌ |
| Schema Files | ❌ | ❌ | ✅ |

## 🎯 Best Practices

### Schema-First Development

```bash
# 1. Create schema first
php artisan turbo:schema create Product --fields="name:string,price:money,category:enum"

# 2. Edit schema file with relationships and validation
# Edit: resources/schemas/Product.yaml

# 3. Generate from schema
php artisan turbo:make Product --schema=Product --tests --factory
```

### Progressive Enhancement

```bash
# 1. Start with basic module
php artisan turbo:make Post

# 2. Add API version if needed
php artisan turbo:api Post

# 3. Create/modify schemas for complex projects
php artisan turbo:schema create Post --template=blog
```

### Enterprise Workflow

```bash
# Generate complete enterprise module
php artisan turbo:make Order \
  --schema=Order \
  --tests \
  --factory \
  --seeder \
  --policies \
  --actions \
  --services \
  --rules \
  --observers \
  --force
```

---

**TurboMaker V2.1.0** - Real commands for real Laravel development with ModelSchema integration!

[🏠 Home](Home) | [📖 Getting Started](Getting-Started) | [🏷️ Field Types](Field-Types) | [📊 Schema System](Schema-System)
