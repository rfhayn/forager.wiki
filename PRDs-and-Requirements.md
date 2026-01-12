# PRDs & Requirements

This page indexes all Product Requirements Documents (PRDs) and high-level requirements documentation. PRDs provide detailed specifications for complex features, including user stories, acceptance criteria, technical implementation details, and validation plans.

**Total PRDs**: 13+
**Coverage**: Milestones M1-M14 with detailed specifications
**Format**: User stories, acceptance criteria, technical specs, validation plans

---

## 📖 What is a PRD?

Product Requirements Documents specify **what** needs to be built:
- **User Stories**: Who needs what and why
- **Acceptance Criteria**: How we know it's done
- **Technical Requirements**: Implementation constraints
- **Validation Plan**: How we verify it works
- **Success Metrics**: How we measure success

**Value**: PRDs ensure alignment between vision and implementation, prevent scope creep, and provide validation criteria.

---

## 📚 Core Requirements Documents

### [requirements.md](https://github.com/rfhayn/forager/blob/main/docs/requirements.md)
**Master requirements document**
- All functional requirements with traceability
- Requirements organized by feature area
- Implementation status tracking
- Cross-references to implementation

**Key Sections**:
- Grocery list management
- Recipe catalog and integration
- Meal planning
- CloudKit sync and household sharing
- Analytics and insights (planned)

---

### [roadmap.md](https://github.com/rfhayn/forager/blob/main/docs/roadmap.md)
**Milestone sequence and timeline**
- Complete milestone breakdown M1-M14
- Time estimates and tracking
- Completion status
- Dependencies and sequencing

**Key Sections**:
- Completed milestones with actuals
- In-progress work status
- Planned features with estimates
- Strategic decision points

---

### [current-story.md](https://github.com/rfhayn/forager/blob/main/docs/current-story.md)
**Active development status**
- Current sprint/phase work
- Immediate next steps
- Blockers and dependencies
- Recent completions

**Updates**: Maintained throughout development

---

## 🏗️ M1-M2: Foundation PRDs

### [Milestone 1 PRD: Professional Grocery Management](https://github.com/rfhayn/forager/blob/main/docs/prds/complete/milestone-1-professional-grocery-management.md)
**Scope**: M1 complete feature set
**Size**: Comprehensive specification

**Key Features**:
- Custom store-layout optimization
- Drag-and-drop category ordering
- Staple item system with auto-population
- Professional iOS UI patterns

**Status**: ✅ Completed, 100% of requirements met

---

### [Milestone 2 PRD: Recipe Integration](https://github.com/rfhayn/forager/blob/main/docs/prds/complete/milestone-2-recipe-integration.md)
**Scope**: Recipe catalog and grocery integration
**Size**: Comprehensive specification

**Key Features**:
- Recipe CRUD operations
- Ingredient template system
- Recipe-to-grocery integration
- Autocomplete with fuzzy matching

**Status**: ✅ Completed, 100% of requirements met

---

## 📏 M3: Quantity Management PRDs

### [Milestone 3 PRD: Structured Quantity Management](https://github.com/rfhayn/forager/blob/main/docs/prds/complete/milesteone-3-qty-mgmt-prd.md)
**Scope**: Recipe scaling and consolidation
**Size**: Detailed technical specification

**Key Features**:
- Structured quantity data model
- Recipe scaling (0.25x-4x)
- Intelligent quantity consolidation
- Unit conversion (volume and weight)
- Kitchen-friendly fractions

**Technical Details**:
- Core Data model changes
- QuantityMergeService design
- UnitConversionService patterns
- Consolidation algorithms

**Success Metrics**:
- 95%+ parsing accuracy
- 30-50% list reduction through consolidation
- <0.5s operation times
- Zero data loss

**Status**: ✅ Completed, all metrics exceeded

---

## ✅ M3.5: Testing & Validation PRDs

### M3.5 Testing Specifications
**Location**: Integrated in M3 PRD and test documentation
**Scope**: Validation infrastructure

