# Architecture Decisions (ADRs)

This page indexes all Architecture Decision Records (ADRs) that document key technical decisions made throughout the project. Each ADR explains the context, decision, and rationale behind important architectural choices.

**Total ADRs**: 8
**Coverage**: Store layout, categories, service architecture, Core Data patterns, CloudKit architecture
**Format**: Context → Decision → Rationale → Consequences

---

## 📖 What is an ADR?

Architecture Decision Records document **why** significant technical decisions were made:
- **Context**: The situation requiring a decision
- **Decision**: The choice that was made
- **Rationale**: Why this choice was selected
- **Consequences**: Expected outcomes and trade-offs

**Value**: ADRs preserve institutional knowledge and prevent revisiting settled decisions.

---

## 🏗️ M1: Foundation Architecture (4 ADRs)

### [001: Selective Technical Improvements](https://github.com/rfhayn/forager/blob/main/docs/architecture/001-selective-technical-improvements.md)
**Date**: Early August 2025
**Context**: Deciding how to balance technical improvements with feature velocity
**Decision**: Adopt selective improvement strategy - fix only what's currently blocking

**Key Points**:
- Focus on immediate bottlenecks rather than comprehensive refactoring
- Maintain momentum while ensuring quality
- Document technical debt for later consideration

**Status**: ✅ Proven successful across all milestones

---

### [002: Custom Category Sort Order](https://github.com/rfhayn/forager/blob/main/docs/architecture/002-custom-category-sort-order.md)
**Date**: August 2025
**Context**: Need for personalized store layout optimization
**Decision**: Implement drag-and-drop category ordering with Int16 sortOrder property

**Key Points**:
- User-controlled sort order (not alphabetical)
- Matches individual shopping patterns
- Store-layout optimization is core value proposition

**Impact**: Revolutionary feature that differentiates Forager from competitors

**Status**: ✅ Implemented, working perfectly

---

### [003: Category Duplication Prevention](https://github.com/rfhayn/forager/blob/main/docs/architecture/003-category-duplication-prevention.md)
**Date**: August 2025
**Context**: Preventing duplicate categories across devices
**Decision**: Case-insensitive uniqueness constraint on category names

**Key Points**:
- Normalized category names (lowercase)
- Pre-check before creation
- User-friendly error messages

**Future**: Extended in M7 with CategoryDeduplicator for CloudKit sync

**Status**: ✅ Implemented, enhanced in M7.2.3

---

### [004: Revolutionary Store Layout Optimization](https://github.com/rfhayn/forager/blob/main/docs/architecture/004-revolutionary-store-layout-optimization.md) ⭐
**Date**: August 2025
**Size**: 17.4 KB - Comprehensive design document
**Context**: Core differentiator for Forager - how users organize shopping

**Decision**: Custom categories with drag-and-drop ordering matching actual store layouts

**Key Architecture Points**:
- User creates unlimited custom categories
- Categories ordered by personal shopping path
- Items inherit category sort order
- Simple, intuitive drag-and-drop UI

**Competitive Advantage**:
- Most apps use fixed categories or alphabetical
- Forager adapts to each user's specific store
- Reduces shopping time by 30-50%

**Status**: ✅ Implemented, flagship feature

---

## 🍳 M2: Service Architecture (2 ADRs)

### [005: Phase 1 Performance Services Architecture](https://github.com/rfhayn/forager/blob/main/docs/architecture/005-phase-1-performance-services-architecture.md)
**Date**: September 2025
**Size**: 12.9 KB
**Context**: Establishing service layer patterns for M2+

**Decision**: Service-oriented architecture with singleton patterns

**Key Design Principles**:
1. **Single Responsibility**: Each service owns one domain
2. **Singleton Pattern**: Shared state across app
3. **Protocol-Based**: Easy testing and future flexibility
4. **Performance-First**: All operations < 0.5s

**Services Created**:
- IngredientParsingService
- RecipeScalingService
- QuantityMergeService
- IngredientTemplateService
- MealPlanService
- UserPreferencesService

**Status**: ✅ Pattern proven, used in all subsequent milestones

---

### [006: Consolidate Staples and Ingredients](https://github.com/rfhayn/forager/blob/main/docs/architecture/006-consolidate-staples-and-ingredients.md)
**Date**: October 2025
**Context**: Duplication between staples and recipe ingredients
**Decision**: Unified IngredientTemplate system

**Key Points**:
- Single source of truth for all ingredients
- Normalization prevents "butter" vs "Butter" fragmentation
- Soft links between templates and grocery items
- Name-based matching (not foreign keys)

**Impact**: 30% reduction in template fragmentation

**Status**: ✅ Implemented, foundation for M4.3.5 normalization

---

## 📏 M3+: Data Model Evolution (1 ADR)

### [007: Core Data Change Process](https://github.com/rfhayn/forager/blob/main/docs/architecture/007-core-data-change-process.md)
**Date**: October 2025
**Size**: 11.6 KB
**Context**: Establishing safe process for Core Data model changes

**Decision**: Lightweight migration with careful versioning and validation

**Process Defined**:
1. Create new model version
2. Mark previous version as current
3. Make additive changes only when possible
4. Test migration thoroughly
5. Provide user-facing migration UI when needed

**Applied To**:
- M3: Adding structured quantity properties
- M7: Adding household relationships

**Lessons Learned**:
- Manual/None codegen requires both +CoreDataClass AND +CoreDataProperties files
- Model changes don't auto-update Swift files
- Lightweight migration works great for additive changes

**Status**: ✅ Process established, successfully used multiple times

---

## ☁️ M7: CloudKit Architecture (1 ADR - Major)

