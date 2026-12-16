# SesliSohbetApp — Windows Test ve Devir-Teslim Rehberi (`Rust str0m` Ekran Paylaşımı Motoru)

> **Amaç:** Bu belge, Linux üzerinde geliştirilen **Faz 1–4** (`str0m` WebRTC çekirdeği + Windows WGC/D3D11/Media Foundation H.264 + WASAPI→Opus + UI Kademeli Geçiş) çalışmalarını Windows makineye devretmek ve yeni bir yapay zeka asistanı oturumunda bağlam kaybı olmadan doğrudan derleme, canlı test ve bug-fix aşamasına geçmek için hazırlanmıştır.

---

## 1. Genel Mimari ve Tamamlanan Fazlar (Faz 1–4)

Bu çalışma ile Tauri IPC üzerinden ham RGBA kare taşıyan yüksek RAM/CPU maliyetli eski akışa dokunulmadan, paralel çalışan **sıfır harici bağımlılıklı, saf Rust `str0m` WebRTC ekran paylaşımı motoru** eklendi.

### Kademeli Geçiş Politikası (Kritik)
* **Eski sistem (`Klasik (Kararlı)`)** silinmedi ve **varsayılan** seçenek olarak korundu.
* Kullanıcı ekran paylaşımı penceresinde **`Rust str0m (60 FPS Beta)`** seçeneğini işaretlediğinde yeni motor devreye girer.
* İki motor birbirini temizce durduracak şekilde izoledir.

### Erkenden Eklenen 5 Mimari Koruma (Gelecek Ses/Kamera Motorları İçin)
1. **Çift Yönlü Oturum + Glare Çözümü:** `peer_session.rs` içinde `SendRecv` yönü ve deterministik Polite/Impolite Glare çözümü (`self_peer_id < remote_peer_id`) hazırdır.
2. **Oturum ≠ Track Yaşam Döngüsü:** `deactivate_local_roles` yalnızca ilgili track'i `Direction::Inactive` yapar; başka aktif track varsa (örn. ileride `MicAudio`) P2P oturumu canlı kalır.
3. **Açık `midRoles` Haritası:** Sinyalleşme zarflarında (`webrtc:native-offer`) her `mid` açıkça `screen-video`, `screen-audio`, `camera-video`, `mic-audio` rolüyle eşlenir.
4. **Ortak Monoton Saat + QoS BWE:** Tüm video/ses kareleri ortak `session_epoch: Instant` saatini paylaşır; BWE bant genişliği bütçesinde `MicAudio > ScreenAudio > CameraVideo > ScreenVideo` önceliği uygulanır.
5. **0-RAM Yayıncı Kartı + İsteğe Bağlı Loopback Önizleme:** Yayıncı varsayılan olarak yerel video decode etmeden telemetri kartı görür; isterse **"Önizlemeyi Göster"** ile `127.0.0.1` loopback önizlemesini açabilir.

---

## 2. Değişen ve Eklenen Dosya Haritası

