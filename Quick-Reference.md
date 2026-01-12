# Quick Reference

This page provides quick access to common patterns, decisions, and best practices used throughout the Forager project. Perfect for developers looking for quick answers without diving into full documentation.

**Topics**: Core Data, CloudKit, SwiftUI, Services, Performance, Testing

---

## 🏗️ Core Data Patterns

### Creating Managed Objects

**Always use ManagedObjectFactory** (M7.2.3+):
```swift
// ✅ Correct - Automatic store assignment
let recipe = ManagedObjectFactory.createRecipe(
    in: viewContext,
    scope: .household(household)
)

// ❌ Wrong - Manual creation risks wrong store
let recipe = Recipe(context: viewContext)
```

**Why**: ManagedObjectFactory automatically assigns objects to the correct store (private vs shared) based on scope.

---

### Household-Scoped Data

**All 8 entities are household-scoped**:
- GroceryItem, Recipe, WeeklyList, MealPlan
- Tag, Ingredient, GroceryListItem, IngredientTemplate

**Pattern**:
```swift
protocol HouseholdScoped: NSManagedObject {
    var household: Household? { get set }
}

enum DataScope {
    case personal          // → Private store (forager.sqlite)
    case household(Household)  // → Shared store (forager_shared.sqlite)
}
```

