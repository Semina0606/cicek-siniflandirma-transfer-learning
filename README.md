# cicek-siniflandirma-transfer-learning
TensorFlow ve MobileNetV2 kullanılarak Transfer Learning yöntemiyle geliştirilmiş 5 sınıflı çiçek türü sınıflandırma uygulaması.
# 🌸 Transfer Learning ile Çiçek Türü Sınıflandırma

Bu proje, **TensorFlow/Keras** ve önceden eğitilmiş **MobileNetV2** modeli kullanılarak Transfer Learning yöntemiyle geliştirilmiş bir görüntü sınıflandırma uygulamasıdır.

## 📊 Veri Seti
TensorFlow'un açık kaynaklı **Flower Photos** veri seti kullanılmıştır (~3.670 görüntü, %80 eğitim / %20 doğrulama):
- `daisy` (Papatya)
- `dandelion` (Karahindiba)
- `roses` (Gül)
- `sunflowers` (Ayçiçeği)
- `tulips` (Lale)

## 🧠 Model ve Eğitim Sonuçları
- **Temel Model:** MobileNetV2 (ImageNet ağırlıkları, dondurulmuş katmanlar)
- **Eğitim Süresi:** 5 Epoch
- **Eğitim Doğruluğu (Accuracy):** %92.00
- **Doğrulama Doğruluğu (Val Accuracy):** %88.28

## 🛠️ Kullanılan Teknolojiler
- Python
- TensorFlow & Keras
- NumPy & Matplotlib
- Google Colab
