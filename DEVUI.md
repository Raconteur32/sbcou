# Modpack Developer UI - Specification

## Overview

A web-based tool that allows modpack developers to visualize configuration changes in their development instance, create patches from those changes, and export them for distribution. The tool runs as a local web server at the root of the game instance directory.

## Purpose

Enable modpack developers to:
1. See differences between expected config state (with existing patches) and current dev instance state
2. Selectively create value patches from detected changes
3. Organize and name patches for distribution
4. Export patches by updating the SQLite database that ships with the modpack

## Architecture

### System Components

```
┌─────────────────────────────────────────┐
│         Browser (Frontend)              │
│  ┌─────────────────────────────────┐   │
│  │ Web Application                 │   │
│  │ ├─ Changes Tree Component       │   │
│  │ ├─ Value Patches Panel          │   │
│  │ └─ Create Patch Modal           │   │
│  └─────────────────────────────────┘   │
└──────────────┬──────────────────────────┘
               │ HTTP/REST API
               │
┌──────────────▼──────────────────────────┐
│    Local Web Server (Backend)          │
│  ┌─────────────────────────────────┐   │
│  │ API Endpoints                   │   │
│  │ ├─ GET  /api/changes            │   │
│  │ ├─ POST /api/value-patch/add    │   │
│  │ ├─ POST /api/value-patch/cancel │   │
│  │ ├─ GET  /api/pending            │   │
│  │ └─ POST /api/patch/create       │   │
│  └─────────────────────────────────┘   │
│  ┌─────────────────────────────────┐   │
│  │ Services                        │   │
│  │ ├─ DiffEngine                   │   │
│  │ ├─ ConfigParser (TOML/JSON)     │   │
│  │ ├─ DatabaseManager (SQLite)     │   │
│  │ └─ ValueProcessor               │   │
│  └─────────────────────────────────┘   │
└──────────────┬──────────────────────────┘
               │ File System Access
               │
┌──────────────▼──────────────────────────┐
│    Game Instance Directory              │
│  ├─ config/                             │
│  │   ├─ somemod/world.toml              │
│  │   └─ anothermod/settings.json        │
│  └─ defaultconfigs/                     │
│      └─ patches.db (SQLite)             │
└─────────────────────────────────────────┘
```

### Technology Stack

**To Be Decided:**
- **Backend:** Node.js, Python, Java, or Go
- **Frontend:** React, Vue, Svelte, or Vanilla JS
- **Deployment:** Standalone executable, npm/pip package, or bundled with mod

**Requirements:**
- TOML and JSON parsing support
- SQLite database access
- Local file system access to config directory
- Web server with REST API

## User Interface Design

### Layout

```
┌─────────────────────────────────────────────────────────────────┐
│                    Modpack Patch Creator                        │
├────────────────────────────────┬────────────────────────────────┤
│                                │                                │
│   Changes Tree                 │   Value Patches (Pending)      │
│   (Left Panel)                 │   (Right Panel)                │
│                                │                                │
│   All detected differences     │   Patches queued for creation  │
│   between expected and current │                                │
│                                │                                │
└────────────────────────────────┴────────────────────────────────┘
```

### Changes Tree (Left Panel)

Hierarchical tree view of all detected configuration changes:

**Example Structure:**
```
Changes Detected
│
├─ 📄 config/somemod/world.toml
│   ├─ 🔧 gameplay [dict]
│   │   Type: DICT
│   │   Path: gameplay
│   │   Change: <complex - expand to see>
│   │   Actions: [Override] [Default] [Delete]
│   │   │
│   │   ├─ 🔢 difficulty
│   │   │   Type: TEXT
│   │   │   Path: gameplay.difficulty
│   │   │   Change: "normal" → "hard"
│   │   │   Actions: [Override] [Default] [Delete]
│   │   │
│   │   └─ 🔧 mobs [dict]
│   │       Type: DICT
│   │       Path: gameplay.mobs
│   │       Change: <complex - expand to see>
│   │       Actions: [Override] [Default] [Delete]
│   │       │
│   │       ├─ 🔢 zombieSpeed
│   │       │   Type: FLOAT
│   │       │   Path: gameplay.mobs.zombieSpeed
│   │       │   Change: 1.0 → 2.5
│   │       │   Actions: [Override] [Default] [Delete]
│   │       │
│   │       └─ 🔢 spawnRate
│   │           Type: FLOAT
│   │           Path: gameplay.mobs.spawnRate
│   │           Change: 1.0 → 0.8
│   │           Actions: [Override] [Default] [Delete]
│   │
│   └─ 📋 enabledFeatures [list]
│       Type: LIST
│       Path: enabledFeatures
│       Change: ["feature1", "feature2"] → ["feature1", "feature3"]
│       Actions: [Override] [Default] [Delete]
│
└─ 📄 config/anothermod/settings.json
    └─ 🔢 maxPlayers
        Type: INTEGER
        Path: maxPlayers
        Change: 10 → 20
        Actions: [Override] [Default] [Delete]
```

