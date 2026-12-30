# Kül Yemini: Kırık Mühür

Tarayıcıda oynanan 2D aksiyon roguelite. Kurulum yok, bağlantıyı aç ve oyna.

| ▶ [Oyunu aç](https://6ally0.github.io/kul-yemini/) | ▶ [Final boss demosunu aç](https://6ally0.github.io/kul-yemini/demo.html) |
|---|---|
| [![Açılış ekranı](ekran/kapak.jpg)](https://6ally0.github.io/kul-yemini/) | [![Malakor dövüşü](ekran/demo.jpg)](https://6ally0.github.io/kul-yemini/demo.html) |
| Tam oyun, köyden başlar. | Uzun yolu atlar: seviyesi, eşyaları ve rünleri hazır Şövalye ile doğrudan son efendi Malakor'un karşısına çıkarsın. Yaklaşık iki dakika sürer. |

## Proje hakkında

Vadiyi ayakta tutan mühür kırılmış, onu koruması gereken komutan Malakor kırıkları kendine taç yapmıştır. Oyuncu beş kahramandan biriyle yola çıkar ve üç bölgeden geçip Malakor'a ulaşmaya çalışır. Ölünce yolculuk baştan başlar, ama köyde yapılan geliştirmeler kalır. Bir tam koşu yaklaşık yarım saat sürecek şekilde tasarlandı.

Oyun motoru ya da hazır oyun kütüphanesi kullanılmadı. Çizim, çarpışma, düşman davranışı, ışık, ses ve arayüz doğrudan tarayıcının kendi özellikleriyle kodlandı.

## Nasıl açılır

- **Bağlantıdan:** https://6ally0.github.io/kul-yemini/ adresi oyunu, https://6ally0.github.io/kul-yemini/demo.html adresi demoyu doğrudan tarayıcıda açar.
- **Bilgisayardan:** *Code → Download ZIP* ile indir, klasöre çıkar, `index.html` (tam oyun) ya da `demo.html` (demo) dosyasına çift tıkla.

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
- **İkinci silahlar:** Bir efendiyi yendiğin kahramanın ikinci silahı açılır. Köydeki askıdan seçilir ve dövüş biçimini değiştirir: Şövalye'nin Yemin Çekici kombonun üçüncü vuruşunda yeri sarsar.
- **Üç bölge:** Zümrüt Orman, Fısıldayan Mağara, Kemik Kalesi. Bölge başına sekiz oda ve üç aşamalı bir efendi.
- **Her koşu başka:** Oda yolu, ödüller ve düşmanlar her seferinde değişir. Kapının üstündeki simge bir sonraki ödülü gösterir.
- **33 düşman türü:** Her birinin animasyonu, sesi ve saldırısı ayrı. Mağaradan itibaren seçkin düşmanlar Zırhlı, Hızlı, Patlayan ya da Can Emen olur.
- **Arena nesneleri:** Kor varili patlayıp çevresini yakar, ayaz kristali dondurur, küp bir düşman mermisini keser.
- **Gizli Mahzen:** Her bölgede çatlak bir duvar saklıdır. Yıkınca bir hazine ve Lanetli Sandık çıkar; sandığın ödülü büyüktür, laneti üç dövüş sürer.
- **Rün sistemi:** 6 rün, bunların birleşiminden doğan 15 rün sözü ve 10 usta rünü.
- **Karanlık Pazarlık:** Kadim Sunak'ta koşu bitene kadar süren bir güç alır, karşılığında bir bedel ödersin.
- **Dükkân örsü:** Rünü yükseltir, eritir ya da eşyana yeni bir yuva açar. Her dükkânda tek iş görür.
- **Kırık Geçit:** Koşunun iki yerinde oyun yandan görünümlü platform bölümüne döner.
- **Köy:** Ölünce kaybolmayan Kül ile kalıcı güçlenir, yeni kahramanlar açarsın.
- **Yemin I–V:** İlk zaferden sonra beş zorluk basamağı sırayla açılır. Düşmanlar güçlenir, kazandığın Kül artar.

| | |
|---|---|
| ![Zümrüt Orman](ekran/orman.jpg) | ![Fısıldayan Mağara](ekran/magara.jpg) |
| ![Kemik Kalesi](ekran/kale.jpg) | ![Kırık Geçit](ekran/gecit.jpg) |

## Kullanılan teknolojiler

| Teknoloji | Ne için |
|---|---|
| TypeScript | Oyunun bütün kodu: 75 dosya, yaklaşık 34 bin satır |
| HTML5 Canvas 2D | Karakterler, harita, ışık, efektler ve arayüz |
| Web Audio API | Ses efektleri |
| Gamepad API | Oyun kolu desteği |
| localStorage | Oyun kaydı; tarayıcıda durur, hiçbir yere gönderilmez |
| Vite | Geliştirme sunucusu ve derleme |
| GitHub Pages | Oyunun yayınlandığı yer |

## Depodaki dosyalar

Bu depo oyunun derlenmiş, oynanabilir hâlidir.

| Dosya | İçinde ne var |
|---|---|
| `index.html` | Tam oyunun açıldığı sayfa ve yükleme ekranı |
| `demo.html` | Final boss demosunun açıldığı sayfa |
| `oyun/` | Derlenmiş oyun kodu (`oyun.js`), görseller ve ses efektleri (`veri-*.js`), müzikler (`muzik/`) |
| `ekran/` | Bu sayfadaki ekran görüntüleri |
| `README.md` | Bu tanıtım yazısı |
| `CREDITS.md` | Görsel ve seslerin yapımcıları ile lisansları |

## Kaynaklar

Görsellerin ve seslerin yapımcıları ile lisansları [CREDITS.md](CREDITS.md) dosyasında. Bu dosyalar kendi yapımcılarına aittir; oyundan ayrı olarak kullanılamaz ya da dağıtılamaz.
