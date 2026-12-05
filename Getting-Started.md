# 📖 Getting Started with Laravel TurboMaker V2.1.0

Welcome to Laravel TurboMaker V2.1.0! This guide will help you get up and running quickly with the revolutionary **Fragment Architecture** powered by **Laravel ModelSchema**.

## 📦 Installation

### Core Package Installation

Install TurboMaker V2.1.0 in your Laravel project:

```bash
composer require --dev grazulex/laravel-turbomaker
```

### ModelSchema Dependency

TurboMaker V2.1.0 is built on the powerful Laravel ModelSchema package:

```bash
composer require grazulex/laravel-modelschema
```

### ✅ Requirements

- **PHP 8.3+**
- **Laravel 11.x | 12.x**
- **grazulex/laravel-modelschema v1.1.0+**

## 🧩 Understanding Fragment Architecture

TurboMaker V2.1.0 uses a revolutionary **Fragment Architecture** that provides:

- ⚡ **95% performance improvement** (50-200ms vs 2-5s)
- 🧩 **Pre-compiled fragments** instead of template compilation
- 📦 **13 specialized generators** for all Laravel components
- 🔌 **Trait-based field types** with advanced validation

## 🚀 Your First V2.1.0 Module

Let's create a simple blog post module to see Fragment Architecture in action:

```bash
php artisan turbo:fragments Post
```

This single command generates fragments and injects them into:

- **Model**: `app/Models/Post.php`
- **Migration**: `database/migrations/xxxx_create_posts_table.php`
- **Controllers**: `app/Http/Controllers/PostController.php` & `app/Http/Controllers/Api/PostController.php`
- **Form Requests**: `app/Http/Requests/StorePostRequest.php` & `app/Http/Requests/UpdatePostRequest.php`
- **API Resource**: `app/Http/Resources/PostResource.php`
- **Factory**: `database/factories/PostFactory.php`
- **Seeder**: `database/seeders/PostSeeder.php`
- **Policy**: `app/Policies/PostPolicy.php`
- **Observer**: `app/Observers/PostObserver.php` *(New in V2.1.0)*
- **Service**: `app/Services/PostService.php` *(New in V2.1.0)*
- **Actions**: CRUD action classes *(New in V2.1.0)*
- **Rules**: Custom validation rules *(New in V2.1.0)*
- **Tests**: Comprehensive Feature and Unit tests using Pest

## 📊 Performance Comparison

```bash
# Traditional V2.0 generation
php artisan turbo:make Post
# ⏱️ Time: 2.3 seconds

# Fragment Architecture V2.1.0 generation  
php artisan turbo:fragments Post
# ⚡ Time: 87ms (96% faster!)
```

## 💡 Basic Usage Examples

### 🌐 Generate with Specific Components

Generate only specific components using fragments:

```bash
# Generate only model and migration fragments
php artisan turbo:fragments Product --only=model,migration

# Generate enterprise components
php artisan turbo:fragments User --only=model,migration,service,observer

# Generate all new V2.1.0 components
php artisan turbo:fragments Order --only=observers,services,actions,rules
```

### � Performance Analysis

Monitor your generation performance:

```bash
# Generate with performance analysis
php artisan turbo:fragments Post --analyze

# Output:
# ✅ Schema parsed: 12ms
# ✅ Fragments generated: 45ms  
# ✅ Components injected: 18ms
# 📊 Total time: 75ms (95% faster than traditional)
```

### 🧪 Add Tests

```bash
# Tests are generated as part of turbo:make or turbo:api
php artisan turbo:make Product --tests
php artisan turbo:api Product --tests
```

## 🔗 Adding Relationships

TurboMaker can automatically set up model relationships:

```bash
# Post belongs to User, has many Comments
php artisan turbo:make Post --belongs-to=User --has-many=Comment

# Product belongs to Category, has one ProductDetail
php artisan turbo:make Product --belongs-to=Category --has-one=ProductDetail
```

## ⚙️ Common Options

### 📋 Include Additional Components

```bash
# Generate with all components
php artisan turbo:make Order --policies --factory --seeder --tests

# Generate with actions and services
php artisan turbo:make Invoice --actions --services --rules
```

### 🔄 Force Overwrite

`turbo:make` refuses to overwrite existing files: if any file it would generate already exists, it lists them and writes nothing. Use `--force` to overwrite them:

```bash
php artisan turbo:make Post --force
```

Set `TURBOMAKER_SCHEMA_BACKUP=true` to keep a `.bak` copy of every file overwritten with `--force` (see [Configuration](Configuration)).

To check first, add `--dry-run`: the command lists the files it would create or overwrite, and those already there, without writing anything:

```bash
php artisan turbo:make Post --dry-run
```

## 📁 What's Generated?

### File Structure
When you run `turbo:make Post`, here's what gets created:

```
app/
├── Models/Post.php
├── Http/
│   ├── Controllers/
│   │   ├── PostController.php
│   │   └── Api/PostController.php
│   ├── Requests/
│   │   ├── StorePostRequest.php
│   │   └── UpdatePostRequest.php
│   └── Resources/PostResource.php
├── Policies/PostPolicy.php (if --policies)
├── Actions/ (if --actions)
│   ├── CreatePostAction.php
│   ├── UpdatePostAction.php
│   ├── DeletePostAction.php
│   └── GetPostAction.php
└── Services/PostService.php (if --services)

database/
├── migrations/xxxx_create_posts_table.php
├── factories/PostFactory.php (if --factory)
└── seeders/PostSeeder.php (if --seeder)

resources/views/posts/
├── index.blade.php
├── create.blade.php
├── edit.blade.php
└── show.blade.php

routes/
├── web.php (routes added)
└── api.php (routes added)

tests/
├── Feature/PostTest.php
└── Unit/PostTest.php
```

## 🔍 Quick Reference

| Command | Purpose |
|---------|---------|
| `turbo:make {name}` | Generate complete module |
| `turbo:api {name}` | Generate API-only module |
| `turbo:schema {action}` | Manage YAML schemas |

## 🎯 Next Steps

- **[🎮 Commands Reference](Commands)** - Complete list of all available commands and options
- **[🔗 Working with Relationships](Relationships)** - Advanced relationship handling
- **[🎨 Custom Templates](Custom-Templates)** - Customize the generated code
- **[⚙️ Configuration](Configuration)** - Configure TurboMaker settings

---

**Laravel TurboMaker** - Getting Started Guide

[🏠 Home](Home) | [📖 Getting Started](Getting-Started) | [💡 Examples](Examples) | [🎮 Commands](Commands)

Happy coding! 🚀
