# ⚽ ScoutLine — Maç Analiz Merkezi

Türkiye ve dünya liglerinden günlük maçları istatistiksel olarak analiz eden, tamamen frontend tabanlı bir web uygulaması.

## 🔗 Canlı Site

> `https://KULLANICI_ADIN.github.io/scoutline`

---

## ✨ Özellikler

- 🇹🇷 Süper Lig, 🏴󠁧󠁢󠁥󠁮󠁧󠁿 Premier League, 🇪🇸 La Liga, 🇩🇪 Bundesliga, 🇮🇹 Serie A ve daha fazlası
- 📊 Her maç için istatistiksel skor tahmini ve kazanma olasılığı
- 🔴 Kırmızı kart risk analizi
- 🚑 Sakat ve eksik oyuncu bilgisi
- 🤖 Anthropic Claude ile derin AI analizi (API key gerektirir)
- 🌙 Tam karanlık tema
- 📱 Mobil uyumlu

---

## 🚀 GitHub Pages'e Yayınlama (Adım Adım)

### 1. Repo oluştur
```
GitHub'a gir → New Repository → İsim: scoutline → Public → Create
```

### 2. Dosyaları yükle
```
index.html dosyasını sürükle bırak veya "uploading an existing file" ile yükle
```

### 3. GitHub Pages'i aç
```
Settings → Pages → Source: Deploy from a branch → Branch: main → / (root) → Save
```

### 4. Birkaç dakika bekle, site hazır!
```
https://KULLANICI_ADIN.github.io/scoutline
```

---

## 🤖 AI Analizi Kurulumu

`index.html` dosyasını aç, en üstteki satırı bul:

```javascript
const ANTHROPIC_KEY = "YOUR_API_KEY_HERE";
```

[console.anthropic.com](https://console.anthropic.com) adresinden API key al ve buraya yaz.

> ⚠️ **Güvenlik Notu:** API key'i public bir repoya yükleme! Bunun yerine Cloudflare Workers veya Vercel kullan.

---

## 📅 Maç Verilerini Güncelleme

`index.html` içindeki `MATCHES` dizisini her gün güncelle:

```javascript
const MATCHES = [
  {
    id: 'tr1',
    league: 'tr',           // tr | epl | laliga | bundesliga | seriea | other
    leagueName: 'Süper Lig',
    time: '19:00',
    status: 'upcoming',     // upcoming | live | done
    home: {
      name: 'Galatasaray',
      form: ['W','W','D','W','W'],  // Son 5 maç
      rank: 1,
      goalsScored: 60,
      goalsConceded: 24
    },
    away: { ... },
    score: null,            // Bittiyse: '2 – 1'
    probHome: 52,           // Yüzde olarak
    probDraw: 26,
    probAway: 22,
    predictedScore: '2–1',
    expectedGoals: '2.8',
    redCardRisk: 'Orta',    // Düşük | Orta | Yüksek
    keyPlayers: {
      home: ['Oyuncu 1', 'Oyuncu 2'],
      away: ['Oyuncu 3']
    },
    missing: {
      home: ['Oyuncu — sakatlik'],
      away: []
    },
    events: [               // Maç bittiyse
      { type: 'goal', text: 'Mertens 45\'' },
      { type: 'red', text: 'X oyuncu 78\'' }
    ],
    analysis: 'Maç analizi metni...'
  }
];
```

---

## 🛠 Teknoloji

- Vanilla HTML + CSS + JavaScript (framework yok)
- Google Fonts (Barlow Condensed + DM Sans)
- Anthropic Claude API (opsiyonel)
- GitHub Pages (ücretsiz hosting)

---

## 📊 Olasılık Hesaplama Rehberi

| Durum | Ev %  | Beraberlik % | Deplasman % |
|-------|-------|--------------|-------------|
| Ev favorisi (güçlü) | 55-65 | 20-25 | 15-20 |
| Dengeli maç | 38-45 | 28-32 | 25-32 |
| Deplasman favorisi | 25-35 | 25-30 | 38-48 |

Flashscore, Sofascore veya Google'daki bahis oranlarını tersine çevirerek gerçek olasılık elde edebilirsin.

---

Made with ⚽ and Claude
