# 📡 Afet Sonrası Bağımsız Haberleşme Ağı  
### *LoRa + Mini Cihaz + Çift Mobil Uygulama + SMS-Tarzı Mesajlaşma*

Bu proje, deprem ve büyük afetlerde GSM altyapısı tamamen çöktüğünde bile çalışabilen,  
LoRa tabanlı mini cihazlar ve iki ayrı mobil uygulama ile oluşturulmuş **bağımsız bir acil durum iletişim sistemidir.**

---

# 🧭 Projenin Amacı

Afetlerde:

- GSM kuleleri çöker  
- İnternet kesilir  
- İnsanlar yardım çağrısı gönderemez  
- Arama kurtarma ekipleri bilgi alamaz  

Bu proje, **telekomdan tamamen bağımsız**, düşük maliyetli, uzun menzilli ve taşınabilir bir **acil iletişim ağı** sağlar.

Amaç:
- 📍 Hayatta kalanların konumunu iletmek  
- 📍 SMS benzeri kısa mesajları göndermek/almak  
- 📍 AFAD ve kurtarma ekiplerine gerçek zamanlı veri sağlamak  
- 📍 İletişimi kesintisiz hale getirmek  

---

# 🧩 Sistem Bileşenleri

## 1️⃣ Sivil Mobil Uygulaması (Citizen App)
Kullanıcı:

- Konum bilgisini gönderir  
- Alive Ping (10–60 saniyede bir)  
- “Yardıma ihtiyacım var” mesajı  
- SMS tarzı kısa mesaj  
- İnternet yoksa → otomatik LoRa Mini Cihazına geçiş  

Teknolojiler:
- Android (Jetpack Compose)  
- BLE (Bluetooth Low Energy)  

---

## 2️⃣ Mini Cihaz (Portable LoRa Device)

Telefon kılıfı/cüzdan içine yerleştirilen ultra taşınabilir bir iletişim modülüdür.

**Bileşenler:**
- ESP32  
- LoRa SX1278  
- Mikro anten  
- Li-Po ince pil  
- Darbeye dayanıklı PCB  

**Görevleri:**
- Telefondan Bluetooth ile veri alır  
- LoRa üzerinden AFAD cihazlarına gönderir  
- Gerektiğinde LoRa Mesh üzerinden sinyal aktarır  

**Avantajları:**
- GSM’e ihtiyaç yok  
- 2–10 km şehir içi / 15+ km açık alan menzili  
- Kılıfa takıldığı için her zaman kullanıcının yanında  
- Depremde kırılmaz, su geçirmez kapaklı  

---

## 3️⃣ AFAD / Arama Kurtarma Uygulaması (Rescue App)

Bu uygulama **mobil baz istasyonu görevi görür**.

**Özellikler:**
- LoRa USB Dongle ile sinyalleri alır  
- Sinyalleri çözümler  
- Konumu haritada gösterir  
- Kullanıcıya geri kısa mesaj gönderebilir  
- Yardım çağrılarını listeleyip sıralar  
- Yoğunluk analizi  
- Ekip yönlendirme  

---

# 🔀 Çalışma Modları

## 🟩 1) Normal Mod (İnternet Varken)

Telefon → İnternet → Sunucu → Komuta Merkezi

---

## 🟦 3) Mesh Mod (Baz da yoksa)


Tamamen bağımsız bir ağ oluşur.

---

# 📨 LoRa ile SMS-Tarzı Mesajlaşma

LoRa düşük bant genişliğine sahiptir, ancak **kısa mesajlar** mükemmel çalışır.

Gönderilebilir örnek metinler:

- “İyiyim.”  
- “Enkaz altındayım.”  
- “3 kişiyiz, yardım lazım.”  
- “Konumum: 41.0, 29.0.”  

AFAD da geri mesaj gönderebilir:

- “Konumunu aldık, ekip geliyor.”  
- “Bulunduğun yerde kal.”  

**Mesaj paket yapısı:**


---

# 📡 LoRa Teknolojisinin Avantajları

- İnternet veya GSM gerektirmez  
- 2–15+ km menzil  
- Çok düşük güç tüketimi  
- Afet sonrası en güvenilir iletişim yöntemi  
- Mesh ağı oluşturabilir  
- Kısa mesaj ve konum için ideal  

---

# 📦 Mini Cihaz Tasarımı

**Boyut:**  
Kredi kartından biraz küçük – 4–6 mm kalınlık.

**Yerleşim:**  
Telefon kılıfının arkasındaki kartlık slotuna yerleştirilir.

**Neden kılıf içinde?**  
- Kullanıcı cihazı sürekli yanında taşır  
- Bluetooth mesafe sorunu çözülür  
- Depremde kırılmaz  
- Taşımak kolay ve doğal  

---

# 🧠 Projenin Yenilikçi Yönleri

- Türkiye’de benzeri olmayan bir bağımsız afet iletişim sistemi  
- sivil → LoRa → AFAD arasında çift yönlü mesajlaşma  
- Telefon kılıfı içine entegre mini cihaz fikri  
- GSM tamamen çökse bile çalışabilir  
- Donanım + yazılım + iletişim teknolojisi tek projede birleşiyor  
- Çok düşük maliyetli, taşınabilir, ölçeklenebilir  

---

# 📍 Kullanım Alanları

- Okullar  
- Apartmanlar / siteler  
- AFAD, UMKE, gönüllü ekipler  
- Yalnız yaşayan bireyler  
- Yüksek deprem riski olan tüm bölgeler  

---

# 🛠️ Donanım Listesi

### Mini Cihaz:
- ESP32 WROOM  
- SX1278 LoRa modülü  
- 1000 mAh Li-Po pil  
- TP4056 şarj devresi  
- Mikro anten  
- Custom PCB  

### AFAD Cihazı:
- LoRa USB Dongle (868 MHz)  
- Android tablet/telefon  
- Rescue App  

---

# 📐 Sistem Mimarisi (Özet)

Sivil Uygulaması
↓ Bluetooth
Mini LoRa Cihazı
↓ LoRa
AFAD Rescue App
↓
Harita – Veri – Ekip Yönlendirme


---

# 🚀 Yol Haritası

- [ ] Mini cihaz prototipi  
- [ ] LoRa iletişim testleri  
- [ ] Sivil uygulaması temel sürüm  
- [ ] Rescue uygulaması temel sürüm  
- [ ] SMS tarzı mesajlaşma  
- [ ] Mesh iletişim prototipi  
- [ ] Sunum & demo  
- [ ] Yarışma teslimi  

---

# 📄 Lisans
MIT License

---

# 👤 Geliştirici
**Buğra Akdemir**  
Afet Teknolojileri – LoRa Tabanlı Haberleşme Sistemleri  

