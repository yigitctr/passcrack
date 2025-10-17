# Pass Cracker (demo)

Bu proje tarayýcý Web Worker kullanarak basit bir MD5 parola kýrýcý demosudur. Sadece eðitim amaçlýdýr. Gerçek sistemlere karþý izinsiz kullaným yasa dýþýdýr.

Hýzlý kullaným:
- `index.html` dosyasýný bir HTTP sunucusunda açýn (tarayýcýlar workerleri file:// üzerinden kýsýtlayabilir).
- Ýþçi sayýsý, maksimum parola uzunluðu ve hedef MD5 hash girin, "Baþlat"a týklayýn.

Notlar:
- Proje demo amaçlýdýr; MD5 hesaplama ve ana döngü performansý geliþtirilebilir.
- Yasal uyarý: Bu araç yalnýzca eðitim / yetkili testler içindir.

Geliþtirme fikirleri:
- UI iyileþtirmeleri, duraklatma/devam ettirme, ilerleme tahmini, farklý hash algoritmalarý (SubtleCrypto) veya WebAssembly ile hýzlandýrma.
