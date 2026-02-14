# ☁️ AWS CLI for Cloud & DevOps Master Cheat Sheet

Bu rehber, AWS kaynaklarını (EC2, S3, IAM, EKS, RDS) terminal üzerinden profesyonelce yönetmek için gereken temel ve ileri seviye komutları içerir.

---

## 🛠️ 1. Başlangıç ve Yapılandırma
AWS CLI'ı kullanmaya başlamadan önce kimlik bilgilerini tanımlamanız gerekir.

**Access Key, Secret Key ve Bölge (Region) ayarlarını yapar:**
```bash
aws configure
```

**Şu an aktif olan yapılandırmayı ve profili gösterir:**
```bash
aws configure list
```

**Hangi kullanıcıyla bağlı olduğunuzu doğrular (Bağlantı testi):**
```bash
aws sts get-caller-identity
```

---

## 📦 2. S3 (Simple Storage Service) Yönetimi
Dosya yükleme, indirme ve kova (bucket) yönetimi.

**Tüm bucket'ları listele:**
```bash
aws s3 ls
```

**Yerel bir klasörü S3 bucket ile senkronize et (Çok kullanılır!):**
```bash
aws s3 sync ./yerel-klasor s3://bucket-adim
```

**Dosya kopyala:**
```bash
aws s3 cp dosya.txt s3://bucket-adim/klasor/
```

**Bir objeyi herkese açık (public) hale getir:**
```bash
aws s3 presign s3://bucket-adim/dosya.txt --expires-in 3600
```

---

## 🖥️ 3. EC2 (Elastic Compute Cloud) Yönetimi
Sunucuları başlatma, durdurma ve durumlarını sorgulama.

**Çalışan tüm instance'ların sadece ID ve Durumlarını listele:**
```bash
aws ec2 describe-instances --query 'Reservations[*].Instances[*].{ID:InstanceId,Status:State.Name}' --output table
```

**Belirli bir instance'ı başlat:**
```bash
aws ec2 start-instances --instance-ids i-1234567890abcdef0
```

**Belirli bir instance'ı durdur:**
```bash
aws ec2 stop-instances --instance-ids i-1234567890abcdef0
```

**Mevcut Güvenlik Gruplarını (Security Groups) gör:**
```bash
aws ec2 describe-security-groups --group-names MySecurityGroup
```

---

## 🔐 4. IAM (Identity and Access Management)
Kullanıcı ve yetki yönetimi.

**Tüm IAM kullanıcılarını listele:**
```bash
aws iam list-users
```

**Belirli bir kullanıcıya ait Access Key'leri gör:**
```bash
aws iam list-access-keys --user-name KullaniciAdi
```

**Yeni bir kullanıcı oluştur:**
```bash
aws iam create-user --user-name YeniKullanici
```

---

## ☸️ 5. EKS (Elastic Kubernetes Service)
Kubernetes küme yönetimi ve bağlantısı.

**Kümeleri listele:**
```bash
aws eks list-clusters
```

**Yerel bilgisayarındaki kubeconfig'i güncelle (Cluster'a bağlanmak için kritik!):**
```bash
aws eks update-kubeconfig --region us-east-1 --name ClusterAdim
```

**Cluster detaylarını gör:**
```bash
aws eks describe-cluster --name ClusterAdim --query cluster.status
```

---

## 🗄️ 6. RDS & DynamoDB
Veritabanı servislerini sorgulama.

**Tüm RDS instance'larını ve endpoint'lerini listele:**
```bash
aws rds describe-db-instances --query 'DBInstances[*].{Name:DBInstanceIdentifier,Endpoint:Endpoint.Address}'
```

**Bir DynamoDB tablosundaki verileri tara (Scan):**
```bash
aws dynamodb scan --table-name TabloAdim
```

---

## 🚀 7. DevOps İleri Seviye Parametreleri

**--profile: Birden fazla AWS hesabınız varsa aralarında geçiş yapmanızı sağlar:**
```bash
aws s3 ls --profile sirket-hesabi
```

**--query: Çıktıyı filtrelemek için kullanılır (JSON üzerinde sorgu yapar):**
```bash
aws ec2 describe-volumes --query 'Volumes[*].Size'
```

**--output: Çıktı formatını değiştirir (json, table, text):**
```bash
aws iam list-users --output table
```

> [!TIP]
> **Pro İpucu:** `aws help` komutunu her zaman kullanabilirsin. Örneğin `aws s3 help` yazarak tüm alt komutlara ve örneklere anında ulaşabilirsin. Cloud Engineer mülakatlarında CLI hakimiyeti, "Ben bu işi pratikte biliyorum" demenin en kısa yoludur!