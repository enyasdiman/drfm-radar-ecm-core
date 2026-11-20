# Proje Raporu 01: DRFM Çekirdeği, Radar/RF Kanalı ve ECM Sistem Tasarımı

## 1. Geliştirme Amacı ve Problem Tanımı
Modern darbe-Doppler ve darbe sıkıştırmalı (LFM/faz kodlu) radarlara karşı klasik gürültü karıştırması (noise jamming) yüksek güç gerektirir ve kolayca bastırılabilir. **DRFM (Digital Radio Frequency Memory)**, düşman radar darbesini yüksek hızlı ADC ile sayısallaştırıp faz bilgisini koruyarak (coherent) bellekte tutar; kontrollü gecikme, Doppler kayması veya darbe içi dilimleme uygulayıp yeniden yayınlayarak radarın eşleşik filtresinden (matched filter) tam işleme kazancıyla ($BT$ kazancı) geçer.

Bu repo, aşağıdaki 3 kritik mühendislik ihtiyacını tek bir doğrulanmış çekirdekte çözmek için geliştirilmiştir:
1. **MATLAB R2025b Sistem Tasarımı:** X-Band (10 GHz) atış kontrol radarı için tek darbe / darbe sıkıştırma / CPI SNR bütçesi, Self-Screening Jammer (SSJ) J/S oranı, burn-through menzili ve 1–12 bit ADC/DAC kuantalamasının ENOB/SFDR üzerindeki etkisinin analitik modellenmesi.
2. **Gerçekçi RF Kanal & Radar Alıcısı:** Kesirli gecikme (FFT faz rampası), iki yönlü Doppler, multipath, LO faz gürültüsü, I/Q dengesizliği, Eşleşik Filtre, Range-Doppler haritası ve 2D CA-CFAR / 1D OS-CFAR dedektörleri.
3. **Faz Tutarlı DRFM ECM Motoru:** Donanım döngü gecikmeli (`120 ns`) RGPO, VGPO, kinematik olarak kuplajlı RGPO+VGPO, Çoklu Sahte Hedef ve ISRJ (Interrupted Sampling Repeater Jamming).

## 2. Repo İçeriği ve Modül Mimarisi
- `matlab/system_design/rf_ew_system_design.m`: X-Band radar parametrelerini ve `system_config.json` dosyasını üretir.
- `matlab/drfm_models/drfm_quantization_sfdr.m`: 1, 2, 4, 8 ve 12-bit DRFM kuantalama spektrumlarını ve `drfm_quantization_ref.json` altın referansını üretir.
- `src/aegis_core/`: `waveforms.py` (LFM, Barker, Frank, PRI), `rf_channel.py`, `radar_rx.py` (Matched Filter, RD Map, CA/OS-CFAR), `types.py`.
- `src/aegis_drfm/`: `quantizer.py` (MATLAB ile bit-uyumlu kuantalayıcı) ve `ecm.py` (`DRFMCore`).
- `apps/web-ew-studio/`: Tarayıcı üzerinden anlık J/S, SNR, ADC bit derinliği ve ECM modu değiştirilebilen etkileşimli arayüz.

## 3. Sayısal Doğrulama Sonuçları
- **MATLAB ↔ Python Çapraz Doğrulama (`tests/test_drfm_core.py`):**
  - 1-bit DRFM: `SQNR = 7.23 dB`, `SFDR = 9.54 dBc` (3. harmonik `-9.54 dBc` teorik değerle birebir), `ENOB = 0.91`
  - 4-bit DRFM: `SQNR = 25.78 dB`, `SFDR = 34.23 dBc`, `ENOB = 3.99`
  - 8-bit DRFM: `SQNR = 49.72 dB`, `SFDR = 67.76 dBc`, `ENOB = 7.97`
  - 12-bit DRFM: `SQNR = 73.76 dB`, `SFDR = 91.00 dBc`, `ENOB = 11.96`
- **Fiziksel ECM Doğrulaması (12.000 km, -25.0 m/s gerçek hedef):**
  - RGPO (+700 m + 120 ns HW loop): Tespit edilen tepe `12.717 km, -25.2 m/s`
  - VGPO (+30 m/s): Tespit edilen tepe `12.019 km, +5.3 m/s`
  - Koordineli RGPO+VGPO (+550 m, +22 m/s): Tespit edilen tepe `12.567 km, -2.9 m/s`
