# Naganen 3D — Anlık 3D Baskı Fiyat Hesaplayıcı & STL Görüntüleyici
### Instant 3D Printing Cost Calculator & STL Viewer

[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Three.js](https://img.shields.io/badge/Three.js-black?style=flat-square&logo=three.js&logoColor=white)](https://threejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

* [🇹🇷 Türkçe Dokümantasyon](#-türkçe)
* [🇬🇧 English Documentation](#-english)

---

<a name="-türkçe"></a>
## 🇹🇷 Türkçe

### 📖 Proje Hakkında

**Naganen 3D**, FDM (Erimiş Filament Üretimi) 3D baskı hizmetleri için geliştirilmiş modern, hafif ve tamamen tarayıcı üzerinde (istemci taraflı) çalışan bir **STL Görüntüleyici ve Anlık Maliyet Hesaplama Aracıdır**.

Kullanıcılar herhangi bir ek yazılım kurmadan STL dosyalarını yükleyebilir, 3 boyutlu olarak inceleyebilir; malzeme türü, katman kalınlığı, duvar sayısı ve doluluk oranını değiştirerek baskı maliyetini ve filament sarfiyatını anlık olarak öğrenebilirler.

---

### ✨ Öne Çıkan Özellikler

- **🔒 %100 İstemci Taraflı ve Gizlilik Odaklı:**
  Yüklenen STL dosyaları hiçbir sunucuya yüklenmez veya harici bir veritabanına kaydedilmez. Dosya okuma ve hacim hesabı doğrudan kullanıcının tarayıcısında (`FileReader` ve `Three.js` ile) gerçekleştirilir.
- **🧊 Etkileşimli 3D Önizleme:**
  - Binary ve ASCII formatındaki `.stl` dosyaları desteği.
  - Sürükle-bırak (Drag & Drop) ve dosya seçici ile yükleme.
  - Test ve inceleme için tek tıkla yüklenebilen örnek 3D model (`TorusKnot`).
  - Fare ile 360° döndürme (OrbitControls), yakınlaştırma (Zoom) ve kaydırma (Pan).
  - Kamera sıfırlama ve Tel Kafes (Wireframe) görünüm modu.
  - Otomatik merkezleme ve modeli baskı tablasına (Y=0) oturtma.
- **📐 Hassas Geometrik Analiz:**
  - **Signed Triangle Volume (İşaretli Üçgen Hacmi)** algoritması ile net katı hacim ($cm^3$) hesabı.
  - Model dış yüzey alanı ($cm^2$) tespiti.
  - Bounding Box (Genişlik X, Derinlik Y, Yükseklik Z) boyut ölçümleri (mm).
- **⚙️ Gerçekçi Dilimleme & Maliyet Motoru:**
  - **Kabuk (Shell) & Kapak Hacmi:** Yüzey alanı, nozül çapı (0.4 mm) ve seçilen duvar sayısı (2, 3, 4) ile katman kalınlığına bağlı alt/üst katman kalınlıklarını hesaba katar.
  - **İç Doluluk (Infill) Hacmi:** Net iç hacme göre %0 ile %100 arasında ayarlanabilir doluluk.
  - **Malzeme Özgül Ağırlığı (Yoğunluk):** Malzemenin yoğunluğuna ($g/cm^3$) göre tam gramaj hesabı (PLA, PETG, TPU).
  - **Baskı Süresi Çarpanı:** Katman kalınlığına göre (0.08 mm Ultra Detay, 0.16 mm Yüksek Detay, 0.20 mm Standart, 0.32 mm Hızlı/Ekonomik) zaman/maliyet oranlaması.
  - **Adet Çarpanı:** Çoklu baskı adetleri için anında toplu fiyatlandırma.
- **📩 Hızlı Teklif & Sipariş Entegrasyonu:**
  - **Mobil Cihazlar:** `Web Share API` desteği ile STL dosyasını doğrudan e-posta veya mesajlaşma uygulamasına otomatik ekleyerek paylaşma.
  - **Masaüstü:** Seçilen tüm parametreleri ve teknik özeti içeren otomatik hazırlanmış `mailto:` bağlantısı.
- **🎨 Modern Dark Mode Arayüz:**
  - Tailwind CSS ile tasarlanmış, duyarlı (responsive) ve mobil uyumlu arayüz.

---

### 🛠️ Kullanılan Teknolojiler

- **HTML5 & Vanilla JavaScript (ES6+)**: Sıfır derleme adımı (no-build), maksimum hız.
- **[Tailwind CSS (CDN)](https://tailwindcss.com/)**: Modern koyu tema ve duyarlı grid tasarımı.
- **[Three.js (r128)](https://threejs.org/)**: WebGL tabanlı 3D sahne, aydınlatma ve mesh yönetimi.
- **STLLoader.js & OrbitControls.js**: Three.js resmi eklentileri ile STL ayrıştırma ve kamera kontrolü.
- **Google Fonts**: Inter & JetBrains Mono tipografileri.

---

### ⚙️ Yapılandırma ve Özelleştirme

`index.html` dosyasının en başında yer alan `CONFIG` nesnesini işletmenize göre kolayca güncelleyebilirsiniz:

```javascript
const CONFIG = {
    brandName: "Naganen 3D",
    siteDomain: "print.naganen.com.tr",
    contactEmail: "naganen@outlook.com.tr", // Sipariş e-postalarının geleceği adres
    currency: "₺",
    nozzleDiameterMm: 0.4,                  // Standart nozül çapı (mm)
    materials: [
        { id: "pla",  name: "PLA",         pricePerKg: 650,  density: 1.24 },
        { id: "petg", name: "PETG",        pricePerKg: 750,  density: 1.27 },
        { id: "tpu",  name: "TPU (Esnek)", pricePerKg: 1100, density: 1.21 }
    ],
    layerMultipliers: {
        "0.08": { factor: 1.65, label: "Ultra Detay (+%65)", badge: "+%65 Süre Farkı" },
        "0.16": { factor: 1.15, label: "Yüksek Detay (+%15)", badge: "+%15 Süre Farkı" },
        "0.20": { factor: 1.00, label: "Standart (1.00x)", badge: "Standart (Baz)" },
        "0.32": { factor: 0.80, label: "%20 Ekonomik (0.80x)", badge: "%20 Ekonomik" }
    }
};
```

---

### 🚀 Başlangıç ve Canlıya Alma

Bu proje tek bir statik dosyadan oluşur. Herhangi bir derleme (build), Node.js veya veritabanı kurulumuna ihtiyaç duymaz.

1. **Yerel Olarak Çalıştırma:**
   - Dosyayı doğrudan tarayıcınızda çift tıklayarak açabilirsiniz (`index.html`).
   - Ya da yerel bir sunucu başlatabilirsiniz:
     ```bash
     # Python ile:
     python -m http.server 8000

     # Node.js npx ile:
     npx serve .
     ```
2. **Web'de Yayınlama:**
   - **GitHub Pages:** Depoya `index.html` yükleyip Settings > Pages sekmesinden aktif edin.
   - **Netlify / Vercel / Cloudflare Pages:** Klasörü sürükleyip bırakarak saniyeler içinde yayına alabilirsiniz.

---

<a name="-english"></a>
## 🇬🇧 English

### 📖 About The Project

**Naganen 3D** is a lightweight, responsive, and 100% client-side **STL Viewer and Instant Cost Estimator** built specifically for FDM (Fused Deposition Modeling) 3D printing services.

Without requiring external software or slicer installations, customers can drag & drop their 3D models in STL format, inspect them in an interactive 3D viewport, adjust production parameters (filament type, layer height, wall loops, infill density, quantity), and instantly obtain estimated printing costs and material weights.

---

### ✨ Key Features

- **🔒 100% Client-Side Privacy:**
  Uploaded 3D models are processed entirely in the browser memory using the HTML5 `FileReader` and `Three.js`. No 3D files are uploaded to any external server or stored in a remote database.
- **🧊 Interactive 3D Viewport:**
  - Full support for both Binary and ASCII `.stl` files.
  - Drag-and-drop or standard file picker upload.
  - Built-in sample model (`TorusKnot`) for immediate testing without personal files.
  - Smooth orbit controls: rotate, pan, and zoom via mouse or touch gestures.
  - One-click Camera Reset and Wireframe mode toggle.
  - Automatic model centering and ground alignment (Y=0) with adaptive build plate grid.
- **📐 Accurate Geometry Engine:**
  - Solid volume calculation ($cm^3$) utilizing the **Signed Triangle Volume** method.
  - Surface area estimation ($cm^2$).
  - Bounding box dimension measurements (Width X, Depth Y, Height Z in millimeters).
- **⚙️ Realistic Slicing & Cost Calculation:**
  - **Shell & Cap Volume:** Considers surface area, nozzle diameter (0.4 mm), wall loop count (2, 3, 4), and adaptive top/bottom roof layers.
  - **Infill Volume:** Accurately calculates internal volume scaled by the selected infill percentage (0% to 100%).
  - **Material Density:** Multiplies calculated volume by filament density ($g/cm^3$) for accurate gram weight (PLA, PETG, TPU).
  - **Print Time Multipliers:** Accounts for machine time variation across layer resolutions (0.08 mm, 0.16 mm, 0.20 mm, 0.32 mm).
  - **Batch Pricing:** Quantity selector for fast multi-part estimates.
- **📩 Instant Quote & Email Dispatch:**
  - **Mobile:** Uses the `Web Share API` to automatically attach the actual `.stl` file to the device's mail or sharing app.
  - **Desktop:** Generates a pre-filled `mailto:` link with all model dimensions, material specs, and calculated estimates.
- **🎨 Sleek Dark-Mode UI:**
  - Designed with Tailwind CSS for high usability across desktops, tablets, and smartphones.

---

### 🛠️ Tech Stack

- **HTML5 & Vanilla JavaScript (ES6+)**: Zero dependencies to install, no build step.
- **[Tailwind CSS (CDN)](https://tailwindcss.com/)**: Utility-first CSS framework for dark mode UI.
- **[Three.js (r128)](https://threejs.org/)**: 3D WebGL rendering engine.
- **STLLoader.js & OrbitControls.js**: Official Three.js loaders and interactive camera controllers.
- **Google Fonts**: Inter and JetBrains Mono fonts.

---

### ⚙️ Configuration & Customization

All business parameters, prices, and materials can be customized via the `CONFIG` object located at the top of `index.html`:

```javascript
const CONFIG = {
    brandName: "Naganen 3D",
    siteDomain: "print.naganen.com.tr",
    contactEmail: "naganen@outlook.com.tr", // Target mailbox for customer quotes
    currency: "₺",
    nozzleDiameterMm: 0.4,                  // Standard nozzle diameter in mm
    materials: [
        { id: "pla",  name: "PLA",         pricePerKg: 650,  density: 1.24 },
        { id: "petg", name: "PETG",        pricePerKg: 750,  density: 1.27 },
        { id: "tpu",  name: "TPU (Esnek)", pricePerKg: 1100, density: 1.21 }
    ],
    layerMultipliers: {
        "0.08": { factor: 1.65, label: "Ultra Detay (+%65)", badge: "+%65 Süre Farkı" },
        "0.16": { factor: 1.15, label: "Yüksek Detay (+%15)", badge: "+%15 Süre Farkı" },
        "0.20": { factor: 1.00, label: "Standart (1.00x)", badge: "Standart (Baz)" },
        "0.32": { factor: 0.80, label: "%20 Ekonomik (0.80x)", badge: "%20 Ekonomik" }
    }
};
```

---

### 🚀 Getting Started & Deployment

Because this project is a standalone static web application, it does not require Node.js, PHP, or database configurations.

1. **Running Locally:**
   - Double-click `index.html` to open directly in any modern browser.
   - Or start a quick static server:
     ```bash
     # With Python:
     python -m http.server 8000

     # With Node.js npx:
     npx serve .
     ```
2. **Deploying to Web:**
   - Deploy instantly to **GitHub Pages**, **Vercel**, **Netlify**, **Cloudflare Pages**, or any Apache/Nginx web hosting server simply by uploading `index.html`.

---

### 📄 License

This project is open-source and available under the [MIT License](LICENSE).