**Node Display Information:**
- **Icon:** Visual indicator of type (🔧 dict, 🔢 primitive, 📋 list)
- **Name:** Config key name
- **Type:** Data type (TEXT, INTEGER, FLOAT, BOOLEAN, DICT, LIST)
- **Path:** Full dot-notation path from file root
- **Change:** Visual representation of the change
  - Primitives: `oldValue → newValue`
  - Complex: `<complex - expand to see>`
  - New values: `(not set) → newValue`
  - Deleted values: `oldValue → (deleted)`
- **Actions:** Three buttons for each node

**Node Actions:**

1. **[Override]** - Creates value_patch with `action="set"`
   - Unconditionally sets the value
   - Overwrites any existing value

2. **[Default]** - Creates value_patch with `action="default"`
   - Only applies if key doesn't exist in target config
   - Skips if key already exists

3. **[Delete]** - Creates value_patch with `action="delete"`
   - Removes the key from config file
   - `target_value` will be NULL

**No [Ignore] Button:**
- Ignored changes simply remain in the tree
- No explicit action needed to ignore
- Only acted-upon changes move to Value Patches panel

### Value Patches Panel (Right Panel)

Display of pending value patches that will be included in the next created patch:

**Example Structure:**
```
Value Patches (Pending)
│
├─ 📄 config/somemod/world.toml
│   ├─ ✅ gameplay.difficulty
│   │   Action: set
│   │   Value: S:99 ("hard")
│   │   [Cancel] ← Restore to Changes Tree
│   │
│   └─ ✅ gameplay.mobs
│       Action: set
│       Value: D:10 (full dictionary)
│       [Cancel]
│
└─ 📄 config/anothermod/settings.json
    ├─ ✅ maxPlayers
    │   Action: set
    │   Value: S:105 (20)
    │   [Cancel]
    │
    └─ ✅ oldFeature
        Action: delete
        Value: NULL
        [Cancel]

[Create Patch] ← Bottom of panel
```

**Panel Behavior:**
- **Read-only display** - No editing of action or value
- **[Cancel] button only** - Removes value_patch and restores change to tree
- **[Create Patch] button** - Opens patch creation modal

### Hierarchical Action Propagation

**Key Principle:** Acting on a parent node removes all child nodes from the Changes Tree.

**Example 1: Override at Parent Level**

```
Before [Override] on "gameplay.mobs":
├─ gameplay.mobs [dict]
│   ├─ zombieSpeed: 1.0 → 2.5
│   └─ spawnRate: 1.0 → 0.8

Action: Developer clicks [Override] on "gameplay.mobs"

After:
├─ Changes Tree: (both nodes removed)
│   └─ gameplay.mobs - REMOVED
│       ├─ zombieSpeed - REMOVED (child)
│       └─ spawnRate - REMOVED (child)
│
└─ Value Patches Panel:
    └─ ✅ gameplay.mobs [set, D:10]
        Current state captured: {zombieSpeed: 2.5, spawnRate: 0.8, enabled: true, ...}
        (Full dictionary including unchanged values)
```

**Example 2: Override at Leaf Level**

```
Before [Override] on "gameplay.difficulty":
├─ gameplay [dict]
│   ├─ difficulty: "normal" → "hard"
│   └─ mobs [dict]
│       ├─ zombieSpeed: 1.0 → 2.5
│       └─ spawnRate: 1.0 → 0.8

Action: Developer clicks [Override] on "gameplay.difficulty"

After:
├─ Changes Tree:
│   └─ gameplay [dict] (still visible, has other changes)
│       └─ mobs [dict] (still visible, has changes)
│           ├─ zombieSpeed: 1.0 → 2.5 (still visible)
│           └─ spawnRate: 1.0 → 0.8 (still visible)
│
└─ Value Patches Panel:
    └─ ✅ gameplay.difficulty [set, S:99]
```

