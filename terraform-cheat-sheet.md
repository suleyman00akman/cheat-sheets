# 🏗️ Terraform for Cloud & DevOps Master Cheat Sheet

Bu rehber, AWS ve diğer sağlayıcılarda altyapı yönetimi yaparken kullanılan temel iş akışını ve ileri seviye Terraform komutlarını içerir.

---

## 🚀 1. Temel İş Akışı (Core Workflow)
Bir Terraform projesini başlatırken ve güncellerken kullanılan standart adımlardır.

**Çalışma dizinini hazırlar, gerekli provider'ları (AWS, Azure vb.) indirir:**
```bash
terraform init
```

**Yapılandırma dosyalarının yazım kurallarına uygunluğunu kontrol eder:**
```bash
terraform validate
```

**Yapılacak değişikliklerin bir önizlemesini sunar (Neler eklenecek, silinecek?):**
```bash
terraform plan
```

**Değişiklikleri gerçek altyapıya uygular:**
```bash
terraform apply
```

**Terraform tarafından yönetilen tüm kaynakları kalıcı olarak siler:**
```bash
terraform destroy
```

---

## 🔍 2. Durum (State) Yönetimi
Terraform'un mevcut altyapıyı takip ettiği `terraform.tfstate` dosyasını yönetmek için kullanılır.

**Mevcut durumda (state) kayıtlı olan tüm kaynakları listele:**
```bash
terraform state list
```

**Belirli bir kaynağın detaylarını state dosyasından göster:**
```bash
terraform state show <kaynak_adi>
```

**Manuel olarak oluşturulmuş bir kaynağı Terraform yönetimine al:**
```bash
terraform import <terraform_kaynak_id> <gercek_bulut_id>
```

**Bir kaynağı state dosyasından çıkar (Buluttan silmez, sadece takibi bırakır):**
```bash
terraform state rm <kaynak_adi>
```

---

## 🛠️ 3. Operasyonel ve İleri Seviye Komutlar
Hata ayıklama ve hız kazanmak için kullanılan komutlardır.

**Dosyaları Terraform standartlarına göre otomatik olarak formatla (Düzenli kod için):**
```bash
terraform fmt
```

**State dosyasını gerçek altyapı ile karşılaştır ve güncelle:**
```bash
terraform refresh
```

**Sadece tek bir kaynağı hedefleyerek işlem yap (Büyük projelerde hız kazandırır):**
```bash
terraform apply -target=aws_instance.web_server
```

**Çıktı değişkenlerini (outputs) görüntüle:**
```bash
terraform output
```

---

## 📦 4. Değişkenler ve Workspace
Farklı ortamları (Dev, Prod) yönetmek için kullanılır.

**Değişken Dosyası Belirtme:**
```bash
terraform apply -var-file="production.tfvars"
```

**Workspace Yönetimi:**
```bash
# Mevcut workspace'leri gör
terraform workspace list

# 'dev' adında yeni ortam oluştur
terraform workspace new dev

# 'dev' ortamına geçiş yap
terraform workspace select dev
```

---

## 💡 5. Profesyonel İpuçları ve Hata Ayıklama

**Kayıtları (Logs) İzleme:**
Terraform hata verdiğinde detayları görmek için `TF_LOG` değişkenini kullanabilirsin:
```bash
export TF_LOG=DEBUG
terraform apply
```

**Kilitlenmeleri Çözme:**
Eğer bir `apply` işlemi yarıda kalırsa ve state kilitlenirse:
```bash
terraform force-unlock <lock_id>
```

> [!IMPORTANT]
> **DevOps Tavsiyesi:** `terraform.tfstate` dosyasını asla GitHub'a yüklemeyin. Bunun yerine AWS projelerinde S3 üzerinde saklayıp DynamoDB ile kilitleme (State Locking) mekanizmasını kurmak en iyi pratiktir.