# 💡 Examples

This page showcases practical examples demonstrating different use cases and patterns for Laravel TurboMaker.

## 🎯 Available Examples

### 📝 Blog System
A complete blog system showcasing:
- **👥 User authentication** and relationships
- **📰 Post and comment** management
- **📂 Category organization**
- **🔧 Comprehensive CRUD** operations

**Commands used:**
```bash
php artisan turbo:make User --has-many=Post --has-many=Comment --policies --tests --factory
php artisan turbo:make Category --has-many=Post --tests --factory
php artisan turbo:make Post --belongs-to=User --belongs-to=Category --has-many=Comment --policies --tests --factory --seeder
php artisan turbo:make Comment --belongs-to=Post --belongs-to=User --policies --tests --factory
```

**System Architecture:**
```
User (1) -----> (M) Post (M) -----> (1) Category
 |                   |
 |                   v
 |               (M) Comment
 |                   ^
 |___________________|
```

**Generated Components:**
- 4 Models with complete relationships
- Web and API controllers
- Authorization policies
- Complete test suites
- Database seeders and factories
- CRUD views for all entities

---

### 🌐 API-Only Application
REST API development example featuring:
- **🚀 API-first architecture**
- **📊 JSON resources** and collections
- **🔐 Authentication** and authorization
- **🧪 Comprehensive API testing**

**Commands used:**
```bash
php artisan turbo:api Product --tests --factory --policies
php artisan turbo:api Category --tests --factory
php artisan turbo:api Order --belongs-to=User --has-many=OrderItem --tests --policies
```

**API Endpoints Generated:**
```
GET    /api/products       # List all products
POST   /api/products       # Create product
GET    /api/products/{id}  # Show product
PUT    /api/products/{id}  # Update product
DELETE /api/products/{id}  # Delete product
```

**Features:**
- JSON API resources with relationships
- Comprehensive validation
- API authentication
- Error handling
- Pagination support

---

### 🛒 E-commerce System
Advanced e-commerce platform demonstrating:
- **🔗 Complex relationship** hierarchies
- **📦 Product catalog** management
- **🛍️ Order processing** workflow
- **📊 Inventory tracking**

**Commands used:**
```bash
# Product Management
php artisan turbo:make Category --has-many=Product --tests --factory
php artisan turbo:make Brand --has-many=Product --tests --factory
php artisan turbo:make Product --belongs-to=Category --belongs-to=Brand --has-many=OrderItem --policies --tests --factory --observers

# Order Management
php artisan turbo:make Order --belongs-to=User --has-many=OrderItem --has-one=Payment --services --actions --observers --tests
php artisan turbo:make OrderItem --belongs-to=Order --belongs-to=Product --tests --factory
php artisan turbo:make Payment --belongs-to=Order --tests --factory --observers
```

**Complex Relationships:**
```
Category (1) -----> (M) Product (M) <----- (1) Brand
                         |
                         v
                    (M) OrderItem (M) -----> (1) Order (1) -----> (1) User
                                                  |
                                                  v
                                              (1) Payment
```

**Advanced Features:**
- Service layer architecture
- Action classes for business logic
- Model observers for events
- Complex validation rules
- Inventory management

---

### ⚙️ Configuration Examples
Different configuration setups for:
- **👥 Team development** standards
- **🌍 Environment-specific** settings
- **📁 Custom file paths** and namespaces
- **⚡ Performance optimizations**

**Team Configuration Example:**
```php
// config/turbomaker.php
return [
    'defaults' => [
        'generate_tests' => true,
        'generate_factory' => true,
        'generate_policies' => true,
    ],
    'model' => [
        'use_uuids' => true,
        'default_traits' => [
            'Illuminate\\Database\\Eloquent\\SoftDeletes',
            'App\\Traits\\Auditable',
        ],
    ],
];
```

**Environment Variables:**
```bash
# .env.local
TURBOMAKER_GENERATE_TESTS=true
TURBOMAKER_GENERATE_FACTORY=true

# .env.production  
TURBOMAKER_GENERATE_TESTS=false
TURBOMAKER_GENERATE_FACTORY=false
```

---

### 🎨 Custom Templates
Template customization examples:
- **📝 Custom stub files**
- **🏗️ Extended base classes**
- **🎯 Framework-specific** templates (Bootstrap, Tailwind)
- **🏢 Company-specific** coding standards