**Key Components**:
- 75+ computed properties for data integrity
- 6 test suites with 100% pass rate
- Performance validation framework
- Automated test infrastructure

**Status**: ✅ Completed, foundation established

---

## 📅 M4: Meal Planning PRDs

### [Milestone 4 PRD: Meal Planning & Enhanced Grocery Integration](https://github.com/rfhayn/forager/blob/main/docs/prds/complete/milestone-4-meal-planning-enhanced-grocery-integration.md)
**Scope**: Calendar-based meal planning
**Size**: Multi-component specification

**Key Components**:
- **M4.1**: Settings infrastructure
- **M4.2**: Calendar meal planning UI
- **M4.3.1**: Recipe source tracking
- **M4.3.2**: Scaled recipe to shopping list
- **M4.3.3**: Bulk add from meal plan
- **M4.3.4**: Meal completion tracking
- **M4.3.5**: Ingredient normalization

**Technical Details**:
- MealPlan and PlannedMeal entities
- Many-to-many relationships for source tracking
- Calendar grid UI implementation
- Progress tracking for bulk operations
- 4-phase normalization approach

**Success Metrics**:
- Calendar UI responsive at 60fps
- Bulk add progress tracking accurate
- Source tracking working across all scenarios
- 30% reduction in template fragmentation

**Status**: ✅ Completed, all components delivered

---

## 🎨 M5: Deployment PRDs

### [Milestone 5 PRD: App Renaming & TestFlight](https://github.com/rfhayn/forager/blob/main/docs/prds/complete/milestone-5-app-renaming-testflight.md)
**Scope**: Professional branding and TestFlight deployment
**Size**: Detailed deployment specification

**Key Features**:
- Complete app rename to "Forager"
- Professional app icon design
- Bundle identifier migration
- Apple Developer Program enrollment
- CloudKit production entitlements
- Internal TestFlight deployment

**Validation**:
- 164+ references updated
- Zero build errors
- TestFlight operational
- CloudKit production environment working

**Status**: ✅ Completed, 100% successful

---

## ☁️ M7: CloudKit Sync PRDs

### [M7 PRD v2.2: CloudKit Sync & External TestFlight](https://github.com/rfhayn/forager/blob/main/docs/prds/milestone-7-cloudkit-sync-external-testflight.md)
**Scope**: Complete M7 requirements
**Size**: Comprehensive specification

**Components**:
- M7.0: App Store prerequisites
- M7.1: CloudKit sync foundation
- M7.2: Household sharing (all sub-components)
- M7.3: Conflict resolution
- M7.4: Sync UI & polish
- M7.5: Architecture hardening
- M7.6-7.7: External TestFlight

**Status**: M7.0-M7.2.3 ✅ Complete, M7.2.2 🔄 In Progress

---

### [M7.2 PRD: Shared Household Zone](https://github.com/rfhayn/forager/blob/main/docs/prds/m7.2-shared-household-zone.md)
**Scope**: CloudKit household sharing architecture
**Size**: Detailed technical specification

**Key Features**:
- Household and HouseholdMember entities
- Shared zone setup and management
- Member invitation system
- Multi-device sync patterns

**Technical Details**:
- CKShare creation and management
- Household-scoped data patterns
- Invitation flow design
- Accept invitation UX

**Status**: ✅ Foundation complete (M7.2.1)

---

### [M7.2.3 PRD v2.2 FINAL: CloudKit Hardening & Household Repositories](https://github.com/rfhayn/forager/blob/main/docs/prds/m7.2.3-cloudkit-hardening-household-repositories.md) ⭐⭐⭐
**Scope**: Production-ready CloudKit architecture
**Size**: 1597 lines of battle-tested specifications

**Why This is Major**:
- Most comprehensive PRD in the project
- External validation by ChatGPT ("Gold Standard") and Gemini ("Production-ready")
- Fixed 4 critical bugs BEFORE implementation
- Complete dual-store architecture specification

