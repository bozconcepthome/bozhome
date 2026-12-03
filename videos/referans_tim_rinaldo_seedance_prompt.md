# Referans: Tim Rinaldo, "Seedance 2.5 is CRAZY" (Higgsfield Seedance 2.5)

Bu prompt, videonun altında kayan yazıdan kare kare okunarak çıkarıldı. Metin birebir aktarıldı.

**Girdi (INPUT):** Tek bir yüz fotoğrafı. Düz gri fonda, karşıdan çekilmiş, vesikalık tarzı bir portre.
**Tahmini ayarlar:**
- Model: Seedance 2.5, Reference to Video
- Süre: **30 sn**
- Oran: 9:16
- Referans: `image_references` olarak 1 yüz fotoğrafı

## Prompt (birebir)

```
**0–3 sec**
Drone starts high above the Burj Khalifa.
Camera smoothly flies downward beside the tower.
Massive Dubai skyline glowing below.
Thousands of city lights fill the background.

**3–6 sec**
Drone continues descending toward the freeway.
Camera smoothly tilts forward.
A Bugatti appears below traveling extremely fast.
Dubai skyscrapers surround the highway.

**6–9 sec**
Wide drone shot follows the Bugatti.
Glossy body reflects the Dubai lights.
The Bugatti accelerates down the freeway.
Burj Khalifa visible in the distance.

**9–12 sec**
Drone smoothly flies alongside the Bugatti.
Camera moves toward the rolled-down driver's window.
I am clearly visible inside.
Dubai skyline rushes past behind me.

**12–15 sec**
Close-up through the open window.
I drive confidently while looking forward.
City lights reflect across the Bugatti.
Background has strong cinematic motion blur.

**15–18 sec**
Interior close-up of me driving.
Close-up of my hands gripping the steering wheel.
Close-up of the luxury dashboard.
Dubai lights move across my face.

**18–21 sec**
Cinematic rearview mirror shot from inside the car.
My face is clearly visible in the mirror.
The Dubai freeway stretches behind me.
Skyscrapers glow through the rear windshield.

**21–24 sec**
Low drone shot beside the Bugatti.
The car accelerates rapidly down the freeway.
Wheels spin as city lights streak past.
Glossy body reflects the surrounding lights.

**24–27 sec**
Drone rises high above the freeway.
Bugatti races through the illuminated Dubai city.
Burj Khalifa appears prominently in the background.
Massive skyline fills the frame.

**27–30 sec**
Drone smoothly descends toward the Bugatti.
Close-up through the open window of me driving.
Cut to the Bugatti headlights.
Final rear tracking shot as the Bugatti speeds away.
Camera pulls back into a massive aerial view of Dubai.
```

## Notlar
- Promptta "I / me / my" geçiyor. Seedance bunları yüklenen yüz fotoğrafındaki kişiyle eşleştiriyor. Daha garanti sonuç için başına `@Image 1 is me (the driver).` satırı eklenebilir.
- Yapısı: her 3 saniyelik blokta 4 kısa cümle var. Birinci cümle kamera hareketi, ikincisi özne veya aksiyon, üçüncüsü ve dördüncüsü ışık veya arka plan detayı. Boz ürün videoları için de aynı şablon kullanılabilir.
- Videodaki "Bugatti" ve logosu üçüncü taraf markasıdır. Kendi reklamlarımızda başka markaların ürün ve logolarını kullanmayalım.
