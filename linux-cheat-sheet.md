# 🐧 Linux for Cloud & DevOps Master Cheat Sheet

Bu rehber, bir Cloud/DevOps mühendisinin sunucu yönetimi, sorun giderme ve otomasyon süreçlerinde en sık ihtiyaç duyduğu Linux komutlarını içerir.

---

## 🏗️ 1. Sistem Bilgisi ve Kaynak İzleme
Sunucunun o anki durumunu (CPU, RAM, Disk) anlamak için kullanılır.

**Canlı sistem kaynakları ve işlem izleme (htop daha görseldir):**
```bash
top
# veya
htop
```

**Disk kullanımını insan tarafından okunabilir formatta gösterir:**
```bash
df -h
```

**Bulunduğun klasördeki dosyaların kapladığı alanı özetler:**
```bash
du -sh *
```

**RAM kullanımını Megabayt cinsinden gösterir:**
```bash
free -m
```

**Sistemin ne kadar süredir açık olduğunu ve yük ortalamasını gösterir:**
```bash
uptime
```

**Çekirdek (kernel) ve işletim sistemi bilgilerini verir:**
```bash
uname -a
```

---

## 🔍 2. Dosya ve Metin İşleme (Log Analizi)
Log dosyaları içinde hata ararken veya konfigürasyon değiştirirken hayat kurtarır.

**Bir dosyanın son 50 satırını canlı izle (Log takibi için kritik!):**
```bash
tail -f -n 50 /var/log/syslog
```

**Dosya içinde belirli bir kelimeyi ara:**
```bash
grep "ERROR" app.log
```

**Klasör içindeki tüm dosyalarda kelime ara (recursive):**
```bash
grep -r "database_url" ./config
```

**Metin dosyasındaki belirli sütunları çek (Örn: Logun sadece tarihini al):**
```bash
awk '{print $1, $4}' access.log
```

**Metin değiştirme (Örn: config içindeki portu 80'den 8080'e yap):**
```bash
sed -i 's/80/8080/g' config.yaml
```

**Dosyaları isimlerine göre ara:**
```bash
find /var/www -name "*.conf"
```

---

## 🌐 3. Network ve Bağlantı Sorun Giderme
Servislerin neden birbirine ulaşamadığını anlamak için kullanılır.

**Belirli bir portun dinlenip dinlenmediğini kontrol et:**
```bash
netstat -tulnp | grep :80
# veya modern hali:
ss -tulnp | grep :80
```

**Bir URL'e veya IP'ye istek at (API testi):**
```bash
curl -I https://google.com
```

**DNS kayıtlarını sorgula:**
```bash
dig google.com
```

**Portun açık olup olmadığını kontrol et:**
```bash
telnet 192.168.1.10 5432
# veya:
nc -zv 192.168.1.10 5432
```

**Paketlerin izlediği yolu gör:**
```bash
traceroute 8.8.8.8
```

---

## 🛠️ 4. Kullanıcı, Yetki ve Güvenlik
Dosya izinleri ve kullanıcı yönetimi DevOps süreçlerinde çok kritiktir.

**Dosya izinlerini değiştir (Sahibi: Oku/Yaz, Grup: Oku, Diğer: Yok):**
```bash
chmod 640 secret.txt
```

**Dosya sahibini değiştir:**
```bash
chown nginx:nginx /var/www/html
```

**Mevcut kullanıcıyı değiştir (root ol):**
```bash
sudo -i
```

**SSH Anahtarı oluştur (GitHub/AWS bağlantıları için):**
```bash
ssh-keygen -t rsa -b 4096
```

**SSH anahtarını sunucuya kopyala:**
```bash
ssh-copy-id kullanıcı@sunucu_ip
```

---

## ⚙️ 5. Servis ve İşlem (Process) Yönetimi
Arka planda çalışan uygulamaları yönetmek için kullanılır.

**Bir servisin durumunu kontrol et:**
```bash
systemctl status docker
```

**Servisi yeniden başlat:**
```bash
systemctl restart nginx
```

**Başlangıçta otomatik çalışmasını sağla:**
```bash
systemctl enable jenkins
```

**Çalışan bir işlemi (process) zorla kapat:**
```bash
kill -9 <PID_NUMARASI>
```

**İsme göre işlem bul ve kapat:**
```bash
pkill -f "python_script"
```

---

## 🚀 6. DevOps İleri Seviye Kısayolları

**Geçmiş komutları listeleme ve tekrar çalıştırma:**
```bash
history
# Listedeki 123. komutu çalıştırmak için:
!123
```

**Uzun komutlara kısa isim (alias) verme:**
```bash
alias dps='docker ps --format "table {{.Names}}\t{{.Status}}"'
```

**Bir komutun çıktısını diğerine girdi olarak verme (xargs):**
```bash
# "test" geçen tüm dosyaları bul ve sil:
find . -name "*test*" | xargs rm -rf
```

> [!TIP]
> **Cloud Engineer Tavsiyesi:** Terminalde `Ctrl + R` tuş kombinasyonunu kullanmayı alışkanlık haline getir. Geçmişte yazdığın karmaşık komutları kelime yazarak anında bulmanı sağlar.