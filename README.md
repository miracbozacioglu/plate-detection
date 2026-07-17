<h1 align="center">🚗 YOLOv8 Plaka Tespiti (License Plate Detection)</h1>

<p align="center">
  <b>Ultralytics YOLOv8</b> tabanlı, araç görselleri üzerinde plakaları gerçek zamanlı olarak tespit eden bir derin öğrenme projesi.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF?style=for-the-badge&logo=yolo&logoColor=black" alt="YOLOv8">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Model-best.pt-success?style=flat-square" alt="Model">
  <img src="https://img.shields.io/badge/Görev-Object%20Detection-orange?style=flat-square" alt="Task">
  <img src="https://img.shields.io/badge/Durum-Aktif-brightgreen?style=flat-square" alt="Status">
</p>

<hr>

## 📌 Proje Hakkında

Bu proje, araç görüntülerindeki **plakaların otomatik olarak tespit edilmesini** amaçlar. Model, [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) mimarisi kullanılarak özel bir plaka veri seti (`plate_dataset`) üzerinde eğitilmiştir. Eğitim ve test süreçlerinin tamamı [plaka_tespiti.ipynb](plaka_tespiti.ipynb) dosyası üzerinden yürütülmektedir.

Eğitim sonucunda elde edilen **en iyi model ağırlığı** (`best.pt`) depoya dahil edilmiştir; bu sayede modeli sıfırdan eğitmeye gerek kalmadan doğrudan tahmin (inference) yapabilirsiniz.

<hr>

## 🖼️ Örnek Çıktılar (Predict Sonuçları)

Modelin araç görselleri üzerinde ürettiği **sınırlayıcı kutu (bounding-box)** içeren tespit sonuçları:

<p align="center">
  <img width="32%" src="runs/detect/predict/240.jpg" alt="Plaka Tespiti Örnek 1">
  <img width="32%" src="runs/detect/predict/78.jpg" alt="Plaka Tespiti Örnek 2">
  <img width="32%" src="runs/detect/predict/281.jpg" alt="Plaka Tespiti Örnek 3">
</p>
<p align="center">
  <img width="32%" src="runs/detect/predict/247.jpg" alt="Plaka Tespiti Örnek 4">
  <img width="32%" src="runs/detect/predict/180.jpg" alt="Plaka Tespiti Örnek 5">
  <img width="32%" src="runs/detect/predict/203.jpg" alt="Plaka Tespiti Örnek 6">
</p>

<p align="center">
  <i>🔎 Kutular ile işaretlenmiş alanlar, modelin tespit ettiği plaka bölgeleridir.</i>
</p>

<hr>

## 📂 Proje Yapısı

```text
plaka_tespiti/
├── data/
│   ├── plate_dataset/          # Eğitim/doğrulama görselleri ve etiketleri
│   ├── plate_dataset.zip       # Sıkıştırılmış veri seti
│   └── config.yaml             # Veri seti yol ve sınıf tanımları
│
├── runs/
│   └── detect/
│       ├── yolo_detect/
│       │   └── weights/
│       │       └── best.pt     # ⭐ Eğitilmiş EN İYİ model ağırlığı
│       └── predict/            # Tahmin (test) çıktıları
│
├── plaka_tespiti.ipynb         # Ana notebook (eğitim + test)
├── .gitignore
└── README.md
```

<hr>

## ⚡ Hızlı Başlangıç / Test Et

Modeli **baştan eğitmenize gerek yoktur.** Hazır `best.pt` ağırlığını kullanarak herhangi bir araç görseli üzerinde saniyeler içinde plaka tespiti yapabilirsiniz.

### 1️⃣ Ultralytics Kütüphanesini Kurun

```bash
pip install ultralytics
```

### 2️⃣ Python ile Tahmin Yapın

```python
from ultralytics import YOLO

# Eğitilmiş en iyi modeli yükle
model = YOLO("runs/detect/yolo_detect/weights/best.pt")

# Bir araç görseli üzerinde plaka tespiti yap
results = model.predict(
    source="test_arac.jpg",   # Kendi görselinizin yolu
    save=True,                # Sonucu kutularla birlikte kaydet
    conf=0.5                  # Güven eşiği
)

print("✅ Sonuçlar 'runs/detect/predict/' klasörüne kaydedildi.")
```

### 3️⃣ Alternatif: Terminal (CLI) ile Tahmin

```bash
yolo detect predict model=runs/detect/yolo_detect/weights/best.pt source=test_arac.jpg conf=0.5
```

> 📁 Çıktı görselleri otomatik olarak `runs/detect/predict/` klasörü altında oluşturulur.

<hr>

## 🛠️ Ortam Hazırlığı ve Eğitim

Modeli sıfırdan eğitmek veya notebook'u incelemek isterseniz:

### Gereksinimler

```bash
pip install ultralytics jupyter
```

### Notebook'u Çalıştırma

1. Depoyu klonlayın ve klasöre girin.
2. `data/plate_dataset.zip` dosyasını `data/` klasörü içine çıkarın.
3. `data/config.yaml` içindeki veri yollarının doğru olduğundan emin olun.
4. Jupyter'ı başlatın ve ana dosyayı açın:

```bash
jupyter notebook plaka_tespiti.ipynb
```

Notebook içerisinde eğitim şu şekilde başlatılır:

```python
from ultralytics import YOLO

# Önceden eğitilmiş temel modelden başla
model = YOLO("yolov8n.pt")

# Kendi veri setimizle eğit
model.train(
    data="data/config.yaml",
    epochs=100,
    imgsz=640,
    name="yolo_detect"
)
```

Eğitim tamamlandığında en iyi ağırlık `runs/detect/yolo_detect/weights/best.pt` yoluna kaydedilir.

<hr>

## 🧰 Kullanılan Teknolojiler

| Teknoloji | Açıklama |
| :--- | :--- |
| **Python 3.10+** | Ana programlama dili |
| **Ultralytics YOLOv8** | Nesne tespiti (object detection) mimarisi |
| **PyTorch** | Derin öğrenme çatısı |
| **Jupyter Notebook** | Eğitim & test ortamı |

<hr>

<p align="center">
  Bu proje eğitim ve araştırma amaçlıdır. Katkılarınız ve önerileriniz için <b>issue</b> açabilirsiniz. ⭐
</p>
