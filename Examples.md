# 💡 Examples - TurboMaker V2.1.0

This page showcases practical examples demonstrating the power of **Fragment Architecture** and **65+ enterprise field types** in Laravel TurboMaker V2.1.0.

## 🧩 Fragment Architecture Examples

### ⚡ Performance Demonstration

**Traditional V2.0 vs Fragment Architecture V2.1.0:**

```bash
# Traditional approach (V2.0)
time php artisan turbo:make Product
# real    0m2.341s

# Fragment Architecture (V2.1.0)  
time php artisan turbo:fragments Product --analyze
# real    0m0.087s (96% faster!)
```

## 🎯 Enterprise Examples with V2.1.0 Field Types

### 💰 Financial/E-commerce System
A complete e-commerce system showcasing V2.1.0 enterprise features:

**Schema: `product.yaml`**
```yaml
core:
  model: Product
  table: products
  fields:
    id:
      type: uuid
      primary: true
    
    name:
      type: string
      length: 255
      rules: ['required', 'min:3', 'max:255']
      index: true
    
    price:
      type: money
      currency: EUR
      precision: 2
      rules: ['required', 'numeric', 'min:0.01']
    
    category:
      type: enum
      values: ['electronics', 'clothing', 'books', 'home']
      default: 'electronics'
      index: true
    
    location:
      type: point
      spatial_index: true
      nullable: true
    
    inventory_data:
      type: encrypted
      nullable: true
  
  relations:
    orders:
      type: belongsToMany
      model: App\Models\Order
      pivot_table: order_product
```

**Fragment Generation:**
```bash
php artisan turbo:fragments Product --enterprise --analyze

# Output:
✅ Schema parsed: 8ms
✅ Enterprise field types processed: 15ms
✅ 13 component fragments generated: 32ms
✅ Security validation passed: 6ms
📊 Total: 61ms (97% faster than traditional)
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
Generate modules with comprehensive testing:
```bash
php artisan turbo:make Product --tests --factory --api --policies
```

## � Schema-Based Examples (V2)

### 🛒 E-commerce Product Schema
Complete e-commerce product with all V2 features:

**Schema File (`resources/schemas/product.schema.yml`):**
```yaml
name: "Product"
table_name: "products"

fields:
  name:
    type: string
    length: 255
    nullable: false
    validation: ["min:3", "max:255"]
    index: true
    
  slug:
    type: string
    length: 255
    unique: true
    validation: ["regex:/^[a-z0-9-]+$/"]
    
  description:
    type: longText
    nullable: true
    
  price:
    type: decimal
    attributes: { precision: 10, scale: 2 }
    validation: ["numeric", "min:0"]
    
  compare_price:
    type: decimal
    attributes: { precision: 10, scale: 2 }
    nullable: true
    validation: ["numeric", "min:0"]
    
  cost_price:
    type: decimal
    attributes: { precision: 10, scale: 2 }
    nullable: true
    validation: ["numeric", "min:0"]
    
  sku:
    type: string
    length: 100
    unique: true
    nullable: true
    
  barcode:
    type: string
    length: 100
    nullable: true
    
  stock_quantity:
    type: integer
    default: 0
    validation: ["min:0"]
    
  weight:
    type: decimal
    attributes: { precision: 8, scale: 2 }
    nullable: true
    validation: ["numeric", "min:0"]
    
  dimensions:
    type: json
    nullable: true
    comment: "Length, width, height in cm"
    
  is_active:
    type: boolean
    default: true
    
  is_featured:
    type: boolean
    default: false
    
  meta_title:
    type: string
    length: 60
    nullable: true
    
  meta_description:
    type: string
    length: 160
    nullable: true
    
  published_at:
    type: datetime
    nullable: true

relationships:
  category:
    type: belongsTo
    model: "Category"
    foreign_key: "category_id"
    
  brand:
    type: belongsTo
    model: "Brand"
    foreign_key: "brand_id"
    
  tags:
    type: belongsToMany
    model: "Tag"
    pivot_table: "product_tags"
    
  images:
    type: morphMany
    model: "Image"
    morph_name: "imageable"
    
  reviews:
    type: hasMany
    model: "Review"
    
  variants:
    type: hasMany
    model: "ProductVariant"
