# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository contains Android's SurfaceFlinger and related graphics components extracted from AOSP. SurfaceFlinger is Android's core graphics composition service that coordinates rendering of the entire display by compositing and managing all visual layers.

## Build System

Uses AOSP Soong build system with `Android.bp` files throughout. This is not a standalone buildable project - it requires the full AOSP build environment.

**Key build targets:**
- `libsurfaceflinger` - Main SurfaceFlinger service library
- `libgui` - Graphics client library
- `librenderengine` - Skia-based rendering engine

## Testing

**Run tests with atest (requires AOSP environment):**
```bash
atest libsurfaceflinger_unittest      # Core unit tests
atest libcompositionengine_test       # Composition engine tests
atest libscheduler_test               # Scheduler tests
atest SurfaceFlinger_test             # Integration tests
atest transactiontrace_testsuite      # Transaction trace regression tests
```

**Presubmit tests** (from TEST_MAPPING):
- `libsurfaceflinger_unittest`
- `libcompositionengine_test`
- `libscheduler_test`
- `CtsGraphicsTestCases`
- `CtsSurfaceControlTests`

## Code Formatting

Uses clang-format with Google style base and custom settings (100 char columns, 4-space indent, left pointer alignment). Format before committing:

```bash
clang-format --style=file -i <file>   # C/C++ files
bpfmt -w <file>                        # Android.bp files
rustfmt --config-path=rustfmt.toml <file>  # Rust files
```

## Architecture

### Core Pipeline (FrontEnd)

The FrontEnd processes client transactions and generates snapshots for composition:

1. **TransactionHandler** - Queues and filters transactions ready to be applied
2. **LayerLifecycleManager** - Maintains `RequestedLayerState` per layer, tracks layer handle lifecycle
3. **LayerHierarchyBuilder** - Generates traversable `LayerHierarchy` from layer states (mirrored layers share nodes)
4. **LayerSnapshotBuilder** - Produces flattened z-ordered `LayerSnapshot` list for composition

### Key Subsystems

| Directory | Purpose |
|-----------|---------|
| `services/surfaceflinger/FrontEnd/` | Layer state management, transactions, snapshots |
| `services/surfaceflinger/CompositionEngine/` | Frame composition coordination |
| `services/surfaceflinger/Scheduler/` | VSync timing, refresh rate, frame pacing |
| `services/surfaceflinger/Display/` | Display mode management |
| `services/surfaceflinger/DisplayHardware/` | HWC2 hardware abstraction |
| `services/surfaceflinger/TimeStats/` | Frame timing and jank detection |
| `services/surfaceflinger/Tracing/` | Layer and transaction tracing for debugging |
| `libs/gui/` | Client-side graphics library, BufferQueue |
| `libs/renderengine/` | Skia-based rendering |

### Key Concepts

**Layers**: Scene graph nodes describing buffer placement relative to other buffers. Child layers inherit properties from parents. Z-ordering via inorder traversal (negative z below parent, non-negative above).

**Transactions**: Atomic batches of layer changes. Associative but not commutative when merged. Queued per ApplyToken (one per process/buffer producer by default).

**Snapshots**: Immutable layer state representations for rendering. Moved (not cloned) from FrontEnd to CompositionEngine on the hot path.

**Buffer Stuffing**: Occurs when SurfaceFlinger misses frames but clients keep producing buffers. Recovery adjusts client animation timeline forward by one frame.

## Debugging Tools

**LayerTraceGenerator**: Generates layer traces from transaction traces for debugging.
```bash
./layertracegenerator [transaction-trace-path] [output-layers-trace-path]
```

**TransactionTrace TestSuite**: Add transaction traces from bugs with corresponding fixed layer traces to `testdata/` for regression testing.
