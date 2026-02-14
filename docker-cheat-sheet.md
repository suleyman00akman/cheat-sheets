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

Konteynerları bir seferde down edip tekrar sıfırdan build edip başlatmak için kullanılır.

**Servisleri indirir imajları durdurur ve tekrar başlatır**
```bash
docker-compose down && docker-compose up -d --build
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



## 🌐 8. Network (Ağ) Yönetimi

Konteynerların birbirleriyle ve dış dünyayla nasıl iletişim kuracağını yönetir.

**Mevcut tüm ağları listeler (bridge, host, none)**
```bash
docker network ls
```

**Yeni bir sanal ağ oluşturur (varsayılan: bridge)**
```bash
docker network create <ad>
```

**Ağa bağlı konteynerları ve IP adreslerini gösterir**
```bash
docker network inspect <ad>
```

**Çalışan bir konteynerı mevcut bir ağa bağlar**
```bash
docker network connect <ağ> <konteyner>
```

**Konteynerın ağ bağlantısını keser**
```bash
docker network disconnect <ağ> <konteyner>
```

**Kullanılmayan bir ağı siler**
```bash
docker network rm <ad>
```

**🔍 Ağ İnceleme (Formatlı Çıktı)**
Hangi konteynerın hangi IP adresini aldığını temiz bir tabloda görmek için:
```bash
docker network inspect <ağ_adı> --format '{{range .Containers}}{{.Name}} -> {{.IPv4Address}}{{println}}{{end}}'
```

---

## 💾 9. Volume (Veri) Yönetimi

Konteynerlar silinse bile verilerin (DB, Log, Uploads) kalıcı olmasını sağlar.

**Tüm volume'ları listeler**
```bash
docker volume ls
```

**Volume'ların ne kadar yer kapladığını detaylıca gösterir**
```bash
docker system df -v
```

**Yeni bir isimlendirilmiş (named) volume oluşturur**
```bash
docker volume create <ad>
```

**Volume'un disk üzerindeki gerçek konumunu gösterir**
```bash
docker volume inspect <ad>
```

**Belirli bir volume'u siler (Kullanımda olmamalıdır)**
```bash
docker volume rm <ad>
```

**Hiçbir konteyner tarafından kullanılmayan tüm volume'ları siler**
```bash
docker volume prune
```

**🛠️ Kritik Kontrol: Volume'u Kim Kullanıyor?**
"Volume in use" hatası aldığında, o birimi kullanan konteynerı bulma komutu:
```bash
docker ps -a --filter volume=<volume_adı> --format "table {{.ID}}\t{{.Names}}\t{{.Status}}"
```

---

## 📊 10. Gelişmiş Çıktı Formatlama (Custom Formatting)

Standart karmaşık çıktılar yerine sadece ihtiyacın olan sütunları içeren tablolar oluştur.

### 🏗️ Konteyner (Container) Formatlama

**En temiz liste: Sadece isim, çalışma durumu ve portlar**
```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

**Hangi konteynerın hangi imajı kullandığını ve süresini gösterir**
```bash
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.RunningFor}}"
```

**Durmuş olanlar dahil tüm konteynerları ID'leri ile listeler**
```bash
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.ID}}"
```

**Konteynerın ağını ve volume'larını gösterir**
```bash
docker ps --format "table {{.Names}}\t{{.Networks}}\t{{.Mounts}}"
```

### 🖼️ İmaj (Image) Formatlama

**İmaj adı, etiketi ve diskte kapladığı boyutu listeler**
```bash
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"
```

**İmajın oluşturulma tarihini gösterir**
```bash
docker images --format "table {{.Repository}}\t{{.ID}}\t{{.CreatedAt}}"
```

**Sadece "dangling" (isimsiz) imajların ID'lerini döner**
```bash
docker images -f "dangling=true" --format "{{.ID}}"
```

### 💾 Volume ve Network Formatlama

**Volume isimlerini ve sürücülerini listeler**
```bash
docker volume ls --format "table {{.Name}}\t{{.Driver}}"
```

**Ağların isimlerini, tiplerini ve kapsama alanlarını gösterir**
```bash
docker network ls --format "table {{.Name}}\t{{.Driver}}\t{{.Scope}}"
```

---

## 🚀 11. Profesyonel İpuçları & DevOps Notları

**Projeyi Volume'lerle Birlikte Silme (Temiz Başlangıç)**
```bash
docker-compose down -v
```

**Kalıcı Kısayollar (Alias) Tanımlama**
Uzun komutları her seferinde yazmamak için:

*Linux / WSL2 (~/.bashrc veya ~/.zshrc):*
```bash
alias dps='docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'
alias dimg='docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"'
```

*Windows PowerShell ($PROFILE):*
```powershell
function dps { docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" }
function dimg { docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}" }
```

> [!NOTE]
> **Network Isolation:** Veritabanı konteynerını sadece backend'in erişebileceği internal bir ağa koymak, dışarıdan gelecek saldırıları engeller.
> **Mount vs Volume:** Geliştirme yaparken kodunu bind mount (`-v ./src:/app`) ile bağla; üretim ortamında veritabanı verileri için named volume kullan.

> [!IMPORTANT]
> **Dangling Veriler:** Projeler değiştikçe arkada çok fazla isimsiz network ve volume kalır. Haftada bir `docker network prune` ve `docker volume prune` yapmayı unutma.