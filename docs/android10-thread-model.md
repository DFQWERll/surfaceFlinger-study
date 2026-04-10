# Android 10 SurfaceFlinger 线程模型分析

## 概述

本文档分析 Android 10 SurfaceFlinger 的线程架构、消息机制和设计理念。

---

## 1. 线程架构

### 1.1 线程列表

| 线程 | 类型 | 优先级 | 职责 |
|------|------|--------|------|
| **Main Thread** | 主进程 | SCHED_FIFO, priority 2 | 合成主循环，处理事务和渲染 |
| **DispSyncThread** | Thread 类 | 默认 | 软件 VSync 模型，生成精确时序回调 |
| **EventThread** (app) | std::thread | SCHED_FIFO, priority 2 | 向 App 分发 VSync 事件 |
| **EventThread** (sf) | std::thread | SCHED_FIFO, priority 2 | 向 SF 主线程分发 VSync 事件 |
| **EventControlThread** | std::thread | URGENT_DISPLAY | 控制硬件 VSync 开关 |
| **TransactionCompletedThread** | std::thread | 普通 | 事务完成回调通知 |
| **RegionSamplingThread** | std::thread | 普通 | 屏幕区域采样 |
| **Binder Threads** | 线程池 (max 4) | 系统管理 | 处理 IPC 调用 |

### 1.2 线程创建流程

```
main_surfaceflinger.cpp
    │
    ├── 设置 Binder 线程池 max=4
    ├── 启动 Binder 线程池
    ├── 创建 SurfaceFlinger 实例
    ├── 设置主进程 SCHED_FIFO 优先级
    │
    └── SurfaceFlinger::init()
            │
            ├── 创建 Scheduler
            ├── 创建 EventThread (app)
            ├── 创建 EventThread (sf)
            ├── 创建 RegionSamplingThread
            └── 创建 StartPropertySetThread
```

---

## 2. DispSync 软件 VSync 模型

Android 10 的核心特征是使用 **DispSync** 作为 VSync 时序的核心组件。

### 2.1 架构图

```
硬件 VSync ──→ SurfaceFlinger::onVsyncReceived()
                        │
                        ▼
              DispSync (数学模型校准)
                        │
                        ▼
              DispSyncThread (软件时序生成)
                   /          \
                  ▼            ▼
         EventThread(app)  EventThread(sf)
              │                  │
              ▼                  ▼
         App Choreographer   MessageQueue
                                 │
                                 ▼
                           Main Thread
```

### 2.2 DispSync 工作原理

```cpp
// DispSync.cpp - 维护硬件 VSync 的数学模型
class DispSyncThread : public Thread {
    virtual bool threadLoop() {
        // 1. 计算下一个事件触发时间
        targetTime = computeNextEventTimeLocked();

        // 2. 精确等待
        mCond.waitRelative(mMutex, targetTime - now);

        // 3. 收集并触发回调
        auto callbacks = gatherCallbackInvocationsLocked();
        fireCallbackInvocations(callbacks);
    }
};
```

**设计理念**：硬件 VSync 中断可能有抖动，DispSync 通过数学模型平滑这些抖动，并支持相位偏移（phase offset），让 App 和 SF 在不同时间点被唤醒。

### 2.3 相位偏移系统 (Phase Offset)

```
Hardware VSync ─────────────────────────────────────────
                    │
     App Phase      │◄──── vsyncPhaseOffsetNs ────►│
     Offset         │                              │
                    ▼                              │
              App 开始绘制                          │
                                                   │
     SF Phase                                      │◄── sfVsyncPhaseOffsetNs ──►│
     Offset                                        │                            │
                                                   ▼                            │
                                             SF 开始合成                         │
                                                                               ▼
                                                                          下一帧显示
```

**设计理念**：
- App 先于 SF 被唤醒，有更多时间绘制
- SF 在 App 完成后被唤醒，合成并提交给 HWC
- 相位偏移可根据设备性能调整

---

## 3. EventThread 状态机

### 3.1 状态定义

```cpp
enum class State {
    Idle,           // 无 VSync 请求，等待
    Quit,           // 线程退出
    SyntheticVSync, // 显示关闭时，生成 60Hz 假 VSync
    VSync,          // 正常硬件 VSync 模式
};
```

### 3.2 VSync 请求类型

```cpp
enum class VSyncRequest {
    None = -1,      // 不接收事件
    Single = 0,     // 只接收下一个事件
    Periodic = 1,   // 接收所有事件 (60Hz)
    // 值 > 1 表示分频，每 N 个事件接收一个
};
```

