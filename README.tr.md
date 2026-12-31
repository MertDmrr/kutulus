# KUTULUŞ

[English](README.md) | **Türkçe**

Unity 6 ile yapılmış 3B üçüncü şahıs aksiyon oyunu. Sökülmeyi reddeden küçük robot TİN'i yönetirsin. Altı dakika içinde beş kontrol kulesini yık, dev robot TUNGA'yı durdur ve bölgeyi temizle.

### [▶ Tarayıcıda oyna](https://mertdmrr.github.io/kutulus/)

Fare ve klavyeyle, masaüstü tarayıcıda oynaman önerilir. Oyun yaklaşık 180 MB olduğu için ilk açılış biraz sürer.

![Lav nehri üzerindeki köprüde çatışma](Gorseller/lav_koprusu.jpg)

## Özellikler

- **Düşmanlar:** İki türde 19 robot. Menzilliler siper alıp seri ateş eder, yakın dövüşçüler depar atar ve ıskalayınca sersemler. Devriye gezer, oyuncuyu görerek ve duyarak fark eder, izini kaybedince devriyeye dönerler.
- **Boss:** Son kule yıkılınca TUNGA ortaya çıkar. Yakında yere vurur, uzakta hücum eder; zayıf noktası göğsündedir.
- **Yıkım:** Kuleler, duvarlar ve kasalar vuruldukları yerden gerçek parçalara ayrılır.
- **Alan:** Yaklaşık 200 x 200 m tek sahne, lav nehri ve beş köprü.
- **Sunum:** Açılış ve bitiş sinematikleri, Türkçe seslendirme, duruma göre değişen müzik, mini harita ve görev listesi.
- **Performans:** Üç kalite seviyesi ve kare hızına göre ayarlanan sahne çözünürlüğü.

## Kontroller

| Tuş | İşlev |
|---|---|
| W A S D, Shift, Space | Hareket, koşma, zıplama |
| Fare, sol / sağ tık | Kamera, ateş / nişan |
| E | Şok dalgası ya da arkadan sessiz indirme |
| C | Kayma |
| M, P | Harita, duraklat |

## Teknik

Unity 6 (6000.2.11f1), C#, URP, NavMesh, Input System, WebGL ve Windows sürümleri. Bu depoda oynanabilir web sürümü var, Unity projesi henüz açık değil.

## Kim ne yaptı

İstanbul Beykent Üniversitesi 3B Oyun Geliştirme Stüdyosu dersi final projesi, Aralık 2026.

- **Mert Demir:** oyun tasarımı, karakter çizimleri (Illustrator), sahne düzeni, yönlendirme, test ve iyileştirme.
- **Yapay zekâ desteği:** C# kodu, shader'lar, 3B modeller, dokular, arayüz görselleri, ses ve müzik Claude ile, MCP for Unity ve Blender kullanılarak üretildi.

## Kaynaklar

- Seslendirme: Piper TTS (tr_TR-fahrettin-medium, CC0), sherpa-onnx (Apache 2.0)
- Yazı tipleri: Orbitron ve Rajdhani (SIL Open Font License)
