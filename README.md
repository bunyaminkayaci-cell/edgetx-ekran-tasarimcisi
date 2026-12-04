# EdgeTX Ekran Tasarımcısı

RadioMaster TX16S MK3 (800×480, EdgeTX 3.0+) için kendi ana ekranını sürükle-bırak ile tasarlayıp
kumandanın çalıştırabileceği bir Lua widget'ına (`/WIDGETS/<AD>/main.lua`) çeviren Windows programı.

- Telemetri değerleri, çubuk göstergeler, zamanlayıcı, anahtar durumu, yapay ufuk
- Pitch / roll / yaw ile dönen 3B helikopter modeli, arm olunca dönen rotor
- Kumandada tam ekranda dokunarak sensör ve uyarı eşiği değiştirme
- Tek tıkla SD karta yazma

## Kurulum

1. [Releases](../../releases/latest) sayfasından `EdgeTX-Ekran-Tasarimcisi-Kurulum-x.y.z.exe` dosyasını indir.
2. Çift tıkla. Windows "bilgisayarınızı korudu" derse **Ek bilgi → Yine de çalıştır**.
3. Yönetici izni gerekmez.

## Güncelleme

Program her açılışta bu deponun son sürümünü (`latest.json`) kontrol eder. Yeni sürüm varsa indirir,
SHA-256 ile doğrular ve kendini güncelleyip yeniden açar. Elle bir şey yapmana gerek yoktur.
