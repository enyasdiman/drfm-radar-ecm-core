# 01 — DRFM Radar & Electronic Countermeasures (ECM) Core

**X-Band Pulse-Doppler Radar, RF Channel Impairments, Coherent DRFM Repeater & MATLAB R2025b System Design**

Bu proje, modern Elektronik Harp (EW) sistemlerinin kalbi olan **DRFM (Digital Radio Frequency Memory)** mimarisini; radar menzil denklemi, RF donanım kusurları (LO faz gürültüsü, I/Q dengesizliği, multipath, ADC/DAC kuantalama spurları) ve faz tutarlı ECM teknikleriyle (**RGPO, VGPO, Koordineli RGPO+VGPO, Çoklu Sahte Hedef, ISRJ, Gürültü Karıştırma**) uçtan uca modeller.

## Görsel Çıktılar

### 1. MATLAB R2025b Radar Link Bütçesi & DRFM ADC/DAC SFDR Analizi
![MATLAB RF System Design](assets/rf_ew_system_design.png)
![MATLAB DRFM Quantization SFDR](assets/drfm_quantization_sfdr.png)

### 2. Range-Doppler Haritasında 6 DRFM ECM Tekniği & STFT Spektrogramı
![DRFM ECM Range-Doppler Gallery](assets/phase1_range_doppler_ecm_gallery.png)
![LFM vs ISRJ STFT](assets/phase1_stft_lfm_vs_isrj.png)

## Hızlı Başlangıç

```powershell
pip install -r requirements.txt
python -m unittest discover -s tests -v
python demo.py
# Canlı Web EW Studio arayüzü:
python apps/web-ew-studio/server.py
```

### MATLAB R2025b Sistem Tasarımı
```powershell
matlab -batch "addpath(genpath('matlab')); rf_ew_system_design(); drfm_quantization_sfdr();"
```

## Detaylı Mühendislik Raporu
Tüm matematiksel modeller, MATLAB ↔ Python çapraz doğrulama tabloları ve modül mimarisi için bkz: [docs/PROJECT_REPORT.md](docs/PROJECT_REPORT.md).
