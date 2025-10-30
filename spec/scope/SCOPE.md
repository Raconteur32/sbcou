# SBCOU - Simple But Complete Option Updater

## Project Overview

**SBCOU** (Simple But Complete Option Updater) is a Minecraft mod configuration management system designed to solve the modpack creator's dilemma: how to ship default configurations while preserving the ability for mod updates to add new configuration options without overwriting user customizations.

## The Problem

Modpack creators face several challenges:
1. **Default Overrides** - Modpacks need to ship modified default configurations
2. **Mod Updates** - When mods update and add new config options, existing solutions either:
   - Overwrite the entire config file (losing user customizations)
   - Never apply new defaults (missing new features)
3. **Granularity** - Existing tools operate at file level, not value level
4. **Space Efficiency** - Accumulating patch files waste disk space with duplicate values

## The Solution

SBCOU provides a three-part system:

### 1. **Database Distribution**
A space-efficient SQLite database (`sbcou/distribution.db`) containing:
- Configuration values with automatic deduplication
- Granular patches targeting specific config paths
- Versioned patch system for sequential application

### 2. **Developer UI Tool**
A web-based tool for modpack developers to:
- Visualize configuration differences
- Create value-level patches
- Organize patches for distribution

### 3. **Mod (Patch Applicator)**
A Minecraft mod that:
- Tracks which patches have been applied
- Applies missing patches before game mods load
- Ensures patches are applied in correct sequence

## Project Goals

### Primary Goals
- **Modpack Default Precedence** - Modpack configurations always override mod defaults
- **Smart Evolution** - New mod options use mod defaults if not specified by modpack
- **Granular Control** - Path-based patching (e.g., `config/mod.toml:gameplay.difficulty`)
- **Space Efficiency** - Normalized database with value deduplication
- **Developer Friendly** - Visual tooling for patch creation

### Non-Goals (Initial Version)
- Backward compatibility or migration systems
- User modification detection/reporting (field reserved for future)
- Multi-user collaboration features
- Patch editing or reordering after creation

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     SBCOU System                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌────────────────────────────────────────────────────┐   │
│  │  DATABASE (Distribution Artifact)                  │   │
│  │  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │   │
│  │  SQLite database containing:                       │   │
│  │  - Normalized values (simple, list, dict)          │   │
│  │  - value_patches (individual operations)           │   │
│  │  - patches (grouped operations)                    │   │
│  │                                                     │   │
│  │  Ships with modpack: sbcou/distribution.db         │   │
│  └────────────────────────────────────────────────────┘   │
│           ▲                                    │            │
│           │                                    │            │
│           │ Creates/Updates                    │ Reads      │
│           │                                    │            │
│  ┌────────┴───────────────┐         ┌─────────▼─────────┐ │
│  │  DEVUI (Creator Tool)  │         │  MOD (Applicator) │ │
│  │  ━━━━━━━━━━━━━━━━━━━━━ │         │  ━━━━━━━━━━━━━━━━ │ │
│  │  Web-based tool for    │         │  Minecraft mod    │ │
│  │  modpack developers:   │         │  that applies     │ │
│  │                        │         │  patches at game  │ │
│  │  - Visualize diffs     │         │  startup:         │ │
│  │  - Create patches      │         │                   │ │
│  │  - Update database     │         │  - Track applied  │ │
│  │                        │         │  - Apply missing  │ │
│  │  Runs locally in       │         │  - Sequential     │ │
│  │  dev instance          │         │                   │ │
│  └────────────────────────┘         └───────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Scope Breakdown

### Scope 1: DATABASE
**Specification:** `spec/DATABASE.md`

**Purpose:** Distribution format for configuration patches

**Responsibilities:**
- Store configuration values with deduplication
- Define patch structure and relationships
- Provide query interface for patch application
- Serve as modpack distribution artifact

**Key Components:**
- Value storage tables (simple_values, list_values, dictionary_values, key_value_pairs)
- Patch storage tables (value_patches, patches)
- Value reference notation (S:42, L:5, D:10)
- SQLite as storage engine

