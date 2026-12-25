<div align="center">

# 🛒 RetailOps Vue — Perakende Mağaza Operasyon Paneli

**Barkod/ürün sorgulama, anlık fiyat güncelleme ve toplu raf etiketi baskı kuyruğu yönetimi için geliştirilen modern Frontend uygulaması.**

![Vue.js](https://img.shields.io/badge/Vue.js-3.x-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Axios](https://img.shields.io/badge/Axios-HTTP%20Client-5A29E4?style=for-the-badge&logo=axios&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-Build%20Tool-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Status](https://img.shields.io/badge/Durum-Geli%C5%9Ftiriliyor-orange?style=for-the-badge)

</div>

---

## 🎯 Proje Hakkında

**RetailOps Vue**, gerçek dünya mağaza içi ERP operasyonlarını simüle etmek amacıyla, hiçbir yapay zeka kod tamamlama desteği kullanılmadan sıfırdan geliştirilen bir uygulamadır.

Temel odak noktası; karmaşık sunucu verilerini temiz bir servis ve çevirmen (**Adapter**) katmanından geçirerek kullanıcı dostu, hataya dayanıklı ve bakımı kolay bir arayüz kurmaktır.

> 📸 _Uygulama arayüzü tamamlandığında ekran görüntüleri ve GIF'ler buraya eklenecektir._

---

## ✨ Planlanan Özellikler ve İlerleme Durumu

### 1. Aşama — Veri Okuma ve Filtreleme

- [x] Sunucudan ürün listesini asenkron olarak çekme (`GET`)
- [x] Yükleniyor (Loading), Hata (Error) ve Boş veri ekranı yönetimi
- [x] Dinamik parametreler ile ürün adı / barkod arama
- [x] Sayfa açılışında otomatik veri yükleme (`onMounted`) ve sayfalama (`limit` / `skip`)
- [ ] Karmaşık ERP alan adlarını temiz veri modeline dönüştürme

### 2. Aşama — Sunucuya Veri Yazma ve Doğrulama

- [ ] Yeni ürün ve stok ekleme formu (`POST`)
- [ ] Anlık fiyat güncelleme ve form doğrulama (`PUT`)
- [ ] Çift tıklama koruması ve HTTP durum kodlarına (`400`, `404`, `500`) özel bildirimler
- [ ] Onay mekanizmalı kayıt silme (`DELETE`)

### 3. Aşama — Temiz Mimari

- [ ] `axios.create` ile merkezi HTTP istemcisi
- [ ] API katmanının `services/` klasörüne ayrılması
- [ ] Arayüzü API değişikliklerinden koruyan Adapter (Çevirmen) katmanı
- [ ] Tekrar kullanılabilir Vue bileşenleri (`components/`)

### 4. Aşama — Perakende Operasyon Provası

- [ ] Hızlı ürün seçimi ve etiket adedi belirleme
- [ ] `localStorage` destekli Raf Etiketi Baskı Sepeti
- [ ] Tek istek ile toplu baskı kuyruğu gönderimi (`Batch POST`)

---

## 🏗️ Hedeflenen Klasör Mimarisi

```text
src/
├── api/            # Merkezi Axios ayarları (baseURL, timeout, interceptors)
├── adapters/       # Ham API/ERP verisini standart modele çeviren fonksiyonlar
├── services/       # Tüm HTTP isteklerinin (GET, POST, PUT, DELETE) bulunduğu katman
├── components/     # Tekrar kullanılabilir arayüz parçaları (Kartlar, Formlar, Sepet)
└── App.vue         # Ana uygulama kabuğu
```

---

## 🚀 Kurulum ve Çalıştırma

Projeyi yerel ortamınızda çalıştırmak için:

```bash
# 1. Repoyu klonlayın
git clone [https://github.com/Orn4te/retail-ops-vue.git](https://github.com/Orn4te/retail-ops-vue.git)

# 2. Proje klasörüne girin
cd retail-ops-vue

# 3. Bağımlılıkları yükleyin
npm install

# 4. Geliştirme sunucusunu başlatın
npm run dev
```

---

## 📝 Geliştirme Notları

- Test API olarak [DummyJSON](https://dummyjson.com/) kullanılmaktadır.
- Her yeni özellik ayrı bir Git dalında (`feat/...`) geliştirilip test edildikten sonra `main` dalına birleştirilmektedir.
