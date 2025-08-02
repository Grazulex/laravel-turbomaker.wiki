# 📚 Table of Contents

Complete guide to navigating the Laravel TurboMaker V2 documentation.

## 🚀 Getting Started

### 📖 [Getting Started](Getting-Started)
- Installation and requirements
- Your first module generation
- Basic usage examples
- File structure overview
- Quick reference

### 💡 [Examples](Examples)
- Blog System (User, Post, Comment relationships)
- **🆕 E-commerce Product Schema** (V2 Schema-based)
- **🆕 User Profile with Custom Fields** (Custom field types)
- **🆕 Advanced Blog Post** (Schema with smart features)
- **🆕 Order Management System** (Complex relationships)
- **🆕 Custom Field Type Examples** (Money, Phone, Coordinates)
- V2 Workflow Examples (Schema-first development)

## 🏷️ V2 Field System

### 🏷️ [Field Types Reference](Field-Types)
- 28+ built-in field types
- String, integer, numeric, boolean types
- Date & time types (date, datetime, timestamp)
- Special types (json, uuid, email, url)
- Smart features (name-based factory generation)
- Context-aware validation
- Automatic casting

### 🎨 [Custom Field Types](Custom-Field-Types)
- Creating custom field types
- AbstractFieldType base class
- FieldTypeInterface implementation
- Real examples (Money, Phone, Coordinates, Slug, Color)
- Registration and configuration
- Advanced patterns and best practices

### 📋 [Schema System](Schema-System)
- YAML schema file structure
- Field definitions and options
- Relationship definitions
- Schema validation
- Schema commands (create, validate, list, show)
- Templates and best practices

## 📚 Core Documentation

### 🎮 [Commands Reference](Commands)
- Core commands (`turbo:make`, `turbo:api`, `turbo:view`, `turbo:test`)
- **🆕 Schema commands** (`turbo:schema`, `turbo:from-schema`)
- Options reference (relationships, components, utilities)
- File generation matrix
- Common patterns and examples
- Exit codes and troubleshooting

### 🔗 [Relationships Guide](Relationships)
- Supported relationship types
- Basic and advanced syntax
- Real-world examples (Blog, E-commerce, CRM)
- Schema-based relationships
- Testing with relationships
- Best practices and troubleshooting

### ⚙️ [Configuration](Configuration)
- Publishing and file structure
- Configuration options explained
- Custom field type registration
- Environment-specific configuration
- Team configuration
- Advanced configuration patterns

### 🎨 [Custom Templates](Custom-Templates)
- Understanding stubs and placeholders
- Customization examples
- V2 schema template integration
- Advanced customization patterns
- Best practices

## ⚡ Advanced Topics

### 🚀 [Advanced Usage](Advanced-Usage)
- Complex relationship patterns
- Modular architecture (DDD, Feature-based)
- Advanced testing patterns
- API development patterns
- Performance optimization
- Batch operations
- CI/CD integration
- Best practices for large projects

## 🎓 Learning Paths

### 👶 Beginner Path
1. **[Installation](Getting-Started#installation)** - Get TurboMaker installed
2. **[First Module](Getting-Started#your-first-module)** - Generate your first CRUD module
3. **[Blog Example](Examples#blog-system)** - Follow a complete example
4. **[Basic Commands](Commands#core-commands)** - Learn essential commands

### 👨‍💻 Intermediate Path
1. **[Relationships](Relationships#basic-relationship-syntax)** - Master model relationships
2. **[Configuration](Configuration#configuration-options-explained)** - Configure for your project
3. **[API Development](Examples#api-only-application)** - Build APIs with TurboMaker
4. **[Custom Templates](Custom-Templates#customization-examples)** - Customize generated code

### 🚀 Advanced Path
1. **[Complex Relationships](Advanced-Usage#complex-relationship-patterns)** - Handle complex scenarios
2. **[Performance](Advanced-Usage#performance-optimization)** - Optimize for scale
3. **[Architecture](Advanced-Usage#modular-architecture-patterns)** - Design modular applications
4. **[CI/CD](Advanced-Usage#custom-workflows)** - Integrate with workflows

## 🔍 Quick Reference

### Common Tasks
- **[Generate CRUD module](Commands#turbomake-name)** - `php artisan turbo:make Post`
- **[Generate API only](Commands#turboapi-name)** - `php artisan turbo:api Product`
- **[Add relationships](Relationships#basic-relationship-syntax)** - `--belongs-to=User --has-many=Comment`
- **[Include tests](Commands#component-options)** - `--tests --factory`

### Troubleshooting
- **[Configuration issues](Configuration#troubleshooting)** - Clear cache, check paths
- **[Relationship problems](Relationships#troubleshooting)** - Missing models, FK constraints
- **[Generation errors](Commands#exit-codes)** - Exit codes and common solutions

### Examples by Use Case
- **Blog/CMS** → [Blog System](Examples#blog-system)
- **REST API** → [API-Only App](Examples#api-only-application)
- **E-commerce** → [E-commerce System](Examples#e-commerce-system)
- **Team Setup** → [Configuration Examples](Examples#configuration-examples)
- **Custom Code** → [Custom Templates](Examples#custom-templates)

## 📋 Documentation Index

### By Topic
- **Authentication & Authorization** → [Examples](Examples#blog-system), [Commands](Commands#component-options)
- **API Development** → [Examples](Examples#api-only-application), [Advanced Usage](Advanced-Usage#api-development-patterns)
- **Database & Relationships** → [Relationships](Relationships), [Advanced Usage](Advanced-Usage#complex-relationship-patterns)
- **Testing** → [Commands](Commands#turbotest-name), [Advanced Usage](Advanced-Usage#advanced-testing-patterns)
- **Configuration** → [Configuration](Configuration), [Examples](Examples#configuration-examples)
- **Customization** → [Custom Templates](Custom-Templates), [Advanced Usage](Advanced-Usage#custom-workflows)

### By Complexity
- **Basic** → [Getting Started](Getting-Started), [Examples](Examples#blog-system)
- **Intermediate** → [Commands](Commands), [Relationships](Relationships), [Configuration](Configuration)
- **Advanced** → [Advanced Usage](Advanced-Usage), [Custom Templates](Custom-Templates)

---

**Laravel TurboMaker** - Complete Documentation Index

[🏠 Home](Home) | [📖 Getting Started](Getting-Started) | [💡 Examples](Examples) | [🎮 Commands](Commands)
