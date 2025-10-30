# Abstract Database - Implementation Guide

**GitHub Issue:** [#1 Abstract Database](https://github.com/Raconteur32/sbcou/issues/1)

## Overview

This guide describes the implementation of a secure, version-controlled database connection system for SBCOU. The abstract base class handles database initialization, version migrations, and transactional operations.

**Key Design:** AbstractDatabase has **zero dependencies** on other project classes. The database directory path is provided at instantiation.

## Purpose

**What:** Abstract base class for all SBCOU database connections
**Where:** `common/src/main/java/com/sbcou/database/AbstractDatabase.java`
**Why:** Provides consistent database access pattern with version control
**Dependencies:** None (completely standalone)

## Key Responsibilities

1. **Database Initialization** - Create database file if it doesn't exist
2. **Version Control** - Track schema versions and apply migrations automatically
3. **Migration Management** - Apply SQL migrations in correct order with rollback support
4. **Transaction Support** - Safe transaction execution with automatic commit/rollback
5. **Connection Management** - Secure connection handling and cleanup

## Architecture

### Class Structure

```java
public abstract class AbstractDatabase {
    private final String dbFileName;
    private final Path dbPath;
    private final String versioningResourcePath;
    private Connection connection;
}
```

### Constructor Signature

```java
public AbstractDatabase(Path dbDirectory, String dbFileName) throws SQLException
```

**Parameters:**
- `dbDirectory` - Directory where database file will be stored (e.g., `/path/to/sbcou/`)
- `dbFileName` - Name of database file (e.g., `distribution.db`)

**Result:** Database file at `dbDirectory/dbFileName`

### Dependency Hierarchy

```
AbstractDatabase (common) - No dependencies
  └─→ DistributionDatabase (common) - Passes sbcou/ path to AbstractDatabase
```

## Implementation Details

### 1. Constructor and Initialization

**Constructor:**
```java
public AbstractDatabase(Path dbDirectory, String dbFileName) throws SQLException {
    this.dbFileName = dbFileName;
    this.dbPath = dbDirectory.resolve(dbFileName);
    this.versioningResourcePath = "database/" + dbFileName.replace(".db", "") + "/";

    initializeDatabase();
}
```

**Key Points:**
- Caller is responsible for determining `dbDirectory`
- `dbFileName` determines migration resource path
- Migration files: `database/<db_name>/v1.sql`, `v2.sql`, etc.

**Usage Example:**
```java
// Caller provides the path
Path sbcouPath = Paths.get("/path/to/minecraft/instance/sbcou");
DistributionDatabase db = new DistributionDatabase(sbcouPath, "distribution.db");
// Result: /path/to/minecraft/instance/sbcou/distribution.db
```

### 2. Database Initialization Flow

```
initializeDatabase()
  ├─→ Create dbDirectory if it doesn't exist
  ├─→ Check if database file exists (isNewDatabase flag)
  ├─→ Create JDBC connection
  ├─→ Set autoCommit = false (transaction mode)
  ├─→ Initialize version tracking table
  └─→ Apply migrations
```

**Code Pattern:**
```java
private void initializeDatabase() throws SQLException {
    try {
        // Create database directory if it doesn't exist
        Files.createDirectories(dbPath.getParent());

        boolean isNewDatabase = !Files.exists(dbPath);

        // Create SQLite connection
        String url = "jdbc:sqlite:" + dbPath.toString();
        connection = DriverManager.getConnection(url);
        connection.setAutoCommit(false); // Transaction mode

        // Initialize version control
        initializeVersionTable();
        applyMigrations(isNewDatabase);

    } catch (IOException e) {
        throw new SQLException("Failed to initialize database directories", e);
    }
}
```

### 3. Version Tracking Table

**Schema:**
```sql
CREATE TABLE IF NOT EXISTS db_version (
    version INTEGER PRIMARY KEY,
    applied_at TEXT NOT NULL,
    description TEXT
)
```

**Purpose:**
- Track which migration versions have been applied
- Record when migrations were applied (ISO 8601 timestamp)
- Store migration description for debugging

**Implementation:**
```java
private void initializeVersionTable() throws SQLException {
    String createVersionTable = """
        CREATE TABLE IF NOT EXISTS db_version (
            version INTEGER PRIMARY KEY,
            applied_at TEXT NOT NULL,
            description TEXT
        )
        """;

    try (Statement stmt = connection.createStatement()) {
        stmt.execute(createVersionTable);
    }
}
```

### 4. Migration System

**Migration File Structure:**
```
JAR resources:
  database/
    distribution/
      v1.sql    # Initial schema (6 tables)
      v2.sql    # Future: Add indexes
      v3.sql    # Future: Add new features
```

**Migration Application Flow:**
```
applyMigrations(isNewDatabase)
  ├─→ getCurrentVersion() from db_version table
  ├─→ getAvailableVersions() from JAR resources
  ├─→ Sort versions ascending
  └─→ For each version > currentVersion:
       ├─→ Read migration SQL from resources
       ├─→ Execute in transaction
       ├─→ recordMigration() in db_version table
       └─→ Commit transaction
```

**Getting Current Version:**
```java
private int getCurrentVersion() throws SQLException {
    String query = "SELECT MAX(version) FROM db_version";
    try (Statement stmt = connection.createStatement();
         ResultSet rs = stmt.executeQuery(query)) {
        return rs.next() ? rs.getInt(1) : 0;
    }
}
```

**Finding Available Migrations:**
```java
private List<Integer> getAvailableVersions() {
    List<Integer> versions = new ArrayList<>();

    // Try to find version files in resources
    int version = 1;
    while (true) {
        String resourcePath = versioningResourcePath + "v" + version + ".sql";
        try (InputStream is = getClass().getClassLoader().getResourceAsStream(resourcePath)) {
            if (is == null) {
                break;
            }
            versions.add(version);
            version++;
        } catch (IOException e) {
            // End of available migrations
            break;
        }
    }

    return versions;
}
```

**Applying Migrations:**
```java
private void applyMigrations(boolean isNewDatabase) throws SQLException {
    int currentVersion = getCurrentVersion();
    List<Integer> availableVersions = getAvailableVersions();

    if (availableVersions.isEmpty()) {
        throw new SQLException("No migration files found for database: " + dbFileName);
    }

    Collections.sort(availableVersions);

    for (Integer version : availableVersions) {
        if (version > currentVersion) {
            applyMigration(version);
        }
    }
}
```

**Applying Single Migration:**
```java
private void applyMigration(int version) throws SQLException {
    String resourcePath = versioningResourcePath + "v" + version + ".sql";

    try (InputStream is = getClass().getClassLoader().getResourceAsStream(resourcePath)) {
        if (is == null) {
            throw new SQLException("Migration file not found: " + resourcePath);
        }

        // Read migration SQL
        String migrationSql;
        try (Scanner scanner = new Scanner(is, "UTF-8")) {
            scanner.useDelimiter("\\A");
            migrationSql = scanner.hasNext() ? scanner.next() : "";
        }

        // Execute migration in transaction
        executeInTransaction(() -> {
            try (Statement stmt = connection.createStatement()) {
                // Split and execute SQL statements
                String[] statements = migrationSql.split(";");
                for (String sql : statements) {
                    String trimmedSql = sql.trim();
                    if (!trimmedSql.isEmpty()) {
                        stmt.execute(trimmedSql);
                    }
                }

                // Record migration
                recordMigration(version, "Applied migration v" + version);

            } catch (SQLException e) {
                throw new RuntimeException("Migration failed for version " + version, e);
            }
        });

    } catch (IOException e) {
        throw new SQLException("Failed to read migration file: " + resourcePath, e);
    }
}
```

**Recording Migration:**
```java
private void recordMigration(int version, String description) throws SQLException {
    String insert = "INSERT INTO db_version (version, applied_at, description) VALUES (?, ?, ?)";
    try (PreparedStatement stmt = connection.prepareStatement(insert)) {
        stmt.setInt(1, version);
        stmt.setString(2, LocalDateTime.now().toString());
        stmt.setString(3, description);
        stmt.executeUpdate();
    }
}
```

### 5. Transaction Support

**Two Transaction Methods:**

**Method 1: Runnable (no return value)**
```java
public void executeInTransaction(Runnable transaction) throws SQLException {
    try {
        transaction.run();
        connection.commit();
    } catch (Exception e) {
        connection.rollback();
        if (e instanceof SQLException) {
            throw (SQLException) e;
        } else {
            throw new SQLException("Transaction failed", e);
        }
    }
}
```

**Method 2: Callable (with return value)**
```java
public <T> T executeInTransaction(TransactionCallable<T> transaction) throws SQLException {
    try {
        T result = transaction.call(connection);
        connection.commit();
        return result;
    } catch (Exception e) {
        connection.rollback();
        if (e instanceof SQLException) {
            throw (SQLException) e;
        } else {
            throw new SQLException("Transaction failed", e);
        }
    }
}

@FunctionalInterface
public interface TransactionCallable<T> {
    T call(Connection connection) throws SQLException;
}
```

**Usage Examples:**
```java
// Example 1: Insert without return value
database.executeInTransaction(() -> {
    try (PreparedStatement stmt = connection.prepareStatement(
            "INSERT INTO patches (name) VALUES (?)")) {
        stmt.setString(1, "001-increase-difficulty");
        stmt.executeUpdate();
    }
});

// Example 2: Insert and return generated ID
int patchId = database.executeInTransaction(conn -> {
    try (PreparedStatement stmt = conn.prepareStatement(
            "INSERT INTO patches (name) VALUES (?)",
            Statement.RETURN_GENERATED_KEYS)) {
        stmt.setString(1, "001-increase-difficulty");
        stmt.executeUpdate();

        try (ResultSet rs = stmt.getGeneratedKeys()) {
            if (rs.next()) {
                return rs.getInt(1);
            }
            throw new SQLException("Failed to get generated patch ID");
        }
    }
});
```

### 6. Connection Management

**Access Pattern:**
```java
protected Connection getConnection() {
    return connection;
}
```

- Protected access (only subclasses can access)
- Used by subclasses to create PreparedStatements
- Connection maintained for lifetime of AbstractDatabase instance

**Cleanup Pattern:**
```java
public void close() throws SQLException {
    if (connection != null && !connection.isClosed()) {
        connection.close();
    }
}
```

**Usage with try-with-resources:**
```java
try (DistributionDatabase db = new DistributionDatabase(sbcouPath, "distribution.db")) {
    List<Patch> patches = db.getAllPatches();
} // Auto-closed
```

## Concurrency Considerations

**SQLite Concurrency:**
- SQLite handles concurrency internally with file-level locking
- **WAL mode** (Write-Ahead Logging) allows multiple readers + single writer
- No need for application-level locking
- JDBC driver handles thread safety

**SBCOU Usage Patterns:**
- **Mod:** Read-only access (multiple instances can read simultaneously)
- **DevUI:** Read-write access (single process expected)
- **Conflict:** SQLite will handle with SQLITE_BUSY errors if both run

## Error Handling

**Critical Errors (throw SQLException):**
- Database directory cannot be created
- Migration file not found in resources
- Migration SQL execution fails
- Connection cannot be established

**Logging Levels:**
- `INFO`: Database connected, migration applied
- `WARN`: (not used)
- `ERROR`: Migration failed, connection failed, IO errors

**Migration Failure Recovery:**
1. Transaction is rolled back automatically
2. Database remains at previous version
3. SQLException propagates to caller with descriptive message

## Testing Strategy

**Unit Tests:**
1. **Initialization Tests**
   - Create new database from scratch
   - Verify version table created
   - Verify directories created

2. **Migration Tests**
   - Apply single migration
   - Apply multiple migrations in sequence
   - Verify version table updated correctly
   - Test idempotency (re-running same version does nothing)

3. **Transaction Tests**
   - Successful transaction commits
   - Failed transaction rolls back
   - Transaction with return value

4. **Version Control Tests**
   - getCurrentVersion() accuracy
   - getAvailableVersions() finds all migration files
   - Migrations applied in correct order

**Integration Tests:**
1. Create database, close, reopen (persistence)
2. Apply migration, verify schema changes
3. Multiple migrations in sequence

## Implementation Checklist

- [ ] Create `common/src/main/java/com/sbcou/database/AbstractDatabase.java`
- [ ] Implement constructor with `Path dbDirectory, String dbFileName`
- [ ] Implement initializeDatabase() method
- [ ] Implement initializeVersionTable() method
- [ ] Implement getCurrentVersion() method
- [ ] Implement getAvailableVersions() method
- [ ] Implement applyMigrations() method
- [ ] Implement applyMigration() method
- [ ] Implement recordMigration() method
- [ ] Implement executeInTransaction() (Runnable version)
- [ ] Implement executeInTransaction() (Callable version)
- [ ] Implement TransactionCallable interface
- [ ] Implement getConnection() method
- [ ] Implement close() method
- [ ] Create `common/src/main/resources/database/distribution/v1.sql`
- [ ] Write unit tests for all methods
- [ ] Write integration tests for migration flow
- [ ] Document in JavaDoc

## Example Usage

**Concrete Implementation (DistributionDatabase):**
```java
public class DistributionDatabase extends AbstractDatabase {

    public DistributionDatabase(Path sbcouDirectory) throws SQLException {
        super(sbcouDirectory, "distribution.db");
    }

    public List<Patch> getAllPatches() throws SQLException {
        String query = "SELECT id, name FROM patches ORDER BY id";
        List<Patch> patches = new ArrayList<>();

        try (PreparedStatement stmt = getConnection().prepareStatement(query);
             ResultSet rs = stmt.executeQuery()) {
            while (rs.next()) {
                patches.add(new Patch(rs.getInt("id"), rs.getString("name")));
            }
        }

        return patches;
    }
}
```

**Usage in Mod (with PathUtils):**
```java
public class SBCOUMod {
    public void initialize() {
        Path sbcouPath = PathUtils.getSBCOUPath(); // From PathUtils

        try (DistributionDatabase db = new DistributionDatabase(sbcouPath)) {
            List<Patch> patches = db.getAllPatches();
            // Apply patches...
        } catch (SQLException e) {
            LOGGER.error("Failed to initialize database", e);
        }
    }
}
```

**Usage in DevUI (with direct path):**
```java
public class DevUIServer {
    public void createPatch(Path gameInstancePath) {
        Path sbcouPath = gameInstancePath.resolve("sbcou");

        try (DistributionDatabase db = new DistributionDatabase(sbcouPath)) {
            // Create patch...
        } catch (SQLException e) {
            throw new RuntimeException("Failed to access database", e);
        }
    }
}
```

## Migration File Example

**File:** `common/src/main/resources/database/distribution/v1.sql`

```sql
-- SBCOU Distribution Database - Version 1
-- Initial schema with value deduplication

CREATE TABLE simple_values (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    type TEXT NOT NULL,
    value TEXT NOT NULL,
    UNIQUE(type, value)
);

CREATE TABLE list_values (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    values TEXT NOT NULL,
    UNIQUE(values)
);

CREATE TABLE dictionary_values (
    id INTEGER PRIMARY KEY AUTOINCREMENT
);

CREATE TABLE key_value_pairs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    dictionary_id INTEGER NOT NULL,
    key TEXT NOT NULL,
    value_ref TEXT NOT NULL,
    FOREIGN KEY (dictionary_id) REFERENCES dictionary_values(id),
    UNIQUE(dictionary_id, key)
);

CREATE TABLE value_patches (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    patch_id INTEGER NOT NULL,
    path TEXT NOT NULL,
    action TEXT NOT NULL CHECK(action IN ('set', 'default', 'delete')),
    to_value TEXT,
    from_value TEXT,
    FOREIGN KEY (patch_id) REFERENCES patches(id)
);

CREATE TABLE patches (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL UNIQUE
);
```

## Reference Implementation

Based on AbstractDatabase from a previous mod project.

**Removed:**
- Backup system (not needed)
- Inter-process file locking (SQLite handles it)
- PathUtils dependency (path provided at construction)

**Kept:**
- Version control with db_version table
- Migration system with automatic application
- Transaction support (Runnable and Callable)
- Connection management

## Original Reference Code

<details>
<summary>Full original AbstractDatabase.java from reference project (click to expand)</summary>

```java
package fr.raconteur.chatlogs.database;

import fr.raconteur.chatlogs.ChatLogsMod;
import fr.raconteur.chatlogs.utils.PathUtils;

import java.io.IOException;
import java.io.InputStream;
import java.io.RandomAccessFile;
import java.nio.channels.FileChannel;
import java.nio.channels.FileLock;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardCopyOption;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Scanner;

public abstract class AbstractDatabase {
    private final String dbFileName;
    private final Path dbPath;
    private final Path backupDir;
    private final String versioningResourcePath;
    private Connection connection;

    // Inter-process locking
    private RandomAccessFile lockRaf;
    private FileLock processLock;

    public AbstractDatabase(String dbFileName) throws SQLException {
        this.dbFileName = dbFileName;

        // Use the same folder as chatlogs
        this.dbPath = PathUtils.getChatlogsPath().resolve(dbFileName);
        this.backupDir = PathUtils.getChatlogsPath().resolve("backups").resolve(dbFileName.replace(".db", ""));
        this.versioningResourcePath = "database/" + dbFileName.replace(".db", "") + "/";

        initializeDatabase();
    }

    private void initializeDatabase() throws SQLException {
        try {
            // Create directories if they don't exist
            Files.createDirectories(dbPath.getParent());
            Files.createDirectories(backupDir);

            // Clean up any orphaned lock files first
            cleanupOrphanedLocks();

            // Acquire inter-process lock
            acquireProcessLock();

            boolean isNewDatabase = !Files.exists(dbPath);

            // Create connection
            String url = "jdbc:sqlite:" + dbPath.toString();
            connection = DriverManager.getConnection(url);
            connection.setAutoCommit(false);

            ChatLogsMod.LOGGER.info("Connected to database: {}", dbPath);

            // Initialize version tracking table
            initializeVersionTable();

            // Apply migrations
            applyMigrations(isNewDatabase);

        } catch (IOException e) {
            releaseProcessLock();
            throw new SQLException("Failed to initialize database directories", e);
        }
    }

    private void initializeVersionTable() throws SQLException {
        String createVersionTable = """
            CREATE TABLE IF NOT EXISTS db_version (
                version INTEGER PRIMARY KEY,
                applied_at TEXT NOT NULL,
                description TEXT
            )
            """;

        try (Statement stmt = connection.createStatement()) {
            stmt.execute(createVersionTable);
        }
    }

    private void applyMigrations(boolean isNewDatabase) throws SQLException {
        int currentVersion = getCurrentVersion();
        List<Integer> availableVersions = getAvailableVersions();

        if (availableVersions.isEmpty()) {
            ChatLogsMod.LOGGER.warn("No migration files found for database: {}", dbFileName);
            return;
        }

        Collections.sort(availableVersions);

        for (Integer version : availableVersions) {
            if (version > currentVersion) {
                applyMigration(version, isNewDatabase && version == availableVersions.get(0));
            }
        }
    }

    private int getCurrentVersion() throws SQLException {
        String query = "SELECT MAX(version) FROM db_version";
        try (Statement stmt = connection.createStatement();
             ResultSet rs = stmt.executeQuery(query)) {
            return rs.next() ? rs.getInt(1) : 0;
        }
    }

    private List<Integer> getAvailableVersions() {
        List<Integer> versions = new ArrayList<>();

        // Try to find version files in resources
        int version = 1;
        while (true) {
            String resourcePath = versioningResourcePath + "v" + version + ".sql";
            ChatLogsMod.LOGGER.info("Looking for migration file: {}", resourcePath);
            try (InputStream is = getClass().getClassLoader().getResourceAsStream(resourcePath)) {
                if (is == null) {
                    ChatLogsMod.LOGGER.info("Migration file not found: {}", resourcePath);
                    break;
                }
                ChatLogsMod.LOGGER.info("Found migration file: {}", resourcePath);
                versions.add(version);
                version++;
            } catch (Exception e) {
                throw new RuntimeException("Critical error checking for version file " + resourcePath + ": " + e.getMessage(), e);
            }
        }

        ChatLogsMod.LOGGER.info("Found {} migration files for database: {}", versions.size(), dbFileName);
        return versions;
    }

    private void applyMigration(int version, boolean skipBackup) throws SQLException {
        String resourcePath = versioningResourcePath + "v" + version + ".sql";

        try (InputStream is = getClass().getClassLoader().getResourceAsStream(resourcePath)) {
            if (is == null) {
                throw new SQLException("Migration file not found: " + resourcePath);
            }

            // Create backup before migration (except for initial creation)
            if (!skipBackup) {
                createBackup(version);
            }

            // Read migration SQL
            String migrationSql;
            try (Scanner scanner = new Scanner(is, "UTF-8")) {
                scanner.useDelimiter("\\A");
                migrationSql = scanner.hasNext() ? scanner.next() : "";
            }

            // Execute migration in transaction
            executeInTransaction(() -> {
                try (Statement stmt = connection.createStatement()) {
                    // Split and execute SQL statements
                    String[] statements = migrationSql.split(";");
                    for (String sql : statements) {
                        String trimmedSql = sql.trim();
                        if (!trimmedSql.isEmpty()) {
                            stmt.execute(trimmedSql);
                        }
                    }

                    // Record migration
                    recordMigration(version, "Applied migration v" + version);

                } catch (SQLException e) {
                    throw new RuntimeException("Migration failed for version " + version, e);
                }
            });

            ChatLogsMod.LOGGER.info("Applied migration v{} to database: {}", version, dbFileName);

        } catch (IOException e) {
            throw new SQLException("Failed to read migration file: " + resourcePath, e);
        }
    }

    private void createBackup(int version) throws SQLException {
        try {
            String timestamp = LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyyMMdd_HHmmss"));
            String backupFileName = String.format("%s_v%d_%s.db", dbFileName.replace(".db", ""), version - 1, timestamp);
            Path backupPath = backupDir.resolve(backupFileName);

            Files.copy(dbPath, backupPath, StandardCopyOption.REPLACE_EXISTING);
            ChatLogsMod.LOGGER.info("Created backup before migration v{}: {}", version, backupPath);

        } catch (IOException e) {
            throw new SQLException("Failed to create backup before migration", e);
        }
    }

    private void recordMigration(int version, String description) throws SQLException {
        String insert = "INSERT INTO db_version (version, applied_at, description) VALUES (?, ?, ?)";
        try (PreparedStatement stmt = connection.prepareStatement(insert)) {
            stmt.setInt(1, version);
            stmt.setString(2, LocalDateTime.now().toString());
            stmt.setString(3, description);
            stmt.executeUpdate();
        }
    }

    public void executeInTransaction(Runnable transaction) throws SQLException {
        try {
            transaction.run();
            connection.commit();
        } catch (Exception e) {
            connection.rollback();
            if (e instanceof SQLException) {
                throw (SQLException) e;
            } else {
                throw new SQLException("Transaction failed", e);
            }
        }
    }

    public <T> T executeInTransaction(TransactionCallable<T> transaction) throws SQLException {
        try {
            T result = transaction.call(connection);
            connection.commit();
            return result;
        } catch (Exception e) {
            connection.rollback();
            if (e instanceof SQLException) {
                throw (SQLException) e;
            } else {
                throw new SQLException("Transaction failed", e);
            }
        }
    }

    protected Connection getConnection() {
        return connection;
    }

    public void close() throws SQLException {
        if (connection != null && !connection.isClosed()) {
            connection.close();
            ChatLogsMod.LOGGER.info("Closed database connection: {}", dbFileName);
        }
        releaseProcessLock();
    }

    /**
     * Clean up any orphaned lock files from previous crashed processes
     */
    private void cleanupOrphanedLocks() {
        Path lockPath = Paths.get(dbPath.toString() + ".lock");
        if (Files.exists(lockPath)) {
            try {
                // Try to acquire lock to test if it's orphaned
                try (RandomAccessFile testRaf = new RandomAccessFile(lockPath.toFile(), "rw");
                     FileChannel testChannel = testRaf.getChannel()) {

                    FileLock testLock = testChannel.tryLock();
                    if (testLock != null) {
                        // Lock was acquired, meaning it was orphaned
                        testLock.release();
                        Files.delete(lockPath);
                        ChatLogsMod.LOGGER.info("Cleaned up orphaned database lock file: {}", lockPath);
                    }
                }
            } catch (IOException e) {
                ChatLogsMod.LOGGER.warn("Failed to clean up potential orphaned lock file: {}", lockPath, e);
            }
        }
    }

    /**
     * Acquire inter-process lock for the database
     */
    private void acquireProcessLock() throws SQLException {
        try {
            Path lockPath = Paths.get(dbPath.toString() + ".lock");
            lockRaf = new RandomAccessFile(lockPath.toFile(), "rw");
            FileChannel channel = lockRaf.getChannel();

            processLock = channel.tryLock();
            if (processLock == null) {
                lockRaf.close();
                throw new SQLException("Minecraft may already be running on this instance. This is not supported by chatlogs mod. (Database locked: " + dbFileName + ")");
            }

            // Write PID for debugging purposes
            lockRaf.seek(0);
            lockRaf.writeUTF("PID:" + ProcessHandle.current().pid() + " DB:" + dbFileName);

            ChatLogsMod.LOGGER.info("Acquired database process lock: {}", dbFileName);

        } catch (IOException e) {
            throw new SQLException("Failed to acquire database process lock: " + dbFileName, e);
        }
    }

    /**
     * Release inter-process lock
     */
    private void releaseProcessLock() {
        try {
            if (processLock != null) {
                processLock.release();
                processLock = null;
                ChatLogsMod.LOGGER.debug("Released database process lock: {}", dbFileName);
            }
        } catch (IOException e) {
            ChatLogsMod.LOGGER.warn("Error releasing database process lock: {}", dbFileName, e);
        }

        try {
            if (lockRaf != null) {
                lockRaf.close();
                lockRaf = null;
            }
        } catch (IOException e) {
            ChatLogsMod.LOGGER.warn("Error closing database lock file: {}", dbFileName, e);
        }

        // Clean up lock file
        try {
            Path lockPath = Paths.get(dbPath.toString() + ".lock");
            if (Files.exists(lockPath)) {
                Files.delete(lockPath);
                ChatLogsMod.LOGGER.debug("Deleted database lock file: {}", lockPath);
            }
        } catch (IOException e) {
            ChatLogsMod.LOGGER.warn("Failed to delete database lock file: {}", dbFileName, e);
        }
    }

    @FunctionalInterface
    public interface TransactionCallable<T> {
        T call(Connection connection) throws SQLException;
    }
}
```

</details>

## Key Design Decision

**Zero Dependencies:** AbstractDatabase takes the database directory path as a constructor parameter, making it completely independent of other project classes. Callers (like DistributionDatabase) are responsible for determining the correct path.

---

**Status:** Ready for Implementation
**Priority:** High (foundation for all database operations)
**Dependencies:** None
