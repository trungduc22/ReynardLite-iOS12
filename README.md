# ReynardLite-iOS12

Fork độc lập **tự biên dịch từ mã nguồn C++ / Swift** trên nền iOS 12 của [MCPEngu/reynard-browser-ios12](https://github.com/MCPEngu/reynard-browser-ios12) (`FIREFOX_161_0_RELEASE`), cherry-pick các bản vá hiệu năng lõi từ [minh-ton/reynard-browser](https://github.com/minh-ton/reynard-browser) và [q621312/reynard-browser-optimized](https://github.com/q621312/reynard-browser-optimized), tối ưu sâu cho thiết bị **iOS 12 1 GB RAM**.

> Cần bản cài ngay trong 2 phút từ `.deb` prebuilt? Xem repo chị em: [trungduc22/ReynardSlim-iOS12](https://github.com/trungduc22/ReynardSlim-iOS12).

## Những gì được tối ưu sâu từ mã nguồn
1. **JIT ít khựng hơn (`minh-ton 50af252`):** Bỏ `vm_protect` & flush icache dư thừa mỗi lần SpiderMonkey JIT ghi code trong `ProcessExecutableMemory.cpp`, `Assembler-arm64.cpp`, `MacroAssembler-arm64.cpp`.
2. **Audio Mixing (`q621312 6a2d77b`):** Bật `AVAudioSessionCategoryOptionMixWithOthers` trong `cubeb_audiounit_ios.mm` để web trên Reynard không ngắt nhạc BackThread đang stream.
3. **Biên dịch `XUL` rút gọn (`tools/development/build-gecko.sh`):** `--enable-optimize="-Os"`, `--enable-lto=thin`, `--disable-webrtc`, `--disable-accessibility`, `--disable-webspeech`, `--disable-jxl`, `--disable-parental-controls`.
4. **FFmpeg rút gọn (`tools/development/build-ffmpeg.sh`):** Chỉ biên dịch decoder/parser âm thanh dự phòng (để VideoToolbox xử lý H.264 phần cứng).
5. **Single-Active-Tab & 60 Hz Typing (`TabManager.swift`, `AddGecko.sh`):** Chuyển tab là giải phóng tab nền ngay (`keepingAtMost: 0` trên máy `<= 1024 MB` RAM), `content.notify.interval = 16666`, nới SpiderMonkey GC tránh khựng khi gõ Gemini/ChatGPT, trừ khử ~20 MB rác desktop trong `GeckoView.framework` (`pdfjs`, `devtools`, `remote`, `hyphenation`, `translations`, `dictionaries`).
6. **Sửa lỗi upstream (`minh-ton`):** Sửa bàn phím bên thứ 3 trên iOS < 15 (`29d8131`), fix fullscreen video trắng (`4daa64b`), fix `navigator.platform` & worker Desktop mode (`f969fdd`).
7. **Đóng gói chuẩn iOS 12 (`tools/release/create-deb.sh`):** `com.trungduc22.reynardlite`, `-Zxz` (không dùng `zstd`), `Conflicts/Replaces: com.mcpengu1.reynard, com.trungduc22.reynard.ultralite, moe.bemly.reynard`.

## CI & Cài qua RepoDrop
Workflow 2 tầng tại `.github/workflows/build-ios12-lite.yml`:
1. `validate-patches` (`ubuntu-latest`): kiểm tra cú pháp script & áp thử 100% patch lên `FIREFOX_161_0_RELEASE`.
2. `build-ios12-lite` (`macos-26`): compile Gecko + Xcode + đóng gói `.deb` + kiểm tra Mach-O `minos=12.0.0` (lần đầu build Gecko từ đầu mất ~1–2 giờ, các lần sau có `gecko-dist` & `sccache`).

Khi đã gắn tag `v*` và có Release:
```powershell
repodrop source add github trungduc22/ReynardLite-iOS12 --prefer deb
repodrop sync
```
