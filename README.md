# Skin Cancer Detection with CNN & Transfer Learning

A deep learning project that classifies skin lesion images as **cancerous** or **non-cancerous** using Convolutional Neural Networks (CNN) and Transfer Learning (VGG16, ResNet50). Deployed as an interactive web application with Streamlit.

## Demo

Upload a skin lesion image and the model predicts whether it is cancerous or not in real time.

```
streamlit run app.py
```

## Results

| Model | Validation Accuracy |
|---|---|
| Custom CNN | ~93% |
| VGG16 (Transfer Learning) | ~85.7% |
| ResNet50 (ImageNet demo) | 95% on sample image |

## Project Structure

```
skin-cancer-detection/
├── Deri Kanseri Sınıflandırma.ipynb   # Training notebook (CNN + Transfer Learning)
├── app.py                              # Streamlit web application
├── Skin_Data/
│   ├── Cancer/                         # Cancerous skin lesion images
│   └── Non_Cancer/                     # Non-cancerous skin lesion images
└── requirements.txt
```

## Installation

```bash
pip install -r requirements.txt
```

## Usage

### Train the Model
Open and run the Jupyter notebook:
```bash
jupyter notebook "Deri Kanseri Sınıflandırma.ipynb"
```
This will train the model and save it as `my_cnn_model.h5`.

### Run the Web App
```bash
streamlit run app.py
```

## Dataset

- **Total images:** 288 (232 train / 56 validation)
- **Classes:** Cancer, Non_Cancer
- **Image size:** 170×170 px (custom CNN) / 224×224 px (VGG16)

## Models Used

- **Custom CNN:** Conv2D → MaxPooling → Dense layers
- **VGG16:** Pre-trained on ImageNet, fine-tuned for binary classification
- **ResNet50:** Pre-trained on ImageNet for general object recognition demo

## Tech Stack

- Python 3.x
- TensorFlow / Keras
- Streamlit
- OpenCV
- Pillow
- NumPy

## Note

The `my_cnn_model.h5` file is excluded from this repository due to its large size. Run the notebook to regenerate it before launching the Streamlit app.

---

## Türkçe Açıklama

### Deri Kanseri Tespiti — CNN ve Transfer Learning

Bu proje, deri lezyonu görüntülerini **kanserli** veya **kansersiz** olarak sınıflandıran derin öğrenme modellerini içermekte ve Streamlit ile web uygulaması olarak sunulmaktadır.

### Sonuçlar

| Model | Doğrulama Doğruluğu |
|---|---|
| Özel CNN | ~%93 |
| VGG16 (Transfer Learning) | ~%85.7 |
| ResNet50 (ImageNet demo) | %95 |

### Kurulum ve Kullanım

```bash
pip install -r requirements.txt
```

**Modeli Eğitmek İçin:**
```bash
jupyter notebook "Deri Kanseri Sınıflandırma.ipynb"
```

**Web Uygulamasını Başlatmak İçin:**
```bash
streamlit run app.py
```

### Veri Seti

- **Toplam görüntü:** 288 (232 eğitim / 56 doğrulama)
- **Sınıflar:** Cancer (Kanser), Non_Cancer (Kanser Değil)
- **Görüntü boyutu:** 170×170 piksel (Özel CNN) / 224×224 piksel (VGG16)

### Kullanılan Modeller

- **Özel CNN:** Conv2D → MaxPooling → Yoğun katmanlar
- **VGG16:** ImageNet üzerinde önceden eğitilmiş, ikili sınıflandırma için ince ayar
- **ResNet50:** ImageNet önceden eğitilmiş model ile genel nesne tanıma demosu

### Not

`my_cnn_model.h5` dosyası büyük boyutu nedeniyle repoya dahil edilmemiştir. Streamlit uygulamasını başlatmadan önce notebook'u çalıştırarak modeli yeniden oluşturun.

## Lisans

MIT License — Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.
