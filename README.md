# EdgeTX Screen Designer · EdgeTX Ekran Tasarımcısı

**[English](#english) · [Türkçe](#türkçe)**

[![Download for Windows](https://img.shields.io/badge/Download-Windows%20installer-f2a23a?style=for-the-badge)](https://github.com/bunyaminkayaci-cell/edgetx-ekran-tasarimcisi/raw/guncelleme/EdgeTX-Ekran-Tasarimcisi-Kurulum.exe)

![EdgeTX Screen Designer](docs/screenshot.png)

---

## English

Design your own main screen for **RadioMaster TX16S MK3** (800×480 colour screen, EdgeTX 3.0+) with drag and drop, and turn it into a Lua widget the radio can run (`/WIDGETS/<NAME>/main.lua`). No coding needed.

### New in 1.7

- **Full-screen design with its own top bar, trims and sliders:** the widget draws the model name, flight mode, signal bars, radio battery and clock itself, plus the 4 trims and the S1/S2/LS/RS sliders. Turn off EdgeTX's own top bar and trims and everything looks like one design.
- **Themes:** Night, Cockpit, Ocean, Forest, Carbon and Daylight (readable in the sun), applied to the whole design with one click.
- All templates updated to the new full-screen layout.

### New in 1.6

- **Fast, smooth screens on EdgeTX 2.11 and newer:** the widget uses EdgeTX's LVGL system, so the screen is built once and only changed values are redrawn. No stutter and no "CPU limit" errors. EdgeTX 2.10 and older can still get the classic code.
- **Ring gauges**, **rounded corners** and a new **FPV / Drone template**
- Changing a value on the radio now opens EdgeTX's own source picker window

![FPV template on the radio](docs/fpv.png)

### Features

- **Telemetry elements:** top bar, trims, sliders, values, ring gauges, bar gauges, timers, switch states, flight mode, model name, clock, radio battery, text, boxes, images
- **Warnings:** a value turns a warning colour (and can blink) when it goes below or above a threshold, e.g. a low battery
- **Artificial horizon** that moves with pitch and roll
- **3D helicopter model** that rotates with pitch, roll and yaw, viewed from behind; the rotor spins up when the model is armed
- **Edit on the radio:** in full-screen mode, tap a value to choose its sensor and warning threshold directly on the radio (saved per model)
- **Ready-made templates:** FPV / drone, Rotorflight helicopter, helicopter with 3D model, airplane, airplane with artificial horizon
- **True-size preview** matching the radio's fonts, plus a **radio CPU meter** so the widget stays within EdgeTX's Lua limit
- **One click to SD card:** writes the widget straight to the radio's SD card
- **8 languages** (English, Türkçe, Deutsch, Español, Français, Italiano, Português, Русский) and **your own language files**
- **Automatic updates:** the program checks for a new version every time it starts and updates itself

### Download and install

1. Download **[EdgeTX-Ekran-Tasarimcisi-Kurulum.exe](https://github.com/bunyaminkayaci-cell/edgetx-ekran-tasarimcisi/raw/guncelleme/EdgeTX-Ekran-Tasarimcisi-Kurulum.exe)** (Windows 10/11, about 85 MB).
2. Double-click it. If Windows says "Windows protected your PC", click **More info → Run anyway** (the installer is not code-signed).
3. No administrator rights are needed. A desktop and Start menu shortcut are created.

### Putting the screen on the radio

1. Connect the radio by USB and choose **USB Storage (SD)**.
2. In the program press **Create Lua → Write to SD card** and pick the SD card's root folder.
3. On the radio open **Screen settings**, add a main view with the **1×1** layout and turn off the top bar, sliders, trims and flight mode.
4. Tap the zone and pick your widget. Long-press it and choose **Full screen** to edit values on the radio.

Sensor names must match the radio's **Model → Telemetry** page. Run **Discover new** there first.

### Translating into another language

Choose **Add language / translate…** in the language menu, download the translation template, translate the values and load the file back. Missing texts fall back to English.

### Support

If this program is useful to you, you can support its development with the **Sponsor** button at the top of this page or the **Support ♥** button in the program.

---

## Türkçe

**RadioMaster TX16S MK3** (800×480 renkli ekran, EdgeTX 3.0+) için kendi ana ekranını sürükle-bırak ile tasarla ve kumandanın çalıştırabileceği bir Lua widget'ına (`/WIDGETS/<AD>/main.lua`) çevir. Kod yazmak gerekmez.

### 1.7'deki yenilikler

- **Kendi üst çubuğu, trimleri ve sürgüleri olan tam ekran tasarım:** widget model adını, uçuş modunu, sinyal çubuklarını, kumanda pilini ve saati kendisi çizer; 4 trimi ve S1/S2/LS/RS sürgülerini de gösterir. EdgeTX'in kendi üst çubuğunu ve trimlerini kapatınca her şey tek bir tasarım gibi görünür.
- **Temalar:** Gece, Kokpit, Okyanus, Orman, Karbon ve Gündüz (güneşte okunur); tek tıkla bütün tasarıma uygulanır.
- Bütün şablonlar yeni tam ekran düzene göre güncellendi.

### 1.6'daki yenilikler

- **EdgeTX 2.11 ve üstünde hızlı, akıcı ekranlar:** widget EdgeTX'in LVGL sistemini kullanır; ekran bir kez kurulur, sadece değişen değerler yeniden çizilir. Takılma ve "CPU limit" hatası olmaz. EdgeTX 2.10 ve öncesi için klasik kod hâlâ seçilebilir.
- **Halka göstergeler**, **yuvarlak köşeler** ve yeni **FPV / Drone şablonu**
- Kumandada bir değeri değiştirmek artık EdgeTX'in kendi kaynak seçme penceresini açar

### Özellikler

- **Telemetri öğeleri:** üst çubuk, trimler, sürgüler, değerler, halka göstergeler, çubuk göstergeler, zamanlayıcılar, anahtar durumları, uçuş modu, model adı, saat, kumanda pili, metin, kutular, resimler
- **Uyarılar:** bir değer eşiğin altına ya da üstüne geçince uyarı rengine döner, istersen yanıp söner (örneğin düşük pil)
- Pitch ve roll ile hareket eden **yapay ufuk**
- Pitch, roll ve yaw ile dönen, arkadan görünen **3B helikopter modeli**; model arm edilince rotor dönmeye başlar
- **Kumandada değiştirme:** tam ekranda bir değere dokunup sensörünü ve uyarı eşiğini doğrudan kumandadan seç (her model için ayrı saklanır)
- **Hazır şablonlar:** FPV / drone, Rotorflight helikopter, 3B modelli helikopter, uçak, yapay ufuklu uçak
- Kumandanın fontlarıyla aynı **gerçek boyutlu önizleme** ve widget'ın EdgeTX Lua sınırında kalması için **kumanda CPU göstergesi**
- **Tek tıkla SD kart:** widget'ı doğrudan kumandanın SD kartına yazar
- **8 dil** (Türkçe, English, Deutsch, Español, Français, Italiano, Português, Русский) ve **kendi dil dosyan**
- **Otomatik güncelleme:** program her açılışta yeni sürümü kontrol eder ve kendini günceller

### İndirme ve kurulum

1. **[EdgeTX-Ekran-Tasarimcisi-Kurulum.exe](https://github.com/bunyaminkayaci-cell/edgetx-ekran-tasarimcisi/raw/guncelleme/EdgeTX-Ekran-Tasarimcisi-Kurulum.exe)** dosyasını indir (Windows 10/11, yaklaşık 85 MB).
2. Çift tıkla. Windows "bilgisayarınızı korudu" derse **Ek bilgi → Yine de çalıştır**'a tıkla (kurulum dosyası imzasız).
3. Yönetici izni gerekmez. Masaüstüne ve Başlat menüsüne kısayol eklenir.

### Ekranı kumandaya yüklemek

1. Kumandayı USB ile bağla ve **USB Storage (SD)** seç.
2. Programda **Lua oluştur → SD karta yaz**'a bas ve SD kartın kök klasörünü seç.
3. Kumandada **Ekran ayarları**'nı aç, **1×1** düzenli bir ana ekran ekle; üst bar, kaydırıcılar, trimler ve uçuş modunu kapat.
4. Bölmeye dokunup widget'ını seç. Değerleri kumandadan değiştirmek için widget'a uzun bas ve **Tam ekran**'ı seç.

Sensör adları kumandadaki **Model → Telemetri** sayfasındaki adlarla aynı olmalı. Önce orada **Yeni sensörleri bul**'u çalıştır.

### Başka bir dile çevirmek

Dil menüsünden **Dil ekle / çeviri…**'yi seç, çeviri şablonunu indir, metinleri çevir ve dosyayı geri yükle. Eksik kalan metinler İngilizce görünür.

### Destek

Program işine yaradıysa, bu sayfanın üstündeki **Sponsor** düğmesiyle ya da programdaki **Destek ol ♥** düğmesiyle geliştirilmesine destek olabilirsin.
