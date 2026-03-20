# Real-Time-Object-Detection-with-YOLOv8-OpenCV_Demo
YOLOv8 ve OpenCV kullanan gerçek zamanlı nesne algılama uygulaması. Eksiklikleri olsa da canlı kamera görüntülerini işleyerek yüksek güvenilirlik puanlarıyla nesneleri algılayıp etiketleyebiliyor.

---

## Öne Çıkan Özellikler

- **Gerçek Zamanlı Tespit:** Düşük gecikme süresi ile canlı video akışı üzerinde nesne tanıma.
- **YOLOv8 Entegrasyonu:** Ultralytics kütüphanesi kullanılarak eğitilmiş modelin (`yolov8n.pt`) projeye dahil edilmesi.
- **Dinamik Etiketleme:** Tespit edilen nesnelerin türü ve doğruluk payı (confidence score) her karede dinamik olarak görselleştirilir.
- **OpenCV İşleme:** Video yakalama, görüntü işleme ve sonuçların ekrana yansıtılması süreçleri OpenCV ile optimize edilmiştir.

---

## Teknik Detaylar

- **Dil:** Python
- **Model:** YOLOv8 (Nano version for high performance)
- **Kütüphaneler:** `ultralytics`, `opencv-python`
- **Algoritma:** Nesnelerin koordinatlarını belirlemek için `xyxy` bounding box hesaplamaları kullanılmıştır.

---

## Kurulum ve Çalıştırma

Bu projeyi bilgisayarınızda çalıştırmak için Python yüklü olmalıdır.

1. **Gerekli kütüphaneleri yükleyin:**
   ```bash
   pip install ultralytics opencv-python
2. **Projeyi çalıştırın:**
   ```bash
   python projeKaynakKod.py
3. **Kullanım:**
   ```bash
   Çıkış yapmak için klavyeden 'q' tuşuna basmanız yeterlidir.

*yolov8n.pt dosyası kod ilk çalıştığında internetten otomatik olarak indirilen bir "zeka" dosyasıdır (model ağırlıkları). ultralytics kütüphanesi bilgisayarınızda yolov8n.pt bulamazsa en güncel halini indirir.*