**Key Architecture Components**:

**1. Dual-Store Architecture**:
- Private Store (`forager.sqlite`): Personal data before household
- Shared Store (`forager_shared.sqlite`): All household data

**2. Household-Scoped Data**:
- ALL 8 entities household-scoped
- Zero special cases, one consistent pattern
- Security-first approach

**3. Automatic Store Assignment**:
- DataScope enum (personal vs household)
- HouseholdScoped protocol
- ManagedObjectFactory for automatic routing

**4. Attach-Then-Share Migration**:
- User prompt with data counts
- "Move All" or "Keep Personal" options
- PreHouseholdDataMigrationSheet UI
- Critical: context.save() after container.share()

**5. Self-Healing Deduplication**:
- CategoryDeduplicator with dedupe-after-creation pattern
- <60s convergence for multi-device launches
- Observer-based import detection

**Critical Bugs Prevented**:
1. ❌ Share creation API wrong → ✅ Fixed: `container.share([household], to: nil)`
2. ❌ Delete rules too aggressive → ✅ Fixed: Cascade for owned, Nullify for value
3. ❌ DataScope coupled to persistence → ✅ Fixed: ObjectID-based via ScopeProvider
4. ❌ Type-switch maintenance hotspot → ✅ Fixed: HouseholdScoped protocol

**Technical Specifications**:
- Complete API signatures for all services
- Detailed error handling patterns
- Migration validation criteria
- Performance targets (<5s sync)
- Security considerations

**Validation Plan**:
- 61 items migrated to shared zone
- CloudKit Dashboard verification
- Multi-device sync testing
- Share acceptance flow validation

**Status**: ✅ Completed, externally validated, production-ready