**Custom Model Template:**
```php
// resources/stubs/turbomaker/model.stub
<?php

namespace {{ namespace }};

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;
use App\Traits\Auditable;
{{ uses }}

class {{ class }} extends Model
{
    use SoftDeletes, Auditable;

    protected $fillable = [
        {{ fields }}
    ];

    protected $casts = [
        'created_at' => 'datetime',
        'updated_at' => 'datetime',
        'deleted_at' => 'datetime',
    ];

    {{ relationships }}
}
```

**Tailwind View Template:**
```blade
<!-- resources/stubs/turbomaker/view.index.stub -->
@extends('layouts.app')

@section('content')
<div class="container mx-auto px-4 py-8">
    <div class="flex justify-between items-center mb-6">
        <h1 class="text-3xl font-bold text-gray-900">{{ class }} Management</h1>
        <a href="{{ route('{{ variables }}.create') }}" 
           class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
            Create New {{ class }}
        </a>
    </div>
    <!-- Rest of the template -->
</div>
@endsection
```

---

## 🚀 Quick Start

Choose an example that matches your use case:

### 📚 For Learning TurboMaker
Start with the **Blog System** - it covers all basic concepts and relationships.

### 🌐 For API Development
Use the **API-Only Application** example for REST API best practices.

### 🏢 For Complex Applications
The **E-commerce System** shows advanced patterns and relationships.

### 🎨 For Customization
Check **Custom Templates** to learn how to modify generated code.

## 📋 Running Examples

Each example includes:
- ✅ Step-by-step generation commands
- 📝 Complete generated code samples
- 🗄️ Database migrations and seeders
- 🧪 Test suites
- 📚 Documentation

To try an example:

1. **Choose your example** based on your needs
2. **Follow the generation commands** in the correct order
3. **Review the generated code** to understand the patterns
4. **Run tests** to verify everything works
5. **Customize** as needed for your project

## 📁 Example Structure

Each example follows this structure:

```
example-name/
├── README.md              # Detailed instructions
├── commands.md            # All TurboMaker commands used
├── generated-code/        # Sample generated files
│   ├── Models/
│   ├── Controllers/
│   ├── tests/
│   └── ...
├── database/              # Migrations and seeders
├── config/                # Configuration files (if custom)
└── documentation/         # Additional documentation
```

## 💡 Tips for Using Examples

### 1. 🎯 Start Simple
Begin with basic examples before attempting complex ones

### 2. 🔍 Understand the Commands
Review the commands used to understand the options

### 3. 🛠️ Customize
Adapt examples to your specific requirements

### 4. 🧪 Test Everything
Run tests to verify the generated code works

### 5. 📖 Learn Patterns
Study the relationship patterns and code organization

## 🎓 Advanced Patterns

### 🔗 Complex Relationships
Learn how to handle multi-level relationships:
```bash
# Order -> OrderItem -> Product -> Category
php artisan turbo:make Category --has-many=Product
php artisan turbo:make Product --belongs-to=Category --has-many=OrderItem
php artisan turbo:make Order --has-many=OrderItem
php artisan turbo:make OrderItem --belongs-to=Order --belongs-to=Product
```

### 🏗️ Service Layer Pattern
Generate complete service architectures:
```bash
php artisan turbo:make Order --services --actions --observers --tests
```

### 🧪 Test-Driven Development
Generate tests first, then implement:
```bash
php artisan turbo:test Product --feature --unit
php artisan turbo:make Product --api --policies
```

## 🔧 Automation Scripts

### 📦 Batch Generation Script
```bash
#!/bin/bash
# generate-blog.sh

echo "Generating Blog System..."

php artisan turbo:make User --has-many=Post --has-many=Comment --policies --tests --factory
php artisan turbo:make Category --has-many=Post --tests --factory
php artisan turbo:make Post --belongs-to=User --belongs-to=Category --has-many=Comment --policies --tests --factory --seeder
php artisan turbo:make Comment --belongs-to=Post --belongs-to=User --policies --tests --factory

echo "Blog system generated successfully!"
echo "Run 'php artisan migrate --seed' to set up the database."
```

### 🧪 Test Generation Script
```bash
#!/bin/bash
# generate-tests.sh

MODELS=("User" "Post" "Category" "Comment")

for model in "${MODELS[@]}"; do
    echo "Generating tests for $model..."
    php artisan turbo:test "$model" --feature --unit --force
done

echo "All tests generated!"
```

---

**Laravel TurboMaker** - Examples Collection

[🏠 Home](Home) | [📖 Getting Started](Getting-Started) | [🎮 Commands](Commands) | [🔗 Relationships](Relationships)

Happy coding! 🚀
