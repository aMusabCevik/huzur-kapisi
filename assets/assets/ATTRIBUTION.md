# Kaynaklar ve Lisanslar

Bu uygulamada kullanılan veri, yazı tipi ve ses kaynakları aşağıda listelenmiştir.

## Kur'an-ı Kerim Arapça Metni
- **Kaynak:** Tanzil Projesi — https://tanzil.net (Uthmani metin)
- **Lisans:** Creative Commons Attribution 3.0 (CC BY 3.0). Metin değiştirilmeden (verbatim) kullanılmıştır; yalnızca baştaki/sondaki boşluklar temizlenmiş ve sûrelerin ilk âyetinin başına eklenmiş besmele ayrı gösterilmek üzere ayrılmıştır.
- Telif hakkı: Tanzil Project, tanzil.net. Metnin değiştirilmesi yasaktır; kaynağa atıf yapılması gerekir.

## Türkçe Mealler
- **Elmalılı Hamdi Yazır meali** (`tr.yazir`) ve **Diyanet İşleri meali** (`tr.diyanet`)
- **Kaynak:** Tanzil Projesi çeviri koleksiyonu (https://tanzil.net/trans/), AlQuran Cloud API üzerinden alınmıştır.
- **Lisans:** Tanzil çevirileri yalnızca ticari olmayan (non-commercial) kullanım içindir; çevirilerin telif hakları ilgili sahiplerine aittir.

## API ve Meta Veriler
- **AlQuran Cloud** — https://alquran.cloud (https://api.alquran.cloud): Arapça metin, mealler, sûre bilgileri (cüz, sayfa, nüzul yeri).
- **Quran.com** — https://quran.com (https://api.quran.com/api/v4): Türkçe sûre adları.

## Türkçe Okunuş (Çeviriyazı)
- **Muhammet Abay** çeviriyazısı (`tr.transliteration`), Tanzil / AlQuran Cloud üzerinden. Okumayı kolaylaştırmak için akademik işaretler (ḥ, ḳ, ẕ vb.) sade harflere çevrilmiştir.

## Yazı Tipleri
- **KFGQPC Uthmanic Script HAFS (Sürüm 0.18, 2019)** ve **KFGQPC Uthman Taha Naskh** — Kral Fahd Mushaf Matbaası (King Fahd Glorious Qur'an Printing Complex), https://fonts.qurancomplex.gov.sa. Ücretsiz kullanım ve dağıtım lisansıyla (assets/fonts/KFGQPC-LICENSE.txt), değiştirilmeden kullanılmıştır.
- **Scheherazade New** — SIL International. SIL Open Font License 1.1 (`assets/fonts/ScheherazadeNew-OFL.txt`)
- **Amiri Quran** — The Amiri Quran Project Authors (https://github.com/aliftype/amiri)
- **Lisans:** SIL Open Font License 1.1 (OFL). Lisans metni: `assets/fonts/OFL.txt`

## Ses Kayıtları
- **EveryAyah** — https://everyayah.com: Âyet âyet kıraat ses kayıtları. Kayıtların hakları ilgili kâriler ve yayıncılara aittir; ücretsiz ve ticari olmayan kullanım amacıyla sunulmaktadır.

## Kelime Kelime Zamanlama ve Sûre Tilavetleri
- **Kelime zamanlamaları:** quran-word-align, Voltaro Studio (CC BY 4.0), mp3quran.net kayıtları ve ayet zamanlamaları üzerinde.
  - Veri seti: https://huggingface.co/datasets/voltarostudio/quran-word-timings-mp3quran — Araç: https://github.com/voltarostudio/quran-word-align
  - **Lisans:** Creative Commons Attribution 4.0 (CC BY 4.0). Veriler uygulamanın metnine uyarlanmıştır: kelime numaraları uygulamadaki kelime bölünmesine eşlenmiş (ör. بَعْدَمَا / لَّوْ مَا), tekrar okunan kelimelerde ilk okunuş alınmış, sırası bozuk birkaç âyet sınırı düzeltilmiş ve milisaniye cinsinden yeniden biçimlendirilmiştir (`tool/build_timings.py`).
- **Tilavetler ve ayet zamanlamaları:** mp3quran.net — https://www.mp3quran.net. Kayıtların hakları ilgili kârilere aittir.

## Ek Mealler
Aşağıdaki mealler fawazahmed0/quran-api (https://github.com/fawazahmed0/quran-api) üzerinden alınmıştır; asıl kaynak her mealin yanında belirtilmiştir. Metinlere yalnızca tipografik düzeltme uygulanmıştır (baştaki/sondaki boşluklar, ´ ve ’ ‘ işaretlerinin düz kesme işaretine çevrilmesi, fazla boşlukların tekleştirilmesi); içerik değiştirilmemiştir (`tool/build_meals.py`).
- **Fî Zılâli'l-Kur'ân (Seyyid Kutub)** (`tur_fizilalilkuran`) — qurandatabase.org, fawazahmed0/quran-api üzerinden
- **Hasan Basri Çantay** (`tur_hasanbasricanta`) — qurandatabase.org, fawazahmed0/quran-api üzerinden
- **Diyanet Vakfı** (`tur_diyanetvakfi`) — tanzil.net, fawazahmed0/quran-api üzerinden
- **Süleyman Ateş** (`tur_suleymanates`) — tanzil.net, fawazahmed0/quran-api üzerinden
- **Ali Bulaç** (`tur_alibulac`) — tanzil.net, fawazahmed0/quran-api üzerinden
- **Muhammed Esed** (`tur_muhammedesed`) — qurandatabase.org, fawazahmed0/quran-api üzerinden
- **Tefhîmu'l-Kur'ân (Mevdûdî)** (`tur_tefhimulkuran`) — qurandatabase.org, fawazahmed0/quran-api üzerinden
- **İbn Kesîr** (`tur_ibnikesir`) — qurandatabase.org, fawazahmed0/quran-api üzerinden
- **Ali Fikri Yavuz** (`tur_alifikriyavuz`) — qurandatabase.org, fawazahmed0/quran-api üzerinden
- **Abdülbâki Gölpınarlı** (`tur_abdulbakigolpin`) — tanzil.net, fawazahmed0/quran-api üzerinden
- **Suat Yıldırım** (`tur_suatyildirim`) — tanzil.net, fawazahmed0/quran-api üzerinden
- **Elmalılı (sadeleştirilmiş)** (`tur_elmallsadelesti`) — qurandatabase.org, fawazahmed0/quran-api üzerinden
- Elmalılı Hamdi Yazır ve Diyanet İşleri mealleri yukarıdaki "Türkçe Mealler" bölümünde belirtilen kaynaktandır (Tanzil, AlQuran Cloud üzerinden).
- **Not:** Elmalılı dışındaki meallerin telif hakları çevirmenlerine/yayıncılarına aittir; uygulama ticari olmayan kişisel kullanım içindir.


## Tefsir
- **Muhtasar Tefsiri (Türkçe)** — el-Muhtasar fi Tefsîri'l-Kur'âni'l-Kerîm, Türkçe çevirisi. Kaynak: QuranEnc.com (https://quranenc.com/tr/browse/turkish_mokhtasar), sürüm v1.0.0-csv.1. Metin değiştirilmeden kullanılmıştır.
- **Sa'dî Tefsiri (Türkçe)** — Abdurrahman es-Sa'dî, Teysîru'l-Kerîmi'r-Rahmân. Türkçe metin: Quranic Universal Library (https://qul.tarteel.ai/resources/tafsir/484), spa5k/tafsir_api v1.2.3 üzerinden. Çevirmen kaynakta belirtilmemiştir; telif hakları sahiplerine aittir.

## Kelime anlamları
- **Türkçe kelime meali** — quran.com (Quran Foundation) kelime kelime Türkçe karşılıkları, api.quran.com v4 üzerinden. Telif hakları çevirmenlerine aittir.
- **Türkçesi olmayan kelimeler:** quran.com'da yaklaşık 6.900 kelimenin Türkçe karşılığı yoktur (yalnızca İngilizce). Bunlardan 6.506'sına aynı sözlük biçiminin Kur'an'daki en sık Türkçe karşılığı konmuş, kalan 385'i İngilizce karşılıklarından Türkçeye çevrilmiştir (`tool/tr_overrides.json`). Uygulamada bu kelimelerin altında "Yaklaşık karşılık" notu görünür.
- **Kök ve sözlük biçimi** — Quranic Arabic Corpus v0.4, Kais Dukes, Leeds Üniversitesi (https://corpus.quran.com), GNU General Public License. Arap harfli düzeltilmiş sürüm: mustafa0x/quran-morphology (https://github.com/mustafa0x/quran-morphology). Veriler uygulamadaki kelime bölünmesine eşlenmiştir (`tool/build_words.py`).

## Ezan sesi
- **Adhan in Istanbul** — Viceskeeni2, Wikimedia Commons (https://commons.wikimedia.org/wiki/File:Adhan_in_Istanbul.webm). **Lisans:** CC0 1.0 (Kamu malı). Videodan yalnızca ses alınmış, tek kanala çevrilmiş, ses düzeyi dengelenmiş ve başına/sonuna kısa geçiş eklenmiştir. Android'de ezan bildirimi sesi olarak kullanılır.
- **The Adhan - Muslim Call to Prayer** — okuyan Aaqib Azeez, yükleyen Atcovi, Wikimedia Commons (https://commons.wikimedia.org/wiki/File:The_Adhan_-_Muslim_Call_to_Prayer_-_Aaqib_Azeez.mp3). **Lisans:** CC0 1.0 (Kamu malı). Kayıttan yalnızca "Hayye ale's-salâh" (iki kez) bölümü (47,55–59,15 sn) kesilmiş, tek kanala çevrilmiş, ses düzeyi dengelenmiş ve kısa geçiş eklenmiştir. Android'de varsayılan kısa ezan bildirimi sesi olarak kullanılır.

## İlçe koordinatları (Konumumu bul)
- **Türkiye İl & İlçe Koordinat Veritabanı** — Abdurrahman Ebrar Koçak, https://github.com/AEKHer/il-ilce-koordinat, MIT Lisansı. Koordinatlar OpenStreetMap Nominatim servisinden elde edilmiştir (© OpenStreetMap katkıcıları, ODbL). Uygulamada 973 ilçenin koordinatı, telefon konumuna en yakın ilçeyi bulmak için kullanılır (`assets/prayer/ilce_coords.json`).
