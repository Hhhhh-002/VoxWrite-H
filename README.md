# 🎤 语音输入法 - 需求分析与架构设计文档

> **版本**: v1.0  
> **作者**: 独立开发者  
> **技术栈**: JDK 17 + Java 17（LTS）/ JavaFX / Spring Boot 3  
> **目标平台**: Windows  

---

## 目录

- [1. 项目概述](#1-项目概述)
- [2. 需求分析](#2-需求分析)
- [3. 非功能需求](#3-非功能需求)
- [4. 整体架构设计](#4-整体架构设计)
- [5. 关键技术栈](#5-关键技术栈)
- [6. 核心模块详解](#6-核心模块详解)
- [7. 数据流设计](#7-数据流设计)
- [8. 状态流转](#8-状态流转)
- [9. 项目目录结构](#9-项目目录结构)
- [10. Maven 核心依赖](#10-maven-核心依赖)
- [11. 未来演进路线](#11-未来演进路线)
- [12. 附录：设计决策记录](#12-附录设计决策记录)

---

## 1. 项目概述

### 1.1 产品定位

一款面向 Windows 平台的**桌面语音输入法**，用户通过快捷键唤起语音识别，说话后自动将识别结果输入到当前聚焦的应用中。支持离线/在线双模式，保护用户隐私。

### 1.2 核心价值

| 价值点 | 说明 |
|--------|------|
| **高效输入** | 语音输入速度是打字 3-5 倍 |
| **免切换** | 全局快捷键，无需离开当前应用 |
| **隐私安全** | 默认本地识别，不上传语音数据 |
| **跨应用** | 任何输入框均可使用（浏览器、IDE、文档等） |

### 1.3 项目约束

| 约束 | 说明 |
|------|------|
| 团队规模 | 1 人（独立开发者） |
| 目标平台 | Windows 10/11 |
| 架构风格 | 模块化单体（Modular Monolith） |
| 发布节奏 | 按功能完成发布 |
| 技术栈 | Java 为主 |

---

## 2. 需求分析

### 2.1 核心业务流程

```
用户说话 → 音频采集 → 语音识别(ASR) → 文本后处理 → 输入到目标应用
                 ↓                        ↓
            VAD 端点检测             用户词库/个性化
```

### 2.2 功能清单

| 模块 | 功能 | 优先级 | 说明 |
|------|------|--------|------|
| **音频采集** | 麦克风录音 | P0 | 实时采集音频流（16kHz 16bit mono） |
| | 音频降噪 | P1 | 环境噪音过滤 |
| | 语音端点检测(VAD) | P0 | 自动检测说话开始/结束 |
| **语音识别** | 离线语音识别 | P0 | Vosk 引擎，无网可用 |
| | 在线语音识别 | P1 | 阿里云/Azure ASR 更高精度 |
| | 实时流式识别 | P0 | 边说边出字 |
| **文本后处理** | 智能标点 | P0 | 自动加标点符号 |
| | 纠错/润色 | P1 | 识别结果校正 |
| | 自定义热词 | P1 | 用户专有名词优先识别 |
| | 长句分段 | P0 | 合理断句 |
| **用户词库** | 本地词库管理 | P1 | 个性化词汇增删改查 |
| | 云同步词库 | P2 | 多设备同步 |
| **输入集成** | 全局快捷键 | P0 | 任何应用均可唤起 |
| | 剪贴板模式 | P1 | 识别结果自动粘贴 |
| | 模拟键盘输入 | P0 | 直接输入到焦点窗口 |
| **设置管理** | 语音设置 | P1 | 语言、识别模式切换 |
| | 快捷键设置 | P0 | 自定义触发方式 |
| | 词库导入/导出 | P2 | 备份与迁移 |

---

## 3. 非功能需求

| 维度 | 目标 |
|------|------|
| 识别延迟 | 离线识别：从说话结束到显示文字 < 1.5s |
| 资源占用 | 内存 < 200MB（含模型加载） |
| 隐私保护 | 音频数据默认本地处理，上传需用户明确授权 |
| 跨平台 | 当前 Windows，代码设计支持扩展 macOS/Linux |
| 启动速度 | 后台常驻 < 3s 启动完成 |
| 稳定性 | 连续运行 7×24 不崩溃 |

---

## 4. 整体架构设计

### 4.1 架构总览

```
┌──────────────────────────────────────────────────────────────┐
│                      JavaFX 桌面客户端                        │
│  ┌────────────────┐  ┌────────────────┐  ┌───────────────┐  │
│  │ 主窗口 (设置)   │  │ 系统托盘 Tray   │  │ 全局快捷键     │  │
│  │ SettingsView   │  │ SystemTray     │  │ JNativeHook   │  │
│  └───────┬────────┘  └───────┬────────┘  └───────┬───────┘  │
└──────────┼──────────────────┼──────────────────┼────────────┘
           │                  │                  │
┌──────────┴──────────────────┴──────────────────┴────────────┐
│                    Spring Boot 后端核心                      │
│  (内嵌模式，与 JavaFX 同进程部署，未来可拆分为独立服务)       │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Audio     │  │ ASR      │  │ NLP      │  │ Dict     │   │
│  │ Module    │  │ Module   │  │ Module   │  │ Module   │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
│       │              │              │              │        │
│  ┌────┴─────┐  ┌────┴─────┐  ┌────┴─────┐  ┌────┴─────┐   │
│  │ Config   │  │ Update   │  │ Stats    │  │ Sync     │   │
│  │ Module   │  │ Module   │  │ Module   │  │ Module   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└───────────────────────────┬────────────────────────────────┘
                            │
┌───────────────────────────┴────────────────────────────────┐
│                    基础设施层                                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ H2/SQLite│  │HTTP/gRPC │  │Java Sound│  │ Logback  │   │
│  │ 本地存储  │  │ 网络通信  │  │ 音频驱动  │  │ 日志     │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 架构决策

| 决策 | 选择 | 理由 |
|------|------|------|
| **单体 vs 微服务** | 模块化单体 (Modular Monolith) | 1人团队，降低运维复杂度，保留模块边界 |
| **UI 框架** | JavaFX + FXML + CSS | 原生桌面 UI，jpackage 原生打包，支持现代 CSS |
| **后端框架** | Spring Boot 内嵌模式 | IoC、事件机制、模块化管理 |
| **模块化** | Spring Modulith | 验证模块边界，未来可直接拆为微服务 |
| **跨平台准备** | 接口抽象层 | Audio/Input 等模块预留平台无关接口 |

### 4.3 模块间通信

模块之间通过 **Spring Event 事件总线 + 接口依赖注入** 通信：

```
// 事件定义
public record AudioCaptureCompleted(AudioFrame audio) {}
public record ASRRecognized(String text, float confidence) {}
public record NLPProcessed(String original, String processedText) {}

// 事件发布
applicationEventPublisher.publishEvent(new ASRRecognized(text, confidence));

// 事件监听
@EventListener
public void handleASRResult(ASRRecognized event) { ... }
```

> **未来微服务迁移**：只需将 Spring Event 替换为 gRPC/消息队列，其余代码不变。

---

## 5. 关键技术栈

### 5.1 技术栈总表

| 层级 | 技术 | 版本 | 说明 |
|------|------|------|------|
| **语言** | Java | JDK 17（LTS） | 你选择的方案 ✅ |
| | | | Records — 简洁数据载体（AudioFrame、RecognizeResult） |
| | | | Sealed Class — 安全的引擎类型层次 |
| | | | Text Block — 清晰的多行配置模板 |
| | | | Pattern Matching — 简洁的类型解构 |
| **构建工具** | Maven | 3.9+ | Java 生态标准 |
| **桌面 UI** | JavaFX | 21+ | 原生桌面 UI，CSS 样式 |
| | FXML | 21+ | UI 布局与逻辑分离 |
| | JFoenix | 9.0.10+ | Material Design 组件 |
| **系统托盘** | java.awt.SystemTray | - | 系统托盘图标与菜单 |
| **全局快捷键** | JNativeHook | 2.2.2 | 全局键盘钩子 |
| **后端框架** | Spring Boot | 3.x | IoC、事件驱动 |
| **模块化** | Spring Modulith | 1.x | 单体模块边界验证 |
| **本地数据库** | H2 Database | 2.x | 嵌入模式，零配置 |
| **ORM** | MyBatis-Plus | 3.5.7+ | 轻量级，适合本地数据库 |
| **音频采集** | Java Sound API | - | 默认支持 |
| | JNA + WASAPI | 5.14.0 | 低延迟 Windows 音频 |
| **语音识别** | Vosk | 0.3.45 | 离线识别引擎 |
| | Whisper.cpp (JNI) | - | 高精度离线引擎（可选） |
| **VAD** | Silero VAD (ONNX) | - | 业界最佳开源 VAD |
| **AI 推理** | ONNX Runtime Java | 1.18.0 | 运行 ONNX 模型 |
| **序列化** | Jackson | 2.x | JSON 配置序列化 |
| | Protocol Buffers | 3.x | 流式数据格式 |
| **Windows API** | JNA | 5.14.0 | 调用 Windows API |
| | JNA Platform | 5.14.0 | Windows 平台封装 |
| **模拟输入** | java.awt.Robot | - | 键盘输入模拟 |
| **窗口管理** | JNA (User32) | - | 获取焦点窗口 |
| **日志** | Logback | 1.4+ | 标准日志框架 |
| **测试** | JUnit 5 | 5.10+ | 单元测试 |
| | Mockito | 5.x | Mock 测试 |
| **打包** | jpackage | - | 原生 exe/msi 安装包 |
| | WiX Toolset | 3.x | Windows 安装程序 |
| **CI/CD** | GitHub Actions | - | 自动构建与发布 |

### 5.2 语音识别引擎选择策略

```
┌──────────────────────────────────────────────────────────────┐
│                    语音识别引擎策略                            │
├──────────────────────────────────────────────────────────────┤
│  离线模式 (默认，优先)：                                      │
│  ├─ Vosk: 轻量级，中文模型 ~50MB，响应 < 1s                  │
│  └─ Whisper.cpp (JNI): 高精度，Large模型 ~3GB                │
│                                                              │
│  在线模式 (可选，需用户授权)：                                 │
│  ├─ 阿里云实时语音识别: 高精度，流式识别                       │
│  └─ Azure Speech: 国际场景                                   │
│                                                              │
│  VAD: Silero VAD (ONNX Runtime) - 始终本地运行               │
│  标点: Python 训练的 ONNX 小模型 - 始终本地运行               │
└──────────────────────────────────────────────────────────────┘
```

---

## 6. 核心模块详解

### 6.1 音频模块 (Audio Module)

**职责**: 音频采集、预处理、VAD 端点检测

```
AudioModule
├── AudioCapture (接口)
│   ├── WindowsWASAPICapture  ← 通过 JNA 调用 WASAPI
│   └── JavaSoundCapture      ← Java Sound API 备选
├── AudioProcessor
│   ├── resample()             → 统一到 16kHz
│   ├── convertToMono()        → 单声道
│   └── normalizeVolume()      → 音量归一化
├── VadDetector
│   ├── SileroVadDetector      → ONNX Runtime 推理
│   └── EnergyVadDetector      → 简单能量检测（备选）
└── AudioBuffer
    └── RingBuffer<T>          → 环形缓冲区
```

**关键接口**:

```java
public interface AudioCapture {
    void startCapture(AudioCallback callback);
    void stopCapture();
    boolean isCapturing();
    AudioDeviceInfo getCurrentDevice();
}

@FunctionalInterface
public interface AudioCallback {
    void onAudioFrame(AudioFrame frame);
    void onError(Throwable error);
    void onStateChange(CaptureState state);
}

public record AudioFrame(
    byte[] pcmData,
    int sampleRate,
    int bitsPerSample,
    int channels,
    Instant timestamp
) {}
```

### 6.2 语音识别模块 (ASR Module)

**职责**: 语音识别引擎管理、流式识别

```
ASRModule
├── ASREngine (接口)
│   ├── VoskEngine              ← 离线 Vosk
│   ├── WhisperEngine           ← Whisper.cpp JNI
│   └── OnlineASREngine         ← 阿里云/Azure
├── ASRController (Spring Service)
│   ├── recognizeStream()       → 流式识别
│   └── recognizeFile()         → 文件识别
├── ModelManager
│   ├── downloadModel()         → 首次下载模型
│   └── switchEngine()          → 切换引擎
└── RecognizeResult
    ├── text                    → 识别文本
    ├── confidence              → 置信度
    ├── isFinal                 → 是否为最终结果
    └── alternatives            → 候选结果
```

**关键接口**:

```java
public interface ASREngine {
    Publisher<RecognizeResult> recognizeStream(Publisher<AudioFrame> audioStream);
    CompletableFuture<RecognizeResult> recognizeFile(Path audioFile, RecognizeOptions options);
    ASREngineStatus getStatus();
    void initialize(ModelConfig config);
    void shutdown();
}
```

### 6.3 文本后处理模块 (NLP Module)

**职责**: 标点恢复、纠错、热词替换、断句

```
NLPModule
├── TextProcessor
│   └── process()               → 完整处理管道
├── PunctuationRestorer
│   └── restore()               → ONNX 模型推理
├── TextCorrector
│   ├── ruleBased()             → 规则纠错
│   └── modelBased()            → 模型纠错（可选）
├── HotwordMatcher
│   └── matchAndBoost()         → Trie 树匹配
├── Segmenter
│   └── segment()               → 语义断句
└── ProcessedText
    ├── original                → 原始文本
    ├── processed               → 处理后的文本
    ├── segments                → 分段列表
    └── corrections             → 纠错记录
```

### 6.4 输入集成模块

**职责**: 将文本输入到当前聚焦的应用

```
InputModule
├── InputMethod (接口)
│   ├── KeyboardSimulator       → java.awt.Robot
│   └── ClipboardPaster         → 剪贴板 + Ctrl+V
├── WindowFocusManager
│   └── getForegroundWindow()   → JNA User32
├── IMEManager
│   ├── switchToChinese()       → 切换中文输入法
│   └── switchToEnglish()       → 切换英文输入法
└── InputOptions
    ├── typeText()              → 逐字输入（支持中文）
    ├── pasteText()             → 剪贴板粘贴
    └── sendUnicode()           → 直接发送 Unicode
```

### 6.5 词库模块

```java
public interface DictionaryService {
    List<Hotword> searchHotwords(String prefix);
    void addHotword(Hotword hotword);
    void removeHotword(String word);
    void importFromFile(Path file);
    void exportToFile(Path file);
    void syncWithCloud();
}

public record Hotword(
    Long id,
    String word,
    Float weight,
    String category,
    LocalDateTime createdAt,
    LocalDateTime updatedAt
) {}
```

### 6.6 配置模块

```java
@Component
@ConfigurationProperties(prefix = "voice-input")
public class AppConfig {
    // 快捷键
    private KeyBinding startKey = new KeyBinding(KeyCode.F2, Set.of());
    private KeyBinding cancelKey = new KeyBinding(KeyCode.ESCAPE, Set.of());
    
    // 识别设置
    private ASRMode asrMode = ASRMode.OFFLINE;
    private String language = "zh-CN";
    
    // 输入设置
    private InputMode inputMode = InputMode.SIMULATE_KEYBOARD;
    
    // 录音设置
    private int sampleRate = 16000;
    private float silenceThreshold = 0.5f;
    private int maxDurationSeconds = 60;
}
```

---

## 7. 数据流设计

### 7.1 实时语音识别数据流

```
用户按下快捷键 (Ctrl+Shift+F2)
    │
    ▼
[JNativeHook] globalKeyPressed()
    │
    ▼
[Spring Event] Publish VoiceInputStartedEvent
    │
    ▼
[JavaFX UI] 显示录音状态（系统气泡/窗口指示器）
    │
    ▼
[AudioCapture] 开始从麦克风采集
    │
    ▼
[AudioProcessor] 16kHz/16bit/mono → 归一化
    │
    ├─── [Silero VAD] 实时检测语音
    │       检测到语音开始 → 通知 UI "录音中..."
    │       检测到语音结束 → 触发识别流程
    │
    ▼
[ASREngine.recognizeStream()]
    │
    ├── 流式中间结果 → 推送 UI 实时显示
    │
    ▼ 识别完成
[NLP Module] 标点 → 纠错 → 热词 → 断句
    │
    ▼
[InputModule] 模拟键盘输入到焦点窗口
    │
    ▼
[Spring Event] Publish VoiceInputCompletedEvent
    │
    ▼
[JavaFX UI] 恢复待机状态
```

### 7.2 数据格式定义

```
┌──────────────┐    PCM 16-bit 16kHz mono
│ AudioFrame   │ ──────────────────────────────────┐
└──────────────┘                                    │
                                                    ▼
┌──────────────┐                            ┌──────────────┐
│ VAD Result   │ ◀───────────────────────── │ AudioBuffer  │
└──────────────┘  语音端点/静音检测          │ (环形缓冲区)  │
      │                                       └──────────────┘
      │ 检测到语音开始/结束                            │
      ▼                                               ▼
┌──────────────┐                            ┌──────────────┐
│ ASREngine    │ ◀───────────────────────── │ 音频片段     │
│ (流式识别)   │                            │ (VAD 裁剪)   │
└──────┬───────┘                            └──────────────┘
       │ 识别结果
       ▼
┌──────────────┐
│ RecognizeResult│
│ - text          │
│ - confidence    │
│ - is_final      │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ ProcessedText│
│ - 带标点      │
│ - 纠错后      │
│ - 分段        │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ 目标应用输入  │
└──────────────┘
```

---

## 8. 状态流转

### 8.1 应用状态机

```
         ┌─────────────────────────────────────┐
         │              IDLE                    │
         │  (待机，后台常驻)                     │
         │  监听全局快捷键                       │
         └──────────┬──────────────────────────┘
                    │ 用户按下录音快捷键
                    ▼
         ┌─────────────────────────────────────┐
         │           LISTENING                  │
         │  (录音中，显示录音指示)               │
         │  VAD 持续检测语音                     │
         ├─────────────────────────────────────┤
         │  ├ 检测到语音开始 → 缓存音频数据      │
         │  ├ 检测到语音结束 → 触发识别          │
         │  └ 超时(60s)    → 回到 IDLE          │
         └──────────┬──────────────────────────┘
                    │ VAD 检测到语音结束 / 手动结束
                    ▼
         ┌─────────────────────────────────────┐
         │            RECOGNIZING               │
         │  (识别中，显示加载中)                  │
         │  ASR 引擎进行语音识别                  │
         └──────────┬──────────────────────────┘
                    │ 识别完成
                    ▼
         ┌─────────────────────────────────────┐
         │           PROCESSING                 │
         │  (文本处理中)                         │
         │  NLP 后处理管道                       │
         └──────────┬──────────────────────────┘
                    │ 处理完成
                    ▼
         ┌─────────────────────────────────────┐
         │          INPUTTING                   │
         │  (输入中，将文本写入目标应用)          │
         │  模拟键盘输入 / 剪贴板粘贴             │
         └──────────┬──────────────────────────┘
                    │ 输入完成
                    ▼
         ┌─────────────────────────────────────┐
         │           COMPLETED                  │
         │  (完成提示，短时显示)                 │
         │  显示识别结果（可选）                  │
         └──────────┬──────────────────────────┘
                    │ 自动 / 手动关闭
                    ▼
         ┌─────────────────────────────────────┐
         │              IDLE                    │
         └─────────────────────────────────────┘

         取消操作 (按 ESC)：任何状态 → IDLE
```

### 8.2 异常状态处理

| 异常场景 | 处理方式 |
|----------|----------|
| 麦克风不可用 | 提示用户检查麦克风，回到 IDLE |
| ASR 引擎加载失败 | fallback 到备选引擎，日志记录 |
| 识别超时 (60s) | 自动结束录音，回到 IDLE |
| 网络断开（在线模式） | fallback 到离线引擎，状态提示 |
| 全局快捷键冲突 | 首次启动时检测冲突并提示 |
| 模型文件缺失 | 自动下载引导界面 |

---

## 9. 项目目录结构

```
voice-input-java/
├── pom.xml                              # Maven 父 POM
├── README.md                            # 项目说明
├── LICENSE                              # 开源协议
│
├── src/
│   ├── main/
│   │   ├── java/com/voiceinput/
│   │   │   │
│   │   │   ├── VoiceInputApp.java              # JavaFX 主入口
│   │   │   ├── SpringBootApp.java              # Spring Boot 启动
│   │   │   │
│   │   │   ├── audio/                          # 音频模块
│   │   │   │   ├── AudioCapture.java           # 接口定义
│   │   │   │   ├── AudioCallback.java          # 回调接口
│   │   │   │   ├── AudioFrame.java             # 音频帧记录
│   │   │   │   ├── AudioProcessor.java         # 音频预处理
│   │   │   │   ├── VadDetector.java            # 端点检测接口
│   │   │   │   ├── SileroVadDetector.java      # Silero VAD 实现
│   │   │   │   ├── EnergyVadDetector.java      # 能量检测备选
│   │   │   │   ├── RingBuffer.java             # 环形缓冲区
│   │   │   │   ├── platform/
│   │   │   │   │   ├── WindowsWASAPICapture.java  # WASAPI 低延迟
│   │   │   │   │   └── JavaSoundCapture.java      # Java Sound 实现
│   │   │   │   └── config/
│   │   │   │       └── AudioConfig.java         # 音频配置
│   │   │   │
│   │   │   ├── asr/                            # 语音识别模块
│   │   │   │   ├── ASREngine.java              # ASR 引擎接口
│   │   │   │   ├── ASRController.java          # ASR 控制器
│   │   │   │   ├── RecognizeResult.java        # 识别结果
│   │   │   │   ├── RecognizeOptions.java       # 识别选项
│   │   │   │   ├── ModelManager.java           # 模型管理
│   │   │   │   ├── VoskEngine.java             # Vosk 实现
│   │   │   │   ├── WhisperEngine.java          # Whisper JNI
│   │   │   │   ├── OnlineASREngine.java        # 在线引擎
│   │   │   │   └── config/
│   │   │   │       └── ASRConfig.java
│   │   │   │
│   │   │   ├── nlp/                            # 文本后处理模块
│   │   │   │   ├── TextProcessor.java          # 处理管道
│   │   │   │   ├── ProcessedText.java          # 处理结果
│   │   │   │   ├── PunctuationRestorer.java    # 标点恢复
│   │   │   │   ├── TextCorrector.java          # 纠错
│   │   │   │   ├── HotwordMatcher.java         # 热词匹配
│   │   │   │   ├── Segmenter.java              # 断句
│   │   │   │   └── config/
│   │   │   │       └── NLPConfig.java
│   │   │   │
│   │   │   ├── input/                          # 输入集成模块
│   │   │   │   ├── InputMethod.java            # 输入方法接口
│   │   │   │   ├── InputController.java        # 输入控制器
│   │   │   │   ├── KeyboardSimulator.java      # 键盘模拟
│   │   │   │   ├── ClipboardManager.java       # 剪贴板模式
│   │   │   │   ├── WindowFocusManager.java     # 窗口焦点管理
│   │   │   │   ├── IMEManager.java             # 输入法管理
│   │   │   │   └── config/
│   │   │   │       └── InputConfig.java
│   │   │   │
│   │   │   ├── dictionary/                     # 词库模块
│   │   │   │   ├── DictionaryService.java      # 词库服务接口
│   │   │   │   ├── DictionaryController.java   # 词库控制器
│   │   │   │   ├── Hotword.java                # 热词实体
│   │   │   │   ├── TrieTree.java               # Trie 树实现
│   │   │   │   └── repository/
│   │   │   │       ├── LocalDictionaryRepo.java    # 本地存储
│   │   │   │       └── mapper/
│   │   │   │           └── HotwordMapper.java      # MyBatis Mapper
│   │   │   │
│   │   │   ├── sync/                           # 同步模块
│   │   │   │   ├── CloudSyncService.java       # 云同步服务
│   │   │   │   └── SyncTask.java               # 同步定时任务
│   │   │   │
│   │   │   ├── config/                         # 配置模块
│   │   │   │   ├── AppConfig.java              # 应用配置
│   │   │   │   ├── ConfigService.java          # 配置服务
│   │   │   │   └── ConfigStorage.java          # 配置存储
│   │   │   │
│   │   │   ├── shortcut/                       # 全局快捷键
│   │   │   │   ├── GlobalShortcutListener.java # 快捷键监听
│   │   │   │   ├── KeyBinding.java             # 按键绑定
│   │   │   │   └── config/
│   │   │   │       └── ShortcutConfig.java
│   │   │   │
│   │   │   ├── stats/                          # 统计模块
│   │   │   │   ├── StatsCollector.java         # 统计收集
│   │   │   │   └── UsageStats.java             # 使用统计
│   │   │   │
│   │   │   ├── ui/                             # JavaFX 界面
│   │   │   │   ├── MainView.java               # 主视图控制器
│   │   │   │   ├── SettingsView.java           # 设置视图
│   │   │   │   ├── DictManageView.java         # 词库管理
│   │   │   │   ├── TrayManager.java            # 系统托盘
│   │   │   │   ├── StatusOverlay.java          # 录音状态浮窗
│   │   │   │   ├── controller/
│   │   │   │   │   └── MainController.java
│   │   │   │   └── component/
│   │   │   │       ├── WaveAnimation.java      # 音频波纹动画
│   │   │   │       └── ToastNotification.java  # 消息提示
│   │   │   │
│   │   │   └── shared/                         # 共享基础设施
│   │   │       ├── event/
│   │   │       │   └── VoiceEvents.java        # 事件定义
│   │   │       ├── exception/
│   │   │       │   └── VoiceInputException.java
│   │   │       └── util/
│   │   │           ├── AudioUtils.java
│   │   │           └── PlatformUtils.java
│   │   │
│   │   └── resources/
│   │       ├── application.yml                 # Spring Boot 配置
│   │       ├── application-dev.yml             # 开发环境配置
│   │       ├── application-prod.yml            # 生产环境配置
│   │       ├── logback-spring.xml              # 日志配置
│   │       ├── mybatis/
│   │       │   └── mapper/
│   │       │       └── HotwordMapper.xml       # MyBatis XML
│   │       ├── fxml/                           # JavaFX FXML 布局
│   │       │   ├── MainView.fxml
│   │       │   ├── SettingsView.fxml
│   │       │   └── DictManageView.fxml
│   │       ├── css/                            # JavaFX CSS
│   │       │   ├── theme.css
│   │       │   ├── settings.css
│   │       │   └── animation.css
│   │       └── i18n/
│   │           ├── messages_zh_CN.properties
│   │           └── messages_en_US.properties
│   │
│   └── test/java/com/voiceinput/
│       ├── audio/
│       │   ├── AudioProcessorTest.java
│       │   └── VadDetectorTest.java
│       ├── asr/
│       │   └── ASRControllerTest.java
│       ├── nlp/
│       │   ├── PunctuationRestorerTest.java
│       │   └── HotwordMatcherTest.java
│       └── dictionary/
│           └── DictionaryServiceTest.java
│
├── models/                         # AI 模型文件 (git LFS)
│   ├── silero-vad.onnx             # Silero VAD 模型
│   ├── punctuation.onnx            # 标点恢复模型
│   └── README.md                   # 模型说明与下载地址
│
├── scripts/                        # 构建与发布脚本
│   ├── build-installer.ps1         # Windows 安装包构建
│   ├── package.bat                 # 打包脚本
│   └── sign.bat                    # 代码签名
│
└── docs/                           # 文档
    ├── ARCHITECTURE.md             # 架构说明
    ├── DEVELOPMENT.md              # 开发指南
    └── CHANGELOG.md                # 变更日志
```

---

## 10. Maven 核心依赖

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.0</version>
        <relativePath/>
    </parent>

    <groupId>com.voiceinput</groupId>
    <artifactId>voice-input-java</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <name>Voice Input Method</name>
    <description>基于语音的桌面输入法工具</description>

    <properties>
        <java.version>17</java.version>
        <javafx.version>21.0.2</javafx.version>  <!-- JavaFX 21 兼容 JDK 17+ -->
        <spring-modulith.version>1.2.0</spring-modulith.version>
        <jna.version>5.14.0</jna.version>
        <onnxruntime.version>1.18.0</onnxruntime.version>
        <mybatis-plus.version>3.5.7</mybatis-plus.version>
    </properties>

    <dependencies>
        <!-- ===== Spring Boot ===== -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>

        <!-- ===== Spring Modulith (模块化单体) ===== -->
        <dependency>
            <groupId>org.springframework.modulith</groupId>
            <artifactId>spring-modulith-starter-core</artifactId>
            <version>${spring-modulith.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.modulith</groupId>
            <artifactId>spring-modulith-starter-test</artifactId>
            <version>${spring-modulith.version}</version>
            <scope>test</scope>
        </dependency>

        <!-- ===== JavaFX ===== -->
        <dependency>
            <groupId>org.openjfx</groupId>
            <artifactId>javafx-controls</artifactId>
            <version>${javafx.version}</version>
        </dependency>
        <dependency>
            <groupId>org.openjfx</groupId>
            <artifactId>javafx-fxml</artifactId>
            <version>${javafx.version}</version>
        </dependency>
        <dependency>
            <groupId>org.openjfx</groupId>
            <artifactId>javafx-media</artifactId>
            <version>${javafx.version}</version>
        </dependency>

        <!-- ===== H2 本地数据库 ===== -->
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- ===== MyBatis-Plus ===== -->
        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
            <version>${mybatis-plus.version}</version>
        </dependency>

        <!-- ===== JNativeHook (全局快捷键) ===== -->
        <dependency>
            <groupId>com.github.kwhat</groupId>
            <artifactId>jnativehook</artifactId>
            <version>2.2.2</version>
        </dependency>

        <!-- ===== JNA (Windows API 调用) ===== -->
        <dependency>
            <groupId>net.java.dev.jna</groupId>
            <artifactId>jna</artifactId>
            <version>${jna.version}</version>
        </dependency>
        <dependency>
            <groupId>net.java.dev.jna</groupId>
            <artifactId>jna-platform</artifactId>
            <version>${jna.version}</version>
        </dependency>

        <!-- ===== ONNX Runtime (AI 推理) ===== -->
        <dependency>
            <groupId>com.microsoft.onnxruntime</groupId>
            <artifactId>onnxruntime</artifactId>
            <version>${onnxruntime.version}</version>
        </dependency>

        <!-- ===== Protocol Buffers ===== -->
        <dependency>
            <groupId>com.google.protobuf</groupId>
            <artifactId>protobuf-java</artifactId>
            <version>3.25.3</version>
        </dependency>

        <!-- ===== Lombok ===== -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>

        <!-- ===== 配置处理 ===== -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-configuration-processor</artifactId>
            <optional>true</optional>
        </dependency>

        <!-- ===== 日志 ===== -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-logging</artifactId>
        </dependency>

        <!-- ===== 测试 ===== -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- JavaFX Maven 插件 -->
            <plugin>
                <groupId>org.openjfx</groupId>
                <artifactId>javafx-maven-plugin</artifactId>
                <version>0.0.8</version>
                <configuration>
                    <mainClass>com.voiceinput.VoiceInputApp</mainClass>
                </configuration>
            </plugin>

            <!-- Spring Boot Maven 插件 -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                    <excludes>
                        <exclude>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                        </exclude>
                    </excludes>
                </configuration>
            </plugin>

            <!-- jpackage 原生打包插件 -->
            <plugin>
                <groupId>org.panteleyev</groupId>
                <artifactId>jpackage-maven-plugin</artifactId>
                <version>1.6.0</version>
                <configuration>
                    <name>VoiceInput</name>
                    <appVersion>${project.version}</appVersion>
                    <vendor>VoiceInput</vendor>
                    <module>com.voiceinput/com.voiceinput.VoiceInputApp</module>
                    <javaOptions>
                        <option>-Xms128m</option>
                        <option>-Xmx256m</option>
                    </javaOptions>
                    <windows>
                        <winDirChooser>true</winDirChooser>
                        <winMenu>true</winMenu>
                        <winShortcut>true</winShortcut>
                        <winMenuGroup>VoiceInput</winMenuGroup>
                    </windows>
                    <icon>src/main/resources/icons/app-icon.ico</icon>
                </configuration>
            </plugin>

            <!-- Protobuf 编译 -->
            <plugin>
                <groupId>org.xolstice.maven.plugins</groupId>
                <artifactId>protobuf-maven-plugin</artifactId>
                <version>0.6.1</version>
                <configuration>
                    <protocVersion>3.25.3</protocVersion>
                </configuration>
                <executions>
                    <execution>
                        <goals>
                            <goal>compile</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 11. 未来演进路线

### 11.1 版本规划

| 阶段 | 版本 | 目标 | 时间估计 |
|------|------|------|----------|
| **MVP** | v0.1 | 基础功能闭环：录音 → Vosk 识别 → 键盘输入 | 4-6 周 |
| **增强** | v0.2 | NLP 后处理（标点、热词）、设置界面 | 2-3 周 |
| **体验** | v0.3 | UI 美化、系统托盘、错误处理、统计 | 2-3 周 |
| **在线** | v0.4 | 在线 ASR 引擎、词库同步 | 3-4 周 |
| **稳定** | v1.0 | 性能优化、安装包、自动更新、文档 | 2-3 周 |

### 11.2 未来可拆分微服务规划

现在采用模块化单体（Spring Modulith），但接口设计已经为未来拆分做好了准备：

```
未来拆分方向（当用户量增长到需要时）:

┌──────────┐    ┌──────────┐    ┌──────────┐
│ ASR 服务  │    │ NLP 服务  │    │ 词库服务  │
│ (Spring) │    │ (Spring) │    │ (Spring) │
└────┬─────┘    └────┬─────┘    └────┬─────┘
     │               │               │
     └───────────────┼───────────────┘
                     │ gRPC
              ┌──────┴──────┐
              │ API Gateway │
              │ (Spring)    │
              └──────┬──────┘
                     │ HTTP/WS
              ┌──────┴──────┐
              │ JavaFX 客户端│
              └─────────────┘
```

**拆分条件**：
- 日活 > 10,000 用户
- 团队 > 3 人
- 模块需要独立扩缩容

**拆分方式**：
1. 保持 Protobuf IDL 不变
2. 将 Spring Event → gRPC 调用
3. 每个模块独立部署为 Spring Boot 服务
4. 共享基础设施（数据库、消息队列）

---

## 12. 附录：设计决策记录

### ADR-1: 模块化单体而非微服务

| 项目 | 内容 |
|------|------|
| **决策** | 采用模块化单体（Modular Monolith） |
| **理由** | 1人团队，微服务的运维成本远超收益 |
| **权衡** | 失去独立扩缩容能力，但获得更快的开发迭代 |
| **引用** | Sam Newman "MonolithFirst" 原则 |

### ADR-2: JavaFX 作为 UI 框架

| 项目 | 内容 |
|------|------|
| **决策** | 采用 JavaFX + FXML + CSS |
| **理由** | 原生 Windows 桌面体验，jpackage 原生打包 |
| **权衡** | 不如 Web 技术灵活，但性能和原生集成更好 |

### ADR-3: H2 作为本地数据库

| 项目 | 内容 |
|------|------|
| **决策** | H2 Database 嵌入模式 |
| **理由** | 无需安装数据库服务，零配置，支持 SQL |
| **权衡** | 并发能力有限，但单用户场景完全够用 |

### ADR-4: Spring Modulith 管理模块边界

| 项目 | 内容 |
|------|------|
| **决策** | Spring Modulith 验证模块边界 |
| **理由** | 编译期验证模块依赖，防止循环依赖 |
| **权衡** | 增加少量构建复杂度，但保障架构整洁 |

### ADR-5: 离线识别优先

| 项目 | 内容 |
|------|------|
| **决策** | Vosk 作为默认离线引擎 |
| **理由** | 保护隐私，无网络下可用，无 API 费用 |
| **权衡** | 识别精度略低于在线引擎，但日常使用足够 |

---

> **文档版本**: v1.0  
> **最后更新**: 2026-06-04  
> **下一步**: 进入开发阶段，从 MVP 模块开始实现