### Complex Value Handling

**Lists - Atomic View:**
- Lists are always treated as complete units
- No element-level actions
- Acting on a list captures the entire current state

**Example:**
```
📋 enabledFeatures [list]
    Type: LIST
    Path: enabledFeatures
    Change: ["feature1", "feature2"] → ["feature1", "feature3"]
    Actions: [Override] [Default] [Delete]

When [Override] clicked:
├─ Captures: ["feature1", "feature3"]
├─ Creates list_value with references to both elements
└─ Creates value_patch with target_value: "L:5"
```

**Dictionaries - Full Override:**
- Acting on a dictionary captures the ENTIRE current state
- Includes both changed AND unchanged values
- All child nodes removed from Changes Tree

**Example:**
```toml
# Expected state (from existing patches)
[gameplay.mobs]
zombieSpeed = 1.0
spawnRate = 1.0
enabled = true
maxCount = 100

# Current state (in dev instance)
[gameplay.mobs]
zombieSpeed = 2.5  # Changed
spawnRate = 0.8    # Changed
enabled = true     # Unchanged
maxCount = 100     # Unchanged

When [Override] clicked on gameplay.mobs:
├─ Captures FULL current state: {zombieSpeed: 2.5, spawnRate: 0.8, enabled: true, maxCount: 100}
├─ Creates database entries for ALL four values
└─ Creates dictionary_value representing complete object
```

## Developer Workflow

### Complete Workflow Example

```
Step 1: Start Tool
├─ Developer runs web server in game instance root
├─ Server starts at http://localhost:3000
└─ Browser opens automatically

Step 2: View Changes
├─ Tool computes baseline:
│   ├─ Reads defaultconfigs/patches.db
│   ├─ Applies existing patches to default configs (in-memory)
│   └─ Result = "Expected State"
├─ Tool reads current config files = "Current State"
├─ Tool computes diff: Current - Expected
└─ Displays Changes Tree

Step 3: Review and Act on Changes
├─ Developer expands gameplay node
├─ Sees difficulty: "normal" → "hard"
├─ Clicks [Override] on gameplay.difficulty
├─ Node moves to Value Patches (Pending) panel
└─ Continues reviewing other changes

Step 4: Organize Pending Patches
├─ Developer reviews Value Patches panel
├─ Decides to cancel one: clicks [Cancel] on maxPlayers
├─ maxPlayers returns to Changes Tree
└─ Final pending list: 3 value patches

Step 5: Create Patch
├─ Developer clicks [Create Patch]
├─ Modal dialog appears
├─ Developer enters name: "difficulty-tweaks"
├─ Clicks [Confirm]
└─ System processes and saves to database

Step 6: Success and Reset
├─ Success popup appears: "Patch created successfully"
├─ Developer clicks [OK]
├─ UI resets:
│   ├─ Clear Value Patches panel
│   ├─ Recalculate Changes Tree (new patch now applied)
│   └─ Return to main view
└─ Ready for next patch creation session
```

## State Management

The UI maintains **three distinct states**:

### 1. Changes Tree (Computed State)

**Source:** Diff between expected and current config states

**Lifecycle:**
- Computed on initial load
- Recomputed after successful patch creation
- Updated when value_patch cancelled (node restored)

**Contents:**
- All detected configuration differences
- Hierarchical structure matching config file structure
- Each node has actions: [Override] [Default] [Delete]

### 2. Pending Value Patches (In-Memory State)

**Storage:** In-memory only (NOT in database)

**Lifecycle:**
- Created when developer acts on a change
- Stored temporarily until patch creation
- Cleared after successful patch creation
- Can be cancelled back to Changes Tree

**Structure:**
```javascript
{
  tempId: "uuid-1234",              // Temporary ID for UI tracking
  file: "config/somemod/world.toml",
  path: "gameplay.difficulty",
  action: "set",                     // or "default" or "delete"
  currentValue: {                    // Raw parsed value, not database ref yet
    type: "TEXT",
    value: "hard"
  }
}

// For complex values:
{
  tempId: "uuid-5678",
  file: "config/somemod/world.toml",
  path: "gameplay.mobs",
  action: "set",
  currentValue: {
    type: "DICT",
    value: {
      zombieSpeed: { type: "FLOAT", value: 2.5 },
      spawnRate: { type: "FLOAT", value: 0.8 },
      enabled: { type: "BOOLEAN", value: true },
      maxCount: { type: "INTEGER", value: 100 }
    }
  }
}
```

