I now have a thorough understanding of the reference project. Let me compile the comprehensive report.
Architectural Map: chadvis-projectm-qt (Reference Implementation)
A complete port-driver's guide to the prior Suno + projectM + QML video creator. All paths are absolute under /Users/derekvanee/Documents/chadvis-projectm-qt. ~18,090 LOC C++ + ~4,354 LOC QML across 10 modules. Status: functional but with significant flag-debt (see §13).
1. Source Module Structure (src/)
Namespace is vc (with vc::suno, vc::pm, vc::ui, qml_bridge sub-namespaces). C++23, RAII-only (std::unique_ptr, std::jthread, custom Result<T>), single static lib project_lib + one executable.
src/core/ — App lifecycle, config, logging, CLI
- Application.hpp/.cpp (src/core/Application.hpp:84) — vc::Application : QObject, the composition root / singleton (APP macro, Application::instance()). Owns AudioEngine, VideoRecorder, PresetManager, LyricsSync, suno::SunoController, VisualizerWindow, QQmlApplicationEngine. parseArgs()->Result<AppOptions>, init()->Result<void>, exec(), quit(). Sets QSGRendererInterface::OpenGL + GL 3.3 core format, loads QML from qrc:/qt/qml/ChadVis/src/qml/main.qml. Destructor order matters (QML engine → visualizer → recorder → audio → qapp). Application.cpp:267-439 init() is the 150-line god-init flagged in AGENTS.md.
- Config.hpp (src/core/Config.hpp:27) — thread-safe singleton (CONFIG macro, std::mutex), holds section structs, dirty-tracking, load/save. Mutable accessors mark dirty.
- ConfigData.hpp (src/core/ConfigData.hpp) — POD structs: AudioConfig, VisualizerConfig, RecordingConfig (with VideoEncoderConfig/AudioEncoderConfig), UIConfig, KeyboardConfig, SunoConfig, KaraokeConfig, OverlayElementConfig.
- ConfigLoader.{hpp,cpp} + ConfigParsers.{hpp,cpp} — TOML read/write via toml++; parsers split per-section.
- Logger.{hpp,cpp} (src/core/Logger.hpp:25) — thin spdlog wrapper; LOG_INFO/... macros; rotating file sink + stdout color sink.
- CliArg.hpp / CliArgs.inc — X-macro CLI table (CLI_BOOL/INT/FLOAT/STRING/PATH) consumed by Application::parseArgs() (Application.cpp:140-203) and allFlagNames() for fuzzy "did you mean" suggestions. ~40 flags gen help+completion.
- CliUtils.{hpp,cpp} — terminal color helpers, fuzzy match, completion-script generation, topic help.
src/audio/ — Playback engine & analysis
- AudioEngine.{hpp,cpp} (src/audio/AudioEngine.hpp:21) — QMediaPlayer + QAudioOutput + QAudioBufferOutput (the buffer tap that feeds analysis). Dual-player gapless (player_/nextPlayer_, swapPlayers() at AudioEngine.cpp:142). Owns Playlist, AudioAnalyzer, AudioQueue, std::jthread analyzerThread_. processAudioBuffer() (AudioEngine.cpp:194) converts Int16/Float → f32, audioQueue_.pushAll() to viz/rec/ana queues, emits pcmReceived. Emits Qt signals stateChanged/positionChanged/.../pcmReceived.
- AudioAnalyzer.{hpp,cpp} (src/audio/AudioAnalyzer.hpp:69) — FFT via PFFFT (FFT_SIZE=2048, SPECTRUM_SIZE=1024). CircularBuffer<T,Size> (O(1) push, std::span getSpans). Outputs AudioSpectrum{magnitudes, leftLevel/rightLevel, beatIntensity, beatDetected}. Energy-ratio beat detection (running-sum O(1)). Known issue: performFFT uses static work arrays (AudioAnalyzer.cpp:102) → thread-unsafe (AGENTS P0).
- AudioQueue.hpp (src/audio/AudioQueue.hpp:46) — lock-free 3-queue SPSC (moodycamel::ReaderWriterQueue): vizQueue_, recQueue_, anaQueue_. Producer=AudioEngine, consumers=VisualizerRenderer/VideoRecorderThread/analyzer jthread. alignas(64) AudioFrame (8 samples stereo). pushAll, popVizBatch, atomic drop counters. AGENTS P1: triple-queue 3x-memory redundancy; should be single ring + multiple consumers.
- Playlist.{hpp,cpp} — M3U load/save, PlaylistItem{path,url,isRemote,valid}, currentChanged/changed custom Signals. AGENTS: path-traversal + no thread safety + loadM3U appends.
- analysis/MediaMetadata.{hpp,cpp} — TagLib wrapper reading title/artist/album art; MetadataReader::read(). MP3/FLAC album art only.
src/visualizer/ — projectM + FBO + Qt window
- VisualizerWindow.{hpp,cpp} (src/visualizer/VisualizerWindow.hpp:27) — QWindow (NOT a QQuickItem), OpenGLSurface, owns QOpenGLContext + VisualizerRenderer, QTimer-driven render loop. This is the real render path embedded into QML via WindowContainer (see main.qml:280). Keyboard handler (preset nav, fullscreen, R/L). Fullscreen toggle. feedAudio() deprecated no-op (audio flows via queue).
- VisualizerRenderer.{hpp,cpp} (src/visualizer/VisualizerRenderer.hpp:48) — protected QOpenGLFunctions_3_3_Core, owns pm::Bridge + RenderTarget, blit shader, double-buffered PBO async pixel readback for recording (captureAsync() at VisualizerRenderer.cpp:229). Pops audio batch from AudioQueue each frame, feeds projectM_.engine().addPCMDataInterleaved(). Records to FBO at recordWidth_/Height_, blits texture to screen.
- RenderTarget.{hpp,cpp} — FBO + color texture (+ optional depth) wrapper, RAII bind guard.
- PresetManager.{hpp,cpp} (src/visualizer/PresetManager.hpp:28) — scans .milk files, favorites/blacklist/playCount, search, select by index/name/path/random, persistence. Uses custom Signal.
- PresetScanner/PresetPersistence/PresetData.hpp — scanner (dir walk), JSON state file, PresetInfo{path,name,author,category,favorite,blacklisted,playCount}.
- RatingManager.{hpp,cpp} — RatingManager::instance() singleton, per-preset 1-5 star ratings JSON file. AGENTS: non-atomic writes.
src/visualizer/projectm/ — projectM v4 C-API wrappers (namespace vc::pm)
- Engine.{hpp,cpp} (src/visualizer/projectm/Engine.hpp:39) — wraps projectm_handle; init(EngineConfig), render(), renderToTarget(RenderTarget&), addPCMData/addPCMDataInterleaved(), loadPreset(path,immediate), setters (fps/beat/duration/aspect/lock). Uses projectm_create/destroy/set_*/load_preset_file/opengl_render_frame/pcm_add_float. All projectM_* calls null-guarded.
- Playlist.{hpp,cpp} (src/visualizer/projectm/Playlist.hpp:21) — wraps projectm_playlist_handle; addPath(recursive), sort, setShuffle, next/previous/setPosition, switched Signal via projectm_playlist_set_preset_switched_event_callback.
- Bridge.{hpp,cpp} (src/visualizer/projectm/Bridge.hpp:17) — composes Engine + Playlist + PresetManager; cross-thread pending-state atomics (pendingPosition_/next_/prev_/random_/lock_/lockChange_) + syncState() to apply them on render thread. nextPreset/previousPreset/randomPreset/lockPreset. presetChanged/presetLoading Signals.
- Config.hpp — ProjectMConfig struct (the projectM-specific subset).
src/suno/ — Suno API client + DB (detailed in §2)
src/qml_bridge/ — C++↔QML bridge singletons (detailed in §2 & §7)
12 bridges + VisualizerItem + VisualizerQFBO + BridgeRegistration + SettingMacros.hpp.
src/ui/ — Auth + (dead) controllers
- SystemBrowserAuth.{hpp,cpp} (src/ui/SystemBrowserAuth.hpp:13) — opens system browser to Suno login, runs local QTcpServer on ports {8080,8888,3000,4200,0} for callback, captures __session cookie. CSRF state_. 3-min timeout. AGENTS P0: CSRF state not validated.
- SunoPersistentAuth.{hpp,cpp} — MISSING from tree but referenced by SunoAuthManager.hpp:10 and CMakeLists.txt:277-278. Build-breaker. Was restored-keychain auth; AGENTS says it stores tokens in plaintext QSettings.
- controllers/{Audio,Recording,Visualizer}Controller.{hpp,cpp} — DEAD CODE. Reference MainWindow, VisualizerPanel, PresetBrowser, PlayerControls, PlaylistView, RecordingControls — none exist. Grep confirms zero external references. Only SunoController is live (used by Application). Do not port these three.
src/recorder/ — FFmpeg export (detailed in §6)
src/lyrics/ — Karaoke data + sync + render (detailed in §4/QML)
src/util/ — Cross-cutting types
- Types.hpp (src/util/Types.hpp) — i8..u64, f32/f64, fs/chr aliases, Duration, Vec2, Color, Rect, Size, Normalized, single lerp().
- Result.hpp (src/util/Result.hpp:47) — Result<T>/Result<void> (std::variant-based), Error{message,location,code} with source_location, monadic map/andThen, TRY/TRY_VOID macros. AGENTS: migrate to std::expected.
- Signal.hpp (src/util/Signal.hpp:13) — non-Qt Signal<Args...> (mutex-protected, slot-id disconnect, RAII ScopedConnection, re-entrancy-safe erase-during-emit). Used heavily in non-QObject domain classes.
- FileUtils.{hpp,cpp} — configDir(), ensureDir(), formatDurationQString(), humanSizeQString(), Color::fromHex/toHex.
- GLIncludes.hpp — empty stub (AGENTS: remove).
Public API / entrypoints
- C++: vc::Application (composition root), #include "core/Application.hpp".
- QML: import ChadVis — exposes singletons AudioBridge/PlaylistBridge/VisualizerBridge/RecordingBridge/PresetBridge/LyricsBridge/SunoBridge/ThemeBridge/OverlayBridge/SettingsBridge + types VisualizerItem/VisualizerQFBO.
- CLI: chadvis-projectm-qt [opts] [files...] (~40 flags via X-macro: --preset, --record, --output, --recording-codec h264_nvenc, --karaoke-*, --theme, --headless, --generate-completion).
2. Suno Network Client (src/suno/)
Endpoint map — src/suno/SunoEndpoints.hpp (single source of truth, constexpr string_view)
- Bases: API_BASE=studio-api-prod.suno.com/api, CLERK_BASE=clerk.suno.com/v1, MODAL_BASE=suno-ai--orpheus-prod-web.modal.run (Orpheus chat), CDN_BASE=cdn1.suno.ai, WEB_BASE=suno.com.
- Studio: LIBRARY=/feed/v3, GENERATE=/generate/v2-web/, ALIGNED_LYRICS=/gen/{}/aligned_lyrics/v2, CONVERT_WAV=/gen/{}/convert_wav/, WAV_FILE=/gen/{}/wav_file/.
- B-Side: ORCHESTRATOR_CHAT/HISTORY=/api/v1/orchestrator/{chat,history}.
- Clerk: CLERK_CLIENT=/client?_is_native=true&_clerk_js_version=, CLERK_SESSION=/client/sessions/, CLERK_VERSION=5.117.0.
- Web auth: SIGN_IN, LOGIN.
SunoClient (src/suno/SunoClient.hpp:22 / .cpp)
- Auth: two-tier — setCookie() parses __session (or __session_Jnxw-muT, or any __session*) JWT, extractSidFromToken() base64-decodes JWT payload → sid claim. refreshAuthToken() does the OS-intent Clerk dance: GET /client → extract last_active_session_id → POST /client/sessions/{sid}/tokens → store jwt. 401 from any API clears token.
- Request shape: createAuthenticatedRequest(endpoint) builds QNetworkRequest with Authorization: Bearer, Accept, User-Agent: Mozilla/5.0, Content-Type: application/json. enqueueRequest(req, method, data, callback) pushes to std::deque<PendingRequest>; processQueue() (1s QTimer) drains one-at-a-time — serial rate limiting (polite to Suno, ~1 req/sec). No explicit retry/backoff — 401 → token clear + errorOccurred.
- API methods: fetchLibrary(page) (GET /feed/v3?hide_disliked&...page=N-1), generate(prompt,tags,instrumental,model="chirp-v3.5") (POST body {gpt_description_prompt,prompt:"",tags,mv,make_instrumental,continue_clip_id:null,continue_at:null}), fetchAlignedLyrics(clipId), initiateWavConversion(clipId) (POST, 202 → poll), pollWavFile(clipId,maxAttempts=60) (2s QTimer::singleShot recursion). All auto-refresh token if needed before proceeding.
- Parsing: onLibraryReply/onGenerateReply handle both {clips:[...]} and top-array shapes; SunoClip populated from id/title/audio_url/image_url/status/metadata.{prompt,tags}.
- Signals (custom Signal<>, not Qt): libraryFetched, generationStarted, alignedLyricsFetched, wavConversionReady, tokenChanged, errorOccurred.
Surrounding Suno classes
- SunoDatabase (src/suno/SunoDatabase.hpp:14) — SQLite (QSqlDatabase): saveClip/saveClips, getAllClips/searchClips, aligned-lyrics cached per clipId. Uses result<...>.
- SunoLibraryManager (src/suno/SunoLibraryManager.hpp:37) — orchestrates paginated library sync to DB; refreshLibrary(page), emits per-page libraryUpdated(clips) + hasMorePagesChanged. NO auto-pagination (intentional change, CHANGELOG).
- SunoLyricsManager (src/suno/SunoLyricsManager.hpp:37) — std::deque rate-limited lyrics fetch queue, activeLyricsRequests_ concurrency tracking.
- SunoDownloader (src/suno/SunoDownloader.hpp:24) — downloads .mp3/.wav to disk, saveLyricsSidecar() (LRC/SRT/JSON .sidecar), saveMetadataSidecar(), tagAudioFile() (TagLib embedded metadata), sanitizeFilename().
- SunoOrchestrator (src/suno/SunoOrchestrator.hpp:19) — B-Side/Orpheus chat client hitting MODAL_BASE; sendMessage(workspaceId), fetchHistory(). AGENTS P1: bypasses the serial queue → 429 risk; JSON .value() no null checks.
- SunoAuthManager (src/suno/SunoAuthManager.hpp:16) — coordinates SunoClient + SunoPersistentAuth + SystemBrowserAuth; emits authenticationRequired/Success/Failed.
- SunoLyrics.hpp (src/suno/SunoLyrics.hpp:17) — AlignedWord/AlignedLine/AlignedLyrics Suno-view structs with to/from LyricsData conversions (canonical parser is LyricsFactory); static LyricsAligner::{align,parseJson,estimateTimings,parseLrc,parseSrt}.
- LyricAligner.hpp (src/suno/LyricAligner.hpp:12) — abstract aligner + no-op PlaceholderAligner.
- SunoModels.hpp (src/suno/SunoModels.hpp) — SunoMetadata, SunoClip, SunoProject, SunoPlaylist, SunoFeatureGate.
Mock/offline mode
No true mock/offline Suno mode exists. No Mock/offline symbols in src/suno/ or src/audio/. The closest things:
- config.suno.debugLyrics + debugLyricsFile (ConfigData.hpp:159) + --test-lyrics <path> CLI — loads lyrics from a file instead of API.
- The audio path has a "watchdog": VisualizerQFBO::feedSilentAudio() (VisualizerQFBO.cpp:156) pushes zeroed PCM buffers into the viz queue at 60Hz when vizDepth()<100 so projectM keeps animating with no audio playing.
- AGENTS flagged submitAudioSamples() empty no-op in AudioBridge.
QML exposure
- SunoBridge (src/qml_bridge/SunoBridge.hpp:16) — QML_SINGLETON. Q_PROPERTY loading, clips (QVariantList), totalClips, hasMorePages, currentPage, chatHistory, filterText. Q_INVOKABLE generate(), refreshLibrary(), sendChatMessage(), fetchChatHistory(). Maintains allClips_ cache + client-side filterText_ re-filtering. Not a QAbstractListModel — plain QVariantList (AGENTS perf flag).
- SunoController (src/ui/controllers/SunoController.hpp:32) — the live controller (facade): owns SunoClient + SunoOrchestrator + SunoDatabase + {Auth,Library,Downloader,Lyrics}Manager. downloadAndPlay(clip), getLyrics(clipId)->AlignedLyrics, refreshLibrary(), syncDatabase(), auth slots, parseAndDisplayLyrics(). directLyricsCache_ survives track restarts.
3. projectM Integration (src/visualizer/projectm/)
- projectM v4 wrapped via 3 thin classes in vc::pm: Engine (handle), Playlist (handle), Bridge (composition + state sync). C-API only (projectM-4/projectM.h, projectM-4/playlist.h).
- Qt render node base class: QWindow (VisualizerWindow), embedded into QML via WindowContainer { window: VisualizerBridge.visualizerWindow } (main.qml:280). This is the production path. The QML-graph-native attempts (VisualizerQFBO=QQuickFramebufferObject, VisualizerItem=QQuickItem) exist but are dead/unpreferred per AGENTS (VisualizerItem never instantiated; VisualizerQFBO retained but bypassed because Qt6 RHI defaults to Vulkan/Metal/D3D11, conflicting with projectM's OpenGL — VisualizerQFBO.hpp:9-15 documents this). Port recommendation: keep QWindow+WindowContainer; it's the proven path.
- Audio path: AudioEngine::processAudioBuffer → audioQueue_.pushAll() → on render thread VisualizerRenderer::renderFrame pops popVizBatch(framesToFeed = sampleRate/fps) → projectM_.engine().addPCMDataInterleaved(buf, popped, 2). So projectM gets exactly one frame's worth of audio per render tick.
- Presets: PresetManager::scan(presetPath, recursive) builds flat vector<PresetInfo>. Bridge::scanPresets also sets up the native projectm_playlist (Playlist::addPath → recursive scan inside projectM's own handle). Two parallel preset systems exist (manager-based selection + native playlist); Bridge::syncState() reconciles pending navigations via atomics. loadPreset(path,immediate) calls projectm_load_preset_file.
- Fallback on projectM init failure: Engine::init returns Result<void>::err("Failed to create projectM instance"); VisualizerRenderer::initialize (VisualizerRenderer.cpp:44-48) logs + returns (no throw), leaves initialized_=false; subsequent renderFrame early-returns on !projectM_.isInitialized(). No fake/dummy visualizer fallback — you just get a black/blit-only canvas.
- FBO capture: RenderTarget is a 32-bit-FBO color attachment; recording mode renders projectM to FBO at recordWidth_/Height_, double-PBO async glReadPixels (captureAsync ping-pongs, maps previous buffer while submitting next) → frameCaptured Signal → VideoRecorder::submitVideoFrame.
4. Audio Analysis (src/audio/)
- FFT: PFFFT (SIMD), FFT_SIZE=2048, real transform (PFFFT_REAL). AudioAnalyzer::performFFT copies circular-buffer samples into a contiguous array, pffft_transform_ordered(...,PFFFT_FORWARD), computes sqrt(re²+im²)/(FFT_SIZE/2). No windowing (AGENTS P1 — spectral leakage). Static work arrays are thread-unsafe but only the single analyzer jthread calls analyze, so practically OK today.
- Beat detection: energy-ratio. Per-frame currentEnergy = sum(magnitudes)/SPECTRUM_SIZE; running sum over 60-frame history ring (runningEnergySum_ O(1)); ratio = currentEnergy/avgEnergy; beat if ratio > beatThreshold_=1.5, spectrum.beatDetected = beatIntensity>1.1. Naive (AGENTS P1 — no spectral flux/onset).
- "Mock waveform generator": none named as such. The silent-audio watchdog (VisualizerQFBO::feedSilentAudio) feeds 512-frame zero buffers every 16ms. No synthetic sine/noise generator.
- Real audio capture abstraction: QAudioBufferOutput is the tap (AudioEngine::onAudioBufferReceived → processAudioBuffer → pushAll + emit pcmReceived). Format-agnostic: Float and Int16 → f32 normalized. scratchBuffer_ resized lazily (AGENTS P0 — alloc in audio callback).
- Threading model (per ARCHITECTURE.md + code):
- Main/GUI thread: Qt event loop, QMediaPlayer, QML, VisualizerWindow event handlers.
- Render thread: implicit within VisualizerWindow's QTimer::timeout→render() (runs on the thread owning the QOpenGLContext — here the GUI thread for the standalone QWindow; for VisualizerQFBO it's Qt's RHI render thread).
- Analyzer thread: std::jthread analyzerWorker — pops anaQueue_, calls analyzer_.analyze, emits spectrumUpdated. Busy-wait sleep_for(5ms) when idle (AGENTS P2).
- Recorder thread: std::jthread inside VideoRecorderThread::threadLoop(stop_token).
- Audio callback: QAudioBufferOutput callback (Qt multimedia thread) → only pushAll (lock-free) + small scratchBuffer_ copy.
- Cross-thread handoff is the 3-queue AudioQueue (no mutexes on hot path).
5. QML System (src/qml/)
Files (paths + LOC)
- main.qml (567) — root ApplicationWindow: header ToolBar (track + REC indicator), footer status bar, SplitView with a static desktop Rectangle sidebar (visible: mainWindow.width>1200, has WindowContainer central area) + mobile Drawer (left edge); both load a shared Component-based AccordionContainer of 8 panels. CSS-style lazy Component{id: ...Panel} instances. Keyboard Shortcuts (Space/N/P/R/M, F = TODO).
- styles/Theme.qml (289) — pragma Singleton QtObject. Mutable accent* + background*/surface*, readonly text/semantic/border/spacing/radius/sizes/animations/typography (Qt.font({family,pixelSize,weight}))/shadows. Helpers formatTime, lighten/darken, withAlpha. Mutators applyAccent/applyBackground recompute derived colors + themeChanged(). Runtime theme switching via these (no QSS needed).
- components/:
- KaraokeMaster.qml (200) — main karaoke display: title/artist, prev/current/next line column, MultiEffect (Qt6 QtQuick.Effects) glow + shadow + blur + brightness mask on current line, accent Rectangle width-tracked to lineProgress overlaid via MultiEffect mask, instrumental-break pill with animated dots.
- VisualizerOverlay.qml (94) — Repeater over OverlayBridge.overlays; per-overlay MultiEffect shadow; animations fade-pulse/scroll-left/scroll-right/bounce via SequentialAnimation/NumberAnimation keyed by modelData.animation int (1-4).
- AccordionContainer.qml (93) / AccordionPanel.qml (104) — expandable accordion with expandedHeight per panel, persisted via SettingsBridge.expandedPanel bidirectionally (main.qml:367).
- AppButton.qml (102) / AppSlider.qml (152) — styled primitives (icon/flat/hovered/radius).
- KaraokeSettings.qml (51) — karaoke control sub-panel.
- panels/ (8): SettingsPanel.qml (526 — monolith, AGENTS P1: split), OverlayPanel.qml (317), PlaylistPanel.qml (292), SunoPanel.qml (250), RecordingPanel.qml (219), PlaybackPanel.qml (213), LyricsPanel.qml (213), PresetsPanel.qml (105).
- shaders/shadow.frag (11) — legacy GLSL2 texture+shadow shader (mostly superseded by MultiEffect).
- styles/Theme.qml already covered.
Qt 6 features used
- MultiEffect (QtQuick.Effects) — glow/shadow/blur/brightness/mask in KaraokeMaster and VisualizerOverlay. Primary modern-effect primitive.
- ShaderEffect/inline GLSL3.3 — manual blit shader in VisualizerRenderer.cpp:152-171 (C++ side, OpenGL under QML pattern), plus shadow.frag.
- SplitView/Drawer/WindowContainer/ApplicationWindow — responsive pseudo-mobile/desktop layout.
- Settings (persistence) — onClosing: SettingsBridge.save().
- Shortcut for hotkeys.
- Quick3D: NOT used. Particles: NOT used (manual Repeater+NumberAnimation dot animations instead).
Largest / monolith QML to split when porting
1. SettingsPanel.qml (526) — AGENTS explicitly flags; split per category.
2. main.qml (567) — but most is the 8-panel Component list + sidebar; acceptable, consider extracting panel registry.
3. OverlayPanel.qml (317), PlaylistPanel.qml (292), SunoPanel.qml (250) — review for split.
6. Recording / Export (src/recorder/)
- Pipe vs file: file output (libavformat avformat_alloc_output_context2 from extension; writes to disk with O_CREAT|O_EXCL + flock race protection + counter-suffix collision avoidance, VideoRecorderFFmpeg.cpp:26-67). No pipe-to-ffmpeg-stdin.
- Frame capture from Qt render: render-thread PBO readback in VisualizerRenderer::captureAsync() → frameCaptured Signal → VideoRecorder::submitVideoFrame(data,w,h,ts) → VideoRecorderThread::pushVideoFrame into FrameGrabber queue (mutex+condvar, max 30 frames, drop-oldest on overflow). Also FrameGrabber can grab(RenderTarget) / grabScreen + GPU/CPU vertical flip.
- Video encode: VideoRecorderFFmpeg RAII-wraps AVFormatContext/AVCodecContext/AVFrame/AVPacket (custom deleters, FFmpegUtils.hpp). initVideoStream/initAudioStream, encodeVideoFrame/encodeAudioFrame, writePacket. SW codec: libx264/libx265/libvpx/libaom/prores/ffv1. HW accel: NVENC (h264/hevc_nvenc), VAAPI, AMF, QuickSync via initHWDevice/initHWFrames/AVBufferRef + getHWPixelFormat. SwsContext swscale (RGBA→YUV420P), SwrContext swresample for audio. Sws/Swr contexts pooled.
- Audio muxing: VideoRecorderThread::setAudioQueue(AudioQueue*) — pops recQueue_ (popRecBatch) in threadLoop, VideoRecorderFFmpeg::encodeAudio(f32 buffer, channels, bytesWritten). Video frame PTS from GrabbedFrame.timestamp (microseconds); audio from sample count/sampleRate. A/V sync via frame timestamps. AGENTS P0: brace-mismatch bug allegedly skips audio encode path — verify before trusting.
- EncoderSettings (EncoderSettings.hpp): rich enums (VideoCodec, AudioCodec, Container, EncoderPreset, PixelFormat, HWAccelDevice), VideoSettings/AudioSettings/EncoderSettings, factory presets youtube1080p60/4k60/twitter720p/discord8mb/lossless/editing/hardware1080p60/hardware4k60. EncoderSettings::fromConfig() reads TOML [recording.video]/[recording.audio].
- VideoRecorder.hpp is just #include "VideoRecorderCore.hpp" — a pointless facade (AGENTS P2). VideoRecorderCore.hpp:27 is the real class (VideoRecorder owns VideoRecorderThread worker_, atomic state_, RecordingStats, three Signals stateChanged/statsUpdated/error).
- State machine: RecordingState{Stopped,Starting,Recording,Stopping,Finalizing,Error}.
7. Core / Cross-cutting Bridges & Controllers
Logging
Logger::init(name,debug) configures spdlog (rotating file + stdout color); LOG_INFO(...) macros forward to SPDLOG_LOGGER_*. FileUtils paths: ~/.cache/chadvis-projectm-qt/logs/.
Config
Config singleton (CONFIG), mutex-protected, load(path)/loadDefault()/save(path). TOML via toml++ (lib or CPM-fallback). ConfigParsers.cpp per-section. CLI overrides applied via templated applyOverride<OptT,CfgT> (Application.cpp:233-263) over the X-macro table.
Thread pool / task system
No general thread pool / task system exists. Dedicated threads: std::jthread analyzerWorker (AudioEngine), std::jthread threadLoop(stop_token) (VideoRecorderThread). Everything else rides the Qt event loop. AGENTS long-term goal suggests std::execution/jthread consideration. For the rebuild, Phase 2's "thread pool / task system" item is greenfield — the reference has nothing to port.
Controllers bridging C++ to QML
There are two distinct layers (note the naming clash):
1. src/ui/controllers/ — SunoController (live, the Suno facade). AudioController/RecordingController/VisualizerController — dead (reference vanished Qt-Widgets MainWindow).
2. src/qml_bridge/ — the actual QML bridges, all QML_ELEMENT QML_SINGLETON, registered via BridgeRegistration::registerBridges(engine, audio, visualizer, recorder, presetManager, lyricsSync, sunoController) and qml_bridge::get*Bridge() accessors:
- AudioBridge (PlaybackState enum, currentTrack QVariantMap, play/pause/seek/next/previous/loadFile/addToPlaylist).
- PlaylistBridge — the one true QAbstractListModel in the codebase (roles: Title/Artist/Path/DurationFormatted/IsCurrent; shuffle/repeatMode props; moveItem/cycleRepeatMode).
- VisualizerBridge — exposes QWindow* visualizerWindow for WindowContainer, nextPreset/previousPreset/toggleActive (no-op per AGENTS).
- RecordingBridge — isRecording/recordingTime/framesWritten/fileSize/encodeFps/bufferHealth, startRecording/stopRecording, wires VideoRecorder Signals.
- PresetBridge — QVariantList presets/activePresets/favoritePresets/categories/currentPreset, search/category filter, select/toggleFavorite/blacklist/setRating. AGENTS: rebuilds QVariantList every access (perf).
- LyricsBridge — hasLyrics/lines/currentLineIndex/lineProgress/wordProgress/isInstrumental/title/artist + search; 6 stubbed methods (export/search/getUpcoming/getContext) per AGENTS.
- SunoBridge — covered §2.
- ThemeBridge — exposes accent/background setters (only 2 writable; AGENTS P2).
- OverlayBridge — QVariantList overlays + add/remove/update, persists to overlays.json (NOT Config), no debounce (AGENTS P2).
- SettingsBridge (SettingsBridge.hpp:17) — the big one: every CONFIG field mirrored as Q_PROPERTY, setters auto-trigger 2s debounced m_autoSaveTimer → CONFIG.save(), save() for explicit, resetToDefaults() (X-macro-generated via SettingMacros.hpp). setPerformancePreset(name) applies encoder presets.
- VisualizerItem/VisualizerQFBO — QML-native projectM items; VisualizerQFBO is the working one (QQuickFramebufferObject::Renderer owns a VisualizerRenderer), but project uses the QWindow+WindowContainer path instead.
Registration: BridgeRegistration.cpp instantiates singletons, engine context property injection, static pointer injection (SunoBridge::setSunoController, etc.).
8. Build System
- CMakeLists.txt (CMakeLists.txt): C++23 required, -Wall -Wextra -Wpedantic, Debug=-g3 -O0 / Release=-O3 -march=native. Globals CMAKE_AUTOMOC/AUTORCC/AUTOUIC OFF (then re-enabled per-target on project_lib). One static project_lib (all sources + .qrc) + one executable chadvis-projectm-qt linking it. Qt6 components: Core Gui Multimedia Network Quick Qml QuickControls2 Sql. qt_policy(SET QTP0001 NEW), qt_add_qml_module(project_lib URI ChadVis VERSION 1.0 ...) registers QML, marks Theme.qml as singleton, NO_PLUGIN. tests/ via add_subdirectory.
- Qt6 features used: qt_add_qml_module (modern QML module), QTP0001 NEW policy.
- projectM: intelligent via cmake/FindProjectM4.cmake — 4-step: (1) CMake config find_package(projectM4), (2) pkg-config projectM-4/libprojectM, (3) manual find_path/find_library, (4) CPM fallback building from github.com/projectM-visualizer/projectm.git tag v4.1.6 (static, all integrations OFF). Option CHADVIS_FORCE_CPM_PROJECTM. Links projectM-4 + projectM-4-playlist (or projectM/projectM-playlist from CPM). Fixes a pkg-config -l:projectM-4→-lprojectM-4 bug (CMakeLists.txt:126).
- Other deps: spdlog/fmt/toml++ (system-or-CPM), pffft (CPM, replaced kissfft), readerwriterqueue (CPM, header-only lock-free queue). System via pkg-config: taglib, glew, glm, ffmpeg (libavcodec/format/util/swscale/swresample).
- Target structure: monolithic project_lib (8 source-list macros + QML_BRIDGE + UI + QML_FILES). AGENTS P3: split into per-module add_subdirectory.
- vcpkg: NOT used (cmake/CPM.cmake is the manager). AGENTS mentions dead Conan.cmake/Vcpkg.cmake modules in cmake/ (only CPM + FindProjectM4 wired).
- Scripts:
- scripts/build.zsh (779) — primary, Zsh-native (setopt ERR_EXIT PIPE_FAIL, zparseopts, zmodload zsh/datetime). Commands: build/clean/run/test/check-deps/install. Auto-detects CPU+RAM (via /proc/*), computes optimal jobs (potato/low/medium/good tiers), passes sccache as ccache launcher, CPM preference env, logs to logs/build.log with extract_build_errors for agentic parsing. -y auto-installs via pacman on Arch. --system-projectm/--cpm-projectm flags. run_logged tees to console+logfile with timestamp formats.
- scripts/build.sh (root, 611) — thin dispatcher referenced by README.
- scripts/build-fast.sh — quick variant (not read).
- scripts/install_projectm_v4_local.sh — clones projectM v4.1.1 locally (Ninja, shared libs, presets auto-download from presets-cream-of-the-crop) + sed-patches CMakeLists.txt for PROJECTM_LOCAL_DIR + patches default.toml preset path. Destructive: rm -rf build + make at end (lines 130-132). AGENTS anti-rm rule violation.
- scripts/setup-arch.sh, check_deps.sh, run_debug.sh, search_db.sh (SQL-injection-flagged), PKGBUILD.
- CI: .github/workflows/ exists (badge: ci.yml).
9. Config & Themes
- config/default.toml (config/default.toml): sections [general](debug=true), [audio], [keyboard], [overlay]([[overlay.elements]] id,text,position{xy},anchor,animation,color,font_size,opacity,visible,animation_speed), [recording]([recording.video] codec=libx264/crf=18/fps=60/wxh/pixel_format=preset; [recording.audio] codec=aac/bitrate=320), [ui] (theme, accent_color, sidebar_width, expanded_panel, drawer_open, show_*), [visualizer]. Gotchas: debug=true (AGENTS P1), output_directory=/home/nsomnia/Videos/... hardcoded (AGENTS P2), preset_path=/usr/share/projectM/presets.
- Config key coverage matches ConfigData.hpp 1:1 (audio/visualizer/recording/ui/keyboard/suno/karaoke/overlay). ConfigParsers serialize/deserialize all.
- QSS themes (resources/*.qss): 10+ files (catppuccin-frappe/macchiato/mocha, dracula, gruvbox, nord via styles/, monokai, tokyo-night, midnight-commander, dark/light). None are wired at runtime — Application::setupStyle() (Application.cpp:481) and setupQmlStyle() are literal no-ops with comments "QML handles its own styling via Theme.qml". There's a separate resources/styles/{dark,gruvbox,nord}.qss sub-tree. Default config ui.theme="dark" but Application never loads any .qss.
- Verdict on porting QSS to the new QML-first project: NO — drop QSS entirely. The reference already abandoned it (setupStyle no-ops, all real styling via Theme.qml + MultiEffect). ThemeBridge exposes the few live mutable colors. The .qss files are dead artifacts from the pre-QML widgets era. Keep styling pure QML via a Theme.qml singleton (mutable accent/background + readonly tokens) + ThemeBridge mirroring — this is the proven, working pattern. Optionally port the color palettes from the nicer .qss files (catppuccin-mocha, tokyo-night) into QML Theme variants if you want multiple built-in themes.
10. Tests (tests/)
- Framework: QtTest (find_package(Qt6 Test), tests/CMakeLists.txt:2).
- Unit (tests/unit/): test_main.cpp aggregates runTestLogger + runTestConfigParsers. Only core/test_Logger.cpp + core/test_ConfigParsers.cpp are wired in tests/unit/CMakeLists.txt. Stubs exist but NOT in CMake: unit/audio/test_SilentAudioSource.cpp, unit/core/test_AudioAnalyzer.cpp, unit/projectm/test_ProjectMWrapper.cpp, unit/visualizer/test_PresetScanner.cpp (AGENTS P1 — targets exist, never compiled).
- Integration (tests/integration/): test_main.cpp + test_projectm_render.cpp — the latter is a 5-line TODO: Implement this file stub.
- Manual: tests/manual/TEST_GUI_LAUNCH.md (manual launch checklist).
- Coverage: ~2 real tests (logger init, TOML parse). AGENTS P5: "minimal test coverage… add unit tests for critical paths."
- Automated vs manual: build+unit via ctest --test-dir build; projectM render and preset scanner are manual (stubs).
11. Key Docs (docs/)
- INDEX.md — hub linking user/dev/integration/lore sections (links are partly aspirational vs actual files).
- SUNO_API_NOTES.md — early reconnaissance: base URLs, key endpoints (/api/feed/v3, /generate/v2-web/), auth strategy (Clerk Bearer + __client_uat/session cookies), dated 2026-04-21. Good primer.
- API_SCRATCH_SUB_AGENT_FINDINGS.md (303 lines) — read this in full before Phase 3. Massive endpoint inventory: auth services, cookies (__session, __client_uat*, _u), JWT claims (user_id, clerk_id, aud=suno-api, sid), full Clerk flow; Main API ( billing 30+ routes, user/session, projects/workspace, generation/clips/media, social/feed/profiles/comments, misc); B-Side/ (50+ internal routes incl /b-side/orpheus, /b-side/marketplace, /labs/*); Statsig feature flags (orpheus_is_, marketplace_); credit-abuse/exploit flags + orpheus-flag-override.js notes; subdomain IP table. Referenced as source for docs/suno_api/.
- QML_REFACTOR_GUIDE.md — brief: notes QML SplitView+Drawer layout, VisualizerItem bridge, Theme.qml accent (mentions KissFFT — stale).
- dev/ARCHITECTURE.md — Singleton-Engine-Controller lore; rendering pipeline (projectM→FBO→PBO capture→overlay→blit); threading model (main/audio/recorder/network). Mentions OverlayEngine (orphaned, removed) and KissFFT (stale, now PFFFT). Read for intent, not current state.
- dev/CONTRIBUTING.md — standards (std::unique_ptr, vc::Result<T> is the law). (Not read; referenced.)
- integration/SUNO.md — Clerk auth lore, SQLite caching, karaoke fallback heuristics, rate-limit politeness (~1.8 clips/sec). Good narrative.
- integration/PROJECTM.md — Bridge/FBO/texture-blit/preset scan. Mentions KissFFT (stale) and "32-bit float FBO" (code is unsigned-byte RGBA). Read for intent.
- integration/INDEX.md — lists SUNO + PROJECTM deep-dives.
- suno_api/ (10 docs) — the authoritative reverse-engineered API set. Read fully before Phase 3. README.md (base URLs, auth flow, model versions V3→V5.5, status codes 430/429, hCaptcha), auth.md (Clerk endpoints, JWT claims, all cookies), generation.md (v2/v2-web/lyrics/infill/mashup/pair/concat/extend/cover/remix/aligned-lyrics/WAV-convert), library.md, billing.md, projects.md, persona.md (V5.5 voice cloning), upload.md, b-side.md, social.md, feature-flags.md, ENDPOINT-INVENTORY.md (150+ routes CSV). suno_api/tmp_suno/*.json are passive-DNS subdomain dumps (raw recon, rarely needed).
- user/{INSTALL,CONFIG,USAGE}.md — user docs (not read in depth).
- lore/{HISTORY,MANIFESTO}.md — flavor.
- docs/SUNO_B_SIDE_DISCOVERY.md, docs/endpoints_sniffed_sort-uniq-tee.list.md — additional recon (not read).
12. Top-Level Docs (distilled)
AGENTS.md (319 lines — actionable distillation)
Process rules: never rm (move to .backup_graveyard/<date>); commit frequently with detailed messages; [x]/[~]/[?]/[!] legend; unlimited tool use; "Chad/Arch BTW" vibe; keep CHANGELOGs updated; C++23 mandatory, prefer std::println/std::expected/monadic std::optional.
P0 Critical (data loss/crash/security):
- PFFFT static locals thread-unsafe
- SunoClient use-after-free on delayed network replies
- VideoRecorderFFmpeg nullptr deref (no avcodec_alloc_context3 check)
- VideoRecorderThread audio-encode brace-mismatch (audio never encoded)
- LyricsOverlayRenderer OOB
- AudioEngine scratchBuffer_ resize in audio callback (RT alloc UB)
- Application destructor order
- Playlist::loadM3U path traversal
- SunoPersistentAuth/SystemBrowserAuth plaintext token storage (use OS keychain)
- SystemBrowserAuth CSRF
