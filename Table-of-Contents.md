# 📚 Table of Contents - TurboMaker V2.1.0

Complete guide to navigating the Laravel TurboMaker V2.1.0 documentation with **Fragment Architecture** and **Laravel ModelSchema** integration.

## 🚀 Getting Started

### 📖 [Getting Started](Getting-Started)
- V2.1.0 installation with ModelSchema dependency
- Fragment Architecture overview
- Your first V2.1.0 module generation
- Performance comparison (V2.0 vs V2.1.0)
- Quick reference and commands

### 🧩 [Fragment Architecture](Fragment-Architecture)
- **NEW in V2.1.0** - Revolutionary performance system
- 95% performance improvement explanation
- Pre-compiled fragments vs traditional templates
- 13 specialized fragment generators
- Performance benchmarks and analytics
- Fragment caching and optimization
- Migration from V2.0 to V2.1.0

### 💡 [Examples](Examples)
- Enterprise E-commerce with money fields
- Geographic applications with spatial types
- Financial systems with encrypted data
- **V2.1.0 Fragment Architecture** demonstrations
- Performance comparisons and benchmarks
- Enterprise field type usage patterns
- ModelSchema integration examples

## 🏷️ V2.1.0 Enterprise Field System

### 🏷️ [Field Types Reference](Field-Types)
- **65+ enterprise field types** (upgraded from 28+)
- ModelSchema integration and trait-based configuration
- Enterprise types: money, geographic, enum, encrypted
- Fragment Architecture optimization for all types
- New V2.1.0 types: point, polygon, geometry, set
- Financial types: money, currency with ISO validation
- Security types: encrypted, hash with algorithms

### 🎨 [Custom Field Types](Custom-Field-Types)
- **V2.1.0 Trait-based architecture** for custom types
- ModelSchema plugin system integration
- FieldTypePlugin base class usage
- Advanced trait configuration patterns
- Custom validation and transformation traits
- Plugin discovery and registration
- Enterprise-grade custom field patterns

### � [Schema System](Schema-System)
- **ModelSchema YAML structure** (core + extensions)
- V2.1.0 enhanced field definitions
- Advanced relationship configurations
- Schema optimization and analysis tools
- Performance recommendations
- Enterprise security validation
- Fragment generation workflow

## 📚 Core V2.1.0 Documentation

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
