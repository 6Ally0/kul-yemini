# Kül Yemini: Kırık Mühür

Tarayıcıda oynanan 2D aksiyon roguelite. Kurulum yok, bağlantıyı aç ve oyna.

### ▶ [Oyunu aç](https://6ally0.github.io/kul-yemini/)

[![Açılış ekranı](kapak.jpg)](https://6ally0.github.io/kul-yemini/)

## Nasıl açılır

- **Bağlantıdan:** https://6ally0.github.io/kul-yemini/ adresi oyunu doğrudan tarayıcıda açar.
- **Bilgisayardan:** *Code → Download ZIP* ile indir, klasöre çıkar, `index.html` dosyasına çift tıkla.

Chrome ve Edge ile denendi. Klavye ve fare ya da gamepad gerekir, telefonda oynanmaz.

## Kontroller

| Tuş | İş |
|---|---|
| W A S D | Hareket |
| Sol tık | Üç vuruşlu kombo |
| Boşluk | Atılma, kısa süre hasar almazsın |
| Q, E, R | Yetenekler (imleci üstünde tutunca açıklaması çıkar) |
| 1 | Can iksiri |
| E | Konuş, al, kapıdan geç |
| I / Esc / M | Eşyalar ve rünler / Duraklat / Ses |

## Oyunda neler var

- **Beş kahraman:** Şövalye, Korucu, Barbar, Suikastçı ve Büyücü. Her birinin silahı, kombosu ve üç yeteneği farklı.
- **Üç bölge:** Zümrüt Orman, Fısıldayan Mağara, Kemik Kalesi. Bölge başına sekiz oda ve üç aşamalı bir efendi.
- **Her koşu başka:** Oda yolu, ödüller ve düşmanlar her seferinde değişir. Kapının üstündeki simge bir sonraki ödülü gösterir.
- **33 düşman türü:** Her birinin animasyonu, sesi ve saldırısı ayrı.
- **Rün sistemi:** 6 rün, bunların birleşiminden doğan 15 rün sözü ve 10 usta rünü.
- **Kırık Geçit:** Koşunun iki yerinde oyun yandan görünümlü platform bölümüne döner.
- **Köy:** Ölünce kaybolmayan Kül ile kalıcı güçlenir, yeni kahramanlar açarsın.

| | |
|---|---|
| ![Zümrüt Orman](ekran-orman.jpg) | ![Fısıldayan Mağara](ekran-magara.jpg) |
| ![Kemik Kalesi](ekran-kale.jpg) | ![Kırık Geçit](ekran-gecit.jpg) |

## Teknik

TypeScript ve HTML5 Canvas 2D ile yazıldı; oyun motoru ya da hazır oyun kütüphanesi kullanılmadı. Zemin, ışık haritası ve gölgeler oyun açılırken kodla çizilir. Oyun kaydı tarayıcıda tutulur, hiçbir yere veri gönderilmez.

Bu depo oyunun derlenmiş, oynanabilir hâlidir: `oyun.js` oyunun kendisi, `veri-*.js` görseller ve ses efektleri, `muzik-*.ogg` müzikler.

## Kaynaklar

Görsellerin ve seslerin yapımcıları ile lisansları [CREDITS.md](CREDITS.md) dosyasında. Bu dosyalar kendi yapımcılarına aittir; oyundan ayrı olarak kullanılamaz ya da dağıtılamaz.
