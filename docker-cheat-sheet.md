# 🐋 Docker & Docker Compose Master Cheat Sheet

Bu rehber, yerel geliştirme ortamında konteyner, imaj ve sistem yönetimi için ihtiyacın olan tüm temel ve ileri seviye komutları içerir.

---

## 🏗️ 1. Projeyi Ayağa Kaldırma ve Build

Konteynerları başlatmak ve imajları oluşturmak için kullanılır.

**Servisleri arka planda (detached) başlatır**
```bash
docker-compose up -d
```

**Kod değişikliği sonrası imajları yeniden build edip başlatır**
```bash
docker-compose up -d --build
```

**Önbelleği kullanmadan sıfırdan build eder (Hata çözümü için)**
```bash
docker-compose build --no-cache
```

**(Yeni) Dosya değişikliklerini anlık konteynera yansıtır**
```bash
docker-compose watch
```

---

## 🔍 2. İzleme ve Gözlemleme

Sistemin durumunu, kaynak tüketimini ve logları kontrol etmek için kullanılır.

**Projedeki servislerin durumunu ve isimlerini gösterir**
```bash
docker-compose ps
```

**Sistemde o an çalışan tüm konteynerları listeler**
```bash
docker ps
```

**Çalışan ve durmuş olan tüm konteynerları listeler**
```bash
docker ps -a
```

**Belirli bir servisin loglarını canlı (follow) izler**
```bash
docker logs -f <servis_adi>
```

**Tüm servislerin son 100 satır logunu getirir**
```bash
docker-compose logs --tail=100
```

**Konteynerların CPU ve RAM tüketimini canlı gösterir**
```bash
docker stats
```

---

## 🛠️ 3. Müdahale ve Yönetim

Çalışan konteynerlara doğrudan müdahale etmek için kullanılır.

**Konteynerın içine girip terminal açar (Bash/Sh)**
```bash
docker-compose exec <servis> sh
```

**Sadece belirli bir servisi yeniden başlatır**
```bash
docker-compose restart <servis>
```

**Konteynerları durdurur (Silmez)**
```bash
docker-compose stop
```

**Durdurulan konteynerları tekrar başlatır**
```bash
docker-compose start
```

---

## 🧹 4. Temizlik ve Resetleme

Disk alanını boşaltmak ve projeyi tamamen sıfırlamak için kullanılır.

> [!WARNING]
> `down -v` komutu veritabanındaki tüm verilerinizi (Volume) kalıcı olarak siler!

**Konteynerları durdurur ve siler**
```bash
docker-compose down
```

**Konteynerları ve tüm veritabanı verilerini (Volume) siler**
```bash
docker-compose down -v
```

**Kullanılmayan tüm imaj, konteyner ve networkleri süpürür**
```bash
docker system prune -a
```

**Sahipsiz tüm verileri (volume) siler**
```bash
docker volume prune
```

---

## 🖼️ 5. İmaj (Image) Yönetimi

Dockerfile'dan oluşturulan paketleri yönetmek, paylaşmak ve incelemek için kullanılır.

**Bilgisayarındaki yerel imajları listeler**
```bash
docker images
```

**Dockerfile'dan imaj oluşturur**
```bash
docker build -t isim:etiket .
```

**İmaja yeni bir isim/versiyon ekler**
```bash
docker tag eski_isim yeni_isim:v1
```

**İmajın teknik detaylarını (JSON) gösterir**
```bash
docker inspect <imaj_adi>
```

**İmajın katmanlarını ve boyutlarını gösterir**
```bash
docker history <imaj_adi>
```

**Belirli bir imajı siler**
```bash
docker rmi <imaj_id>
```

---

## 🗑️ 6. "Dangling" (İsimsiz) İmaj Yönetimi

İsimsiz `<none>:<none>` olarak görünen ve yer kaplayan imajları temizlemek için kullanılır.

**Dangling imajları listeleme**
```bash
docker images -f "dangling=true"
```

**Sadece Dangling ID'lerini al**
```bash
docker images -f "dangling=true" -q
```

**Tüm isimsiz imajları tek hamlede sil**
```bash
docker image prune
```

---

## 💻 7. Windows (PowerShell) İpuçları

Windows üzerinde yerel watch komutu bulunmadığı için şu PowerShell döngülerini kullanabilirsin:

**Konteynerları Canlı İzle (2 saniyede bir):**
```powershell
while($true) { Clear-Host; docker ps; sleep 2 }
```

**Logları Canlı Takip Et:**
```bash
docker-compose logs -f --tail=20
```

> [!TIP]
> **En Güçlü Temizlik Komutu:** Sistemde biriken tüm gereksiz imaj, konteyner ve birimleri temizlemek için:
> ```bash
> docker system prune -a --volumes
> ```