### 3. Database (Persistent State)

**Storage:** SQLite database at `defaultconfigs/patches.db`

**Lifecycle:**
- Only written when developer confirms patch creation
- Atomic transaction - all or nothing
- Becomes the distribution artifact for modpack

**Update Process:**
- Triggered by [Confirm] in Create Patch dialog
- Values processed with deduplication
- value_patches inserted
- patch group created
- Transaction committed
- Database updated in-place

## Baseline Detection and Diff Computation

### Baseline Calculation

The tool needs to determine the "expected state" to compute differences.

**Process:**

```
1. Locate Database
   ├─ Check for defaultconfigs/patches.db
   ├─ If exists: Continue to step 2
   └─ If not exists: Expected State = Fresh default configs (no patches applied)

2. Load Existing Patches
   ├─ Read SQLite database
   ├─ Query: SELECT * FROM patches ORDER BY id
   └─ Build list of all patches

3. Apply Patches to Default Configs (In-Memory)
   ├─ For each mod config file:
   │   ├─ Load default config (from mods)
   │   ├─ Apply patches 1, 2, 3... in sequence
   │   └─ Result = Expected config state for this file
   └─ Complete for all config files = "Expected State"

4. Load Current Configs
   ├─ Read all files from config/ directory
   └─ Parse TOML/JSON = "Current State"

5. Compute Diff
   ├─ For each config file:
   │   ├─ Compare Expected vs Current
   │   ├─ Identify modified values
   │   ├─ Identify new values (in Current, not in Expected)
   │   └─ Identify deleted values (in Expected, not in Current)
   └─ Build hierarchical diff tree
```

**Edge Cases:**

**New Modpack (no patches.db):**
```
Expected State = Fresh default configs
Current State = Whatever developer configured
Diff = All changes from defaults
```

**Config File Doesn't Exist:**
```
If expected config exists but current doesn't:
  → Show as "file deleted" (can create delete patch)

If current config exists but expected doesn't:
  → Show all values as "new" (can create set/default patches)
```

## Patch Creation Process

### Create Patch Dialog

**Modal Dialog:**
```
┌─────────────────────────────────────┐
│ Create Patch                        │
├─────────────────────────────────────┤
│ Patch Name:                         │
│ [_________________________]         │
│ (empty by default)                  │
│                                     │
│ Pending Value Patches: 3            │
│ ☑ gameplay.difficulty [set]         │
│ ☑ gameplay.mobs [set]               │
│ ☑ maxPlayers [default]              │
│                                     │
│      [Cancel]  [Confirm]            │
└─────────────────────────────────────┘
```

### Validation Rules

**Before database transaction begins:**

```python
def validate_patch_creation(patch_name, pending_value_patches):
    # Rule 1: Patch name cannot be empty
    if patch_name.strip() == "":
        return error("Patch name cannot be empty")

    # Rule 2: Patch name must be unique
    existing = query("SELECT id FROM patches WHERE name=?", patch_name)
    if existing:
        return error(f"Patch name '{patch_name}' already exists")

    # Rule 3: Must have at least one pending value_patch
    if len(pending_value_patches) == 0:
        return error("No value patches to create")

    return success()
```

### Database Transaction Process

**Atomic commit - all operations succeed or all fail:**

```
BEGIN TRANSACTION

Step 1: Process Values with Deduplication
├─ For each pending value_patch:
│   ├─ Parse currentValue recursively
│   ├─ For simple values:
│   │   ├─ Check: SELECT id FROM simple_values WHERE type=? AND value=?
│   │   ├─ If exists: Reuse existing id → "S:42"
│   │   └─ If not: INSERT and get new id → "S:99"
│   ├─ For lists:
│   │   ├─ Process each element recursively (get references)
│   │   ├─ Build values string: "S:1,S:2,S:3"
│   │   ├─ Check: SELECT id FROM list_values WHERE values=?
│   │   ├─ If exists: Reuse → "L:5"
│   │   └─ If not: INSERT → "L:10"
│   └─ For dicts:
│       ├─ Process each key-value pair recursively
│       ├─ Create/reuse key_value_pairs
│       ├─ Build pairs string: "1,2,3"
│       ├─ Check: SELECT id FROM dictionary_values WHERE pairs=?
│       ├─ If exists: Reuse → "D:42"
│       └─ If not: INSERT → "D:50"
└─ Result: Each pending value_patch has target_value reference

Step 2: Create value_patches
├─ For each pending value_patch:
│   └─ INSERT INTO value_patches (file, path, action, from_value, target_value)
│       VALUES (?, ?, ?, NULL, ?)
└─ Collect value_patch IDs: [1, 2, 3]

Step 3: Create Patch Group
├─ Build value_patches string: "1,2,3"
└─ INSERT INTO patches (name, value_patches) VALUES (?, ?)

COMMIT TRANSACTION

Result: Database updated in-place at defaultconfigs/patches.db
```