### Rust / Tauri (`src-tauri/`)
* `src-tauri/Cargo.toml` — `str0m = "0.25"` (`rust-crypto`, OpenSSL/CMake yok), `rusty-opus = "1"` (`v1.2.1`, saf Rust), `windows = "0.62"` WGC/D3D11/DXGI/Media Foundation feature'ları eklendi.
* `src-tauri/src/platform/native_rtc/mod.rs` — Motor yaşam döngüsü, `sese-wgc-mft` yakalama/kodlama thread'i, `WindowsScreenAudioPipe` bağlantısı, QoS BWE ve yerel loopback yönetimi.
* `src-tauri/src/platform/native_rtc/peer_session.rs` — `str0m` oturum sarmalayıcısı, Glare çözümü, `midRoles` haritalama, H.264/Opus örnek yazımı.
* `src-tauri/src/platform/native_rtc/runtime_loop.rs` — UDP soket + bounded kanal olay döngüsü ve zamanlayıcı (`poll_output` / `handle_timeout`).
* `src-tauri/src/platform/native_rtc/screen_capture.rs` — **Windows WGC (`GraphicsCaptureItem`) + D3D11 `VideoProcessor` BGRA→NV12 GPU dönüştürücü** + kaynak kapandı (`Closed`) olayı.
* `src-tauri/src/platform/native_rtc/video_encoder.rs` — **Windows Media Foundation H.264 kodlayıcı**: Async HW MFT (NVENC/AMF/QSV) Zero-Copy DXGI yüzeyi + Sync SW MFT fallback + `ICodecAPI` düşük gecikme/PLI/BWE.
* `src-tauri/src/platform/native_rtc/screen_audio_opus.rs` — **48 kHz Stereo `ScreenOpusEncoder`** (96 kbps, FEC+DTX) + 12 blokluk bounded `WindowsScreenAudioPipe`.
* `src-tauri/src/platform/windows_audio_loopback.rs` — Eski IPC komutunu bozmadan `AudioChunkSink` ile iç PCM kancası (`start_internal_pcm_capture`).
* `src-tauri/src/commands/native_rtc_cmd.rs` — 9 Tauri komutu (`native_rtc_*`).
* `src-tauri/src/platform/embedded_signaling/` & `signaling-server/src/handlers/webrtc-sdp-ice-relay.socket-handler.ts` — `webrtc:native-offer`, `webrtc:native-answer`, `webrtc:native-ice-candidate`, `webrtc:native-tracks-inactive` röleleri.

### TypeScript / React (`src/`)
* **Domain:** `src/domain/entities/native-rtc-media.entity.ts`, `src/domain/contracts/native-rtc-engine.contract.ts`, `src/domain/contracts/native-rtc-viewer.contract.ts`
* **Application:** `src/application/use-cases/media/manage-native-screen-broadcast.use-case.ts`, `src/application/use-cases/shortcuts/manage-keyboard-shortcuts.use-case.ts`
* **Composition:** `src/composition/app-dependency.container.ts`
* **Infrastructure:** `src/infrastructure/tauri-bridge/native-rtc-engine.bridge.ts`, `src/infrastructure/webrtc/native-rtc-viewer.manager.ts`, `src/infrastructure/signaling/signaling-native-rtc.parser.ts`
* **Presentation:**
  * `src/presentation/components/native-screen-engine-options.bar.tsx` (Motor seçici + kalite/FPS/içerik/imleç/sarı çerçeve ayarları)
  * `src/presentation/components/native-screen-stage-card.component.tsx` (0-RAM canlı yayın & telemetri kartı)
  * `src/presentation/components/screen-share-picker.modal.tsx`
  * `src/presentation/components/video-spotlight-stage.component.tsx`
  * `src/presentation/components/bottom-media-actions.bar.tsx`

---

## 3. Linux'ta Son Doğrulanan Durum (Devir Anı)

* `npm run typecheck`: **0 hata**
* `npm run lint`: **0 hata, 0 uyarı** (`max-lines <= 280`, katman sınırları, dosya sonekleri temiz)
* `npm run lint:rust`: **0 hata, 0 uyarı** (Linux hedefinde Clippy temiz, `unwrap/expect/panic = deny`)
* `cargo test --manifest-path src-tauri/Cargo.toml --offline`: **27 / 27 geçti**

> **Önemli Not:** `#[cfg(target_os = "windows")]` altındaki WGC / D3D11 / Media Foundation / WASAPI kodları Linux ortamında `windows-0.62.2` crate kaynak imzalarına göre yazıldı; gerçek Windows MSVC/SDK derlemesi ilk kez Windows makinede yapılacaktır.

---

## 4. Windows'ta Adım Adım Test ve Doğrulama Prosedürü

### Adım 1: Bağımlılıklar ve Statik Derleme Kontrolü
```bash
git pull
npm install
npm run build:signaling
npm run typecheck
npm run lint
npm run lint:rust
cargo test --manifest-path src-tauri/Cargo.toml
```
* **İlk bakılacak yer:** `npm run lint:rust` sırasında `#[cfg(target_os = "windows")]` bloklarında (`screen_capture.rs`, `video_encoder.rs`, `screen_audio_opus.rs`, `windows_audio_loopback.rs`) `windows-0.62.2` tip/COM/borrow uyuşmazlığı çıkarsa yalnızca ilgili Windows bloklarını `AGENTS.md` kurallarına uygun (`unwrap/expect/panic` yasak) düzelt.