### [008: Shared Zone Architecture](https://github.com/rfhayn/forager/blob/main/docs/architecture/008-shared-zone-architecture.md) ⭐⭐⭐
**Date**: December 2025
**Size**: 27.6 KB - **Largest and most comprehensive ADR**
**Context**: Major architectural pivot from CKShare to Shared Zones

**Decision**: Use CloudKit Shared Zones with household-scoped data

**Why This is Major**:
- Complete rethink of sharing model
- 3.5 hours invested in CKShare approach abandoned
- New approach better for family collaboration
- Simpler UX: invite once, share everything automatically

**Key Architecture Components**:

**1. Dual-Store Architecture**:
- **Private Store** (`forager.sqlite`): Personal data before joining household
- **Shared Store** (`forager_shared.sqlite`): All household data

**2. Household-Scoped Data**:
- ALL 8 entities scoped to households:
  - GroceryItem, Recipe, WeeklyList, MealPlan
  - Tag, Ingredient, GroceryListItem, IngredientTemplate
- Security-first: Explicit ownership prevents data leakage
- Zero special cases, one consistent pattern

**3. Automatic Store Assignment**:
```swift
enum DataScope {
    case personal  // → Private store
    case household(Household)  // → Shared store
}

protocol HouseholdScoped {
    var household: Household? { get set }
}
```

**4. ManagedObjectFactory**:
- Automatic store assignment based on scope
- Prevents "wrong store" bugs
- Background context support
- ObjectID-based to prevent stale references

**5. Attach-Then-Share Migration**:
- Move existing personal data to household when joining
- User prompt with data counts
- "Move All" or "Keep Personal" options
- Fixed critical bug: missing `context.save()` after `container.share()`

**External Validation**:
- ✅ **ChatGPT**: "Gold Standard for NSPersistentCloudKitContainer implementations"
- ✅ **Gemini**: "Production-ready, no architectural changes required before coding"
- ✅ Fixed 4 critical bugs BEFORE implementation

**Critical Bugs Prevented**:
1. ❌ Share creation API wrong → ✅ Fixed: `container.share([household], to: nil)`
2. ❌ Delete rules too aggressive → ✅ Fixed: Cascade for owned, Nullify for value
3. ❌ DataScope coupled to persistence → ✅ Fixed: ObjectID-based via ScopeProvider
4. ❌ Type-switch maintenance hotspot → ✅ Fixed: HouseholdScoped protocol

**Related Components**:
- CategoryDeduplicator: Self-healing dedupe-after-creation pattern
- CloudKitSyncMonitor: Real-time sync event tracking
- HouseholdService: Household and member management

**Status**: ✅ Implemented and operational, 61 items migrated to shared zone

**Documentation**:
- See [CloudKit Implementation](CloudKit-Implementation) for complete M7.2.3 details
- PRD v2.2 FINAL: 1597 lines of battle-tested specifications

---

## 🔍 ADRs by Topic

### Store Layout & Organization
- [001: Selective Technical Improvements](https://github.com/rfhayn/forager/blob/main/docs/architecture/001-selective-technical-improvements.md)
- [002: Custom Category Sort Order](https://github.com/rfhayn/forager/blob/main/docs/architecture/002-custom-category-sort-order.md)
- [003: Category Duplication Prevention](https://github.com/rfhayn/forager/blob/main/docs/architecture/003-category-duplication-prevention.md)
- [004: Revolutionary Store Layout Optimization](https://github.com/rfhayn/forager/blob/main/docs/architecture/004-revolutionary-store-layout-optimization.md) ⭐

### Service Architecture
- [005: Phase 1 Performance Services Architecture](https://github.com/rfhayn/forager/blob/main/docs/architecture/005-phase-1-performance-services-architecture.md)
- [006: Consolidate Staples and Ingredients](https://github.com/rfhayn/forager/blob/main/docs/architecture/006-consolidate-staples-and-ingredients.md)

### Core Data
- [007: Core Data Change Process](https://github.com/rfhayn/forager/blob/main/docs/architecture/007-core-data-change-process.md)
- [008: Shared Zone Architecture](https://github.com/rfhayn/forager/blob/main/docs/architecture/008-shared-zone-architecture.md) (includes Core Data patterns)

### CloudKit & Sync
- [008: Shared Zone Architecture](https://github.com/rfhayn/forager/blob/main/docs/architecture/008-shared-zone-architecture.md) ⭐⭐⭐

---

## 📊 ADR Statistics

**By Milestone**:
- M1: 4 ADRs (foundation)
- M2: 2 ADRs (service layer)
- M3+: 1 ADR (Core Data process)
- M7: 1 ADR (CloudKit - largest)

**By Size**:
- Small (2-7 KB): 3 ADRs
- Medium (9-13 KB): 4 ADRs
- Large (27+ KB): 1 ADR (008 - Shared Zone) ⭐

**By Impact**:
- 🔵 Foundational: 001, 005, 007
- 🟢 Feature-Defining: 002, 004
- 🟡 Optimization: 003, 006
- 🔴 Transformational: 008 ⭐

---

## 💡 Key Decision Themes

**Performance First**:
- All services target <0.5s operations
- Indexed queries for instant search
- Background processing for non-blocking UI

**User Control**:
- Custom category ordering (not alphabetical)
- Store layout matches personal shopping path
- Flexible normalization with preserve-plural lists

**Zero Technical Debt**:
- Incremental improvements over comprehensive refactoring
- Document debt, fix when blocking
- Maintain clean architecture throughout

**Security & Privacy**:
- Household-scoped data prevents leakage
- Explicit ownership model
- Privacy-first CloudKit integration

---

**Next**: Explore [CloudKit Implementation](CloudKit-Implementation) for detailed M7 sync documentation, or see [Quick Reference](Quick-Reference) for common patterns.