**Source**: [ADR 008: Shared Zone Architecture](https://github.com/rfhayn/forager/blob/main/docs/architecture/008-shared-zone-architecture.md)

---

### Querying Data

**Always use fetchLimit and predicates**:
```swift
// ✅ Correct - Limited, sorted, efficient
let fetchRequest: NSFetchRequest<Category> = Category.fetchRequest()
fetchRequest.predicate = NSPredicate(format: "household == %@", household)
fetchRequest.sortDescriptors = [NSSortDescriptor(keyPath: \Category.sortOrder, ascending: true)]
fetchRequest.fetchLimit = 100
let categories = try context.fetch(fetchRequest)

// ❌ Wrong - Fetches all objects, poor performance
let allCategories = try context.fetch(Category.fetchRequest())
```

**Target**: All queries < 0.1s

**Source**: [06: Core Data Performance](https://github.com/rfhayn/forager/blob/main/docs/learning-notes/06-story-1-2-5-core-data-performance-and-architecture.md)

---

### Core Data Model Changes

**Process** (from ADR 007):
1. Create new model version in Xcode
2. Mark new version as current
3. Make additive changes when possible
4. Update both +CoreDataClass AND +CoreDataProperties files (Manual/None codegen)
5. Test lightweight migration thoroughly

**Critical**: Model changes don't auto-update Swift files with Manual/None codegen!

**Source**: [ADR 007: Core Data Change Process](https://github.com/rfhayn/forager/blob/main/docs/architecture/007-core-data-change-process.md)

---

### Saving Changes

**Service ownership pattern** (M7.5 goal):
```swift
// ✅ Correct - Service owns the save
class RecipeService {
    func createRecipe(...) -> Recipe {
        let recipe = ManagedObjectFactory.createRecipe(...)
        // ... configure recipe
        try context.save()
        return recipe
    }
}

// ❌ Wrong - View calls save directly
// Leads to inconsistent state management
try context.save()
```

**Source**: [M7 PRD v2.2](https://github.com/rfhayn/forager/blob/main/docs/prds/milestone-7-cloudkit-sync-external-testflight.md)

---

## ☁️ CloudKit Patterns

### Dual-Store Architecture

**Private Store** (`forager.sqlite`):
- Personal data before joining household
- Syncs via CloudKit private database

**Shared Store** (`forager_shared.sqlite`):
- All household data after joining
- Syncs via CloudKit shared database

**Source**: [CloudKit Implementation](CloudKit-Implementation)

---

### CloudKit Share Creation

**Critical pattern** (fixed in M7.2.3):
```swift
// ✅ Correct - Save after share creation
let (_, share, _) = try container.share([household], to: nil)
household.cloudKitShare = share
try viewContext.save()  // CRITICAL - Don't forget!

// ❌ Wrong - Share created but never persisted
let (_, share, _) = try container.share([household], to: nil)
// Missing save() means share never syncs to CloudKit
```

**Why**: Without `context.save()`, the CKShare exists in memory but never persists to Core Data or CloudKit.

**Source**: [M7.2.3 CloudKit Hardening PRD](https://github.com/rfhayn/forager/blob/main/docs/prds/m7.2.3-cloudkit-hardening-household-repositories.md)

---

### CloudKit Sync Monitoring

**CloudKitSyncMonitor pattern**:
```swift
NotificationCenter.default.addObserver(
    forName: NSPersistentCloudKitContainer.eventChangedNotification,
    object: nil,
    queue: .main
) { notification in
    // Handle sync events
}
```

**Sync Status**: synced, error, notSynced

**Source**: [M7.1 CloudKit Sync Foundation](https://github.com/rfhayn/forager/blob/main/docs/learning-notes/22-m7.1.1-cloudkit-schema-validation.md)

---

### Race Condition Prevention

**Serial queue synchronization**:
```swift
static let setupQueue = DispatchQueue(label: "com.forager.persistence.setup")

setupQueue.sync {
    // Setup operations that must be atomic
    // Prevents observer/timeout races
}
```

**Why**: Prevents race conditions between CloudKit observers and timeout handlers.

**Source**: [27: CloudKit Sync Debugging](https://github.com/rfhayn/forager/blob/main/docs/m7-docs/27-m7-cloudkit-sync-debugging.md)

---

### Deduplication Pattern

**Dedupe-after-creation** (Apple recommended):
```swift
// 1. Let CloudKit import complete
// 2. Observe import completion
// 3. Then deduplicate

NotificationCenter.default.addObserver(
    forName: NSPersistentCloudKitContainer.eventChangedNotification,
    ...
) { notification in
    if event.type == .import && event.succeeded {
        CategoryDeduplicator.shared.deduplicateIfNeeded(in: context)
    }
}
```

**Target**: <60s convergence for multi-device launches

**Source**: [Phase 3.8 Session Summary](https://github.com/rfhayn/forager/blob/main/docs/m7-docs/m7.2.3-phase3.8-session-summary.md)

---

## 🎨 SwiftUI Patterns

### Sheet Presentation

**Use `.sheet(item:)` for dynamic content**:
```swift
// ✅ Correct - Works reliably
.sheet(item: $selectedRecipe) { recipe in
    RecipeDetailSheet(recipe: recipe)
}

// ❌ Wrong - Can show blank sheet
.sheet(isPresented: $showRecipe) {
    if let recipe = selectedRecipe {
        RecipeDetailSheet(recipe: recipe)
    }
}
```

**Why**: `.sheet(item:)` ensures the sheet has data before presentation.

**Source**: [17: Calendar Meal Planning](https://github.com/rfhayn/forager/blob/main/docs/learning-notes/17-m4.2-calendar-meal-planning.md)

---

### Navigation State Management

**Observable pattern** (M7.5 cleanup target):
```swift
@Observable
class NavigationState {
    var selectedRecipe: Recipe?
    var selectedList: WeeklyList?
    // ... other navigation state
}
```

**Source**: [M7 PRD v2.2](https://github.com/rfhayn/forager/blob/main/docs/prds/milestone-7-cloudkit-sync-external-testflight.md)

---

### Performance - 60fps Target

**Key principles**:
- No heavy operations on main thread
- Use `@FetchRequest` for Core Data queries
- Lazy loading for large lists
- Background context for bulk operations

**Target**: All UI interactions maintain 60fps

**Source**: [M1-M4 Performance Standards](https://github.com/rfhayn/forager/blob/main/docs/learning-notes/06-story-1-2-5-core-data-performance-and-architecture.md)

---

## 🔧 Service Architecture

### Singleton Pattern

**Standard service pattern**:
```swift
protocol RecipeServiceProtocol {
    func createRecipe(...) -> Recipe
    func updateRecipe(...)
    func deleteRecipe(...)
}

class RecipeService: RecipeServiceProtocol {
    static let shared = RecipeService()
    private init() {}

    // Service methods...
}
```

**Why**: Shared state across app, easy testing with protocols.

**Source**: [ADR 005: Phase 1 Performance Services Architecture](https://github.com/rfhayn/forager/blob/main/docs/architecture/005-phase-1-performance-services-architecture.md)

---

### Service Ownership

**Each service owns its domain**:
- `PersistenceController`: Core Data stack, CloudKit setup
- `HouseholdService`: Household and member management
- `RecipeService`: Recipe CRUD operations
- `MealPlanService`: Meal planning operations
- `IngredientParsingService`: Ingredient parsing
- `QuantityMergeService`: Quantity consolidation
- `UserPreferencesService`: Settings and preferences

**Source**: [ADR 005](https://github.com/rfhayn/forager/blob/main/docs/architecture/005-phase-1-performance-services-architecture.md)

---

### Background Context Pattern

**For bulk operations**:
```swift
let backgroundContext = container.newBackgroundContext()
backgroundContext.perform {
    // Bulk operations here
    try backgroundContext.save()
}
```

**When to use**: Bulk imports, migrations, consolidation operations

**Source**: [M7.2.3 Persistence Decomposition](https://github.com/rfhayn/forager/blob/main/docs/m7-docs/M7.2.3-PHASE1-SESSION-SUMMARY.md)

---

## 🚀 Performance Targets

### Strict Performance Standards

| Operation | Target | Typical Achieved |
|-----------|--------|------------------|
| Core Data queries | < 0.1s | < 0.05s |
| Search | < 0.2s | < 0.15s |
| Autocomplete | < 0.1s | < 0.08s |
| Ingredient parsing | < 0.05s | < 0.03s |
| Recipe scaling | < 0.5s | < 0.4s |
| Consolidation analysis | < 0.5s | < 0.3s |
| CloudKit sync | < 5s | < 5s |
| UI responsiveness | 60fps | 60fps |

**Validation**: All targets met or exceeded across 119+ hours

**Source**: [README Performance Metrics](https://github.com/rfhayn/forager/blob/main/README.md)

---

## 📏 Common Data Patterns

### Category Sort Order

**Pattern**: Int16 sortOrder property
```swift
// Drag-and-drop updates sortOrder
category.sortOrder = Int16(newIndex)

// Query by sortOrder
fetchRequest.sortDescriptors = [
    NSSortDescriptor(keyPath: \Category.sortOrder, ascending: true)
]
```

**Why**: User-controlled ordering matching actual shopping path.

**Source**: [ADR 002: Custom Category Sort Order](https://github.com/rfhayn/forager/blob/main/docs/architecture/002-custom-category-sort-order.md)

---

### Structured Quantities

**Properties**:
- `amount: Double?` - Numeric quantity
- `unit: String?` - Unit of measurement
- `rawQuantity: String` - Original user input

**Pattern**:
```swift
// Parse input
let parsed = IngredientParsingService.shared.parse("2 cups flour")
item.amount = parsed.amount
item.unit = parsed.unit
item.rawQuantity = parsed.rawQuantity

// Display
let display = item.displayQuantity  // "2 cups" or "2 cups" with fraction
```

**Source**: [14: Structured Quantities](https://github.com/rfhayn/forager/blob/main/docs/learning-notes/14-m3-phase1-2-structured-quantities.md)

---

### Template Normalization

**Pattern**: Lowercase names for matching
```swift
// Create/find template
let normalizedName = name.lowercased()
let template = IngredientTemplateService.shared
    .findOrCreate(name: normalizedName, category: category)

// Soft link (name-based, not foreign key)
ingredient.templateName = template.name
```

**Why**: Prevents "Butter" vs "butter" duplication.

**Source**: [ADR 006: Consolidate Staples and Ingredients](https://github.com/rfhayn/forager/blob/main/docs/architecture/006-consolidate-staples-and-ingredients.md)

---

## 🧪 Testing Patterns

### Computed Properties for Validation

**Pattern**: 75+ computed properties
```swift
extension Recipe {
    var isValid: Bool {
        return !name.isEmpty && !ingredients.isEmpty
    }

    var ingredientCount: Int {
        return ingredients?.count ?? 0
    }
}
```

**Why**: Encapsulates validation logic, easy to test.

**Source**: [M3.5 Foundation Validation](https://github.com/rfhayn/forager/blob/main/docs/prds/complete/milesteone-3-qty-mgmt-prd.md)

---

### Test Suite Organization

**Structure**:
- Unit tests for services (target: 50%+ coverage)
- Integration tests for Core Data operations
- Performance tests for strict targets
- UI tests for critical paths

**Source**: [M6 PRD: Testing Foundation](https://github.com/rfhayn/forager/blob/main/docs/prds/milestone-6-testing-foundation-ai-augmentation.md)

---

## 🐛 Common Pitfalls

### CloudKit Issues

**Problem**: UICloudSharingController broken on iOS 18.x
**Solution**: Bypass entirely, use public link sharing with ShareSheet

**Problem**: CloudKit propagation delays
**Solution**: 30-second retry with 5-second intervals (not 3 seconds)

**Problem**: Share not persisting to CloudKit
**Solution**: Always call `context.save()` after `container.share()`

**Source**: [33: Device B Bug Fixes](https://github.com/rfhayn/forager/blob/main/docs/m7-docs/33-m7.2.2-device-b-bug-fixes.md)

---

### Core Data Issues

**Problem**: "Wrong store" errors
**Solution**: Use ManagedObjectFactory for automatic store assignment

**Problem**: Stale object references
**Solution**: Use ObjectID-based patterns, not direct references

**Problem**: N+1 query problems
**Solution**: Use batch fetching with relationshipKeyPathsForPrefetching

**Source**: [M7.2.3 CloudKit Hardening](https://github.com/rfhayn/forager/blob/main/docs/prds/m7.2.3-cloudkit-hardening-household-repositories.md)

---

### SwiftUI Issues

**Problem**: Blank sheets appearing
**Solution**: Use `.sheet(item:)` instead of `.sheet(isPresented:)`

**Problem**: Navigation state not updating
**Solution**: Use `@Observable` and proper state management

**Source**: [17: Calendar Meal Planning](https://github.com/rfhayn/forager/blob/main/docs/learning-notes/17-m4.2-calendar-meal-planning.md)

---

## 📊 Development Best Practices

### Phase-Based Planning

**Pattern**: 45-90 minute phases
- Clear deliverable per phase
- Validation after each phase
- Time tracking for accuracy

**Result**: 89% planning accuracy

**Source**: [Milestones Overview](Milestones-Overview)

---

### Zero Technical Debt

**Principles**:
- Fix only what's blocking
- Document debt for later
- Maintain clean architecture
- Never compromise on performance

**Result**: Zero technical debt across 119+ hours

**Source**: [ADR 001: Selective Technical Improvements](https://github.com/rfhayn/forager/blob/main/docs/architecture/001-selective-technical-improvements.md)

---

### Documentation-Driven Development

**Pattern**:
- Write PRD before coding
- Document decisions in ADRs
- Create learning notes after completion
- Update requirements with traceability

**Result**: 22+ learning notes, 8 ADRs, 13+ PRDs

**Source**: [Learning Notes Index](Learning-Notes-Index)

---

### External Validation

**M7.2.3 Pattern**:
1. Write detailed PRD with API signatures
2. Submit to ChatGPT and Gemini for review
3. Fix identified bugs BEFORE implementation
4. Result: "Gold Standard" validation

**Prevented**: 4 critical bugs before coding

**Source**: [M7.2.3 PRD v2.2 FINAL](https://github.com/rfhayn/forager/blob/main/docs/prds/m7.2.3-cloudkit-hardening-household-repositories.md)

---

## 🔍 Quick Lookup

### Find Information By...

**Topic**:
- Core Data → [Learning Notes](Learning-Notes-Index), [ADR 007](https://github.com/rfhayn/forager/blob/main/docs/architecture/007-core-data-change-process.md)
- CloudKit → [CloudKit Implementation](CloudKit-Implementation), [ADR 008](https://github.com/rfhayn/forager/blob/main/docs/architecture/008-shared-zone-architecture.md)
- Services → [ADR 005](https://github.com/rfhayn/forager/blob/main/docs/architecture/005-phase-1-performance-services-architecture.md)
- UI Patterns → [Learning Notes M4](https://github.com/rfhayn/forager/blob/main/docs/learning-notes/17-m4.2-calendar-meal-planning.md)

**Milestone**:
- M1-M5 → [Milestones Overview](Milestones-Overview)
- M7 → [CloudKit Implementation](CloudKit-Implementation)
- All → [Learning Notes Index](Learning-Notes-Index)

**Problem**:
- Performance → [ADR 005](https://github.com/rfhayn/forager/blob/main/docs/architecture/005-phase-1-performance-services-architecture.md), [Learning Note 06](https://github.com/rfhayn/forager/blob/main/docs/learning-notes/06-story-1-2-5-core-data-performance-and-architecture.md)
- Sync Issues → [CloudKit Debugging](https://github.com/rfhayn/forager/blob/main/docs/m7-docs/27-m7-cloudkit-sync-debugging.md)
- Race Conditions → [CloudKit Debugging](https://github.com/rfhayn/forager/blob/main/docs/m7-docs/27-m7-cloudkit-sync-debugging.md)

---

## 💡 Key Architectural Decisions

### Why Dual-Store Architecture?

**Decision**: Separate private and shared stores
**Rationale**: Clean separation of personal vs household data, prevents leakage
**Trade-off**: More complexity vs better security and control

**Source**: [ADR 008: Shared Zone Architecture](https://github.com/rfhayn/forager/blob/main/docs/architecture/008-shared-zone-architecture.md)

---

### Why Household-Scoped Everything?

**Decision**: ALL 8 entities household-scoped (no special cases)
**Rationale**: One consistent pattern, security-first, prevents data leakage
**Trade-off**: Requires household even for personal use vs simpler for some users

**Source**: [ADR 008](https://github.com/rfhayn/forager/blob/main/docs/architecture/008-shared-zone-architecture.md)

---

### Why Template System?

**Decision**: Single IngredientTemplate for all ingredients
**Rationale**: Prevents duplication, enables normalization, better autocomplete
**Trade-off**: More complex initially vs cleaner data long-term

**Source**: [ADR 006: Consolidate Staples and Ingredients](https://github.com/rfhayn/forager/blob/main/docs/architecture/006-consolidate-staples-and-ingredients.md)

---

### Why Custom Category Ordering?

**Decision**: User-controlled sortOrder (not alphabetical)
**Rationale**: Matches personal shopping path, core competitive advantage
**Trade-off**: More UI complexity vs revolutionary UX improvement

**Source**: [ADR 004: Revolutionary Store Layout Optimization](https://github.com/rfhayn/forager/blob/main/docs/architecture/004-revolutionary-store-layout-optimization.md)

---

## 📚 Common Code Snippets

### Fetch with Household Filter
```swift
let fetchRequest: NSFetchRequest<Recipe> = Recipe.fetchRequest()
fetchRequest.predicate = NSPredicate(
    format: "household == %@",
    argumentArray: [household]
)
fetchRequest.sortDescriptors = [
    NSSortDescriptor(keyPath: \Recipe.name, ascending: true)
]
let recipes = try context.fetch(fetchRequest)
```

---

### Create with Automatic Store Assignment
```swift
let recipe = ManagedObjectFactory.createRecipe(
    in: viewContext,
    scope: .household(household)
)
recipe.name = "Chocolate Cake"
// Recipe automatically in shared store
```

---

### Parse Ingredient Quantity
```swift
let parsed = IngredientParsingService.shared.parse("2 1/2 cups flour")
ingredient.amount = parsed.amount  // 2.5
ingredient.unit = parsed.unit      // "cups"
ingredient.name = parsed.name      // "flour"
ingredient.rawQuantity = "2 1/2 cups"
```

---

### CloudKit Share Creation
```swift
// Create household
let household = Household(context: viewContext)
household.name = "Smith Family"
try viewContext.save()

// Create share
let (_, share, _) = try container.share([household], to: nil)
household.cloudKitShare = share
try viewContext.save()  // Critical!

// Generate public URL
let url = share.url
```

---

## 🎯 Success Metrics

### Planning Accuracy: 89%
- Consistent time estimation across milestones
- Phase-based approach improves accuracy
- M7.2.2 exception due to iOS 18.x bugs

### Performance: 100% Targets Met
- All operations < 0.5s maintained
- CloudKit sync < 5s achieved
- 60fps UI maintained

### Quality: Zero Technical Debt
- Clean architecture throughout
- No breaking changes in 119+ hours
- 100% build success rate

**Source**: [Milestones Overview](Milestones-Overview), [README](https://github.com/rfhayn/forager/blob/main/README.md)

---

**Need More Details?** Explore the full documentation:
- [Learning Notes Index](Learning-Notes-Index) - Implementation journey
- [Architecture Decisions](Architecture-Decisions) - Why decisions were made
- [CloudKit Implementation](CloudKit-Implementation) - M7 complete documentation
- [PRDs & Requirements](PRDs-and-Requirements) - Detailed specifications