### Success Flow

```
1. Developer clicks [Confirm] in Create Patch dialog
2. System validates patch name and pending list
3. System executes database transaction
4. On success:
   ├─ Show success popup:
   │   ┌───────────────────┐
   │   │ Success           │
   │   ├───────────────────┤
   │   │ Patch created     │
   │   │ successfully      │
   │   │                   │
   │   │      [OK]         │
   │   └───────────────────┘
   └─ Wait for user to click [OK]
5. After [OK] clicked:
   ├─ Clear Pending Value Patches (in-memory state)
   ├─ Recalculate Changes Tree:
   │   ├─ Re-apply baseline detection (now includes new patch)
   │   ├─ Compute new diff
   │   └─ Update Changes Tree display
   └─ Return to main view (ready for next session)
```

### Error Handling

```
Validation Errors:
├─ Empty patch name → Show error message in modal
├─ Duplicate patch name → Show error message in modal
└─ No pending patches → Disable [Create Patch] button

Transaction Errors:
├─ Database locked → Retry with exponential backoff
├─ Disk full → Show error popup with details
├─ Constraint violation → Rollback and show error
└─ Any error → ROLLBACK transaction, show error popup
```

## API Specification

### GET /api/changes

**Description:** Compute and return diff tree between expected and current config states

**Response:**
```json
{
  "changes": [
    {
      "file": "config/somemod/world.toml",
      "path": "gameplay.difficulty",
      "type": "TEXT",
      "expectedValue": "normal",
      "currentValue": "hard",
      "changeType": "modified"
    },
    {
      "file": "config/somemod/world.toml",
      "path": "gameplay.mobs",
      "type": "DICT",
      "changeType": "modified",
      "children": [
        {
          "path": "gameplay.mobs.zombieSpeed",
          "type": "FLOAT",
          "expectedValue": 1.0,
          "currentValue": 2.5,
          "changeType": "modified"
        },
        {
          "path": "gameplay.mobs.spawnRate",
          "type": "FLOAT",
          "expectedValue": 1.0,
          "currentValue": 0.8,
          "changeType": "modified"
        }
      ]
    },
    {
      "file": "config/somemod/world.toml",
      "path": "enabledFeatures",
      "type": "LIST",
      "expectedValue": ["feature1", "feature2"],
      "currentValue": ["feature1", "feature3"],
      "changeType": "modified"
    },
    {
      "file": "config/anothermod/settings.json",
      "path": "maxPlayers",
      "type": "INTEGER",
      "expectedValue": 10,
      "currentValue": 20,
      "changeType": "modified"
    }
  ]
}
```

**Change Types:**
- `"modified"` - Value changed
- `"added"` - Key exists in current but not in expected
- `"deleted"` - Key exists in expected but not in current

### POST /api/value-patch/add

**Description:** Add change to pending value_patches (in-memory only)

**Request:**
```json
{
  "file": "config/somemod/world.toml",
  "path": "gameplay.difficulty",
  "action": "set",
  "currentValue": {
    "type": "TEXT",
    "value": "hard"
  }
}
```

**Response:**
```json
{
  "success": true,
  "tempId": "uuid-1234-5678-90ab",
  "pendingCount": 3
}
```

### POST /api/value-patch/cancel

**Description:** Remove value_patch from pending list, restore to Changes Tree

**Request:**
```json
{
  "tempId": "uuid-1234-5678-90ab"
}
```

**Response:**
```json
{
  "success": true,
  "pendingCount": 2
}
```

### GET /api/pending

**Description:** Get current pending value_patches