**Status:** Schema fully defined, ready for implementation

---

### Scope 2: DEVUI
**Specification:** `spec/DEVUI.md`

**Purpose:** Tool for modpack developers to create and manage patches

**Responsibilities:**
- Compute configuration differences
- Visualize changes in hierarchical tree
- Allow selective patch creation
- Update distribution database

**Key Components:**
- Web server (local, runs at game instance root)
- Changes Tree visualization
- Value Patches staging panel
- Patch creation dialog
- Database transaction management

**Status:** UI and workflow fully specified, technology stack to be decided

---

### Scope 3: MOD
**Specification:** `spec/MOD.md`

**Purpose:** Minecraft mod that applies patches at game startup

**Responsibilities:**
- Track which patches have been applied
- Detect missing patches
- Apply patches in sequence before mods load configs
- Handle TOML and JSON config files

**Key Components:**
- Patch application tracking system
- Config file parser (TOML/JSON)
- Value resolution algorithm
- Patch action executor (set, default, delete)
- Single-pass file patching

**Status:** Core algorithm defined, mod loader and tracking system to be designed

## Development Phases

### Phase 1: Core Infrastructure
- Implement database schema
- Build value processing and deduplication logic
- Create patch application engine (without tracking)

### Phase 2: Mod Implementation
- Choose mod loader (Forge/Fabric/NeoForge)
- Implement patch tracking system
- Integrate with Minecraft startup lifecycle
- Handle TOML/JSON parsing

### Phase 3: Developer UI
- Choose technology stack (backend/frontend)
- Implement baseline detection and diff computation
- Build Changes Tree visualization
- Create patch creation workflow

### Phase 4: Testing & Refinement
- Test with real modpacks
- Performance optimization
- Error handling improvements
- Documentation and guides

## Success Criteria

A successful SBCOU implementation will:
1. ✅ Allow modpack creators to ship granular config overrides
2. ✅ Preserve user customizations when mods update
3. ✅ Apply new mod config options automatically if not patched
4. ✅ Use minimal disk space through value deduplication
5. ✅ Provide intuitive tooling for patch creation
6. ✅ Apply patches reliably before mods load configs
7. ✅ Support TOML and JSON config formats
8. ✅ Track patch application to avoid duplicates

## Technology Decisions

### Decided
- **Database:** SQLite (embedded, widely supported)
- **Config Formats:** TOML and JSON (initial support)
- **Value Reference:** Strict notation (S:42, L:5, D:10)
- **Patch Batching:** Single pass per file
- **Deduplication:** UNIQUE constraints on database

### To Be Decided
- **Mod Loader:** Forge, Fabric, NeoForge, or multi-loader
- **DEVUI Backend:** Node.js, Python, Java, or Go
- **DEVUI Frontend:** React, Vue, Svelte, or Vanilla JS
- **Deployment:** Standalone executable, package, or bundled
- **Tracking Storage:** Database table, file, or embedded in configs

## Game Instance Structure
```
{gameInstanceRoot}/
├── config/                      # Minecraft config files
│   ├── somemod/
│   │   └── world.toml
│   └── anothermod/
│       └── settings.json
├── mods/
│   └── sbcou-<version>.jar      # SBCOU mod file
└── sbcou/                       # SBCOU mod directory
    ├── distribution.db          # Patch database (ships with modpack)
    └── applied_patches.json     # Patch application tracking (generated by mod)
```

## Next Steps

1. **Review Specifications** - Ensure all three scopes are clearly defined
2. **Technology Selection** - Choose tech stack for DEVUI and MOD
3. **Implementation Planning** - Define development milestones
4. **Prototype Development** - Build proof-of-concept for each scope
5. **Integration Testing** - Verify all three parts work together

## Project Status

**Current Phase:** Requirements Discovery Complete
**Next Phase:** Technology Selection and Implementation Planning