### Adım 2: Canlı Uygulama Testleri (`npm run tauri dev`)
1. **Gerileme (Regression) Kontrolü:** `Klasik (Kararlı)` modda ekran paylaşımı + uygulama/sistem sesi açıp sorunsuz çalıştığını doğrula.
2. **Rust str0m Beta Başlatma:** `Rust str0m (60 FPS Beta)` → `1080p` / `60 FPS` / `Oyun (Akıcı)` seçip paylaşımı başlat:
   * Yayın kartında donanım kodlayıcı rozetini (`NVENC` / `AMF` / `QSV` veya fallback ise `SW`) kontrol et.
   * Görev Yöneticisi'nde uygulama RAM tüketimini gözlemle (hedef düşük ayak izi, IPC RGBA şişmesi olmamalı).
3. **0-RAM & Loopback Önizleme:** Karttaki **"Önizlemeyi Göster"** düğmesine basıp `127.0.0.1` loopback görüntüsünün açıldığını, tekrar basınca kapandığını doğrula.
4. **İzleyici Tarafı (Uçtan Uca P2P):** İkinci bir cihazdan/istemciden odaya bağlanıp:
   * H.264 görüntünün WebView `<video>` içinde takılmadan 60 FPS aktığını,
   * **Sistem Sesi** ve **Uygulama Sesi (PID)** modlarında Opus sesinin senkron geldiğini,
   * Paylaşılan pencere kapatıldığında `native-rtc:source-closed` olayının yayını temizce sonlandırdığını,
   * `Kısayol` veya alt çubuktaki `Durdur` düğmesiyle temiz kapanışı kontrol et.

### Bilinen Olası Windows Hata Noktaları (Hızlı Debug Rehberi)
* **Async MFT `MF_E_NOTACCEPTING` / `METransformNeedInput`:** `video_encoder.rs` içindeki `IMFMediaEventGenerator::GetEvent(MF_EVENT_FLAG_NO_WAIT)` döngüsü ve `MF_TRANSFORM_ASYNC_UNLOCK` özniteliği.
* **D3D11 NV12 VideoProcessor Renk/Stride:** `screen_capture.rs` içindeki `GpuNv12Converter` (`DXGI_FORMAT_NV12` çıktı yüzeyi + `IMFDXGIDeviceManager`).
* **WebView2 H.264 SDP Eşleşmesi:** `peer_session.rs` ve `native-rtc-viewer.manager.ts` içindeki H.264 profile/level-asymmetry-allowed SDP pazarlığı.
* **Win11 Sarı Çerçeve (`IsBorderRequired`):** Eski Windows 10 sürümlerinde `SetIsBorderRequired` hata dönerse best-effort yoksayılmalı (`screen_capture.rs`).

---

## 5. Windows'taki Yeni Sohbet İçin Hazır Başlangıç Komutu

Windows makinede yeni bir Antigravity sohbeti açtığında şunu yapıştır:

```text
AGENTS.md ve docs/WINDOWS_TEST_HANDOFF.md dosyalarını oku.
Windows ortamındayız. Sıfır Tarayıcı WebRTC (Faz 0-4: Ekran Alıcısı WebCodecs/fMP4 + Rust cpal/RNNoise/Opus Ses + Media Foundation H.264 Kamera + str0m SCTP DataChannel)
Windows derleme (npm run lint:rust) ve toplu canlı test/bug-fix aşamasına geçiyoruz.
Önce `npm run lint:rust` ve `cargo test --manifest-path src-tauri/Cargo.toml` çalıştırıp durumu raporla.
```

---

## 6. Güncelleme — Sıfır Tarayıcı WebRTC (Faz 0–4) Toplu Canlı Test Listesi

`Native Rust Motoru (Beta)` anahtarı (**Ayarlar → Ekosistem**) eklendi ve varsayılan olarak **kapalı** (kademeli geçiş korunuyor).

