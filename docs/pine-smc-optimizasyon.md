# Pine Script SMC Revizyonu (Hız + Erken Sinyal)

Aşağıdaki revizyon, paylaştığınız LuxAlgo SMC kodunu **doğrudan uygulanabilir** hale getirmek için hazırlanmıştır.

> Önemli: Pine sürümü belirtilmediğinde script v1 gibi yorumlanabilir. Bu nedenle scriptin en üstüne mutlaka sürüm satırını ekleyin.

```pine
//@version=5
indicator('Smart Money Concepts [LuxAlgo] - Fast/Early', 'LuxAlgo - SMC Fast/Early', overlay = true, max_labels_count = 500, max_lines_count = 500, max_boxes_count = 500)
```

---

## 1) Zorunlu düzeltme: Pine sürüm satırı

Scriptinizin ilk satırlarında bu olmalı:

```pine
//@version=5
```

Bu olmadan yeni dil özellikleri (UDT, array davranışları vb.) beklenmedik şekilde derlenebilir.

---

## 2) Performans iyileştirmesi (Order Block araması)

`storeOrdeBlock()` fonksiyonunda kullanılan `slice + max/min + indexof` deseni büyük geçmişte pahalıdır.

### Ekleyin: tek geçişli arama

```pine
findExtremeIndex(int leftIndex, int rightIndex, bool isBearish) =>
    int li = math.max(0, leftIndex)
    int ri = math.max(li, rightIndex)

    int bestIndex = li
    float bestVal = isBearish ? parsedHighs.get(li) : parsedLows.get(li)

    for i = li + 1 to ri
        float v = isBearish ? parsedHighs.get(i) : parsedLows.get(i)
        if (isBearish and v > bestVal) or (not isBearish and v < bestVal)
            bestVal := v
            bestIndex := i

    bestIndex
```

### Değiştirin: `storeOrdeBlock` → `storeOrderBlock`

```pine
storeOrderBlock(pivot p_ivot, bool internal = false, int bias) =>
    if (not internal and showSwingOrderBlocksInput) or (internal and showInternalOrderBlocksInput)
        int parsedIndex = findExtremeIndex(p_ivot.barIndex, bar_index, bias == BEARISH)

        orderBlock o_rderBlock = orderBlock.new(
             parsedHighs.get(parsedIndex),
             parsedLows.get(parsedIndex),
             times.get(parsedIndex),
             bias)

        array<orderBlock> orderBlocks = internal ? internalOrderBlocks : swingOrderBlocks
        if orderBlocks.size() >= 100
            orderBlocks.pop()
        orderBlocks.unshift(o_rderBlock)
```

Ve çağrıları güncelleyin:

```pine
storeOrderBlock(p_ivot, internal, BULLISH)
storeOrderBlock(p_ivot, internal, BEARISH)
```

---

## 3) Erken sinyal (Close/Wick + ATR offset)

`displayStructure()` için yeni input’lar:

```pine
breakSourceInput    = input.string('Close', 'Break Source', options = ['Close', 'Wick'], group = SMART_GROUP)
earlyAtrFactorInput = input.float(0.05, 'Early Break ATR Offset', minval = 0.0, step = 0.01, group = SMART_GROUP)
```

`displayStructure()` içinde kırılım koşulları:

```pine
float earlyOffset = atrMeasure * earlyAtrFactorInput

bool bullishBreak = breakSourceInput == 'Wick'
     ? high > (p_ivot.currentLevel - earlyOffset)
     : close > (p_ivot.currentLevel - earlyOffset)

if bullishBreak and not p_ivot.crossed and extraCondition
    ...

p_ivot          := internal ? internalLow : swingLow
extraCondition  := internal ? internalLow.currentLevel != swingLow.currentLevel and bearishBar : true

bool bearishBreak = breakSourceInput == 'Wick'
     ? low < (p_ivot.currentLevel + earlyOffset)
     : close < (p_ivot.currentLevel + earlyOffset)

if bearishBreak and not p_ivot.crossed and extraCondition
    ...
```

> Not: Bu ayar sinyali erkene çeker; gürültüyü azaltmak için `Confluence Filter = true` önerilir.

---

## 4) Internal yapı penceresini input yapın

Mevcut sabit çağrı:

```pine
getCurrentStructure(5, false, true)
```

Yerine:

```pine
internalLengthInput = input.int(3, 'Internal Swing Length', minval = 2, maxval = 10, group = INTERNAL_GROUP)
...
getCurrentStructure(internalLengthInput, false, true)
```

---

## 5) Volatilite ölçümünü hafifletin

Mevcut hesapta uzun kümülatif yapı var. Daha dengeli alternatif:

```pine
atrLengthInput = input.int(100, 'ATR Length', minval = 10, group = BLOCKS_GROUP)

atrMeasure = ta.atr(atrLengthInput)
rangeMeasure = ta.rma(ta.tr, atrLengthInput)
volatilityMeasure = orderBlockFilterInput == ATR ? atrMeasure : rangeMeasure
```

---

## 6) Dizi cache boyutu sınırı

Uzun grafikte diziler sınırsız büyümesin:

```pine
maxCacheInput = input.int(5000, 'Max Cache Bars', minval = 1000, step = 500, group = SMART_GROUP)

trimFloatArray(array<float> a, int maxSize) =>
    while a.size() > maxSize
        a.shift()

trimIntArray(array<int> a, int maxSize) =>
    while a.size() > maxSize
        a.shift()
```

Push sonrasında:

```pine
parsedHighs.push(parsedHigh)
parsedLows.push(parsedLow)
highs.push(high)
lows.push(low)
times.push(time)

trimFloatArray(parsedHighs, maxCacheInput)
trimFloatArray(parsedLows, maxCacheInput)
trimFloatArray(highs, maxCacheInput)
trimFloatArray(lows, maxCacheInput)
trimIntArray(times, maxCacheInput)
```

---

## Önerilen başlangıç preset’i

- `Break Source = Wick`
- `Early Break ATR Offset = 0.03 ~ 0.06`
- `Internal Swing Length = 3`
- `Confluence Filter = true`
- `ATR Length = 100`
- `Order Block Filter = ATR`

Bu kombinasyon, çoğu enstrümanda varsayılan sürüme göre daha erken BOS/CHoCH üretirken performansı da iyileştirir.