**关键机制**：
- 当显示关闭时，EventThread 生成 16ms 间隔的合成 VSync，防止 App 阻塞
- 支持 Single/Periodic/分频等请求模式

---

## 4. 主循环与消息队列

### 4.1 主循环结构

```cpp
// SurfaceFlinger.cpp
void SurfaceFlinger::run() {
    do {
        waitForEvent();  // 阻塞在 MessageQueue
    } while (true);
}

// MessageQueue.cpp
void MessageQueue::waitMessage() {
    do {
        IPCThreadState::self()->flushCommands();  // 刷新 Binder IPC
        int32_t ret = mLooper->pollOnce(-1);
        switch (ret) {
            case Looper::POLL_CALLBACK:
                continue;  // 处理完消息后，回到循环顶部
            // ...
        }
    } while (true);
}
```

### 4.2 消息类型

| 消息 | 作用 |
|------|------|
| `INVALIDATE` | 图层内容变化，评估是否需要合成 |
| `REFRESH` | 执行实际的合成操作 |

---

## 5. INVALIDATE 与 REFRESH 两阶段设计

### 5.1 流程图

```
VSync 到达
    │
    ▼
┌─────────────────────────────────────────────────┐
│  INVALIDATE 阶段（评估阶段）                      │
│                                                 │
│  1. 检查是否丢帧 (previousFrameMissed)           │
│  2. handleMessageTransaction() - 处理事务        │
│  3. handleMessageInvalidate() - 锁存新 Buffer    │
│  4. 计算 refreshNeeded                          │
└─────────────────────────────────────────────────┘
    │
    │ 只有当 refreshNeeded == true 时
    ▼
┌─────────────────────────────────────────────────┐
│  REFRESH 阶段（合成阶段）                         │
│                                                 │
│  1. preComposition()                            │
│  2. rebuildLayerStacks()                        │
│  3. calculateWorkingSet()                       │
│  4. beginFrame() / prepareFrame()               │
│  5. doComposition()  ← 实际的 GPU/HWC 合成       │
│  6. postComposition()                           │
└─────────────────────────────────────────────────┘
```

### 5.2 关键代码

```cpp
// INVALIDATE 处理
case MessageQueue::INVALIDATE: {
    // ... 丢帧检测和背压处理 ...

    bool refreshNeeded = handleMessageTransaction();  // 事务是否有变化
    refreshNeeded |= handleMessageInvalidate();       // 是否有新 buffer
    refreshNeeded |= mRepaintEverything;              // 是否强制重绘

    if (refreshNeeded && CC_LIKELY(mBootStage != BootStage::BOOTLOADER)) {
        signalRefresh();  // 只有需要时才触发 REFRESH
    }
    break;
}

// signalRefresh() 发送 REFRESH 消息
void SurfaceFlinger::signalRefresh() {
    mRefreshPending = true;
    mEventQueue->refresh();  // → mHandler->dispatchRefresh()
}
```

### 5.3 为什么分两阶段？

#### 避免不必要的合成

```cpp
// 如果没有任何变化，refreshNeeded = false
// 就不会触发昂贵的 doComposition()
if (refreshNeeded) {
    signalRefresh();
}
```

场景：VSync 到了，但没有 App 提交新 buffer，也没有事务 → 跳过合成，省电省性能。

#### 背压处理 (Backpressure)

```cpp
if (frameMissed && mPropagateBackpressure) {
    if ((hwcFrameMissed && !gpuFrameMissed) ||
        mPropagateBackpressureClientComposition) {
        signalLayerUpdate();  // 重新请求下一个 VSync
        break;                // 跳过本次，不发 REFRESH
    }
}
```

场景：上一帧还没完成（丢帧），跳过本次合成，等下一个 VSync 再处理。

#### 消息去重

```cpp
void MessageQueue::Handler::dispatchRefresh() {
    // 原子操作检查是否已有 REFRESH 在队列中
    if ((android_atomic_or(eventMaskRefresh, &mEventMask) & eventMaskRefresh) == 0) {
        mQueue.mLooper->sendMessage(this, Message(MessageQueue::REFRESH));
    }
}
```

即使多次调用 `signalRefresh()`，只会有一个 REFRESH 消息在队列中。

#### 职责分离

| 阶段 | 职责 | 耗时 |
|------|------|------|
| INVALIDATE | 状态更新、决策 | 轻量 |
| REFRESH | GPU/HWC 渲染合成 | 重量 |

---

## 6. 为什么 REFRESH 要通过消息队列？

虽然 INVALIDATE 处理时已经在主线程，但 REFRESH 仍通过 post message 发送，原因如下：

### 6.1 执行流程

