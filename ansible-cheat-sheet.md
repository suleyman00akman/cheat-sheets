# 📜 Ansible for Cloud & DevOps Master Cheat Sheet

Bu rehber, sunucu otomasyonu ve konfigürasyon yönetimi süreçlerinde kullanılan temel Ansible komutlarını ve çalışma mantığını içerir.

---

## 🏗️ 1. Temel İş Akışı ve Bağlantı Testi
Ansible'ın sunuculara ulaşıp ulaşamadığını kontrol etmek için kullanılır.

**Envanterdeki tüm sunuculara ping atar (Bağlantı testi):**
```bash
ansible all -m ping
```

**Hazırlanan bir playbook dosyasını çalıştırır:**
```bash
ansible-playbook site.yml
```

**Mevcut envanter (host) dosyasını detaylıca listeler:**
```bash
ansible-inventory --list
```

**Tüm sunucularda tek seferlik (ad-hoc) bir komut çalıştırır:**
```bash
ansible all -a "/sbin/reboot"
```

---

## 📂 2. Ansible Ad-Hoc Komutları
Playbook yazmadan önce terminalden hızlıca işlem yapmak için kullanılır.

**Tüm sunucularda belirli bir paketi (nginx) kur:**
```bash
ansible webservers -m apt -a "name=nginx state=present" --become
```

**Sunuculardaki bir servisi yeniden başlat:**
```bash
ansible all -m service -a "name=docker state=restarted" --become
```

**Yereldeki bir dosyayı sunuculara kopyala:**
```bash
ansible all -m copy -a "src=/etc/hosts dest=/tmp/hosts"
```

**Sunucular hakkında tüm teknik bilgileri (facts) topla:**
```bash
ansible all -m setup
```

---

## 📑 3. Playbook Yönetimi
Karmaşık yapılandırmaları yönetmek ve otomatize etmek için kullanılır.

**Playbook'u çalıştırmadan önce sadece hataları kontrol et (Syntax Check):**
```bash
ansible-playbook playbook.yml --syntax-check
```

**"Dry Run" modu: Değişiklik yapmadan neler olacağını göster:**
```bash
ansible-playbook playbook.yml --check
```

**Sadece belirli bir "tag"e sahip görevleri (tasks) çalıştır:**
```bash
ansible-playbook playbook.yml --tags "install"
```

**Playbook'u belirli bir kullanıcıyla çalıştır:**
```bash
ansible-playbook playbook.yml -u ubuntu --become
```

---

## 🔐 4. Ansible Vault (Güvenli Şifre Yönetimi)
Hassas verileri (şifreler, API anahtarları) şifrelemek için kullanılır.

**Yeni bir şifreli dosya oluştur:**
```bash
ansible-vault create secrets.yml
```

**Mevcut şifreli bir dosyayı düzenle:**
```bash
ansible-vault edit secrets.yml
```

**Bir dosyayı şifrele / şifresini çöz:**
```bash
ansible-vault encrypt credentials.yml
ansible-vault decrypt credentials.yml
```

**Şifreli bir dosyayı içeren playbook'u çalıştır:**
```bash
ansible-playbook playbook.yml --ask-vault-pass
```

---

## 🏗️ 5. Ansible Galaxy ve Roller (Roles)
Hazır rolleri indirmek ve proje yapısını kurmak için kullanılır.

**Yeni bir rol yapısı (klasörleri) oluştur:**
```bash
ansible-galaxy init my_new_role
```

**Topluluk tarafından yazılmış bir rolü indir:**
```bash
ansible-galaxy install geerlingguy.nginx
```

**Kurulu rolleri listele:**
```bash
ansible-galaxy list
```

---

## 💡 6. Profesyonel DevOps İpuçları

**--become (sudo):**
Ansible varsayılan olarak düşük yetkili kullanıcıyla bağlanır. Root yetkisi gereken işlemler için mutlaka `--become` eklenmelidir.

**Idempotency (Eşgüçlülük):**
Ansible'ın en büyük gücüdür. Bir komutu 10 kere de çalıştırsanız, sunucu istenen durumdaysa hiçbir değişiklik yapmaz.

**Hosts Dosyası:**
Sunucu gruplarını `/etc/ansible/hosts` veya proje dizinindeki bir `inventory.ini` dosyasında tanımlamayı unutmayın.

> [!TIP]
> **Cloud Engineer Notu:** AWS üzerinde çalışırken "Dynamic Inventory" kullanarak, yeni açılan EC2 instance'larını Ansible'ın otomatik olarak tanımasını sağlayabilirsin. Bu, ölçeklenebilir altyapılar için hayati önem taşır.