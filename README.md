# Kutuphane Chatbot (PyQt5 — Offline FAQ)

Kütüphane hizmetleri ve politikaları hakkında sık sorulan sorulara hızlı erişim sağlayan PyQt5 tabanlı etkileşimli masaüstü chatbot uygulaması.

## Özellikler

- Masaüstü sohbet arayüzü (PyQt5)
- Kategori bazlı soru-cevap sistemi
- `difflib.SequenceMatcher` ile bulanık metin eşleştirme ve benzer soru önerileri
- Tamamen çevrimdışı (`faq.json`) çalışma

## Teknik Mimari

- `chatbot_window.py`: GUI ve kullanıcı etkileşimlerini yönetir
- `chatbot_logic.py`: Temel chatbot işlevselliği ve soru eşleştirme
- `faq.json`: Kategorize edilmiş soru ve cevapları saklar

## Kurulum

1. Depoyu klonlayın:
   ```bash
   git clone https://github.com/Berkayselcukogluu/chatbot_kutuphane2.git
   cd chatbot_kutuphane2
   ```

2. Gerekli bağımlılıkları yükleyin:
   ```bash
   pip install -r requirements.txt
   ```

3. Uygulamayı çalıştırın:
   ```bash
   python chatbot_window.py
   ```

## Kullanım

1. Uygulamayı başlatın.
2. Ana menüden bir kategori seçin veya doğrudan kendi sorunuzu yazın.
3. Yanıtı görüntüleyin ve takip seçenekleriyle devam edin.

## Bağımlılıklar

- Python 3.8+
- PyQt5

![image](https://github.com/user-attachments/assets/1538de33-46f7-4f96-a451-479940820ea5)
