# Şehir Dayanıklılık Simülatörü

Afet, deprem ve yol kapanması senaryolarında kent içi yol ağının, hastanelerin ve toplanma alanlarının kırılganlığını kriz anından önce test etmek için geliştirilmiş web tabanlı **Afet Planlama ve Erişilebilirlik Karar Destek Sistemi**.

Pilot uygulama **Kadıköy** ilçesi üzerinde **19.008 konut binası** ve **67 hastane** verisiyle çalışmaktadır; açık harita (OpenStreetMap) ve kurum verileriyle beslenen modüler yapısı sayesinde farklı ilçe ve şehirlere uyarlanabilir.

## Temel Özellikler

* **Trafik ve Kısmi Yol Kapatma Senaryoları:** Saatlik trafik profili ve canlı trafik (TomTom API) desteği; yolun tamamını, tek bir parçasını, iki sokak arasını veya bir enkaz/çökme noktasının çevresini kapatıp etkiyi anlık ölçme.
* **Yaya Tahliye Rotası:** Seçilen herhangi bir noktadan yürüyerek ulaşılabilecek en yakın 3 toplanma alanını ve varış sürelerini hesaplama.
* **Toplanma Alanı Kapasite Analizi:** Kişi başı 2 m² standardına göre toplanma alanlarının doluluk ve yeterlilik analizi.
* **Hastane Yatak Kapasitesi ve Taşma Modeli:** Afet anında başvuran nüfus ve boş yatak oranlarına göre en yakın hastane dolduğunda diğer hastanelere yönlenme ve boş yatağa ulaşma süresi hesabı.
* **Afet Sonrası Yol Kapanma Simülasyonu:** Yol tipi, yanındaki bina kat yüksekliği ve afet şiddetine göre olasılıksal (Monte Carlo) enkaz kaynaklı yol kapanma ve en kırılgan mahalle analizi.
* **Yeni Tesis Yeri Önerisi:** Erişim süresini en çok iyileştirecek yeni acil servis / tesis konumlarını harita üzerinde önerme.
* **Dayanıklılık Eğrisi ve Raporlama:** Yol ağının kırılma eşiğini analiz etme ve tüm sonuçları tek tıkla çok sayfalı Excel raporu olarak dışa aktarma.

## Proje Yapısı

* `sehir-simulator-backend/` — Python & FastAPI tabanlı simülasyon, ağ analizi ve API servisi
* `sehir-simulator-frontend/` — React, Vite ve Leaflet tabanlı etkileşimli harita ve kullanıcı arayüzü
* `sehir-simulator-infrastructure/` — Docker ve Nginx dağıtım yapılandırmaları

## Yerel Kurulum ve Çalıştırma

### 1. Backend
```bash
cd sehir-simulator-backend
pip install -r requirements.txt
uvicorn api.main:app --host 127.0.0.1 --port 8000
```

### 2. Frontend
```bash
cd sehir-simulator-frontend
npm install
npm run dev
```

Tarayıcıdan `http://localhost:5173` adresine giderek uygulamayı açabilirsiniz.
