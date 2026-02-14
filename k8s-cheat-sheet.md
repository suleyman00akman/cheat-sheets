# ☸️ Kubernetes (K8s) for Cloud & DevOps Master Cheat Sheet

Bu rehber, konteyner orkestrasyonu süreçlerinde en sık kullanılan `kubectl` komutlarını ve kaynak yönetimi stratejilerini içerir.

---

## 🏗️ 1. Kaynakları Görüntüleme ve Sorgulama (Get)
Kümedeki mevcut durumu anlamak için kullanılır.

**Mevcut Pod'ları listeler:**
```bash
kubectl get pods
```

**Kümedeki worker node'ların durumunu gösterir:**
```bash
kubectl get nodes
```

**Pod, Service, Deployment ve ReplicaSet'leri topluca listeler:**
```bash
kubectl get all
```

**Servisleri ve bağlı IP/Port bilgilerini gösterir:**
```bash
kubectl get svc
```

**Tüm Namespace'leri (ad alanlarını) listeler:**
```bash
kubectl get ns
```

---

## 🔍 2. Detaylı İnceleme ve Hata Ayıklama (Debug)
"Bu pod neden çalışmıyor?" sorusunun yanıtını burada bulursun.

**Pod'un detaylarını ve olay geçmişini (Events) gör:**
```bash
kubectl describe pod <pod_adi>
```

**Pod'un loglarını canlı olarak izle:**
```bash
kubectl logs -f <pod_adi>
```

**Çoklu konteyner içeren bir podda belirli bir konteynerın logunu al:**
```bash
kubectl logs -f <pod_adi> -c <konteyner_adi>
```

**Çalışan bir pod'un içine terminal aç (SSH gibi):**
```bash
kubectl exec -it <pod_adi> -- sh
```

**Pod'un önceki (crash olan) haline ait logları gör:**
```bash
kubectl logs <pod_adi> --previous
```

---

## 🚀 3. Kaynak Oluşturma ve Güncelleme (Apply)
Bildirimsel (declarative) yönetim için kullanılır.

**YAML dosyasındaki yapılandırmayı uygula:**
```bash
kubectl apply -f deployment.yaml
```

**Bir Deployment'ı güncelle (Örn: Imaj versiyonu değiştirme):**
```bash
kubectl set image deployment/<deploy_adi> <konteyner>=<yeni_imaj>
```

**Deployment durumunu ve geçmişini kontrol et:**
```bash
kubectl rollout status deployment/<deploy_adi>
kubectl rollout history deployment/<deploy_adi>
```

**Hatalı bir güncellemeyi geri al (Rollback):**
```bash
kubectl rollout undo deployment/<deploy_adi>
```

---

## 📈 4. Ölçeklendirme ve Yönetim (Scale)
Yük arttığında kaynakları yönetmek için kullanılır.

**Pod sayısını manuel olarak 5'e çıkar:**
```bash
kubectl scale deployment/<deploy_adi> --replicas=5
```

**Belirli bir kaynağı düzenle (Edit):**
```bash
kubectl edit svc/<servis_adi>
```

**Bir kaynağı sil:**
```bash
kubectl delete -f deployment.yaml
kubectl delete pod <pod_adi> --force
```

---

## ⚙️ 5. Bağlam (Context) ve Yapılandırma
Farklı kümelere (AWS EKS, Local Minikube vb.) geçiş yapmak için kullanılır.

**Mevcut context'leri listele:**
```bash
kubectl config get-contexts
```

**Başka bir küme/bağlama geçiş yap:**
```bash
kubectl config use-context <context_adi>
```

**Varsayılan namespace'i kalıcı olarak değiştir:**
```bash
kubectl config set-context --current --namespace=<ns_adi>
```

---

## 💡 6. Profesyonel DevOps İpuçları

**CrashLoopBackOff Çözümü:**
Bu hatayı aldığında ilk yapman gereken `kubectl describe pod` ile olaylara bakmak ve ardından `kubectl logs --previous` ile neden kapandığını incelemektir.

**Dry Run:**
Bir komutun ne yapacağını uygulamadan görmek için:
```bash
kubectl apply -f file.yaml --dry-run=client -o yaml
```

**Aliases:**
Hızlanmak için terminaline şu kısayolu ekle:
```bash
alias k='kubectl'
```

> [!TIP]
> **Cloud Engineer Notu:** AWS üzerinde EKS kullanırken bağlantı sorunlarını gidermek için önce `aws eks update-kubeconfig` komutuyla config dosyanı güncellediğinden emin ol.