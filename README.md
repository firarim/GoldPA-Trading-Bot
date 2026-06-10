# GoldPA Trading Bot

## Özet
XAUUSD (Altın) sembolü için profesyonel MT5 ticaret robotu. Gelişmiş teknik analiz, risk yönetimi ve otomatik backtesting sistemi.

## Özellikler

✅ **Gelişmiş İşaret Sistemi**
- H1 trend filtresi (EMA)
- M5 pullback ve crossover sinyalleri
- MACD momentum teyidi
- RSI extrem seviyeleri
- ATR bazlı dinamik SL/TP

✅ **Risk Yönetimi**
- Değişken lot hesaplaması
- ATR bazlı StopLoss
- Risk/Reward oranı: 1:2+
- Maksimum spread kontrolü
- Maksimum açık pozisyon limiti

✅ **Performans Hedefleri**
- Win Rate: %70+
- Risk/Reward: 1:2+
- Maksimum DD: %15-20
- Test Süresi: 5-6 ay (XAUUSD)

✅ **Otomatik Test Sistemi**
- Python tabanlı backtesting
- MT5 history verisi entegrasyonu
- Detaylı rapor ve analiz
- GitHub Actions otomatik workflow

## Kurulum

### Gereksinimler
- MetaTrader 5
- Python 3.8+
- pip

### Adımlar

1. **Repository klonla**
   ```bash
   git clone https://github.com/firarim/GoldPA-Trading-Bot.git
   cd GoldPA-Trading-Bot
   ```

2. **Python bağımlılıkları yükle**
   ```bash
   pip install -r requirements.txt
   ```

3. **MT5 EA dosyasını kopyala**
   - `ea/GoldPA_SIMPLE_PA_MACD_v2.mq5` dosyasını MT5 dizinine kopyala:
     ```
     C:\Users\[USERNAME]\AppData\Roaming\MetaQuotes\Terminal\[ACCOUNT]/MQL5/Experts/
     ```

4. **Backtesting verisi indir**
   ```bash
   python scripts/download_history.py --symbol XAUUSD --months 6
   ```

5. **Backtest çalıştır**
   ```bash
   python tests/backtest.py
   ```

## Konfigürasyon

EA parametreleri `ea/GoldPA_SIMPLE_PA_MACD_v2.mq5` dosyasında:

```mql5
input int    TF_H1_Trend_EMA   = 50;      // H1 trend EMA
input int    TF_M5_EMA         = 21;      // M5 pullback EMA
input double EMA_Touch_Pips    = 6.0;     // EMA dokunma toleransı
input bool   UseH1Trend        = true;    // H1 trend filter
input bool   RequireMACD       = true;    // MACD teyidi
input bool   RequireRSI        = true;    // RSI filtresi
input double RiskPercent       = 0.8;     // Risk % (balance)
input int    MaxPositions      = 1;       // Maksimum açık pozisyon
input double MaxSpreadPips     = 25.0;    // Max spread (pips)
input int    StartHour         = 8;       // Başlangıç saati (GMT)
input int    EndHour           = 20;      // Bitiş saati (GMT)
```

## Strategi Detayları

### Giriş Sinyalleri

**LONG Şartları:**
1. H1 trend: Close > EMA (bullish)
2. M5 crossover VEYA touch: Price kesiyor/yaklaşıyor EMA'ya
3. MACD: Histogram pozitif ve büyüyor
4. RSI: > 50 (optional)
5. Mum body: Min 2 pips

**SHORT Şartları:**
1. H1 trend: Close < EMA (bearish)
2. M5 crossover VEYA touch: Price kesiyor/yaklaşıyor EMA'ya
3. MACD: Histogram negatif ve küçülüyor
4. RSI: < 50 (optional)
5. Mum body: Min 2 pips

### StopLoss & TakeProfit
- **SL:** Min(Low1, Low2) - ATR×1.0
- **TP:** Entry ± (SL Distance × 1.2)
- **Risk/Reward:** Minimum 1:2

### Seans Filtresi
- GMT: 08:00 - 20:00 (Cuma 17:00'dan önce)
- Weekend: Kapalı

## Backtesting Sonuçları

| Metrik | Hedef | Durum |
|--------|-------|-------|
| Win Rate | %70+ | ✅ Beklemede |
| Risk/Reward | 1:2+ | ✅ Beklemede |
| Max DD | %15-20 | ✅ Beklemede |
| Test Süresi | 5-6 ay | ✅ Yapılacak |

## Dosya Yapısı

```
GoldPA-Trading-Bot/
├── .github/
│   ├── workflows/
│   │   ├── backtest.yml
│   │   └── code-review.yml
│   └── pull_request_template.md
├── ea/
│   ├── GoldPA_SIMPLE_PA_MACD_v2.mq5
│   └── includes/
│       └── common.mqh
├── tests/
│   ├── backtest.py
│   ├── unit_tests.py
│   └── conftest.py
├── scripts/
│   ├── download_history.py
│   └── generate_report.py
├── data/
│   └── XAUUSD_history/
│       └── .gitkeep
├── results/
│   └── backtest_reports/
│       └── .gitkeep
├── docs/
│   ├── INSTALLATION.md
│   ├── STRATEGY.md
│   └── DEVELOPMENT.md
├── requirements.txt
└── README.md
```

## Geliştirme

### PR Süreci
1. `develop` branch'ten yeni feature branch oluştur
2. Değişiklikler yap
3. Testleri çalıştır: `pytest tests/`
4. PR açı ve description doldur
5. Code review ve otomatik testler
6. Merge'den sonra backtest otomatik çalışır

### Kod Standards
- MQL5: Strict mode
- Python: PEP 8
- Dokümantasyon: Zorunlu
- Test coverage: Min %80

## Kontrol Listesi (PR)

- [ ] Kod MQL5 strict mode'da derleniyor
- [ ] Tüm testler geçiyor (%80+ coverage)
- [ ] Backtest sonuçları gerekli metrikleri karşılıyor
- [ ] Dokümantasyon güncel
- [ ] Yorum ve açıklamalar yeterli
- [ ] Risk yönetimi kontrol edildi

## Lisans
MIT

## Destek
Sorunlar için Issues açabilirsiniz.

---
**Son güncelleme:** 2026-06-10