```

**Commands:**
```bash
# Create schema
php artisan turbo:schema create Product --template=ecommerce

# Generate from schema
php artisan turbo:from-schema Product --views --tests --factory --seeder --policies

# Validate schema
php artisan turbo:schema validate Product
```

### 👤 User Profile with Custom Fields
Advanced user system with custom field types:

**Schema File (`resources/schemas/user.schema.yml`):**
```yaml
name: "User"
table_name: "users"

fields:
  first_name:
    type: string
    length: 100
    nullable: false
    validation: ["min:2"]
    
  last_name:
    type: string
    length: 100
    nullable: false
    validation: ["min:2"]
    
  email:
    type: email
    unique: true
    
  phone:
    type: phone  # Custom field type
    nullable: true
    validation: ["phone:international"]
    
  birth_date:
    type: date
    nullable: true
    validation: ["before:today"]
    
  avatar_url:
    type: url
    nullable: true
    
  bio:
    type: text
    nullable: true
    validation: ["max:500"]
    
  location:
    type: coordinates  # Custom field type
    nullable: true
    
  website:
    type: url
    nullable: true
    
  social_links:
    type: json
    nullable: true
    
  preferences:
    type: json
    nullable: true
    
  is_verified:
    type: boolean
    default: false
    
  is_active:
    type: boolean
    default: true
    
  last_login_at:
    type: datetime
    nullable: true

relationships:
  posts:
    type: hasMany
    model: "Post"
    
  comments:
    type: hasMany
    model: "Comment"
    
  profile:
    type: hasOne
    model: "UserProfile"
```

### 📝 Blog Post with Advanced Features
Modern blog system using schema approach:

**Schema File (`resources/schemas/blog_post.schema.yml`):**
```yaml
name: "BlogPost"
table_name: "blog_posts"

fields:
  title:
    type: string
    length: 255
    nullable: false
    validation: ["min:3", "max:255"]
    index: true
    
  slug:
    type: slug  # Custom field type
    unique: true
    
  excerpt:
    type: text
    nullable: true
    validation: ["max:300"]
    
  content:
    type: longText
    nullable: false
    validation: ["min:10"]
    
  featured_image:
    type: url
    nullable: true
    
  status:
    type: string
    length: 20
    default: "draft"
    validation: ["in:draft,published,archived"]
    index: true
    
  reading_time:
    type: integer
    nullable: true
    validation: ["min:1"]
    comment: "Estimated reading time in minutes"
    
  view_count:
    type: unsignedBigInteger
    default: 0
    
  like_count:
    type: unsignedBigInteger
    default: 0
    
  seo_title:
    type: string
    length: 60
    nullable: true
    
  seo_description:
    type: string
    length: 160
    nullable: true
    
  featured_until:
    type: datetime
    nullable: true
    
  published_at:
    type: datetime
    nullable: true

relationships:
  author:
    type: belongsTo
    model: "User"
    foreign_key: "author_id"
    
  category:
    type: belongsTo
    model: "Category"
    
  tags:
    type: belongsToMany
    model: "Tag"
    pivot_table: "blog_post_tags"
    
  comments:
    type: hasMany
    model: "Comment"
    
  likes:
    type: morphMany
    model: "Like"
    morph_name: "likeable"
```

### 🏪 Order Management System
Complex order system demonstrating relationships:

**Schema File (`resources/schemas/order.schema.yml`):**
```yaml
name: "Order"
table_name: "orders"

fields:
  order_number:
    type: string
    length: 20
    unique: true
    
  status:
    type: string
    length: 20
    default: "pending"
    validation: ["in:pending,processing,shipped,delivered,cancelled"]
    index: true
    
  subtotal:
    type: money  # Custom field type
    validation: ["numeric", "min:0"]
    
  tax_amount:
    type: money
    validation: ["numeric", "min:0"]
    
  shipping_amount:
    type: money
    validation: ["numeric", "min:0"]
    
  discount_amount:
    type: money
    default: 0
    validation: ["numeric", "min:0"]
    
  total_amount:
    type: money
    validation: ["numeric", "min:0"]
    
  currency:
    type: string
    length: 3
    default: "USD"
    
  notes:
    type: text
    nullable: true
    
  shipped_at:
    type: datetime
    nullable: true
    
  delivered_at:
    type: datetime
    nullable: true