```
┌──────────────────────────────────────────────────────────────┐
│  Loop iteration 1                                            │
│                                                              │
│  1. flushCommands()  ← 刷新 Binder IPC                       │
│  2. pollOnce() → 收到 VSync，触发 INVALIDATE                  │
│  3. handleMessageTransaction()                               │
│  4. handleMessageInvalidate()                                │
│  5. signalRefresh() → post REFRESH 到 Looper 队列            │
│  6. return POLL_CALLBACK                                     │
│  7. continue → 回到循环顶部                                   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  Loop iteration 2                                            │
│                                                              │
│  1. flushCommands()  ← 再次刷新 IPC（处理 INVALIDATE 期间     │
│                         可能产生的 Binder 响应）              │
│  2. pollOnce() → 立即取出 REFRESH 消息                       │
│  3. handleMessageRefresh() → 执行合成                        │
│  4. return POLL_CALLBACK                                     │
│  5. continue                                                 │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 6.2 设计原因

| 原因 | 说明 |
|------|------|
| **IPC 刷新时机** | 两阶段之间有 `flushCommands()`，让 Binder 响应能及时发送 |
| **消息去重** | 多处触发 `signalRefresh()` 只会执行一次 REFRESH |
| **允许插入其他消息** | Looper 可以在两阶段间处理紧急消息 |
| **Systrace 可观测性** | 分开的消息便于性能分析 |

**本质**：这是一个 **Yield Point** 设计模式，在两个重要阶段之间给系统一个"喘息"的机会。

---

## 7. 触发 REFRESH 的所有路径

### 7.1 路径汇总

```
                                    ┌─────────────────┐
                                    │  HWC onRefresh  │
                                    │  (硬件回调)      │
                                    └────────┬────────┘
                                             │
                                             ▼
┌──────────────┐                  ┌─────────────────────┐
│repaintEverything│               │repaintEverythingForHWC│
│ (调试/配置变化) │                │                       │
└───────┬──────┘                  └───────────┬───────────┘
        │                                     │
        ▼                                     ▼
┌───────────────┐                    ┌───────────────┐
│signalTransaction│                  │   invalidate  │
└───────┬───────┘                    └───────┬───────┘
        │                                     │
        ▼                                     ▼
┌───────────────┐                    ┌───────────────┐
│signalLayerUpdate│                  │  请求下一个    │
└───────┬───────┘                    │    VSync      │
        │                            └───────┬───────┘
        ▼                                    │
┌───────────────┐                            │
│   invalidate  │ ◄──────────────────────────┘
└───────┬───────┘
        │
        ▼
┌───────────────────────────────────────────────────┐
│                  INVALIDATE                       │
│  handleMessageTransaction()                       │
│  handleMessageInvalidate()                        │
│  refreshNeeded?                                   │
└───────────────────────┬───────────────────────────┘
                        │ if true
                        ▼
              ┌───────────────┐       ┌─────────────┐
              │ signalRefresh │ ◄─────│ debug 1006  │
              └───────┬───────┘       │ (直接调用)   │
                      │               └─────────────┘
                      ▼
              ┌───────────────┐
              │    REFRESH    │
              │ doComposition │
              └───────────────┘
```

### 7.2 各路径详解

#### 正常路径：INVALIDATE → REFRESH

```cpp
// SurfaceFlinger.cpp:1702
case MessageQueue::INVALIDATE: {
    bool refreshNeeded = handleMessageTransaction();
    refreshNeeded |= handleMessageInvalidate();
    if (refreshNeeded) {
        signalRefresh();
    }
}
```

#### HWC 回调：硬件请求刷新

```cpp
// HWC2.cpp - HWC HAL 回调
Return<void> onRefresh(Hwc2::Display display) override {
    mCallback->onRefreshReceived(mSequenceId, display);
}

// SurfaceFlinger.cpp
void SurfaceFlinger::onRefreshReceived(int sequenceId, hwc2_display_t) {
    repaintEverythingForHWC();
}

