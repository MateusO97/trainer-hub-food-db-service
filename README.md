# 🍎 Food Database Service

[![Kotlin](https://img.shields.io/badge/Kotlin-1.9.22-7F52FF?style=flat&logo=kotlin)](https://kotlinlang.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.3-6DB33F?style=flat&logo=springboot)](https://spring.io/projects/spring-boot)
[![Status](https://img.shields.io/badge/Status-Not_Started-red?style=flat)](#)

Comprehensive food database with nutritional information and search capabilities for Trainer Hub platform.

---

## 🔗 Trainer Hub Ecosystem

**📚 [Documentation Hub](https://github.com/MateusO97/trainer-hub-docs)** | **🗺️ [Ecosystem Map](https://github.com/MateusO97/trainer-hub-docs/blob/master/ECOSYSTEM-MAP.md)** | **📋 [All Repositories](https://github.com/MateusO97/trainer-hub-docs/blob/master/REPOSITORIES.md)** | **🔌 [API Contracts](https://github.com/MateusO97/trainer-hub-docs/blob/master/docs/API-CONTRACTS.md)**

---

## 📋 Overview

The **Food DB Service** provides a comprehensive database of foods with detailed nutritional information:
- Pre-loaded data from USDA, TACO, and other sources
- Full-text search with filters (name, brand, category, barcode)
- Complete nutritional data (macros, micros, vitamins, minerals)
- Multiple serving units with conversions
- User-created custom foods
- Food verification system

This service is part of **Wave 1** (foundational services) with no business logic dependencies beyond Auth Service.

---

## ✨ Features

- ✅ 500,000+ pre-loaded foods from verified sources
- ✅ Advanced search (name, brand, category, barcode)
- ✅ Complete nutrition data (30+ nutrients tracked)
- ✅ Multiple serving units (g, ml, cups, tablespoons, pieces)
- ✅ User custom foods with moderation
- ✅ Barcode scanning support (EAN-13, UPC-A)
- ✅ Food categories & classifications
- ✅ Alternative names & localization (PT-BR, EN)
- ✅ Redis caching for fast lookups

---

## 🏗️ Architecture

**Port**: `8083`  
**Database**: PostgreSQL (with full-text search extensions)  
**Cache**: Redis  
**Pattern**: Clean Architecture (Controller → Service → Repository → Entity)

### Dependencies
- **Auth Service** (8081) - Token validation

### Data Sources
- USDA FoodData Central
- TACO (Brazilian Food Composition Table)
- OpenFoodFacts (barcode data)
- User-contributed custom foods

### API Endpoints

```
GET    /api/v1/foods/search?q={query}&limit={limit}&category={cat}
GET    /api/v1/foods/{foodId}
GET    /api/v1/foods/barcode/{barcode}
GET    /api/v1/foods/categories
POST   /api/v1/foods/custom (create user food)
GET    /api/v1/foods/user/{userId} (user's custom foods)
PATCH  /api/v1/foods/custom/{foodId}
DELETE /api/v1/foods/custom/{foodId}
POST   /api/v1/foods/{foodId}/verify (admin only)
```

---

## 🚀 Quick Start

```bash
# Clone repository
git clone https://github.com/MateusO97/trainer-hub-food-db-service.git
cd trainer-hub-food-db-service

# Start dependencies (PostgreSQL + Redis)
docker-compose up -d

# Load initial food database (may take 5-10 minutes)
./gradlew loadFoodData

# Build and run
./gradlew bootRun

# Run tests
./gradlew test

# Check code quality
./gradlew ktlintCheck detekt
```

---

## 🗄️ Database Schema

### Tables
- `foods` - Main food entries with nutrition data
- `food_categories` - Classification system
- `food_nutrients` - Detailed micronutrient data
- `alternative_units` - Serving size conversions
- `custom_foods` - User-created entries
- `barcodes` - EAN/UPC barcode mappings

### Indexes
- Full-text search on `foods.name`, `foods.brand`
- GIN index on `foods.search_vector` (tsvector)
- B-tree on `foods.category_id`, `barcodes.code`

See full schema in `src/main/resources/db/migration/V1__initial_schema.sql`

---

## 📊 Nutritional Data Tracked

### Macronutrients
Calories, Protein, Carbohydrates, Fiber, Sugar, Fat, Saturated Fat, Trans Fat, Cholesterol

### Micronutrients (30+)
Vitamins: A, B1, B2, B3, B6, B12, C, D, E, K, Folate  
Minerals: Calcium, Iron, Magnesium, Phosphorus, Potassium, Sodium, Zinc, Copper, Manganese, Selenium

---

## 📚 Documentation

- **[API Contract](https://github.com/MateusO97/trainer-hub-docs/blob/master/docs/API-CONTRACTS.md#3-food-db-service-apis)** - Detailed API specification
- **[Architecture](https://github.com/MateusO97/trainer-hub-docs/blob/master/docs/02-ARCHITECTURE.md)** - Overall system design
- **[Engineering Standards](https://github.com/MateusO97/trainer-hub-docs/blob/master/docs/INFRASTRUCTURE/)** - Coding guidelines

---

## 🧪 Testing

- **Unit Tests**: ≥80% coverage required
- **Integration Tests**: TestContainers for PostgreSQL with full-text search
- **Performance Tests**: Search latency < 200ms p95

```bash
./gradlew test jacocoTestReport
open build/reports/jacoco/test/html/index.html
```

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Kotlin 1.9.22 |
| Framework | Spring Boot 3.2.3 |
| Database | PostgreSQL 15 (with pg_trgm extension) |
| Cache | Redis 7.0 |
| Build Tool | Gradle 8.6 |
| Testing | JUnit 5, Mockito, TestContainers |
| Linting | ktlint 11.6.1, detekt 1.23.0 |
| Documentation | SpringDoc OpenAPI 2.3.0 |

---

## 🤝 Contributing

See [Git Workflow](https://github.com/MateusO97/trainer-hub-docs/blob/master/docs/INFRASTRUCTURE/GIT-WORKFLOW.md) and [Coding Standards](https://github.com/MateusO97/trainer-hub-docs/blob/master/docs/INFRASTRUCTURE/CODING-STANDARDS.md).

1. Create feature branch: `git checkout -b feature/FOOD-001-description`
2. Implement with tests (≥80% coverage)
3. Run linting: `./gradlew ktlintCheck detekt`
4. Create PR following [PR Standards](https://github.com/MateusO97/trainer-hub-docs/blob/master/docs/INFRASTRUCTURE/PR-STANDARDS.md)
5. Wait for CI/CD and code review

---

## 📄 License

MIT License - See [LICENSE](LICENSE)

---

**Part of [Trainer Hub Platform](https://github.com/MateusO97/trainer-hub-docs)** 🏋️
