# Pelagos · Okyanus Simülasyonu

`index.html` tek başına çalışır: WebGL2 + saf JavaScript, harici kütüphane yok. Dosyayı tarayıcıda açman yeterli.
Gereksinim: WebGL2 ve `EXT_color_buffer_float` (güncel Chrome/Edge/Firefox/Safari). Desteklenmiyorsa Türkçe hata mesajı gösterir.

Model: GPT-6.3 Astra (Hermes alt ajanı) tarafından üretildi, Hermes tarafından doğrulandı.

## Fizik / teknik
- **Tessendorf FFT okyanusu** — dalga alanı GPU'da (fragment shader ile ping-pong IFFT) her karede yeniden hesaplanır; 128 / 256 / 512 çözünürlük.
- **JONSWAP spektrumu** — rüzgâr hızı + rüzgâr mesafesinden (fetch) tepe frekansı ve α hesaplanır; yönsel yayılım.
- **Soluğan (swell)** bileşeni, ayrı yön ve yükseklik.
- **Sonlu derinlik dağılım bağıntısı** (`ω² = gk·tanh(kh)`) — su derinliği ayarlanabilir.
- **Choppy dalgalar** — yatay yer değiştirme (Dx, Dz) ile sivri tepeler.
- **Köpük** — dalga kırılmasına bağlı beyaz köpükler, rüzgârla artar.
- **Işık** — Fresnel yansıma, GGX güneş parlaması, dalga tepelerinde ışık geçirgenliği (translucency), Mie saçılımlı gökyüzü, bulutlar, gün doğumu/batımı, gece yıldızlar ve ay, ufukta sis.
- **Şamandıra** — dalga yüzeyine göre yüzer ve yalpalar, ışıklı.
- Arayüzde Beaufort sınıfı, rüzgâr hızı, belirgin dalga yüksekliği (Hs) ve tepe periyodu canlı gösterilir.

## Kontroller
| Eylem | Tuş |
|---|---|
| Bakış / yakınlaşma | Sürükle / tekerlek / sıkıştır |
| Serbest uçuş | W A S D, Q / E (alçal / yüksel) |
| Oynat / duraklat | Boşluk |
| Arayüzü gizle / kamerayı sıfırla | H / R |
| Ekran görüntüsü kaydet | P |

**Ayarlar** panelinde: Beaufort 0–12 hazır deniz durumları, rüzgâr hızı/yönü, rüzgâr mesafesi, dalga sivriliği, soluğan yüksekliği/yönü, su derinliği, köpük, günün saati, bulut örtüsü, kamera modu, görüş açısı, kalite. Ayrıca okyanus sesi ve zaman hızı.

## Doğrulama
Headless Chromium (SwiftShader) ile test edildi: FFT 128/256/512, kamera ve klavye, ses, PNG dışa aktarma, mobil görünüm, WebGL bağlam kaybı/geri yükleme, `file://` ile doğrudan açılış ve desteklenmeyen tarayıcı mesajı. Shader derleme hatası yok. Ekran görüntüleri `screenshots/` klasöründe.
