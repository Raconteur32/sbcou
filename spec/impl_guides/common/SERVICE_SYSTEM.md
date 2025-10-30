# Service System - Implementation Guide

**GitHub Issue:** [#2 Service System](https://github.com/Raconteur32/sbcou/issues/2)

## Overview

This guide describes the implementation of a service loader system for SBCOU in the common/ subproject. Services provide platform-specific implementations (mod loader, devui, test environment) while keeping common code environment-agnostic.

**This guide only covers common/ implementation. Platform-specific implementations (Fabric, DevUI) will be defined in separate guides.**

## Purpose

**What:** Service discovery and loading system for platform-specific implementations
**Where:** `common/src/main/java/com/sbcou/service/`
**Why:** Allow common code to access platform-specific functionality without direct dependencies
**Pattern:** Service Provider Interface (SPI) with Java ServiceLoader

## Key Responsibilities

1. **Service Definition** - Define service interfaces in common/
2. **Service Discovery** - Locate and load service implementations at runtime
3. **Service Access** - Provide unified access to platform-specific implementations
4. **Service Validation** - Ensure exactly one service implementation is available

## Architecture

### Service Pattern Overview

```
common/src/main/java/com/sbcou/service/
  ├─→ Services.java              # Service loader and accessor
  └─→ IPlatformService.java      # Platform-specific operations interface

common/src/test/java/com/sbcou/service/test/
  └─→ TestPlatformService.java   # Test implementation

fabric/service/                   # TO BE DEFINED LATER
devui/service/                    # TO BE DEFINED LATER
```

### Service Lifecycle

```
Application Startup
  ├─→ Services.load() called by platform (Fabric/DevUI)
  ├─→ ServiceLoader discovers implementations via META-INF/services
  ├─→ Exactly one implementation must be found
  ├─→ Service instance cached for future use
  └─→ Service methods accessible via Services.getPlatform()
```

## Implementation Details

### 1. Service Interface

**File:** `common/src/main/java/com/sbcou/service/IPlatformService.java`

```java
package com.sbcou.service;

import java.nio.file.Path;

/**
 * Platform-specific operations that vary between mod loaders, devui, and test environments.
 *
 * Implementations:
 * - FabricPlatformService (fabric subproject)
 * - DevUIPlatformService (devui subproject)
 * - TestPlatformService (common test)
 */
public interface IPlatformService {

    /**
     * Get the platform name for logging and debugging.
     * @return Platform identifier (e.g., "fabric", "devui", "test")
     */
    String getPlatformName();

    /**
     * Get the game instance root directory.
     * For mods: Minecraft instance directory
     * For devui: User-selected instance directory
     * For tests: Temporary test directory
     *
     * @return Path to game instance root
     */
    Path getGameInstancePath();

    /**
     * Get the sbcou directory (gameInstance/sbcou/).
     * Default implementation: gameInstance/sbcou/
     *
     * @return Path to sbcou directory
     */
    default Path getSBCOUPath() {
        return getGameInstancePath().resolve("sbcou");
    }

    /**
     * Check if the platform is a development/test environment.
     * @return true for test environments, false for production (mod/devui)
     */
    boolean isDevelopment();
}
```

### 2. Service Loader and Accessor

**File:** `common/src/main/java/com/sbcou/service/Services.java`

```java
package com.sbcou.service;

import java.util.ServiceLoader;
import java.util.stream.StreamSupport;

/**
 * Central service loader and accessor for platform-specific services.
 * Uses Java ServiceLoader to discover implementations at runtime.
 */
public class Services {

    private static IPlatformService platformService;

    /**
     * Load all services. Must be called once during application initialization.
     * @throws IllegalStateException if no service or multiple services are found
     */
    public static void load() {
        if (platformService != null) {
            throw new IllegalStateException("Services already loaded");
        }

        platformService = loadService(IPlatformService.class);
    }

    /**
     * Get the platform service implementation.
     * @return Platform service
     * @throws IllegalStateException if services not loaded
     */
    public static IPlatformService getPlatform() {
        if (platformService == null) {
            throw new IllegalStateException("Services not loaded. Call Services.load() first.");
        }
        return platformService;
    }

    /**
     * Load a service implementation using Java ServiceLoader.
     * Ensures exactly one implementation is available.
     */
    private static <T> T loadService(Class<T> serviceClass) {
        ServiceLoader<T> loader = ServiceLoader.load(serviceClass);

        var services = StreamSupport.stream(loader.spliterator(), false)
            .toList();

        if (services.isEmpty()) {
            throw new IllegalStateException(
                "No service implementation found for " + serviceClass.getName() +
                ". Check META-INF/services configuration."
            );
        }

        if (services.size() > 1) {
            throw new IllegalStateException(
                "Multiple service implementations found for " + serviceClass.getName() +
                ": " + services.stream().map(s -> s.getClass().getName()).toList() +
                ". Only one implementation should be on the classpath."
            );
        }

        T service = services.get(0);
        System.out.println("[SBCOU] Loaded service: " + serviceClass.getSimpleName() +
                          " -> " + service.getClass().getName());
        return service;
    }

    /**
     * Check if services are loaded.
     */
    public static boolean isLoaded() {
        return platformService != null;
    }

    /**
     * Reset service state. Only for testing purposes.
     */
    static void resetForTesting() {
        platformService = null;
    }
}
```

### 3. Test Implementation

**File:** `common/src/test/java/com/sbcou/service/test/TestPlatformService.java`

```java
package com.sbcou.service.test;

import com.sbcou.service.IPlatformService;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class TestPlatformService implements IPlatformService {

    private Path tempDirectory;

    public TestPlatformService() {
        try {
            tempDirectory = Files.createTempDirectory("sbcou-test-");
        } catch (IOException e) {
            throw new RuntimeException("Failed to create test directory", e);
        }
    }

    @Override
    public String getPlatformName() {
        return "test";
    }

    @Override
    public Path getGameInstancePath() {
        return tempDirectory;
    }

    @Override
    public boolean isDevelopment() {
        return true;
    }

    public void cleanup() throws IOException {
        if (tempDirectory != null && Files.exists(tempDirectory)) {
            deleteDirectory(tempDirectory);
        }
    }

    private void deleteDirectory(Path directory) throws IOException {
        Files.walk(directory)
            .sorted((a, b) -> b.compareTo(a))
            .forEach(path -> {
                try {
                    Files.delete(path);
                } catch (IOException e) {
                    throw new RuntimeException("Failed to delete: " + path, e);
                }
            });
    }
}
```

**Service Registration:** `common/src/test/resources/META-INF/services/com.sbcou.service.IPlatformService`

```
com.sbcou.service.test.TestPlatformService
```

## Usage Examples

### In Common Code

```java
// Example: Getting platform-specific paths
public class SomeComponent {
    public void initialize() {
        Path sbcouPath = Services.getPlatform().getSBCOUPath();
        Path instancePath = Services.getPlatform().getGameInstancePath();

        // Use paths for component initialization
    }
}
```

### In Tests

```java
@BeforeEach
public void setup() {
    Services.resetForTesting();
    Services.load();
}

@AfterEach
public void cleanup() throws IOException {
    TestPlatformService testService = (TestPlatformService) Services.getPlatform();
    testService.cleanup();
    Services.resetForTesting();
}

@Test
public void testWithService() {
    Path sbcouPath = Services.getPlatform().getSBCOUPath();
    // Use the path...
}
```

## Testing Strategy

### Service Loading Tests

**File:** `common/src/test/java/com/sbcou/service/ServicesTest.java`

Tests for the Services class itself:

```java
@Test
public void testServiceLoading() {
    Services.resetForTesting();
    Services.load();
    assertTrue(Services.isLoaded());
    assertEquals("test", Services.getPlatform().getPlatformName());
}

@Test
public void testDoubleLoadThrows() {
    Services.resetForTesting();
    Services.load();
    assertThrows(IllegalStateException.class, () -> Services.load());
}

@Test
public void testAccessBeforeLoadThrows() {
    Services.resetForTesting();
    assertThrows(IllegalStateException.class, () -> Services.getPlatform());
}
```

### Platform Service Implementation Tests

**File:** `common/src/test/java/com/sbcou/service/PlatformServiceTest.java`

**Purpose:** Verify that the service implementation correctly implements all IPlatformService methods. This test pattern should be replicated in Fabric and DevUI.

```java
@Test
public void testAllServiceMethodsWork() {
    IPlatformService service = Services.getPlatform();

    assertDoesNotThrow(() -> {
        String name = service.getPlatformName();
        Path instancePath = service.getGameInstancePath();
        Path sbcouPath = service.getSBCOUPath();
        boolean isDev = service.isDevelopment();

        assertNotNull(name);
        assertFalse(name.isEmpty());
        assertNotNull(instancePath);
        assertTrue(Files.exists(instancePath));
        assertNotNull(sbcouPath);
        assertEquals("sbcou", sbcouPath.getFileName().toString());
    });
}
```

## Implementation Checklist

- [ ] Create `common/src/main/java/com/sbcou/service/IPlatformService.java`
- [ ] Create `common/src/main/java/com/sbcou/service/Services.java`
- [ ] Create `common/src/test/java/com/sbcou/service/test/TestPlatformService.java`
- [ ] Create `common/src/test/resources/META-INF/services/com.sbcou.service.IPlatformService`
- [ ] Write `common/src/test/java/com/sbcou/service/ServicesTest.java`
- [ ] Write `common/src/test/java/com/sbcou/service/PlatformServiceTest.java`
- [ ] Document in JavaDoc

## Future Platform Implementations

Separate issues will be created for:
- Fabric service implementation (fabric/ subproject)
- DevUI service implementation (devui/ subproject)

Each must provide:
1. Implementation of IPlatformService
2. META-INF/services registration
3. Tests verifying all methods work correctly

---

**Status:** Ready for Implementation
**Priority:** Medium (not blocking AbstractDatabase implementation)
**Dependencies:** None