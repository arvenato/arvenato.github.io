# Graph Report - arvenato.github.io  (2026-12-17)

## Corpus Check
- 6 files · ~65,941 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 2 file(s) not represented in the graph (top: (none) 1, .webmanifest 1)

## Summary
- 1095 nodes · 3121 edges · 85 communities (50 shown, 35 thin omitted)
- Extraction: 88% EXTRACTED · 12% INFERRED · 0% AMBIGUOUS · INFERRED: 379 edges (avg confidence: 0.85)
- Token cost: 1,590,807 input · 0 output

## Community Hubs (Navigation)
- Ekran Kabuğu ve Modallar
- Fatura, Cari ve Teklif Formları
- Ana Sayfa ve Ajanda
- Kasa (POS) Satış
- Kategori/Marka Eşleştirme
- Giriş, Güvenlik ve Firma
- Excel/PDF İçe Aktarma
- Stok Sayımı ve Barkod
- Pazaryerinde Ürün Gövdesi
- Pazaryeri Sipariş Okuma
- Fiyat/Stok Farkı ve Gönderim
- Kargo Fişi ve Mobil Görünüm
- Tedarikçi Siparişleri
- Veri Senkronu ve Yedek
- Ürünler Ekranı
- Otomatik Stok/Fiyat Eşitleme
- Pazaryeri Ekranı ve Aşamalar
- Gönderim Sırası (pz_kuyruk)
- Bildirimler ve Cariler
- Kâr Hesabı
- İlan Durumu Önbelleği
- Supabase Veritabanı Şeması
- Pazaryeri Faturalandırma
- Toplama Ortak İşaretleri
- Kurulum ve Kullanım Dokümanı
- Paket ve İptal İşlemleri
- Sipariş İşleme Alma
- Firmalar Arası Ortak Stok
- Otomatik Fatura Ayarları
- Dükkân e-Fatura Kuyruğu
- Pazaryeri İadeleri
- Trendyol e-Faturam Senkronu
- Komisyon ve Hakediş
- Otomatik Sipariş Takibi
- Toplama Listesi
- Pazaryeri Sunucu Çağrısı
- Kargo Değişimi ve Gecikenler
- Müşteri Soruları
- Sipariş Paneli Rozetleri
- Faturalar Ekranı
- Pazaryerinde Ürün Açma
- Satışa Kapat / Aç
- Sipariş Paneli Sayaçları
- Sipariş Fatura Düğmesi
- Fatura PDF Deposu
- Pazaryeri Fiyat Kuralları
- Sunucu Turu Durumu
- Ürün Açma Ayarları
- Sayfalı Okuma Yardımcıları
- Tedarikçi Düğmeleri
- Yengeç Paneli
- Tedarik Fonksiyonu
- Ürün Arşivi
- Service Worker Önbelleği
- Tekil: _maske
- Tekil: AKTAR_ATLA
- Tekil: ANA_KANAL
- Tekil: ANA_KISA marketplace short codes
- Tekil: BIRIMLER (stok birimleri)
- Tekil: GIDER_KAT expense categories
- Tekil: KANALLAR sales channels
- Tekil: #kapi login gate
- Tekil: kisaHash
- Tekil: M_YENI_KAYIT
- Tekil: #modalRoot
- Tekil: #muhTabs accounting tabs nav
- Tekil: ODEME payment methods
- Tekil: PZ_GERI_ALINAN
- Tekil: PZ_HB_RET
- Tekil: PZ_IADE_DURUM
- Tekil: PZ_IPTAL_NEDEN
- Tekil: PZ_ISLEM
- Tekil: PZ_OTOFAT_GUN
- Tekil: Service worker kaydı (sw.js, sürüm bandı
- Tekil: URUN_EKSIK (eksik bilgi filtreleri)
- Tekil: urunSecim (seçili ürünler Set)
- Tekil: VIEW_AD screen titles

## God Nodes (most connected - your core abstractions)
1. `toast` - 101 edges
2. `render()` - 92 edges
3. `openModal` - 89 edges
4. `closeModal` - 79 edges
5. `#main click [data-act] yönlendiricisi` - 59 edges
6. `stokMiktar()` - 52 edges
7. `errMsg` - 42 edges
8. `pzCagir()` - 38 edges
9. `pzUrunGovde()` - 38 edges
10. `Pazaryeri (marketplace integration)` - 35 edges

## Surprising Connections (you probably didn't know these)
- `Personel görünümü (staff screen permissions)` --conceptually_related_to--> `Adding employees (Hesabım > Kullanıcılar)`  [INFERRED]
  index.html → README.md
- `Supabase table kayitlar (firma_id, koleksiyon, id, veri)` --conceptually_related_to--> `Supabase database + auth (per-firm records)`  [INFERRED]
  index.html → README.md
- `Supabase database + auth (per-firm records)` --conceptually_related_to--> `supabase-js 2.45.4 (CDN)`  [INFERRED]
  README.md → index.html
- `Install as app (PWA: Chrome/Android/iPhone)` --conceptually_related_to--> `manifest.webmanifest link (PWA)`  [INFERRED]
  README.md → index.html
- `config.js (publishable Supabase key)` --references--> `<script src=config.js> (UYGULAMA_AYAR)`  [INFERRED]
  README.md → index.html

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Home marketplace order loading flow** — index_anapzyukle, index__anapzyukle, index_pzcagir, index_pzdepo, index_pzortak, index__anapz, index_anapzkartlar, index_anacirohtml [EXTRACTED 1.00]
- **Cargo slip printing and marking flow** — index_kargofismodal, index_kargofisyazdir, index_pzfisisaretle, index_pzfis, index_ortak_onbellek, index_jsbarcode [EXTRACTED 1.00]
- **Hash routing and render pipeline** — index_setview, index_render, index_notices, index_rerenderkeepfocus, index_yerindeguncelle, index_mobilcerceve, index_tablokartla [INFERRED 0.85]
- **Trendyol e-Faturam senkron akışı** — index_efatsenk, index_efkistek, index_efatgecerli, index_efatkayit, index_fattamamla, index_faturalarikaydet, index_efk [EXTRACTED 1.00]
- **Orijinal fatura PDF depolama/görüntüleme akışı** — index_faturagormodal, index_fpdfdepodan, index_faturapdfal, index_fpdfdepoya, index_pdfsayfalariciz, index_fpdfarkaplan, index_supabase_storage_fatura_pdf [EXTRACTED 1.00]
- **Teklif belge çıktısı (PDF/Word/HTML/metin)** — index_teklifindirmodal, index_teklifpdf, index_teklifdocx, index_teklifhtml, index_teklifmetin, index_dosyakaydet, index_loadscript [EXTRACTED 1.00]
- **Pazaryeri fiyat/stok gönderim akışı (kuyruğa alma)** — index_pzfssecilimodal, index_pztekmodal, index_frduzenkaydet, index_hizliduzenle, index_pzfiyatrapormodal, index_pzfssiraya, index_pztiekle, index_tablo_pz_kuyruk [EXTRACTED 1.00]
- **Ortak stok senkronu (firmalar arası)** — index_ortakyukle, index_ortakhepsi, index_ortakhesapla, index_ortakkanal, index_ortakolay, index_stokmiktar, index_supabase_realtime [EXTRACTED 1.00]
- **Pazaryeri fiyat/stok dönüşümü (paket + firma ek kuralları)** — index_pzpf, index_pzps, index_pzpk, index_pzek, index_pzamzek, index_pzpzrek [EXTRACTED 1.00]
- **POS kasa satış akışı (sepet → hareketler + stok çıkışı → fiş)** — index_postara, index_posekle, index_postamamla, index_posfisyazdir, index_tablo_hareketler, index_tablo_stokhareketleri [INFERRED 0.85]
- **Personel maaş hakediş hesabı** — index_hakedis, index_buayek, index_devreden, index_devredenavans, index_buaymaasodenen, index_kalanmaas [INFERRED 0.85]
- **Tedarikçi sipariş akışı (form → WhatsApp/PDF → teslim stok girişi)** — index_siparisform, index_sipariswhatsapp, index_siparispdfgonder, index_tdsipmodal, index_tablo_tsiparisler, index_tablo_stokhareketleri [INFERRED 0.85]
- **Stok sayımı akışı (okut → onay → gerçek stoğa yaz)** — index_sayimbagla, index_syoku, index_syurunbul, index_sylisteyeal, index_syonayla, index_syyaz, index_syyenikaydet [EXTRACTED 1.00]
- **Pazaryeri siparişi faturalandırma (taslak → köprü /kes → pazaryerine bildirim)** — index_pzfaturamodal, index_pzfaturalandir, index_pzfaturaveri, index_pzfaturagovde, index_pzfatpzgonder, index_pzhbfaturagonder, index_pzfatpzbildir, index_pzpaketgonder, index_efatura_kopru [EXTRACTED 1.00]
- **Mağaza e-Fatura kuyruğu (efkes- kaydı → kuyruk işleme → kesim)** — index_efkesform, index_efkkuyrukisle, index_efkkes, index_efkgovde, index_efklistehtml, index_efkkayitlar, index_tablo_ayar [EXTRACTED 1.00]
- **Sunucu sırasına toplu gönderim akışı (pz_kuyruk, stok/fiyat öncelikli)** — index_pztopluacmodal, index_pzurungovde, index_pztiekle, index_pz_oncelikli_islem, index_tablo_pz_kuyruk, index_pztiyenile, index_pztibant [EXTRACTED 1.00]
- **İstemci tarafı stok eşitleme akışı** — index_pzstoktetikle, index_pzstokesitle, index_pzbaglial, index_pzdenemehedefler, index_pzcagir, index_ayar_pazaryeristok [EXTRACTED 1.00]
- **Kategori/marka/özellik eşleştirme akışı** — index_pzeslesmehtml, index_pzkateslesmodal, index_pzmarkaeslesmodal, index_pzozotomodal, index_pzeskaydet, index_ayar_pzeslesme [EXTRACTED 1.00]
- **Cross-device shared-cache sync (IndexedDB + ortak_onbellek)** — index_pzortak, index_pzdepo, index_pzoeortakcek, index_pzilanortakcek, index_pztoportakcek, index_pzamzislyukle [INFERRED 0.85]
- **Auto category/brand matching flow** — index_pzotoesmodal, index_pzoecalis, index_pzoekaydet, index_pzkatoner, index_pzeskaydet [EXTRACTED 1.00]
- **Picking list (toplama) flow** — index_pztoplamasayfa, index_pztoplamamodal, index_pztoplamahesap, index_pztopisaret, index_pztopisaretyaz, index_pztedarikekle [EXTRACTED 1.00]
- **Giriş → 2FA → şifre kuralı → firma seçimi → veri başlatma akışı** — index_uygulamabaslat, index_girisekrani, index_guvenlikkapisi, index_mfakurekrani, index_mfakodekrani, index_sifreyenileekrani, index_firmasec, index_firmaac, index_veribaslat [EXTRACTED 1.00]
- **Supabase kayitlar eşitleme (artımlı okuma, yerel uygula, realtime)** — index__tumunuyukle, index_kayituygula, index_yereluygula, index__yuknot, index_uzakgeldi, index_uzakuygula, index_api, index_topluyaz, index_tablo_kayitlar, index_supabase_realtime [EXTRACTED 1.00]
- **Pazaryeri iade yönetimi (listele, onayla, reddet)** — index_pziadeyukle, index_pziadehtml, index_pziadeonay, index_pziaderedmodal, index_pziadekargohtml, index_pzcagir [EXTRACTED 1.00]

## Communities (85 total, 35 thin omitted)

### Community 0 - "Ekran Kabuğu ve Modallar"
Cohesion: 0.05
Nodes (112): AJ_HAZIR hazır ajanda kayıtları, AJ_TUR ajanda türleri, ajandaForm() ajanda kaydı modalı, AKTARIM_KAYNAK, aramaAdresi, avansEkrani, ayIsGunu, BANKA_ADLARI (+104 more)

### Community 1 - "Fatura, Cari ve Teklif Formları"
Cohesion: 0.06
Nodes (73): ajandaTamamla() ödeme/tahsilat tamamla, api (setDoc/del/newId/setFirma), bankaAd(), bankaBakiye(), bankaHareketleri(), cariById(), cariKullanimSay(), cariOdemeForm() cari ödeme dağıtımı (+65 more)

### Community 2 - "Ana Sayfa ve Ajanda"
Cohesion: 0.07
Nodes (46): _anaPz (home marketplace order cache), ajandaOlaylari() ajanda olay birleştirici, ajandaTekrarlar() tekrarlayan tarihler, ajandaYakin(), ajSagMenu() takvim sağ tık menüsü, ajSatir() ajanda satırı, anaCiroHtml(), anaPzKartlar() (+38 more)

### Community 3 - "Kasa (POS) Satış"
Cohesion: 0.12
Nodes (46): cariBakiye(), Satış fişi (receipt), Kasa / POS satış, ks (POS kasa state), ksBos, ksDokunmatik, ksFiyat, ksIsk (+38 more)

### Community 4 - "Kategori/Marka Eşleştirme"
Cohesion: 0.09
Nodes (41): _ES_VARSAY, _esSec / _esGor, _esTok(), ayar › pzEslesme (kategori/marka eşleştirme), Kavram: eslestirme, Kategori/marka/özellik eşleştirme, Kavram: ortak_onbellek, PZ_ES_PZ / PZ_ES_MARKA (+33 more)

### Community 5 - "Giriş, Güvenlik ve Firma"
Cohesion: 0.11
Nodes (39): #altMenu mobile full menu, #altNav mobile bottom nav, altMenuAc(), CFG (window.UYGULAMA_AYAR), cikisYap(), ekranAcik(), ekranListesi(), firma_uyeleri.ekranlar (uye_ekran_ayarla) (+31 more)

### Community 6 - "Excel/PDF İçe Aktarma"
Cohesion: 0.09
Nodes (34): _norm, AKTAR_ALAN (Excel column map), baslikSatiri, colIdx, csvOku, JSZip library, FAT_ALAN fatura sütun eşleme, fatAktarSecenek() (+26 more)

### Community 7 - "Stok Sayımı ve Barkod"
Cohesion: 0.12
Nodes (31): barkodGecerli, BarcodeDetector Web API, html5-qrcode library (QR_URL), fmtMiktar(), gercekStok() depo stoğu, kameraAc, kameraDurdur, kamOzellikler (+23 more)

### Community 8 - "Pazaryerinde Ürün Gövdesi"
Cohesion: 0.08
Nodes (30): Amazon (SP-API listing gövdesi), Bidmay, Hepsiburada, İdefix, N11, Ozon, Pazarama, Shopify (+22 more)

### Community 9 - "Pazaryeri Sipariş Okuma"
Cohesion: 0.12
Nodes (26): _anaPzYukle(), _anaSure timeout race, IndexedDB 'arvenato-pz' (kv store), Aylık rapor, pzAralik(), pzAralikOku(), pzCanliYenile(), pzDepo (+18 more)

### Community 10 - "Fiyat/Stok Farkı ve Gönderim"
Cohesion: 0.16
Nodes (25): _frBuyuk() büyük fiyat değişimi, frDuzenAc(), frDuzenKaydet(), frEsAc(), frEsOnizle(), Kavram: fiyat, Fiyat / stok farkı raporu, Pazaryeri paket ürünü (+17 more)

### Community 11 - "Kargo Fişi ve Mobil Görünüm"
Cohesion: 0.09
Nodes (23): Amazon Kolay Gönderi (Direct-to-Consumer Shipping), amzEtiketli, amzEtiketModal(), #appBar mobile app bar, esc(), JsBarcode library (LIBS.barkod), kargoFisModal(), kargoFisYazdir() (+15 more)

### Community 12 - "Tedarikçi Siparişleri"
Cohesion: 0.14
Nodes (28): html2canvas library, jsPDF library, WhatsApp (wa.me / web / app), KDV (VAT), KDV_ORAN VAT rates, PDF_LIB (jsPDF/html2canvas URLs), pzTedarikEkle(), pzTedSatirEs() (+20 more)

### Community 13 - "Veri Senkronu ve Yedek"
Cohesion: 0.18
Nodes (26): _tumunuYukle() — artımlı kayıt okuma, _yukNot(), cariTopluSil(), cariTopluTur(), idUret, Veri eşitleme (Supabase senkron), Yedek / geri yükleme, kayitUygula() (+18 more)

### Community 14 - "Ürünler Ekranı"
Cohesion: 0.11
Nodes (20): digerFirmaYukle(), Sipariş verilecekler, ortakBekler(), pzFarkSay(), pzTyTukendi(), satilanAdet(), satRozet(), sayiFiltre() (+12 more)

### Community 15 - "Otomatik Stok/Fiyat Eşitleme"
Cohesion: 0.22
Nodes (19): ayar › pazaryeriFiyat (fiyat gönderim kaydı), ayar › pazaryeriStok (stok gönderim kaydı), hizliDuzenle() çift tıkla düzenle, Fiyat gönderimi, Stok/fiyat önceliği (sıranın en önü), Stok eşitleme, PZ_ONCELIKLI_ISLEM (stokGonder, fiyatGonder), PZ_STOK_YAZ (+11 more)

### Community 16 - "Pazaryeri Ekranı ve Aşamalar"
Cohesion: 0.18
Nodes (16): KARGO_BEKLER statuses, Pazaryeri siparişi (marketplace order), PZ_ASAMA, PZ_YOLDA, pzAsama(), pzAsamaUy(), pzIslemede(), pzKargoBekler() (+8 more)

### Community 17 - "Gönderim Sırası (pz_kuyruk)"
Cohesion: 0.22
Nodes (18): Gönderim sırası (pz_kuyruk), Kavram: iptal, localStorage (urun-sira, urun-sayfa-boyut, arv-bild-gor-*), PZ_ILAN, pzAmzResimGetir(), pzAmzResimler(), pzIptalHatirla(), pzIptalKayit() (+10 more)

### Community 18 - "Bildirimler ve Cariler"
Cohesion: 0.14
Nodes (15): BILD_A localStorage key, #bildBtn notifications button, BILD_GRUP notification groups, bildAc(), bildGorulen(), bildGuncelle(), cariSecim selection set, Bildirimler (notifications) (+7 more)

### Community 19 - "Kâr Hesabı"
Cohesion: 0.21
Nodes (17): KAR_ADET_VARSAYILAN Trendyol adet baremi, karAyar() kâr hesabı ayarları, karBagla() kâr ekranı olay bağlama, karBaremler() kargo baremleri, karFiyatBul() hedef kâra göre fiyat, karHesapla() pazaryeri kâr hesabı, karKargo(), karMinAdet() en az satış adedi baremi (+9 more)

### Community 20 - "İlan Durumu Önbelleği"
Cohesion: 0.26
Nodes (18): Kavram: ilan, PZ_ILAN_RENK, pzFsHataUygula(), pzIlan (ilan durumu önbelleği), pzIlanBilgi(), pzIlanDurum(), pzIlanHazirla(), pzIlanKaldir() (+10 more)

### Community 21 - "Supabase Veritabanı Şeması"
Cohesion: 0.23
Nodes (10): kayitlar_firma_idx, public.firma_olustur(), public.firma_uyeleri, public.firmalar, public.kayitlar, public.sahip_mi(), public.uye_cikar(), public.uye_ekle() (+2 more)

### Community 22 - "Pazaryeri Faturalandırma"
Cohesion: 0.24
Nodes (15): PZ_FAT_BILDIR, PZ_FAT_ONEK, pzFatCanliAyarla(), pzFatHbAyarla(), pzFatKayit(), pzFatPzAyarla(), pzFatSecim(), pzFaturaEkle() (+7 more)

### Community 23 - "Toplama Ortak İşaretleri"
Cohesion: 0.23
Nodes (16): pzEksigeAt(), pzEksikDugme(), pzSatirEksigeAt(), pzSatirEksikDugme(), pzSatirTopAnahtar(), pzSipEksikte(), pzSipTopAnahtarlar(), pzTopBirles() (+8 more)

### Community 24 - "Kurulum ve Kullanım Dokümanı"
Cohesion: 0.15
Nodes (13): <script src=config.js> (UYGULAMA_AYAR), manifest.webmanifest link (PWA), supabase-js 2.45.4 (CDN), Arvenato Ön Muhasebe (README), Supabase Auth URL configuration (Site/Redirect URLs), Adding employees (Hesabım > Kullanıcılar), config.js (publishable Supabase key), GitHub Pages hosting (+5 more)

### Community 25 - "Paket ve İptal İşlemleri"
Cohesion: 0.18
Nodes (15): e-Faturam köprüsü (EFK, dükkan bilgisayarı), Paket işlemleri (paketle/iptal), PZ_HB_IPTAL_NEDEN, pzFatHb(), pzFatPzBildir(), pzFatPzGonder(), pzHbCeza(), pzHbFaturaGonder() (+7 more)

### Community 26 - "Sipariş İşleme Alma"
Cohesion: 0.14
Nodes (11): PZ_PAKET_YETKI, pzAmzIslIsaretle(), pzHbDesi(), pzHSecBar(), pzIptalEdilir(), pzIslemeAl(), pzIslemeAlinir(), pzPaketAcik() (+3 more)

### Community 27 - "Firmalar Arası Ortak Stok"
Cohesion: 0.24
Nodes (14): aktarKod() stok kodu önek dönüşümü, firmaAktarModal() başka firmaya aktar, firmaKodYukle(), Ortak stok (firmalar arası havuz), ortakHepsi() sayfalı okuma, ortakHesapla(), ortakKanal() realtime kanal, ortakOlay() (+6 more)

### Community 28 - "Otomatik Fatura Ayarları"
Cohesion: 0.24
Nodes (14): EFAT_PROFILLER, efatProfil(), efkIstek() e-Fatura köprüsü isteği, e-Fatura bridge (Trendyol e-Faturam köprü), pazaryeriAyarModal(), pzFatTKey(), pzOtoFatAday(), pzOtoFatAdaylar() (+6 more)

### Community 29 - "Dükkân e-Fatura Kuyruğu"
Cohesion: 0.22
Nodes (13): efkEksikler(), efKesForm(), efkGovde(), efkKes(), efkKuyrukIsle(), IL81, e-Fatura / e-Arşiv, pzFaturaGovde() (+5 more)

### Community 30 - "Pazaryeri İadeleri"
Cohesion: 0.21
Nodes (13): Kavram: iade, pzAmzIslGuncel(), pzAmzIslYukle(), pzIade (returns state), pzIadeBul(), pzIadeKargoHtml(), pzIadeOnay(), pzIadeRedModal() (+5 more)

### Community 31 - "Trendyol e-Faturam Senkronu"
Cohesion: 0.19
Nodes (13): efatGecerli() geçerli e-fatura filtresi, efatKayit() Trendyol faturasını kayda çevir, efatSenk() Trendyol e-Faturam senkronu, EFK e-Fatura köprüsü localhost:8796, fatSecim seçili faturalar, faturaPdfAl() köprüden orijinal PDF, faturaSatirExcel() fatura satırları Excel, faturaXml() köprüden UBL XML (+5 more)

### Community 32 - "Komisyon ve Hakediş"
Cohesion: 0.24
Nodes (11): Hakediş, Pazaryeri komisyonu, PZ_KOMISYON_VARSAYILAN, pzHakedisHarita(), pzHakedisOku(), pzHakedisYenile(), pzHkOnbellek, pzIslemTuru() (+3 more)

### Community 33 - "Otomatik Sipariş Takibi"
Cohesion: 0.29
Nodes (12): Otomatik sipariş takibi, PZ_OTO_ARALIK / PZ_OTO_TAM, PZ_OTO_HARIC, pzBagliAl(), pzOto (otomatik takip durumu), pzOtoKontrol(), pzOtoPlanla(), pzOtoTamA (+4 more)

### Community 34 - "Toplama Listesi"
Cohesion: 0.27
Nodes (10): anaPzYukle(), Kavram: toplama, pzHSecilen(), pzKargoEtiket(), pzTedForm(), pzToplamaHesap(), pzToplamaModal(), pzToplamaSayfa() (+2 more)

### Community 35 - "Pazaryeri Sunucu Çağrısı"
Cohesion: 0.20
Nodes (10): KAR_PZ pazaryeri gider varsayılanları, Pazaryeri (marketplace integration), PZ_FONK, PZ_FORMLAR, PZ_FS_YAZ (fiyat/stok yazılabilen pazaryerleri), PZ_RENK marketplace colors, pzCagir(), pzEtiket() (+2 more)

### Community 36 - "Kargo Değişimi ve Gecikenler"
Cohesion: 0.25
Nodes (9): KARGO_TEK, Kargo, PZ_TY_KARGO (Trendyol kargo kodları), pzBugunKargoKpi(), pzGecikenListe(), pzHbKargoModal(), pzKargoAdi(), pzKargoDegisModal() (+1 more)

### Community 37 - "Müşteri Soruları"
Cohesion: 0.25
Nodes (10): Müşteri soruları, PZ_ADLAR, pzTarih(), sq (müşteri soruları durumu), SQ_PZ, sqGonder(), sqKey(), sqRozet() (+2 more)

### Community 38 - "Sipariş Paneli Rozetleri"
Cohesion: 0.25
Nodes (9): PZ_PANEL_ANA, PZ_PANEL_TAM, pzGecikenHtml(), pzIadeHtml(), pzKimlikUrun(), pzOzelFiltreHtml(), pzRozet(), pzSipNoLink() (+1 more)

### Community 39 - "Faturalar Ekranı"
Cohesion: 0.29
Nodes (10): EFK_DURUM, efkKayitlar(), efkListeHtml(), FAT_SAYFA sayfalama (100), faturaDurum(), faturaKalan() fatura kalan borç, faturaOdenen(), FDURUM fatura durumları (+2 more)

### Community 40 - "Pazaryerinde Ürün Açma"
Cohesion: 0.36
Nodes (8): ayar › pzUrunAc (ürün açma sonuçları), GD_DURUM, gdOnaySorgula(), gdOneri(), gdTekrarEkle(), Pazaryerinde ürün açma, pzGonderimHtml(), pzGonderimListe()

### Community 41 - "Satışa Kapat / Aç"
Cohesion: 0.36
Nodes (8): Pazaryeri gönderim kuyruğu, Satışa kapat / aç (öncelikli stok 0), pzAltKimlik(), pzAltKodlar(), pzKodEsleme(), pzStokAcikPz(), satisKapaliMi(), satisKapatModal() satışa kapat/aç

### Community 42 - "Sipariş Paneli Sayaçları"
Cohesion: 0.29
Nodes (5): PZ_DURUM, PZ_PAKET_ACIK, pzSay(), pzSiparisPanel(), pzSonGonderimHtml()

### Community 43 - "Sipariş Fatura Düğmesi"
Cohesion: 0.38
Nodes (6): PZ_FAT_GENEL, pzFatCanli(), pzFatKesik(), pzFatPz(), pzFaturaDugme(), pzSipFatura()

### Community 44 - "Fatura PDF Deposu"
Cohesion: 0.80
Nodes (5): FPDF_KOVA fatura-pdf depo kovası, fpdfArkaPlan() 90 günlük PDF arka plan aktarımı, fpdfDepodan() depodan PDF, fpdfDepoya() PDF'i depoya yaz, Supabase Storage: fatura-pdf

### Community 45 - "Pazaryeri Fiyat Kuralları"
Cohesion: 0.60
Nodes (5): Pazaryeri fiyat kuralları, pzAmzEk() Arvenato Amazon +50 TL kuralı, pzCarpanliFiyat() Pazarama çarpanlı fiyat, pzEk(), pzPzrEk() Arvenato Pazarama +75 TL kuralı

### Community 46 - "Sunucu Turu Durumu"
Cohesion: 0.67
Nodes (4): ayar › pazaryeriSunucu (sunucu turu durumu), pzOtoSatir(), pzSunucu(), pzSunucuAktif()

### Community 47 - "Ürün Açma Ayarları"
Cohesion: 0.83
Nodes (4): ayar › pzUrunAyar (ürün açma ayarları), pzAmzGenericListe(), pzUrunAyar(), pzUrunAyarModal()

### Community 48 - "Sayfalı Okuma Yardımcıları"
Cohesion: 0.50
Nodes (4): pzBekle, pzOtoOku(), pzSayfaliOku(), pzTekrarla()

### Community 50 - "Yengeç Paneli"
Cohesion: 0.67
Nodes (3): YENGEC_KAYNAK (app.yengec.co), Yengeç paneli (app.yengec.co), yengecHazirBildir()

## Knowledge Gaps
- **163 isolated node(s):** `GitHub Pages hosting`, `Supabase Auth URL configuration (Site/Redirect URLs)`, `Backup .json migration (Yedek al / Yedekten geri yükle)`, `Updates via GitHub push (data stays in Supabase)`, `<script src=config.js> (UYGULAMA_AYAR)` (+158 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 244 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **35 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `render()` connect `Bildirimler ve Cariler` to `Ekran Kabuğu ve Modallar`, `Fatura, Cari ve Teklif Formları`, `Ana Sayfa ve Ajanda`, `Kasa (POS) Satış`, `Kategori/Marka Eşleştirme`, `Giriş, Güvenlik ve Firma`, `Stok Sayımı ve Barkod`, `Pazaryeri Sipariş Okuma`, `Fiyat/Stok Farkı ve Gönderim`, `Kargo Fişi ve Mobil Görünüm`, `Tedarikçi Siparişleri`, `Veri Senkronu ve Yedek`, `Ürünler Ekranı`, `Otomatik Stok/Fiyat Eşitleme`, `Pazaryeri Ekranı ve Aşamalar`, `Gönderim Sırası (pz_kuyruk)`, `Kâr Hesabı`, `İlan Durumu Önbelleği`, `Pazaryeri Faturalandırma`, `Toplama Ortak İşaretleri`, `Paket ve İptal İşlemleri`, `Sipariş İşleme Alma`, `Firmalar Arası Ortak Stok`, `Dükkân e-Fatura Kuyruğu`, `Pazaryeri İadeleri`, `Toplama Listesi`, `Kargo Değişimi ve Gecikenler`, `Müşteri Soruları`, `Faturalar Ekranı`, `Pazaryerinde Ürün Açma`?**
  _High betweenness centrality (0.225) - this node is a cross-community bridge._
- **What connects `GitHub Pages hosting`, `Supabase Auth URL configuration (Site/Redirect URLs)`, `Backup .json migration (Yedek al / Yedekten geri yükle)` to the rest of the system?**
  _163 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Ekran Kabuğu ve Modallar` be split into smaller, more focused modules?**
  _Cohesion score 0.05051480051480051 - nodes in this community are weakly interconnected._
- **Why does `toast` connect `Ekran Kabuğu ve Modallar` to `Fatura, Cari ve Teklif Formları`, `Kasa (POS) Satış`, `Kategori/Marka Eşleştirme`, `Giriş, Güvenlik ve Firma`, `Excel/PDF İçe Aktarma`, `Stok Sayımı ve Barkod`, `Pazaryeri Sipariş Okuma`, `Fiyat/Stok Farkı ve Gönderim`, `Kargo Fişi ve Mobil Görünüm`, `Tedarikçi Siparişleri`, `Veri Senkronu ve Yedek`, `Kâr Hesabı`, `İlan Durumu Önbelleği`, `Pazaryeri Faturalandırma`, `Toplama Ortak İşaretleri`, `Paket ve İptal İşlemleri`, `Sipariş İşleme Alma`, `Otomatik Fatura Ayarları`, `Dükkân e-Fatura Kuyruğu`, `Pazaryeri İadeleri`, `Trendyol e-Faturam Senkronu`, `Otomatik Sipariş Takibi`, `Toplama Listesi`, `Kargo Değişimi ve Gecikenler`, `Müşteri Soruları`?**
  _High betweenness centrality (0.142) - this node is a cross-community bridge._
- **Should `Fatura, Cari ve Teklif Formları` be split into smaller, more focused modules?**
  _Cohesion score 0.055501460564751706 - nodes in this community are weakly interconnected._
- **Why does `openModal` connect `Ekran Kabuğu ve Modallar` to `Fatura, Cari ve Teklif Formları`, `Kasa (POS) Satış`, `Kategori/Marka Eşleştirme`, `Giriş, Güvenlik ve Firma`, `Excel/PDF İçe Aktarma`, `Stok Sayımı ve Barkod`, `Fiyat/Stok Farkı ve Gönderim`, `Kargo Fişi ve Mobil Görünüm`, `Tedarikçi Siparişleri`, `Veri Senkronu ve Yedek`, `Otomatik Stok/Fiyat Eşitleme`, `Gönderim Sırası (pz_kuyruk)`, `Bildirimler ve Cariler`, `Kâr Hesabı`, `Pazaryeri Faturalandırma`, `Paket ve İptal İşlemleri`, `Firmalar Arası Ortak Stok`, `Otomatik Fatura Ayarları`, `Dükkân e-Fatura Kuyruğu`, `Pazaryeri İadeleri`, `Otomatik Sipariş Takibi`, `Toplama Listesi`, `Kargo Değişimi ve Gecikenler`, `Satışa Kapat / Aç`, `Ürün Açma Ayarları`?**
  _High betweenness centrality (0.078) - this node is a cross-community bridge._
- **Should `Ana Sayfa ve Ajanda` be split into smaller, more focused modules?**
  _Cohesion score 0.06894049346879536 - nodes in this community are weakly interconnected._