# SBCOU Development Guide

This document contains development guidelines, project structure, and current state of advancement for the SBCOU (Simple But Complete Option Updater) project.

## Project Overview

SBCOU is a Minecraft mod configuration management system with three main components:
- **DATABASE** - SQLite distribution format (`sbcou/distribution.db`)
- **DEVUI** - Web-based patch creation tool for modpack developers
- **MOD** - Minecraft mod that applies patches at game startup

For complete project goals and architecture, see `spec/scope/SCOPE.md`.

## Project Structure

Based on [jaredlll08's MultiLoader-Template](https://github.com/jaredlll08/MultiLoader-Template):

```
test-sc/
├── CLAUDE.md                    # This file - development guidelines and status
├── spec/                        # Specification documents
│   ├── scope/                   # Scope specifications
│   │   ├── SCOPE.md             # Project overview and architecture
│   │   ├── DATABASE.md          # Database schema (sbcou/distribution.db)
│   │   ├── DEVUI.md             # Developer UI tool specification
│   │   └── MOD.md               # Mod implementation (with applied_patches.json)
│   └── impl_guides/             # Implementation guides
│       ├── common/              # Common subproject guides
│       ├── comod/               # Comod subproject guides
│       ├── devui/               # DevUI subproject guides
│       └── fabric/              # Fabric subproject guides
├── common/                      # Base shared code (database, instance files, constants)
├── comod/                       # Mod-specific shared code (patch tracking, application)
├── fabric/                      # Fabric loader implementation
├── devui/                       # Developer UI (Javalin + Svelte, self-contained JAR)
│   └── frontend/                # Svelte source (built into JAR resources)
├── build.gradle                 # Root build configuration
└── settings.gradle              # Subproject definitions
```

**Dependency Hierarchy:**
```
common (database, sbcou files, constants)
  ├─→ devui (depends on common directly)
  └─→ comod (mod-shared: tracking, patch application)
       └─→ fabric (Fabric-specific initialization)
       └─→ forge (Future: Forge-specific initialization)
       └─→ neoforge (Future: NeoForge-specific initialization)
```

**Architecture Strategy:**
- **common/** - Core logic used by ALL subprojects (database access, sbcou file operations, constants)
- **comod/** - Mod-only logic shared across all loaders (patch tracking, patch application, mod utilities)
- **fabric/** - Fabric-specific initialization and hooks (depends on comod)
- **devui/** - Web app for patch creation (depends on common only, not comod)
- Clean separation: devui JARs won't include mod-specific code, mod JARs won't include web server code

## Specification Documents

### Core Specifications
- **`spec/scope/SCOPE.md`** - **START HERE** for project overview, goals, and architecture
- **`spec/scope/DATABASE.md`** - Database schema with INSERT OR IGNORE patterns and value deduplication
- **`spec/scope/DEVUI.md`** - Web UI for creating patches with tree visualization and in-memory staging
- **`spec/scope/MOD.md`** - Mod that applies patches with JSON tracking (`applied_patches.json`)

### Key Concepts
- **Value Deduplication** - Using `INSERT OR IGNORE` + `SELECT` for automatic deduplication
- **Value References** - `S:42`, `L:5`, `D:10` notation for linking values across tables
- **Patch Tracking** - JSON file `sbcou/applied_patches.json` with id, name, datetime
- **Single-Pass Patching** - All patches for a file applied in one read-modify-write operation
- **In-Memory Staging** - DEVUI stages changes before atomic database commit

## Development Guidelines

### Design Principles

1. **Evidence Over Assumptions**
   - Test deduplication logic with real data
   - Verify patch application on actual config files
   - Measure performance with realistic patch counts (100+ patches)

2. **Simplicity First**
   - Start with core functionality (DATABASE → MOD → DEVUI order)
   - Defer advanced features (`from_value` comparison, backup/recovery, patch editing)
   - Use simplest solution that works (JSON for tracking, SQLite UNIQUE constraints)

3. **Modular Design**
   - Each scope (DATABASE, DEVUI, MOD) is independent
   - Clear interfaces between components
   - Database is read-only for MOD, read-write for DEVUI

4. **Forward Compatibility**
   - Schema includes `from_value` field (reserved for future use)
   - Tracking format can be extended (already includes timestamp, can add more fields)
   - Database can add new tables without breaking existing code

### Database Development

**Schema Creation:**
```sql
-- All tables use AUTOINCREMENT for IDs
-- All value tables have UNIQUE constraints for deduplication
-- Use INSERT OR IGNORE + SELECT pattern for all value insertions
```

**Deduplication Pattern:**
```python
# Standard pattern for all value tables
INSERT OR IGNORE INTO simple_values (type, value) VALUES (?, ?);
SELECT id FROM simple_values WHERE type=? AND value=?;
# Returns existing or newly inserted ID
```

**Testing Priorities:**
1. Value insertion with deduplication (verify UNIQUE constraints work)
2. Complex nested value structures (lists of dicts of lists)
3. Recursive value resolution algorithm
4. Large patch counts (100+ patches, 1000+ values)
5. Database file size with realistic data

### DEVUI Development

**Technology Stack:**
- **Backend:** Javalin 5.x (lightweight embedded web server)
- **Frontend:** Svelte (small bundle, clean syntax)
- **Build:** Gradle Shadow plugin (fat JAR with all dependencies)
- **Deployment:** Single executable JAR file (java -jar devui.jar)

**Key Features:**
1. Baseline detection (apply existing patches to mod defaults in-memory)
2. Diff computation (expected state vs current dev instance state)
3. Tree visualization with expand/collapse for nested configs
4. In-memory staging (no database writes until user confirms)
5. INSERT OR IGNORE pattern for all value insertions (reuse existing values)

**Testing Priorities:**
1. Diff accuracy with deeply nested structures
2. Value deduplication effectiveness (verify space savings)
3. Database transaction atomicity (all-or-nothing commits)
4. UI performance with large config files (100+ keys)
5. Hierarchical action propagation (parent node actions remove children)

### MOD Development

**Mod Loader:**
- **Primary:** Fabric (initial implementation)
- **Architecture:** MultiLoader-Template for future expansion to Forge/NeoForge
- **Libraries:** night-config (TOML), gson (JSON), sqlite-jdbc (database)

**Initialization Hook:**
- Must run **before** other mods load their configs
- Early loading phase or mod constructor
- Create `sbcou/` directory if it doesn't exist

**Testing Priorities:**
1. JSON tracking file load/save (`applied_patches.json`)
2. Patch ID calculation (missing patches detection)
3. Value resolution from database (recursive lookup)
4. TOML and JSON parsing/serialization (preserve formatting if possible)
5. Single-pass file patching (batch operations correctly)
6. Datetime handling (ISO 8601 format)

## Current State of Advancement

### ✅ Phase 1: Requirements Discovery (COMPLETE)
- [x] Define project goals and architecture
- [x] Design database schema with deduplication
- [x] Specify value reference notation (S:N, L:N, D:N)
- [x] Design DEVUI workflow and UI components
- [x] Specify MOD tracking system (JSON format)
- [x] Document all three scopes with detailed specifications

### ✅ Phase 2: Technology Selection (COMPLETE)
- [x] Choose mod loader (Fabric primary, MultiLoader-Template for future)
- [x] Choose DEVUI backend (Javalin 5.x embedded web server)
- [x] Choose DEVUI frontend (Svelte)
- [x] Select TOML/JSON parsing libraries (night-config, gson)
- [x] Decide DEVUI deployment (Single JAR with Shadow plugin)
- [x] Define shared code strategy (common/ + comod/ subprojects)

### 🔄 Phase 3: Implementation Guides (IN PROGRESS)
- [x] Create impl_guides directory structure (common/, comod/, devui/, fabric/)
- [ ] Define common/ implementation guides (database, config parsing, utilities)
- [ ] Define comod/ implementation guides (tracking, patch application)
- [ ] Define devui/ implementation guides (server, API, frontend)
- [ ] Define fabric/ implementation guides (mod initialization, hooks)

### ⏸️ Phase 4: Project Setup (PENDING)
- [ ] Initialize MultiLoader-Template structure
- [ ] Configure Gradle build files (root, common, comod, fabric, devui)
- [ ] Set up dependency configurations
- [ ] Create basic package structure for each subproject

### ⏸️ Phase 5: Database Implementation (PENDING)
- [ ] Create schema SQL file with all 6 tables
- [ ] Implement INSERT OR IGNORE + SELECT pattern
- [ ] Test value deduplication with realistic data
- [ ] Verify recursive value resolution
- [ ] Create example database with test patches
- [ ] Performance benchmarking (insertion, lookup, resolution)

### ⏸️ Phase 6: Common Implementation (PENDING)
- [ ] Implement database service (SQLite connection, queries)
- [ ] Implement value resolver (recursive lookup algorithm)
- [ ] Implement config parser (TOML/JSON parsing)
- [ ] Implement file utilities (sbcou directory operations)
- [ ] Unit tests for common components

### ⏸️ Phase 7: Comod Implementation (PENDING)
- [ ] Implement tracking service (applied_patches.json operations)
- [ ] Implement patch application engine (set/default/delete actions)
- [ ] Implement config patcher (single-pass file patching)
- [ ] Unit tests for comod components

### ⏸️ Phase 8: Fabric MOD Implementation (PENDING)
- [ ] Implement Fabric mod initialization (early loading phase)
- [ ] Hook into Fabric lifecycle events
- [ ] Create sbcou/ directory on startup
- [ ] Trigger patch application before mod config loading
- [ ] Integration tests with real Minecraft instance

### ⏸️ Phase 9: DEVUI Implementation (PENDING)
- [ ] Implement Javalin server with static file serving
- [ ] Implement REST API (config scanning, patch creation)
- [ ] Implement baseline detection (apply existing patches in-memory)
- [ ] Implement diff computation engine
- [ ] Build Svelte frontend (Changes Tree, Value Patches panel)
- [ ] Implement patch creation workflow with validation
- [ ] Build to single JAR with Shadow plugin
- [ ] Test with real config files from popular mods

### ⏸️ Phase 10: Integration Testing (PENDING)
- [ ] Create test modpack with multiple mods
- [ ] Test DATABASE creation via DEVUI
- [ ] Test MOD patch application on fresh instance
- [ ] Test modpack update scenario (add new patches)
- [ ] Test error handling and recovery
- [ ] Performance testing with large configs
- [ ] Cross-platform testing (Windows/Linux/Mac)

### ⏸️ Phase 11: Documentation & Polish (PENDING)
- [ ] User guide for modpack creators
- [ ] API documentation for database schema
- [ ] Developer documentation for contributing
- [ ] Example workflows and tutorials
- [ ] Troubleshooting guide
- [ ] Release preparation (versioning, changelog)

## Deferred Features

These features are explicitly **out of scope** for the initial version:

1. **`from_value` Comparison** - Field exists but not used for validation during patch application
2. **User Modification Reporting** - Detect when patches override user manual changes
3. **Backup/Recovery** - Automatic config file backups before patching
4. **Patch Editing** - Modify existing patches after creation (create new patches instead)
5. **Advanced Tracking** - Additional fields beyond id, name, datetime (e.g., checksums, mod version)
6. **Config Formats Beyond TOML/JSON** - YAML, Properties files support
7. **Multi-User Collaboration** - Sharing patches between developers, merge conflicts
8. **Patch Reordering** - Change patch application sequence after creation
9. **Visual Diff View** - Side-by-side file comparison in DEVUI
10. **Patch Preview** - Show what configs will look like after patches applied

## Technology Stack Decisions

### Mod Implementation
- **Loader:** Fabric (primary target)
- **Architecture:** MultiLoader-Template (Forge/NeoForge support planned)
- **TOML Parser:** night-config (widely used in modding ecosystem)
- **JSON Parser:** gson (simple API, good performance)
- **Database:** sqlite-jdbc (Java SQLite driver)

### DEVUI Implementation
- **Backend:** Javalin 5.x (lightweight, ~1MB, built on Jetty)
- **Frontend:** Svelte (smallest bundle, ~50-100KB gzipped)
- **Build Tool:** Gradle with Shadow plugin (creates fat JAR)
- **Distribution:** Single executable JAR (java -jar devui.jar)
- **Shared Code:** Reuses common/ subproject (database, parsing, tracking)

### Architecture Benefits
- **Single Ecosystem** - All Java, consistent tooling
- **Code Reuse** - Database and parsing logic shared between mod and devui
- **Simple Distribution** - JAR files for both mod and devui
- **Pragmatic Design** - Acceptable code duplication for simplicity

## Open Decisions

### Non-Critical Decisions (Can Be Deferred)

- Backup strategy for config files
- Logging verbosity and log rotation
- User notification method (silent, log only, in-game message)
- Parallel file patching (performance optimization)
- Database indexing strategy (performance)
- Canonical value format normalization rules
- DEVUI port configuration (fixed vs configurable)
- Config file discovery method (scan directory vs patches.db only)

## Development Workflow

### Getting Started

1. **Read Specifications**
   - Start with `spec/scope/SCOPE.md` for overview
   - Read scope-specific specs (DATABASE.md, DEVUI.md, MOD.md)
   - Understand value reference notation and tracking format

2. **Make Technology Decisions**
   - Choose mod loader based on target audience
   - Choose DEVUI stack based on team expertise
   - Select parsing libraries based on mod loader

3. **Set Up Development Environment**
   - Database: SQLite CLI tools, DB browser
   - DEVUI: Web development environment for chosen stack
   - MOD: Minecraft development environment for chosen loader

4. **Implement in Order**
   - **Phase 3:** Database schema and test data
   - **Phase 4:** MOD (can test with manually created database)
   - **Phase 5:** DEVUI (can test with real mod configs)
   - **Phase 6:** Integration testing

### Testing Strategy

**Database Testing:**
- Unit tests for INSERT OR IGNORE pattern
- Test value deduplication effectiveness
- Test recursive resolution with nested structures
- Performance benchmarks with large datasets

**MOD Testing:**
- Unit tests for tracking file operations
- Unit tests for value resolution
- Integration tests with real Minecraft instance
- Test all patch actions (set, default, delete)
- Test error handling (corrupted files, missing values)

**DEVUI Testing:**
- Unit tests for diff computation
- UI component tests (tree, panels, modals)
- Integration tests with real config files
- Test database transaction atomicity
- Test value deduplication during patch creation

**Integration Testing:**
- End-to-end workflow: DEVUI creates patches → MOD applies them
- Test modpack update scenarios
- Test error recovery
- Performance testing with realistic data

## Git Commit Guidelines

**Commit Message Format:**
- Write clear, concise commit messages describing the changes
- Use imperative mood ("Add feature" not "Added feature")
- **DO NOT include Claude Code attribution or co-authorship in commits**
- Keep commits focused on a single logical change

**Example:**
```
Add database schema with value deduplication

- Implement INSERT OR IGNORE pattern for all value tables
- Add UNIQUE constraints for automatic deduplication
- Create recursive value resolution algorithm
```

## Contributing Guidelines

(For future contributors)

1. **Read Specifications First** - Understand `spec/scope/SCOPE.md` and relevant scope specs
2. **Follow Design Principles** - Evidence-based, simple, modular
3. **Write Tests** - Unit tests, integration tests, real-world scenarios
4. **Document Decisions** - Update this file with rationale for technical choices
5. **Maintain Separation** - Keep DATABASE, DEVUI, and MOD independent
6. **Update Specifications** - If design changes, update spec files to match
7. **Follow Git Commit Guidelines** - No AI tool attribution in commit messages

## Troubleshooting

### Common Issues During Development

**Database Issues:**
- UNIQUE constraint violations → Check INSERT OR IGNORE usage
- Value resolution fails → Verify reference format (S:N, L:N, D:N)
- Database locked → Close connections properly, check WAL mode

**MOD Issues:**
- Patches not applied → Check initialization hook timing
- Config parsing fails → Verify TOML/JSON library configuration
- Tracking file corrupted → Validate JSON structure on save

**DEVUI Issues:**
- Diff computation incorrect → Verify baseline calculation (apply existing patches)
- Tree not updating → Check React/Vue state management
- Database write fails → Verify transaction boundaries

## Resources

### External Documentation
- SQLite Documentation: https://www.sqlite.org/docs.html
- TOML Specification: https://toml.io/
- JSON Specification: https://www.json.org/
- ISO 8601 DateTime Format: https://en.wikipedia.org/wiki/ISO_8601

### Minecraft Modding Resources
- Fabric Documentation: https://fabricmc.net/wiki/
- MultiLoader-Template: https://github.com/jaredlll08/MultiLoader-Template
- night-config: https://github.com/TheElectronWill/night-config

### DEVUI Technology Resources
- Javalin Documentation: https://javalin.io/documentation
- Svelte Documentation: https://svelte.dev/docs
- Gradle Shadow Plugin: https://github.com/johnrengelman/shadow

## Questions or Issues

For questions about the specification or implementation:
- Check "Pending Questions" sections in scope specs (DATABASE.md, DEVUI.md, MOD.md)
- Review "Open Decisions" section in this file
- Create issues/discussions in project repository (when applicable)

---

**Project Status:** Technology Selection Complete, Ready for Implementation

**Last Updated:** 2025-01-30