relationships:
  customer:
    type: belongsTo
    model: "User"
    foreign_key: "customer_id"
    
  items:
    type: hasMany
    model: "OrderItem"
    
  shipping_address:
    type: belongsTo
    model: "Address"
    foreign_key: "shipping_address_id"
    
  billing_address:
    type: belongsTo
    model: "Address"
    foreign_key: "billing_address_id"
    
  payments:
    type: hasMany
    model: "Payment"
```

## 🎨 Custom Field Type Examples

### 💰 Money Field Type
```php
// app/TurboMaker/FieldTypes/MoneyFieldType.php
class MoneyFieldType extends AbstractFieldType
{
    public function getMigrationDefinition(): string
    {
        $precision = $this->getAttribute('precision', 10);
        $scale = $this->getAttribute('scale', 2);
        
        return "decimal('{$this->name}', {$precision}, {$scale})";
    }
    
    public function getValidationRules(): array
    {
        return array_merge(parent::getValidationRules(), [
            'numeric',
            'min:0'
        ]);
    }
    
    public function getCastType(): ?string
    {
        return 'decimal:' . $this->getAttribute('scale', 2);
    }
}
```

### 📱 Phone Field Type
```php
// app/TurboMaker/FieldTypes/PhoneFieldType.php
class PhoneFieldType extends AbstractFieldType
{
    public function getMigrationDefinition(): string
    {
        $length = $this->getAttribute('length', 20);
        return "string('{$this->name}', {$length})";
    }
    
    public function getValidationRules(): array
    {
        $format = $this->getAttribute('format', 'international');
        return array_merge(parent::getValidationRules(), [
            "phone:{$format}"
        ]);
    }
    
    public function getFactoryDefinition(): string
    {
        return 'fake()->phoneNumber()';
    }
}
```

### 🗺️ Coordinates Field Type
```php
// app/TurboMaker/FieldTypes/CoordinatesFieldType.php
class CoordinatesFieldType extends AbstractFieldType
{
    public function getMigrationDefinition(): string
    {
        return "json('{$this->name}')";
    }
    
    public function getValidationRules(): array
    {
        return array_merge(parent::getValidationRules(), [
            'array',
            'required_array_keys:lat,lng'
        ]);
    }
    
    public function getCastType(): ?string
    {
        return 'array';
    }
    
    public function getFactoryDefinition(): string
    {
        return "['lat' => fake()->latitude(), 'lng' => fake()->longitude()]";
    }
}
```

## 🚀 V2 Workflow Examples

### 📋 Schema-First Development
```bash
# 1. Create schema with template
php artisan turbo:schema create Product --template=ecommerce

# 2. Customize schema in resources/schemas/product.schema.yml

# 3. Validate schema
php artisan turbo:schema validate Product

# 4. Generate complete module from schema
php artisan turbo:from-schema Product --views --tests --factory --seeder --policies

# 5. Run migrations
php artisan migrate --seed
```

### 🎨 Custom Field Type Development
```bash
# 1. Create custom field type
php artisan make:field-type Money

# 2. Register in config/turbomaker.php

# 3. Use in schema
# fields:
#   price:
#     type: money
#     attributes: { precision: 10, scale: 2 }

# 4. Generate from schema
php artisan turbo:from-schema Product
```

## �🔧 Automation Scripts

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
    echo "Generating module with tests for $model..."
    php artisan turbo:make "$model" --tests --factory --force
done

echo "All modules with tests generated!"
```

---

**Laravel TurboMaker** - Examples Collection

[🏠 Home](Home) | [📖 Getting Started](Getting-Started) | [🎮 Commands](Commands) | [🏷️ Field Types](Field-Types) | [🎨 Custom Field Types](Custom-Field-Types) | [📋 Schema System](Schema-System)

Happy coding! 🚀