### Yeni Eklenen Modüller (Faz 0–4)
* **Rust:** `audio_playback.rs` (`cpal` + sürekli fazlı resampler + 140 ms gecikme tavanı + `MicAudio`/`ScreenAudio` VAD izolasyonu), `fmp4_muxer.rs`, `video_egress.rs` (`127.0.0.1` token korumalı binary WS), `mic_dsp.rs` (sürekli fazlı resampler + Biquad + `nnnoiseless` 2×480 i16 RNNoise + VAD), `mic_capture.rs` (`cpal` 960 örnek / 20 ms VoIP Opus), `camera_capture.rs` (Windows MF `IMFSourceReader` NV12 + D3D11 + `WindowsMftH264Encoder`), `peer_session.rs` & `runtime_loop.rs` (tek oturumda `"sesli-control"` + `"sesli-file"` SCTP DataChannel + `native-rtc:peer-health` RTT).
* **TypeScript:** `native-h264-video-player.service.ts` (WebCodecs GPU `<canvas>` + fMP4 MSE `<video>`), `native-video-surface.component.tsx`, `native-audio-engine.bridge.ts`, `native-audio-diagnostics.banner.tsx`, `native-camera-engine.bridge.ts`, `manage-native-camera.use-case.ts`, `native-datachannel.bridge.ts`, `native-str0m-mesh.manager.ts`, `adaptive-mesh-engine.manager.ts`.
* **Linux Doğrulama (Devir Anı):** `npm run typecheck` (0 hata), `npm run lint` (0 hata, 0 uyarı), `cargo clippy --all-targets -- -D warnings` (0 hata, 0 uyarı), **45 / 45 Rust testi geçti**.

### Windows'ta Toptan Canlı Test Adımları
1. **Derleme Kontrolü:** `npm run lint:rust` ve `cargo test --manifest-path src-tauri/Cargo.toml` ile özellikle `camera_capture.rs` (`windows_mf_cam`) ve `cpal` WASAPI derlemesini teyit et.
2. **Beta Anahtarını Aç:** İki istemcide de **Ayarlar → Ekosistem → `Native Rust Motoru (Beta)`** kutusunu işaretle ve aynı odaya gir.
3. **Ses Yönlendirme + Gecikme + Robotikleşme Kontrolü:**
   * **Ayarlar → Ses** altında **`Native Rust Ses Tanılayıcısı (cpal + Opus 960)`** kartına bak: doğru mikrofon/hoparlör adı ve `Hz`, `Tampon <= 140 ms`, `Drop: 0` görünmeli.
   * Konuşma sırasında 44.1 kHz / 48 kHz cihazlarda sesin doğal (robotikleşmeden) aktığını, konuşma halkasının yalnızca mikrofonda yandığını (ekran sesinde yanmadığını), canlı giriş/çıkış cihaz değişimini ve `Mute` / `Deafen` / `Enhanced (RNNoise)` geçişlerini test et.
4. **Sıfır-WebRTC Ekran İzleme & Önizleme:** Ekran paylaşımı aç, yayıncı ve izleyici tarafında görüntünün `WebCodecs` `<canvas>` üzerinden <10 ms gecikmeyle aktığını ve ekran çizim katmanının (`ScreenAnnotationCanvas`) hizalı çalıştığını doğrula.
5. **Native Rust H.264 Kamera:** Kamera seçiciden kamerayı aç (`Rust H.264` rozeti), hem kendi katılımcı kartında hem uzak katılımcıda akıcılığı ve kamera kapatıldığında ses/ekran oturumunun kopmadığını doğrula.
6. **SCTP DataChannel & Sıfır Tarayıcı WebRTC Kontrolü (Faz 4):**
   * Sohbet mesajı gönder/düzenle/sil, küçük ve >1 MB dosya aktarımı yap (backpressure kopmasız %100 tamamlansın), ekran üzerine çizim yap, profil adı/avatar ve Mute/Deafen durum senkronizasyonunu + katılımcı ping (`RTT ms`) göstergesini doğrula.
   * Beta açıkken WebView DevTools'da aktif `RTCPeerConnection` sayısının **0** olduğunu doğrula; Beta'yı kapatıp yeniden odaya girince klasik WebRTC/WebAudio modunun eksiksiz çalıştığını teyit et.

