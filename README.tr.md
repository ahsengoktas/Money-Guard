# 💰 Money Guard

[English](README.md) | **Türkçe**

### Finansını yönet. Hayatını kolaylaştır.

**Money Guard**, gelir ve giderleri kaydetmek, güncel bakiyeyi takip etmek, harcama alışkanlıklarını incelemek ve döviz kurlarını görüntülemek için geliştirilmiş responsive bir kişisel finans yönetimi uygulamasıdır. GoIT React takım projesi kapsamında iki kişilik **FinDuo** ekibi tarafından geliştirilmiştir.

🌐 **[Canlı Demo](https://ahsengoktas.github.io/Money-Guard/)** · 💻 **[GitHub Reposu](https://github.com/ahsengoktas/Money-Guard)**

![Money Guard ana ekranı: bakiye, işlem geçmişi ve döviz kurları](docs/images/dashboard.webp)

---

## ✨ Öne Çıkan Özellikler

- 🔐 Form doğrulamalı kayıt, giriş ve çıkış işlemleri; korumalı rotalar
- 💰 Güncel bakiye ve işlem geçmişini tek ekranda görüntüleme
- 📝 Gelir ve gider kayıtlarını ekleme, düzenleme ve silme; otomatik bakiye güncelleme
- 📊 Kategori bazlı harcama grafikleri, ay ve yıl filtreleri, finansal özetler
- 💱 Bir saatlik önbellekleme ile USD ve EUR alış-satış kurları
- 📱 Mobil, tablet ve masaüstü ekranlara uyumlu responsive tasarım
- 🔔 Yükleme göstergeleri, bildirimler ve hata yönetimi

<details>
<summary>📊 İstatistik ekranını incele</summary>

![Money Guard istatistik ekranı: kategori grafiği ve dönem filtreleri](docs/images/statistics.webp)

</details>

---

## 🛠 Kullanılan Teknolojiler

| Alan                          | Teknolojiler                                                               |
| ----------------------------- | -------------------------------------------------------------------------- |
| Frontend                      | `React` · `JavaScript` · `HTML5` · `CSS3` · `CSS Modules`                  |
| Yönlendirme ve durum yönetimi | `React Router` · `Redux Toolkit` · `React Redux` · `Redux Persist`         |
| Form ve doğrulama             | `React Hook Form` · `Yup`                                                  |
| API ve grafik                 | `Axios` · `Wallet API` · `Monobank API` · `Chart.js` · `react-chartjs-2`   |
| Arayüz                        | `React Datepicker` · `React Toastify` · `React Loader Spinner`             |
| Geliştirme ve dağıtım         | `Vite` · `Oxlint` · `Prettier` · `Git` · `GitHub Actions` · `GitHub Pages` |

---

## 👥 Ekip & Görev Dağılımı

| Ekip üyesi        | Rol                | Geliştirme alanı                                                                                                                 | Profil                                                                                                  |
| ----------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Ahsen Göktaş**  | Frontend Developer | Kayıt ve giriş · Dashboard & Navigation · İstatistikler · Repo yönetimi ve PR entegrasyonları                                    | [GitHub](https://github.com/ahsengoktas) · [LinkedIn](https://www.linkedin.com/in/ahsengoktas/)         |
| **Zeynep Şimşek** | Frontend Developer | İşlem yönetimi ve bakiye · Gelir ve gider formları · Döviz kurları · Loader · Ortak arayüz altyapısı · Sunum tasarımı ve içeriği | [GitHub](https://github.com/simsekzeynep) · [LinkedIn](https://www.linkedin.com/in/zeynep-t-9207911a3/) |

Geliştirme sürecinde feature branch, pull request ve kod incelemeleriyle ilerleyerek farklı modüllerimizi tutarlı bir ürün deneyiminde birleştirdik.

---

## 🏗 Proje Yapısı

```text
src/
├── assets/       # İkonlar ve optimize edilmiş görseller
├── components/   # Tekrar kullanılabilir arayüz ve özellik bileşenleri
├── helpers/      # Ortak doğrulama ve istatistik yardımcıları
├── hooks/        # Özel React hook'ları
├── pages/        # Uygulama sayfaları
├── redux/        # Store, slice, selector ve asenkron işlemler
├── routes/       # Public, private ve currency rota kontrolleri
├── services/     # Wallet API istemcisi
├── styles/       # Global stiller, fontlar ve tasarım değişkenleri
├── app.jsx       # Uygulama rotaları ve yükleme durumu
└── main.jsx      # Uygulama giriş noktası ve provider bileşenleri
```

### Öne Çıkan Teknik Özellikler

- Modüler Redux mimarisi ve kimlik doğrulama token'ının saklanması.
- React.lazy ve Suspense ile rota bazlı lazy loading.
- Kimlik doğrulamalı Wallet API istemcisi ve ayrı döviz istekleri; önbellekleme, yinelenen isteklerin önlenmesi ve zaman aşımı yönetimi.
- Responsive CSS Modules, ortak tasarım değişkenleri, SVG ikonlar ve WebP görseller.
- GitHub Actions üzerinden otomatik GitHub Pages dağıtımı.

---

## 🚀 Kurulum ve Çalıştırma

**Gereksinimler:** Node.js 22.12+ ve npm (dağıtım iş akışında Node.js 22 kullanılmaktadır).

```bash
git clone https://github.com/ahsengoktas/Money-Guard.git
cd Money-Guard
npm ci
```

Projenin kök dizininde `.env.template` dosyasını referans alarak `.env` dosyası oluşturun:

```dotenv
VITE_API_URL=https://wallet.b.goit.study/api
VITE_CURRENCY_API_URL=https://api.monobank.ua/bank/currency
```

Yukarıdaki API adreslerini kullanın. İlgili API özelliklerinin çalışması için iki değişken de gereklidir. Vite, `VITE_` önekli değişkenleri tarayıcıya sunar; bu değişkenlerde gizli anahtar veya özel erişim bilgisi saklamayın.

```bash
npm run dev
```

Vite tarafından terminalde gösterilen yerel adresi açın (genellikle `http://localhost:5173`).

| Komut                          | Açıklama                                                                          |
| ------------------------------ | --------------------------------------------------------------------------------- |
| `npm run build`                | Production derlemesi oluşturur                                                    |
| `npm run preview`              | Production derlemesini önizler                                                    |
| `npm run lint`                 | Oxlint ile kod kalitesini kontrol eder                                            |
| `npm run format`               | Prettier ile dosyaları biçimlendirir                                              |
| `npm run format:check`         | Dosyaları değiştirmeden biçim kontrolü yapar                                      |
| `node --test tests/*.test.mjs` | Mevcut Node.js testlerini çalıştırır (glob genişletmesini destekleyen terminalde) |

---

## ✅ Proje Kalitesi

**Responsive Tasarım** · **Lazy Loading** · **WebP & SVG Görseller** · **GitHub Actions Dağıtımı**

Repoda döviz, loader ve istatistik mantığına yönelik testler ile lint ve format kontrolü araçları bulunmaktadır.

### 📈 PageSpeed Insights Sonuçları

Aşağıdaki puanlar proje değerlendirmesi sırasında alınan ve proje sunumunda paylaşılan ölçümlerdir. Sekiz puanın tamamı, teknik kabul kriterinde belirtilen en az 70/100 puan şartının üzerindedir.

| Gösterge           |  📱 Mobil  | 🖥️ Masaüstü |
| ------------------ | :--------: | :---------: |
| Performans         | 🟢 **99**  | 🟢 **100**  |
| Erişilebilirlik    | 🟢 **100** | 🟢 **100**  |
| En İyi Uygulamalar | 🟢 **100** | 🟢 **100**  |
| SEO                | 🟢 **91**  |  🟢 **91**  |

[Yeni bir PageSpeed Insights analizi çalıştır](https://pagespeed.web.dev/analysis?url=https%3A%2F%2Fahsengoktas.github.io%2FMoney-Guard%2F)

> Puanlar kayıtlı değerlendirmeyi yansıtır; canlı ölçüm değildir. Sonuçlar testten teste değişebilir.

---

## 📄 Lisans ve Kaynaklar

Bu proje, [**GoIT**](https://goit.global/tr/) Full Stack Developer Programı kapsamında eğitim amaçlı bir ekip projesi olarak geliştirilmiştir.

Money Guard, finansal kayıtlar için **Wallet API**, döviz kurları için **Monobank API** kullanmaktadır. Üçüncü taraf hizmetler ve görsel varlıklar, ilgili sağlayıcıların kullanım koşullarına ve lisanslarına tabidir.

Repoda şu anda ayrıca tanımlanmış bir açık kaynak lisansı bulunmamaktadır.

**© 2026 FinDuo**