**Related Documentation**:
- [ADR 008: Shared Zone Architecture](https://github.com/rfhayn/forager/blob/main/docs/architecture/008-shared-zone-architecture.md) (27.6 KB ADR)
- [M7.2.3 Phase 1 Session Summary](https://github.com/rfhayn/forager/blob/main/docs/m7-docs/M7.2.3-PHASE1-SESSION-SUMMARY.md)
- See [CloudKit Implementation](CloudKit-Implementation) for complete details

---

## 🧪 M6: Testing PRDs

### [M6 PRD: Testing Foundation & AI Augmentation](https://github.com/rfhayn/forager/blob/main/docs/prds/milestone-6-testing-foundation-ai-augmentation.md)
**Scope**: Comprehensive testing infrastructure
**Size**: Detailed specification

**Key Components**:
- Human-written test baseline (50%+ service coverage)
- AI test reviewer operational on every PR
- Testing standards documentation
- CI/CD pipeline integration
- Semantic coverage gap detection

**Technical Details**:
- XCTest patterns and best practices
- GitHub Actions workflow setup
- AI test review CLI integration
- Coverage measurement and reporting
- Performance benchmarking tests

**Success Metrics**:
- 50%+ unit test coverage for services
- AI reviewer catching 70%+ of test gaps
- All tests passing in CI/CD
- Performance tests validating <0.5s targets

**Status**: 📅 Planned (after M7)

---

## 🔍 M8: Parsing Intelligence PRDs

### [M8 PRD: Ingredient Parsing Intelligence](https://github.com/rfhayn/forager/blob/main/docs/prds/milestone-8-ingredient-parsing-intelligence.md)
**Scope**: Advanced ingredient parsing with ML
**Size**: Multi-phase specification

**Components**:
- **M8.1**: Parsing resilience & telemetry (3-4h)
- **M8.2**: Telemetry analysis & strategy (2h)
- **M8.3**: Hybrid NLP parser (8-10h)
- **M8.4**: ML-powered parsing (15-20h, optional)

**Technical Details**:
- Enhanced regex patterns
- Context-aware parsing
- Core ML model training
- On-device inference
- Continuous learning pipeline

**Success Metrics**:
- M8.3: 95% → 98%+ parsing accuracy
- M8.4: 98% → 99.5%+ parsing accuracy
- <0.05s parsing time maintained
- Zero performance regression

**Strategic Decision Point**: M8.2 determines rule-based vs ML approach

**Status**: 📅 Planned (after M6)

---

## 🔧 M9: Technical Debt PRDs

### [M9 PRD: Technical Debt & Codebase Optimization](https://github.com/rfhayn/forager/blob/main/docs/prds/milestone-9-technical-debt-codebase-optimization.md)
**Scope**: Comprehensive codebase optimization
**Size**: Detailed 4-phase specification

**Phases**:
1. **Quick Wins** (20-25h): Remove unused code, consolidate duplicates
2. **Architecture & Structure** (40-50h): Service layer refactoring, navigation cleanup
3. **Performance & Data Model** (60-70h): Core Data optimization, CloudKit efficiency
4. **Quality & Standards** (15-20h): Code style, SwiftLint, documentation

**Impact Targets**:
- ~2,000 lines of code removed
- 50-80% performance improvement in key areas
- Zero regressions in functionality
- Improved maintainability and scalability

**Technical Details**:
- Unused property removal strategy
- Service ownership consolidation
- Query optimization patterns
- Memory usage improvements
- CloudKit sync efficiency enhancements

**Validation**:
- Performance benchmarks before/after
- Test suite 100% pass rate maintained
- Code coverage maintained or improved
- Documentation completeness verified

**Status**: 📅 Planned (after M8)

---

## 🚀 M10-M14: Intelligence Platform PRDs

### [M10 PRD: Analytics & Insights](https://github.com/rfhayn/forager/blob/main/docs/prds/milestone-10-analytics-insights.md)
**Scope**: Shopping analytics dashboard
**Time**: 8-12 hours

**Key Features**:
- Shopping pattern analysis
- Cost tracking and trends
- Recipe usage analytics
- Meal planning insights dashboard

**Status**: 📅 Planned (after M9)

---

### [M11 PRD: Health & Nutrition](https://github.com/rfhayn/forager/blob/main/docs/prds/milestone-11-health-nutrition.md)
**Scope**: Nutritional tracking and insights
**Time**: 10-15 hours

**Key Features**:
- Nutritional information tracking
- Dietary preference management
- Health goal integration
- Nutrition insights and recommendations

**Status**: 📅 Planned (after M10)

---

### [M12 PRD: Budget Intelligence](https://github.com/rfhayn/forager/blob/main/docs/prds/milestone-12-budget-intelligence.md)
**Scope**: Budget planning and optimization
**Time**: 10-15 hours

**Key Features**:
- Price tracking and history
- Budget planning and alerts
- Cost optimization recommendations
- Store price comparison

**Status**: 📅 Planned (after M11)

---

### [M13 PRD: AI-Powered Recipe Assistant](https://github.com/rfhayn/forager/blob/main/docs/prds/milestone-13-ai-recipe-assistant.md)
**Scope**: AI-enhanced recipe experience
**Time**: 10-15 hours

**Key Features**:
- Natural language recipe input
- Smart recipe recommendations
- Ingredient substitution suggestions
- Meal planning AI assistance

**Status**: 📅 Planned (after M12)

---

### [M14 PRD: Advanced Collaboration](https://github.com/rfhayn/forager/blob/main/docs/prds/milestone-14-advanced-collaboration.md)
**Scope**: Enhanced household features
**Time**: 10-15 hours

**Key Features**:
- Household member roles and permissions
- Shared meal planning calendars
- Collaborative shopping lists
- Family preference management

**Status**: 📅 Planned (after M13)

---

## 🔍 PRDs by Status

### ✅ Completed PRDs (11)
- M1: Professional Grocery Management
- M2: Recipe Integration
- M3: Structured Quantity Management
- M3.5: Foundation Validation (integrated in M3)
- M4: Meal Planning & Enhanced Grocery Integration
- M5.0: App Renaming & TestFlight
- M7.0: App Store Prerequisites (in M7 PRD)
- M7.1: CloudKit Sync Foundation (in M7 PRD)
- M7.2: Shared Household Zone
- M7.2.1: Household Setup (in M7.2 PRD)
- M7.2.3: CloudKit Hardening ⭐⭐⭐

### 🔄 In Progress (1)
- M7.2.2: Member Invitation & Acceptance (in M7 PRD, bug fixes complete)

### 📅 Planned PRDs (8)
- M7.3-M7.7: CloudKit completion (in M7 PRD)
- M6: Testing Foundation & AI Augmentation
- M8: Ingredient Parsing Intelligence
- M9: Technical Debt & Codebase Optimization
- M10: Analytics & Insights
- M11: Health & Nutrition
- M12: Budget Intelligence
- M13: AI-Powered Recipe Assistant
- M14: Advanced Collaboration

---

## 📊 PRD Statistics

**By Size**:
- Small (< 500 lines): 5 PRDs
- Medium (500-1000 lines): 4 PRDs
- Large (1000-1500 lines): 3 PRDs
- Extra Large (1500+ lines): 1 PRD (M7.2.3 - 1597 lines) ⭐

**By Complexity**:
- Foundation: M1, M2, M5
- Core Features: M3, M4
- Infrastructure: M3.5, M6, M7.0
- Advanced Architecture: M7.1, M7.2, M7.2.3 ⭐
- Intelligence Platform: M8, M10-M14
- Technical Excellence: M9

**By Impact**:
- 🔵 Foundational: M1, M2, M5
- 🟢 Feature-Defining: M3, M4
- 🟡 Quality Assurance: M3.5, M6, M9
- 🔴 Transformational: M7.2.3 ⭐, M8, M13

---

## 💡 PRD Best Practices

**What Makes PRDs Effective**:
1. **Clear User Stories**: Who needs what and why
2. **Measurable Acceptance Criteria**: Unambiguous completion definition
3. **Technical Specifications**: Implementation constraints and patterns
4. **Validation Plans**: How to verify correctness
5. **Success Metrics**: Quantifiable targets

**Lessons from M7.2.3**:
- External validation catches critical bugs early
- Detailed API signatures prevent implementation errors
- Security considerations upfront prevent vulnerabilities
- Comprehensive validation criteria ensure production readiness

**Documentation Principles**:
- Single source of truth for requirements
- Traceability to implementation
- Version control alongside code
- Regular updates based on learnings

---

## 📖 Additional Requirements Documentation

### [project-index.md](https://github.com/rfhayn/forager/blob/main/docs/project-index.md)
**Central navigation hub**
- Links to all documentation
- Organized by topic and milestone
- Quick reference for common needs

### Phase Plans and Implementation Plans
**Location**: `docs/m7-docs/` and phase-specific docs
- Detailed phase breakdown for complex milestones
- Implementation strategies
- Step-by-step execution plans

**Examples**:
- [M7.2.2 Task 1 Implementation Plan](https://github.com/rfhayn/forager/blob/main/docs/m7-docs/m7.2.2-task1-implementation-plan.md)
- [M7.2.3 Phase 1 Session Summary](https://github.com/rfhayn/forager/blob/main/docs/m7-docs/M7.2.3-PHASE1-SESSION-SUMMARY.md)

### Architecture Pivot Documents
**Location**: `docs/m7-docs/`
- Major architectural decision points
- Exploration of alternatives
- Rationale for chosen approach

**Example**:
- [M7 Architecture Pivot: CKShare vs Shared Zone](https://github.com/rfhayn/forager/blob/main/docs/m7-docs/m7-architecture-pivot-ckshare-vs-shared-zone.md)

---

**Next**: Explore [Architecture Decisions](Architecture-Decisions) to understand why key technical decisions were made, or see [Quick Reference](Quick-Reference) for common patterns and best practices.