void SurfaceFlinger::repaintEverythingForHWC() {
    mRepaintEverything = true;
    mEventQueue->invalidate();  // 走 INVALIDATE 路径
}
```

**场景**：HWC 检测到显示参数变化（如分辨率切换）时主动通知 SF。

#### 调试命令：强制刷新

```cpp
// SurfaceFlinger.cpp - Binder 调试接口
case 1006: { // send empty update
    signalRefresh();  // 直接触发，跳过 INVALIDATE
    return NO_ERROR;
}
```

**用途**：`adb shell service call SurfaceFlinger 1006` 用于调试。

#### repaintEverything：全屏重绘

```cpp
void SurfaceFlinger::repaintEverything() {
    mRepaintEverything = true;
    signalTransaction();  // → signalLayerUpdate() → invalidate()
}
```

**触发场景**：
- `case 1004`: 强制重绘
- `case 1008`: 切换 HWC 使用
- `case 1009`: 切换 transform hint
- 显示配置变化

### 7.3 路径特性对比

| 路径 | 是否经过 INVALIDATE | 是否等待 VSync |
|------|---------------------|----------------|
| 正常 VSync | ✓ | ✓ |
| HWC onRefresh | ✓ | ✓ |
| repaintEverything | ✓ | ✓ |
| debug 1006 | ✗ | ✗ (立即执行) |

**设计意图**：几乎所有路径都走 INVALIDATE，保证与 VSync 同步、允许背压控制、统一状态更新流程。

---

## 8. 同步机制

### 8.1 同步原语

| 机制 | 用途 |
|------|------|
| `mStateLock` (Mutex) | 保护图层状态，Binder 线程与主线程同步 |
| `mTransactionCV` (Condition) | 事务等待信号 |
| `std::condition_variable` | EventThread/EventControlThread 状态等待 |
| `std::atomic` | mTransactionFlags, mRefreshPending 等标志 |
| `Barrier` | 同步消息完成等待 |

### 8.2 时序图

```
EventThread                MessageQueue              SurfaceFlinger
    │                          │                          │
    │──── VSync Event ────────►│                          │
    │                          │                          │
    │                    eventReceiver()                  │
    │                          │                          │
    │                    dispatchInvalidate()             │
    │                          │                          │
    │                          │──── INVALIDATE ─────────►│
    │                          │                          │
    │                          │              handleMessageTransaction()
    │                          │              handleMessageInvalidate()
    │                          │                          │
    │                          │                  refreshNeeded?
    │                          │                     │
    │                          │◄── signalRefresh() ─┘ (if true)
    │                          │                          │
    │                    dispatchRefresh()                │
    │                          │                          │
    │                          │──── REFRESH ────────────►│
    │                          │                          │
    │                          │              handleMessageRefresh()
    │                          │              doComposition()
```

---

## 9. 与新版本 (Android 11+) 的关键差异

| 特性 | Android 10 | Android 11+ |
|------|------------|-------------|
| **VSync 模型** | DispSync (软件数学模型) | VSyncDispatch (内核驱动) |
| **线程基类** | 混用 Thread 类和 std::thread | 统一使用 std::thread |
| **Scheduler** | 简单，管理连接和空闲计时器 | 复杂，支持可变刷新率和内容检测 |
| **EventControlThread** | 独立线程控制 VSync 开关 | 合并到其他机制 |
| **BackgroundExecutor** | 不存在 | 引入高/低优先级后台执行器 |
| **HwcAsyncWorker** | 不存在 | HWC validate 异步执行 |
| **FrontEnd 抽象** | 不存在 | 引入 LayerLifecycleManager 等 |

---

## 10. 设计哲学总结

1. **软件 VSync 模型 (DispSync)**：通过数学建模平滑硬件抖动，提供精确可控的时序
2. **相位偏移流水线**：App 和 SF 错峰运行，最大化并行度
3. **实时优先级**：关键路径线程使用 SCHED_FIFO 保证响应
4. **两阶段合成**：INVALIDATE 评估 + REFRESH 执行，避免不必要的合成
5. **Yield Point 设计**：通过消息队列在阶段间插入 IPC 刷新点
6. **合成 VSync 降级**：显示关闭时不阻塞应用
7. **简洁的主循环**：基于 Looper 的事件驱动，主线程只做合成

---

## 参考文件

| 组件 | 路径 |
|------|------|
| Main Entry Point | `services/surfaceflinger/main_surfaceflinger.cpp` |
| SurfaceFlinger Core | `services/surfaceflinger/SurfaceFlinger.{h,cpp}` |
| EventThread | `services/surfaceflinger/Scheduler/EventThread.{h,cpp}` |
| DispSync | `services/surfaceflinger/Scheduler/DispSync.{h,cpp}` |
| Scheduler | `services/surfaceflinger/Scheduler/Scheduler.{h,cpp}` |
| EventControlThread | `services/surfaceflinger/Scheduler/EventControlThread.{h,cpp}` |
| MessageQueue | `services/surfaceflinger/Scheduler/MessageQueue.{h,cpp}` |
| TransactionCompletedThread | `services/surfaceflinger/TransactionCompletedThread.{h,cpp}` |
| RegionSamplingThread | `services/surfaceflinger/RegionSamplingThread.{h,cpp}` |
