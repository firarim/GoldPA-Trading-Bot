# Geliştirme Rehberi

## Ortam Kurulumu

### 1. Repository Klonla
```bash
git clone https://github.com/firarim/GoldPA-Trading-Bot.git
cd GoldPA-Trading-Bot
```

### 2. Virtual Environment Oluştur
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# veya
venv\Scripts\activate  # Windows
```

### 3. Bağımlılıkları Yükle
```bash
pip install -r requirements.txt
```

### 4. Pre-commit Hook Kur (İsteğe bağlı)
```bash
pip install pre-commit
pre-commit install
```

## Geliştirme Workflow

### Branch Stratejisi
- `main` - Production ready code
- `develop` - Development branch
- `feature/*` - Feature branches
- `fix/*` - Bug fix branches

### Feature Geliştirme

1. **Develop branch'ten feature branch oluştur**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/your-feature-name
   ```

2. **Kod yazıp testleri ekle**
   ```bash
   # Değişiklikler yap
   # Tests ekle: tests/test_your_feature.py
   ```

3. **Testleri çalıştır**
   ```bash
   pytest tests/ -v --cov
   ```

4. **Kodu formatla**
   ```bash
   black ea/ tests/ scripts/
   flake8 tests/ scripts/
   ```

5. **Commit ve Push**
   ```bash
   git add .
   git commit -m "feat: Add new feature description"
   git push origin feature/your-feature-name
   ```

6. **Pull Request Aç**
   - GitHub'da PR açıp template doldir
   - Detaylı açıklama yaz
   - Backtesting sonuçları ekle

## MQL5 Kod Yazma Standards

### Header
```mql5
//+------------------------------------------------------------------+
//| EA_Name - Description                                           |
//+------------------------------------------------------------------+
#property copyright "Author Name"
#property version   "1.00"
#property strict
```

### Naming Conventions
- **Functions:** camelCase
  ```mql5
  bool LoadIndicators();  // ✅ Doğru
  bool load_indicators(); // ❌ Yanlış
  ```

- **Variables:** camelCase
  ```mql5
  double slDistance;      // ✅ Doğru
  double sl_distance;     // ❌ Yanlış
  ```

- **Constants:** UPPER_SNAKE_CASE
  ```mql5
  #define MAX_POSITIONS 1      // ✅ Doğru
  const int maxPositions = 1;  // ❌ Yanlış
  ```

### Kod Yapısı
```mql5
// 1. Includes
#include <Trade\Trade.mqh>
#include "includes\common.mqh"

// 2. Properties
#property copyright "..."
#property version   "..."

// 3. Input Parameters
input int TF_H1_Trend_EMA = 50;

// 4. Global Objects
CTrade trade;

// 5. Global Variables
int hEMA = INVALID_HANDLE;

// 6. Functions
int OnInit() { ... }
void OnTick() { ... }
```

### Error Handling
```mql5
// ✅ Doğru
if(hEMA == INVALID_HANDLE) {
  Print("ERROR: Failed to create EMA handle");
  return INIT_FAILED;
}

// ❌ Yanlış
if(hEMA == INVALID_HANDLE) return INIT_FAILED;  // Açıklama yok
```

## Python Test Yazma

### Test Strukturu
```python
import pytest
from backtest import BacktestEngine

class TestBacktestEngine:
    """Backtest engine testleri"""
    
    @pytest.fixture
    def engine(self):
        """Engine fixture"""
        return BacktestEngine(
            symbol="XAUUSD",
            timeframe="M5"
        )
    
    def test_initialization(self, engine):
        """Engine başlatılması test edilir"""
        assert engine.symbol == "XAUUSD"
        assert engine.timeframe == "M5"
    
    def test_entry_signal_long(self, engine):
        """LONG sinyali test edilir"""
        # Arrange
        data = prepare_test_data()
        
        # Act
        signal = engine.check_signal(data)
        
        # Assert
        assert signal == "LONG"
```

### Test Çalıştırma
```bash
# Tüm testleri çalıştır
pytest tests/ -v

# Coverage ile
pytest tests/ --cov=tests/ --cov-report=html

# Spesifik test
pytest tests/test_backtest.py::TestBacktestEngine::test_initialization -v
```

## Backtesting

### MT5 History Verisi İndirme
```bash
python scripts/download_history.py \
  --symbol XAUUSD \
  --timeframe M5 \
  --months 6 \
  --account_number YOUR_ACCOUNT
```

### Backtest Çalıştırma
```bash
python tests/backtest.py \
  --symbol XAUUSD \
  --start-date 2025-12-10 \
  --end-date 2026-06-10 \
  --risk-percent 0.8
```

### Backtest Sonucu
Sonuçlar `results/backtest_reports/` dizinine kaydedilir:
- `backtest_YYYYMMDD_HHMMSS.json` - Ham veriler
- `backtest_YYYYMMDD_HHMMSS.html` - Grafik rapor

## Code Review Checklist

PR açarken kontrol et:

### MQL5 Kodu
- [ ] Kod MQL5 strict mode'da derleniyor
- [ ] Indicator handle'ları check ediliyor
- [ ] Array işlemleri güvenli
- [ ] Memory leak yok
- [ ] Error handling var
- [ ] Yorum ve dokümantasyon yeterli

### Python Kodu
- [ ] PEP 8 standardına uygun
- [ ] Type hints var
- [ ] Docstring var
- [ ] Test coverage %80+
- [ ] Exception handling var

### Strategi
- [ ] Risk yönetimi doğru
- [ ] SL ve TP hesapları kontrol edildi
- [ ] Win rate %70+ sağlıyor mu?
- [ ] Risk/Reward 1:2+ sağlıyor mu?
- [ ] Backtest raporunda anomali yok

## Sık Sorunlar ve Çözümleri

### Problem: Indicator handle INVALID_HANDLE
**Çözüm:**
```mql5
// OnInit() başında yeterli wait time var mı?
Sleep(100);
hEMA = iMA(_Symbol, PERIOD_H1, 50, 0, MODE_EMA, PRICE_CLOSE);
```

### Problem: Backtest verisi yok
**Çözüm:**
```bash
# MT5'de terminal tuşu (Ctrl+T) aç
# Marketwatch'e XAUUSD ekle
# Sağ tık -> Türkçe: Canlı Veriler / English: Live Quotes
# Tarihsel veri yüklenecek
```

### Problem: Tests başarısız
**Çözüm:**
```bash
# Detaylı çıktı ile çalıştır
pytest tests/ -vv -s

# Spesifik test debug et
pytest tests/test_backtest.py -vv -s --tb=long
```

## Kaynaklar

- [MQL5 Dokümantasyon](https://www.mql5.com/en/docs)
- [MetaTrader 5 API](https://www.mql5.com/en/docs/integration/python_metatrader5)
- [Pytest Rehberi](https://docs.pytest.org/)
- [PEP 8 Style Guide](https://pep8.org/)

---
**Son güncelleme:** 2026-06-10
