<!--
	README: Full rewrite for NovaChat project
	- Completely new, project-focused, Turkish-language README
	- Contains badges, quick start, API & Socket examples, testing/CI notes, env vars, security, contribution
-->

[![CI](https://github.com/bahattinyunus/NovaChat-Real-Time-Messaging-App/actions/workflows/ci.yml/badge.svg)](https://github.com/bahattinyunus/NovaChat-Real-Time-Messaging-App/actions/workflows/ci.yml) [![Codecov](https://codecov.io/gh/bahattinyunus/NovaChat-Real-Time-Messaging-App/branch/main/graph/badge.svg?token=)](https://codecov.io/gh/bahattinyunus/NovaChat-Real-Time-Messaging-App) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

# NovaChat — Real‑Time Messaging App

![NovaChat Logo](assets/logo.svg)

NovaChat, öğrenme ve hızlı prototipleme amacıyla hazırlanmış, gerçek‑zamanlı mesajlaşma özellikleri barındıran bir full‑stack scaffold uygulamasıdır. Bu repo; backend, frontend, gerçek‑zaman katmanı, temel auth ve Docker Compose ile tek komutla çalıştırılabilecek bir yerel ortam içerir.

## Ekran Görüntüleri & Demo

- Aşağıda proje içinde bulunan bazı görseller ve animasyon yer alır. Bu dosyalar `assets/` klasöründen yüklenir.

- Demo animasyon: uygulama akışını gösterir.

![](assets/demo-animation.svg)

- Uygulama arayüzünden bir ekran görüntüsü (placeholder).

![Screenshot](assets/screenshot-placeholder.svg)

Not: Gerçek ekran görüntülerini isterseniz bana gönderin veya `frontend` klasöründeki çalışır örnekten yüksek çözünürlüklü ekran görüntüleri alıp README'ye ekleyeyim.

---

## Assets & Optimizasyon

Projede kullanılan görseller `assets/` klasöründe bulunur. Mevcut SVG dosyalarının minify edilmiş versiyonları da `assets/*.min.svg` olarak eklendi. Eğer PNG / WebP gibi raster fallbacks isterseniz, yerel olarak SVG'den dönüştürmek için aşağıdaki adımları takip edin:

1. `sharp` paketini kurun (global değil proje içinde tercih edilir):

```powershell
cd "C:\github repolarım\NovaChat – Real-Time Messaging App"
npm install sharp
```

2. SVG'leri PNG/WebP'ye dönüştürün:

```powershell
node tools/generate-raster-images.js
```

Bu script `assets/` içinde `logo.png`, `logo.webp`, `screenshot-placeholder.png` vb. dosyalar oluşturacaktır.

GIF / Video demo eklemek isterseniz:

- Basit bir rehber: frontend uygulamasını çalıştırıp (veya bir ekran kaydı oluşturarak) `ffmpeg` ile MP4 veya GIF üretebilirsiniz:

```powershell
# 5 saniyelik ekran kaydı örneği (Windows):
# (manuel olarak çalıştırılacak bir GUI kayıt aracı kullanmak genelde daha pratiktir.)

# ffmpeg ile MP4 -> GIF örneği (önce MP4 kaydedin):
ffmpeg -i demo.mp4 -vf "fps=15,scale=900:-1:flags=lanczos" -loop 0 demo.gif
```

Eğer isterseniz ben bu repo için bir `demo.mp4`/`demo.gif` placeholder oluşturup README'ye ekleyebilirim; ancak gerçek uygulama görüntüleri sizin tarafınızdan ya da repository'de çalıştırılarak kaydedilmelidir (ben remote ortamda ekran görüntüsü alamıyorum).

Ana hedefler

- Hızlı başlangıç: minimal ama çalışır bir backend + frontend iskeleti.
- Gerçek‑zamanlı altyapı: Socket.IO ile mesajlaşma, presence ve bildirim akışı.
- Kolay geliştirilebilir: MongoDB ile mesajların kalıcılığı, JWT ile basit auth.

---

## İçindekiler

- [Hızlı Başlangıç (Docker)](#hızlı-başlangıç-docker)
- [Yerel Geliştirme (Docker olmadan)](#yerel-geliştirme-docker-olmadan)
- [API & WebSocket (kısa)](#api--websocket-kısa)
- [Örnekler: curl & Socket.IO](#örnekler-curl--socketio)
- [Testler ve CI](#testler-ve-ci)
- [Ortam Değişkenleri](#ortam-değişkenleri)
- [Proje Yapısı](#proje-yapısı)
- [Güvenlik Notları](#güvenlik-notları)
- [Katkıda Bulunma](#katkıda-bulunma)
- [Lisans](#lisans)

---

## Hızlı Başlangıç (Docker)

1. Depoyu klonlayın ve köke gidin:

```
cp .env.example .env
```

#### 2. Docker Compose ile ayağa kaldır:

```
docker compose up --build
```

#### 3. Frontend:

`http://localhost:5173`

#### 4. Backend:

`http://localhost:5000/api`

---

### 📌 **Roadmap**

* [ ] Mesaj şifreleme
* [ ] Sesli arama
* [ ] Karanlık tema
* [ ] Mobil responsive iyileştirme
* [ ] Mesajın uçtan uca şifrelenmesi
* [ ] Story özelliği

---

### 🧪 **Testing**

* Jest + Supertest ile backend API testleri
* React Testing Library ile UI testleri

---

# 🏗️ **Milestone Planı (3 Hafta)**

## **Hafta 1 — Backend Temel Yapı**

✔ Auth
✔ User modeli
✔ Socket.IO setup
✔ Redis bağlantısı
✔ Chat & Message modelleri
✔ Basic DM sistemi

---

## **Hafta 2 — Frontend**

✔ Login/Register
✔ Chat list + kullanıcı arama
✔ Real-time mesajlaşma UI
✔ Typing indicator
✔ Profil & status

---

## **Hafta 3 — Advanced Features**

✔ Seen/Delivered
✔ Dosya gönderme
✔ Rate limit
✔ Docker Compose
✔ README ve dokümantasyon


﻿

# 🚀 **PROJECT: NovaChat – Real-Time Messaging App**

**Stack:**

* **Frontend:** React + Tailwind
* **Backend:** Node.js (Express)
* **Real-Time:** Socket.IO
* **Database:** MongoDB
* **Cache/Presence:** Redis
* **DevOps:** Docker + Docker Compose
* **Auth:** JWT + Refresh Token

---

# 📁 **Klasör Yapısı (Ideal Repo Architecture)**

```
nova-chat/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── sockets/
│   │   └── utils/
│   ├── tests/
│   ├── Dockerfile
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── hooks/
│   │   └── utils/
│   ├── public/
│   ├── Dockerfile
│   └── package.json
│
├── docker-compose.yml
├── README.md
└── .env.example
```

---

# 🧩 **Öne Çıkan Özellikler (Feature List)**

### **1) Auth & User System**

* JWT login/register
* Refresh tokens
* Profil fotoğrafı + status (online/idle/offline)

---

### **2) Real-Time Messaging (Core)**

* Tekil DM
* Grup sohbeti
* **Typing indicator**
* **Message seen / delivered** durumları
* Mesaj silme & düzenleme
* Dosya gönderme (resim, pdf)

---

### **3) Presence System (Redis)**

* “Online / offline / yazıyor…”
* Başka cihazdan giriş → aktif oturum yönetimi

---

### **4) Search + Chat List**

* Kullanıcı arama
* Son mesaj + okunmamış mesaj sayısı

---

### **5) Notifications**

* Websocket’ten real-time bildirim
* Tarayıcı notifikasyonu

---

### **6) Security & System Design**

* Rate limiter
* XSS & CSRF koruması
* Mesajların şifrelenmesi (basit AES veya libsodium)

---

### **7) DevOps**

* Docker Compose ile:

  * backend
  * frontend
  * mongo
  * redis
    hepsi tek komutla ayağa kalkar:

  ```
  docker compose up --build
  ```

---

ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>NovaChat — Real‑Time Messaging App — YAPAY ZEKA</h3>

<p>
  <i>Akıllı sistemler, veri ve geleceğin teknolojileri için geliştirilen öncü çalışma.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/NovaChat-Real-Time-Messaging-App#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-YAPAY%20ZEKA-C8102E?style=for-the-badge" alt="PROJECT FOCUS: YAPAY ZEKA" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/NovaChat-Real-Time-Messaging-App#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