**Response:**
```json
{
  "pending": [
    {
      "tempId": "uuid-1234",
      "file": "config/somemod/world.toml",
      "path": "gameplay.difficulty",
      "action": "set",
      "currentValue": {
        "type": "TEXT",
        "value": "hard"
      }
    },
    {
      "tempId": "uuid-5678",
      "file": "config/somemod/world.toml",
      "path": "gameplay.mobs",
      "action": "set",
      "currentValue": {
        "type": "DICT",
        "value": {
          "zombieSpeed": { "type": "FLOAT", "value": 2.5 },
          "spawnRate": { "type": "FLOAT", "value": 0.8 }
        }
      }
    }
  ]
}
```

### POST /api/patch/create

**Description:** Create patch in database from pending value_patches

**Request:**
```json
{
  "name": "difficulty-tweaks",
  "pendingValuePatches": [
    {
      "file": "config/somemod/world.toml",
      "path": "gameplay.difficulty",
      "action": "set",
      "currentValue": {
        "type": "TEXT",
        "value": "hard"
      }
    },
    {
      "file": "config/somemod/world.toml",
      "path": "gameplay.mobs",
      "action": "set",
      "currentValue": {
        "type": "DICT",
        "value": {
          "zombieSpeed": { "type": "FLOAT", "value": 2.5 },
          "spawnRate": { "type": "FLOAT", "value": 0.8 }
        }
      }
    }
  ]
}
```

**Success Response:**
```json
{
  "success": true,
  "patchId": 11,
  "patchName": "difficulty-tweaks",
  "message": "Patch created successfully"
}
```

**Error Response:**
```json
{
  "success": false,
  "error": "Patch name 'difficulty-tweaks' already exists"
}
```

## Design Decisions Summary

| Aspect | Decision | Rationale |
|--------|----------|-----------|
| **Tool Type** | Web-based (local server) | Rich UI capabilities, cross-platform, modern frameworks |
| **Server Location** | Game instance root | Direct access to config/ and defaultconfigs/ directories |
| **Changes Display** | Hierarchical tree | Matches config file structure, intuitive navigation |
| **List Handling** | Atomic (no element actions) | Simplicity, predictable behavior |
| **Dict Handling** | Full override | Captures complete state including unchanged values |
| **Ignored Changes** | No explicit action | Simply leave in tree, no [Ignore] button clutter |
| **Value Patches** | Read-only except [Cancel] | Simple, clear workflow |
| **State Management** | In-memory until confirm | Atomic database operations, easy to cancel |
| **Patch Naming** | Empty by default, developer enters | Descriptive names for organization |
| **Name Validation** | Uniqueness enforced | Prevent conflicts and confusion |
| **Database Export** | In-place update | Direct update to distribution artifact |
| **Success Feedback** | Simple popup + reset | Clean workflow, ready for next session |
| **from_value** | NULL for now | Deferred feature, simplifies initial version |

## Open Questions for Implementation

1. **Backend Technology** - Node.js, Python, Java, or Go?
2. **Frontend Framework** - React, Vue, Svelte, or Vanilla JS?
3. **Deployment Method** - Standalone executable, npm/pip package, or bundled with mod?
4. **Server Launch** - Manual command, automatic on game start, or in-game command?
5. **Port Configuration** - Fixed port (3000) or configurable?
6. **Config Format Detection** - Auto-detect TOML/JSON or require configuration?
7. **Default Config Discovery** - How to find mod default configs for baseline?
8. **Large Config Performance** - Optimization strategies for 100+ config files?
9. **Concurrent Access** - Handle multiple developers or sessions?
10. **Error Recovery** - How to handle corrupted configs or database?

## Future Enhancements (Deferred)

**Not in scope for initial version:**

1. **from_value Usage** - Detect and report user modifications overridden by patches
2. **Patch Editing** - Modify existing patches after creation
3. **Patch Reordering** - Change patch application sequence
4. **Patch Deletion** - Remove patches from database
5. **Visual Diff** - Side-by-side file comparison view
6. **Multi-Patch Creation** - Organize pending value_patches into multiple named patches
7. **Patch Preview** - Show what configs will look like after patch applied
8. **Export Options** - SQL script export, partial database export
9. **Import Patches** - Merge patches from other sources
10. **Collaborative Features** - Share patches between developers
11. **Undo/Redo** - Reverse patch creation operations
12. **Search/Filter** - Find specific changes in large trees
13. **Batch Actions** - Apply same action to multiple nodes
14. **Config Validation** - Verify values are valid for mod

## Project Status

**Phase:** Requirements Discovery Complete
**Next Steps:** Technology stack selection, implementation planning
