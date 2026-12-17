# Graph Report - arvenato.github.io  (2026-12-17)

## Corpus Check
- 7 files · ~65,941 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 3 file(s) not represented in the graph (top: (none) 2, .webmanifest 1)

## Summary
- 889 nodes · 1282 edges · 125 communities (56 shown, 69 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 91 edges (avg confidence: 0.83)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Arayüz kabuğu ve menüler
- e-Fatura köprüsü
- Pazaryeri stok/fiyat eşleme
- Personel avans ve maaş
- Sipariş formu ve PDF
- Barkod ve kimlikler
- Kasa satış (POS)
- Banka ve cari işlemleri
- Ajanda
- Giriş ve firma seçimi
- Pazaryeri ayar ve iade
- Pazaryeri canlı veri
- Veritabanı şeması
- Formlar ve veri arayüzü
- Firma açma ve kayıt uygulama
- Ortak stok havuzu
- Fatura aktarımı
- Fatura PDF ve görüntüleme
- Pazaryeri kategori eşleme
- Tedarik ve kargo etiketi
- Cari toplu işlemler
- Ana sayfa pazaryeri özeti
- Firmalar arası aktarım
- Pazaryeri fiyat çarpanı
- Ana sayfa ciro ve KPI
- Toplama listesi eksikleri
- Fatura silme ve stok
- Kâr hesabı
- Ortak önbellek
- Bildirimler
- Hızlı düzenleme
- İlan durumu
- Stok sayım ve hareket
- Toplu iptal
- İlan okuma/gönderme
- Fiyat eşitleme raporu
- Mağaza ve otomatik kontrol
- Ürün açma takibi
- Pazaryeri fatura ve plan
- Cari bakiye kuralı
- Sipariş işleme alma
- Pazaryeri raporu
- Tedarikçi B2B arama
- Excel/Yengeç aktarımı
- Yönlendirme ve ekran yetkisi
- Kargo ve toplama
- Ürün resimleri
- Hakediş ve kesinti
- Ajanda formu
- Banka formu
- Ortak stok biçimi
- Tedarik düğmeleri
- Sipariş aşamaları
- Cari temizleme
- İade gösterimi
- Satır kâr ve tutar
- Fatura formu
- Personel formu
- Otomatik planlama
- Özel filtre
- Sipariş seçimi
- Virman
- Servis çalışanı (sw.js)
- AKTAR_ALAN (Excel import field mapping)
- BANKA_ADLARI
- EFK_DURUM
- ekranListesi
- errMsg
- faturaBelge
- Supabase function arvenato-tedarik
- gorselBuyut (image lightbox)
- IL81 provinces
- IZIN_TIP
- kameraDurdur (stop camera)
- kamOzellikler (camera torch/zoom)
- KS_SEPET (4 carts)
- mSheetKapat
- _norm (Turkish text normalizer)
- ODEME_TIP
- pz marketplace state
- PZ_ADLAR
- PZ_FAT_BILDIR
- PZ_FAT_GENEL
- PZ_FAT_ONEK
- PZ_FONK arvenato-pazaryeri function
- PZ_FORMLAR marketplace credential forms
- PZ_KOMISYON_ACIK flag
- PZ_PAKET_YETKI
- pzAralik
- pzCokluUyari
- pzDonemde
- pzEsUrunlerModal
- pzFiyatGider
- pzFsSiraya (queue marketplace price/stoc
- pzIptalIadeKpi
- pzKirmiziSekme
- pzKomisyonModal
- pzOto
- pzOtoUygun
- pzPaketAcik
- pzPaketDestek
- pzSay
- pzSipPanel link resolver
- pzSon
- pzSonGonderimHtml
- pzTopOrt (shared picking-mark sync state
- pzTur
- SIP_DURUM order statuses
- sipStokKontrol0
- sq customer questions state
- SQ_PZ
- Supabase stokHareketleri (stock movement
- sy stock-count state
- tabloKartla (mobil kart tablo)
- TD_FONK arvenato-tedarik function
- TD_HAZIR preset suppliers
- tdCanli state
- toast
- today
- ui (arayüz filtre durumu)
- urunListeSecModal
- yengecKurulumModal (bookmarklet setup)

## God Nodes (most connected - your core abstractions)
1. `Arvenato Plus PWA (index.html)` - 35 edges
2. `api (setDoc/del/newId adaptörü)` - 32 edges
3. `Mobile Menü sheet (#altMenu)` - 22 edges
4. `pzFaturalandir` - 21 edges
5. `vStok` - 19 edges
6. `pzUrunGovde (build marketplace payload)` - 18 edges
7. `openModal` - 18 edges
8. `render (ana görünüm çizici)` - 17 edges
9. `pzCagir (marketplace proxy call)` - 16 edges
10. `#main click data-act dispatcher` - 16 edges

## Surprising Connections (you probably didn't know these)
- `Modules: gelir, gider, cari, banka, stok, teklif, personel, fatura, ajanda` --references--> `Teklifler view (#teklifler)`  [INFERRED]
  README.md → index.html
- `Modules: gelir, gider, cari, banka, stok, teklif, personel, fatura, ajanda` --references--> `Ajanda view (#ajanda)`  [INFERRED]
  README.md → index.html
- `Modules: gelir, gider, cari, banka, stok, teklif, personel, fatura, ajanda` --references--> `Gelirler view (#gelirler)`  [INFERRED]
  README.md → index.html
- `Çalışan ekleme (Hesabım > Kullanıcılar)` --conceptually_related_to--> `Personel mode CSS (body.personel hides admin UI)`  [INFERRED]
  README.md → index.html
- `Supabase database & auth` --references--> `supabase-js CDN script`  [INFERRED]
  README.md → index.html

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Marketplace order to ledger posting** — index_pzsiparisplan, index_pzsatisgruplari, index_pzkimlikurun, index_pzhakedisharita, index_pzsiparispanel [EXTRACTED 0.85]
- **Marketplace auto-matching flow** — index_pzotoesmodal, index_pzoecalis, index_pzkatoner, index_pzoekaydet, index_pzeskaydet, index_pzozvarsayilan [EXTRACTED 0.85]
- **Marketplace listing status read/badge flow** — index_pzilanoku, index_pzilanyaz, index_pzilansakla, index_pzilandurum, index_pzilanrozet, index_pzilanortakcek [EXTRACTED 0.85]
- **Marketplace order fetch pipeline** — index_pzgetir, index_pzsiparislerioku, index_pzaralikoku, index_pzsayfalioku, index_pztekrarla, index_pzdepo [EXTRACTED 0.85]
- **Marketplace price/stock adjustment rules** — index_pzpf, index_pzps, index_pzpk, index_pzek, index_pzamzek, index_pzpzrek [EXTRACTED 0.90]
- **Modal-based CRUD forms built on openModal** — index_openmodal, index_hareketform, index_cariform, index_firmaform, index_tedarikciform, index_tfiyatform [EXTRACTED 0.90]
- **Marketplace Faturalandir flow (live invoice, notify marketplace)** — index_pzfaturalandir, index_pzfaturaveri, index_pzfaturagovde, index_pzpaketgonder, index_pzhbfaturagonder, index_pzfatpzbildir [EXTRACTED 0.90]
- **Marketplace package/cancel modals** — index_pzpaketmodal, index_pzhbpaketmodal, index_pzpaketbilgimodal, index_pzpaketgonder, index_pziptalstoksifirla [EXTRACTED 0.90]
- **Stock count barcode scan and confirm flow** — index_sayimbagla, index_syoku, index_sylisteyeal, index_syonayla, index_syyaz [EXTRACTED 0.90]
- **Supplier ordering flow (assign supplier, list, order form, WhatsApp/PDF)** — index_siptedsecim, index_siptedyaz, index_tdsipmodal, index_siparisform, index_sipariswhatsapp, index_siparispdfgonder [EXTRACTED 0.90]
- **Tahsilat receipt generation flow** — index_makbuzmodal, index_makbuzpdf, index_makbuzmetin, index_makbuzbilgi, index_sayiyazi, index_tutaryazi, index_yenimakbuzno [EXTRACTED 0.90]
- **Supplier live price lookup and saved price flow** — index_tdcanligetir, index_tdfonk, index_tdsepetpenceresi, index_tdcanlikaydet, index_tfiyatform, index_tdexcelmodal, index_tdtoplu_yaz [EXTRACTED 0.90]
- **Manual e-Fatura issuing flow (form to queue to bridge to local records)** — index_efkesform, index_efkkuyrukisle, index_efkkes, index_efkgovde, index_pzfaturagovde [EXTRACTED 0.95]
- **Invoice PDF fetch, cache and display pipeline** — index_faturapdfal, index_fpdfdepodan, index_fpdfdepoya, index_fpdfarkaplan, index_pdfsayfalariciz, index_faturagormodal [EXTRACTED 0.95]
- **Cross-firm shared stock sync flow** — index_ortakyukle, index_ortakhesapla, index_ortakkanal, index_ortakolay, index_ortaksonra, index_ortakyuklesonra, index_ortak [EXTRACTED 0.95]
- **Invoice import pipeline (Excel / PDF / e-Fatura bridge)** — index_faturaexcelmodal, index_faturapdfmodal, index_efatsenk, index_fattamamla, index_faturalarikaydet [EXTRACTED 0.95]
- **Marketplace profit calculation flow** — index_karayar, index_karhesapla, index_karfiyatbul, index_karbaremler, index_karminadet, index_vkar, index_karbagla [EXTRACTED 0.95]
- **Marketplace returns flow (load, list, approve, reject)** — index_pziadeyukle, index_pziadehtml, index_pziadeonay, index_pziaderedmodal, index_pziade [EXTRACTED 0.95]
- **Bildirim (zil) akışı** — index_bildliste, index_bildguncelle, index_bildac, index_bildgorulen [EXTRACTED 1.00]
- **Excel/CSV product import pipeline** — index_stokaktarmodal, index_xlsxoku, index_csvoku, index_kolontahmin, index_basliksatiri [EXTRACTED 1.00]
- **Incremental load, local apply and realtime sync of kayitlar** — index_tumunuyukle, index_kayituygula, index_yereluygula, index_uzakgeldi, index_uzakuygula, index_veribaslat, index_veriyenile [EXTRACTED 1.00]
- **Login, MFA, password renewal and company selection flow** — index_girisekrani, index_guvenlikkapisi, index_mfakurekrani, index_mfakodekrani, index_sifreyenileekrani, index_firmasec, index_firmaac [EXTRACTED 1.00]
- **Mobile app shell** — index_app_bar, index_alt_nav, index_alt_menu, index_mfab, index_msheet [EXTRACTED 1.00]
- **Muhasebe module views** — index_view_faturalar, index_view_cariler, index_view_bankalar, index_view_gelirler, index_view_giderler, index_view_hareketler, index_view_rapor, index_view_odemeler, index_view_personeller [EXTRACTED 1.00]
- **Cross-device picking mark sync (local + ortak_onbellek)** — index_pztopisaret, index_pztopisaretyaz, index_pztoportakcek, index_pztoportakgonder, index_pztopbirles, index_pztopyerel [EXTRACTED 1.00]
- **Yengec/Trendyol product import flow** — index_yengechazirbildir, index_yengecaktarmodal, index_yengecplan, index_topluyaz, index_aktarim_kaynak, index_yengeckurulummodal [EXTRACTED 1.00]
- **Product opening on marketplaces (prepare, send, poll)** — index_pzachazirla, index_pzaccalis, index_pzactakip, index_pzackaydet, index_pzacdurumhtml [EXTRACTED 1.00]
- **Deploy stack: GitHub Pages + Supabase + PWA** — readme_github_pages, readme_supabase, readme_pwa_install [EXTRACTED 1.00]
- **Teklif export formats (HTML, PDF, DOCX)** — index_teklifhtml, index_teklifpdf, index_teklifdocx, index_teklifmetin, index_dosyakaydet [EXTRACTED 1.00]
- **Marketplace credential save/test/remove flow** — index_pazaryeriayarmodal, index_supabase_pazaryeri_hesap, index_pzcagir, index_pzraporgetir [INFERRED 0.75]
- **Amazon listing payload helpers** — index_pzamzmarka, index_pzamzean, index_pzamzmuaf, index_pzamzad, index_pzamzoto, index_pzamzkopyabirlestir, index_pzeangecerli [INFERRED 0.85]
- **Bulk marketplace listing flow (payload build, queue, status banner)** — index_pztopluacmodal, index_pzurungovde, index_pztiekle, index_pztiyenile, index_pztibant, index_supabase_pz_kuyruk [INFERRED 0.85]
- **Picking list (Toplama) flow: compute, marks, supplier restock** — index_pztoplamahesap, index_pztoplamamodal, index_pztoplamasayfa, index_pztedarikekle, index_tdhizliara, index_pzkargoadi [INFERRED 0.85]
- **Marketplace price/stock push via server queue** — index_pzfssiraya, index_pztiekle, index_table_pz_kuyruk, index_pztekmodal, index_pzfsselicimodal, index_pzfiyatraporumodal, index_hizliduzenle [INFERRED 0.85]
- **Marketplace stock and price sync flow** — index_pzstokesitle, index_pzstoktetikle, index_pzfiyatgonder, index_pzbaglial, index_ayar_pazaryeristok [INFERRED 0.85]
- **Pazaryeri kargo fişi akışı** — index_anapzkartlar, index_kargofismodal, index_kargofisyazdir, index_pzfisisaretle, index_amzetiketmodal [INFERRED 0.85]
- **Personel payroll calculation (hakediş, devreden, kalan maaş)** — index_hakedis, index_devreden, index_kalanmaas, index_buayek, index_personelodenen [INFERRED 0.85]
- **POS sale completion flow (barcode scan to receipt)** — index_postara, index_posekle, index_posyenile, index_postamamla, index_posfisyazdir [INFERRED 0.85]
- **Stock movement entry modals writing stokHareketleri** — index_stokhareketform, index_sayimform, index_hizliduzenle, index_stokgecmis, index_uruntopluform [INFERRED 0.85]

## Communities (125 total, 69 thin omitted)

### Community 0 - "Arayüz kabuğu ve menüler"
Cohesion: 0.06
Nodes (64): Mobile Menü sheet (#altMenu), Mobile bottom nav (#altNav), Mobile app bar (#appBar), Arvenato Plus PWA (index.html), Bildirimler (notifications) bell, config.js script reference, Ajanda calendar CSS (.aj-*), Mobile card-table CSS (table.kart) (+56 more)

### Community 1 - "e-Fatura köprüsü"
Cohesion: 0.07
Nodes (64): closeModal, EFAT_PROFILLER, efatProfil, Local e-Fatura bridge (localhost:8796), e-Faturam local bridge (efkIstek), efkEksikler, efKesForm, efkGovde (+56 more)

### Community 2 - "Pazaryeri stok/fiyat eşleme"
Cohesion: 0.07
Nodes (40): ayar doc pazaryeriStok / pazaryeriFiyat / pzUrunAc / pzUrunAyar / pzEslesme, gdOnaySorgula, gdOneri, gdTekrarEkle, PZ_FS_YAZ (marketplaces supporting price/stock push), pzAcHazirla (prepare product-open summary), pzAmzAd, pzAmzEan (+32 more)

### Community 3 - "Personel avans ve maaş"
Cohesion: 0.08
Nodes (29): avansEkrani(), ayIsGunu(), baslikSatiri(), buAyAvans(), buAyEk(), buAyMaasOdenen(), devreden(), devredenAvans() (+21 more)

### Community 4 - "Sipariş formu ve PDF"
Cohesion: 0.08
Nodes (32): aramaAdresi, barkodHaritasi, siparisForm (order modal), siparisMetin, siparisPdf, siparisPdfGonder, siparisWhatsapp, sipKdv (+24 more)

### Community 5 - "Barkod ve kimlikler"
Cohesion: 0.09
Nodes (31): kameraAc(), pzDenemeKimlikler, pzDenemeKodlar, pzKimlik, pzKimlikUrun, pzKomisyonOrani, pzPazaryeriCari, pzSatisGruplari (+23 more)

### Community 6 - "Kasa satış (POS)"
Cohesion: 0.10
Nodes (23): POS cart state (ks), ksKaydet(), ksNetFiyat(), ksSatir(), ksTop(), ksYukle(), posAdet(), posAra() (+15 more)

### Community 7 - "Banka ve cari işlemleri"
Cohesion: 0.10
Nodes (29): amzEtiketModal (Amazon Kolay Gönderi), bankaAd, bankaBakiye, bankaHareketleri, cariById, cariTopluExcel, dosyaKaydet, faturaIndirModal (+21 more)

### Community 8 - "Ajanda"
Cohesion: 0.08
Nodes (27): ajandaOlaylari, ajandaTamamla, ajandaTekrarlar, ajandaYakin, ajChip, ajSatir, ajTablo, cariOdemeForm (+19 more)

### Community 9 - "Giriş ve firma seçimi"
Cohesion: 0.13
Nodes (21): cikisYap (sign out), firmaOlusturEkrani, firmaSec (company picker), girisEkrani (login/signup/reset), guvenlikKapisi (MFA/password/firma gate), hesapModal (account menu), kapiGoster (gate screen), kullanicilarModal (user/permission admin) (+13 more)

### Community 10 - "Pazaryeri ayar ve iade"
Cohesion: 0.13
Nodes (19): Supabase function arvenato-pazaryeri, pazaryeriAyarModal (marketplace & e-invoice settings modal), pzAyar (marketplace account status state), pzCagir (marketplace proxy call), pzHataSade, pzHbKargoModal, pzIade state (returns), pzIadeBul (+11 more)

### Community 11 - "Pazaryeri canlı veri"
Cohesion: 0.13
Nodes (19): pzAralikOku, pzCanli (live refresh state), pzCanliYenile, pzDepo (IndexedDB store), pzGetir, pzHakedisOku, pzIlk, pzIptalHatirla (+11 more)

### Community 12 - "Veritabanı şeması"
Cohesion: 0.23
Nodes (10): kayitlar_firma_idx, public.firma_olustur(), public.firma_uyeleri, public.firmalar, public.kayitlar, public.sahip_mi(), public.uye_cikar(), public.uye_ekle() (+2 more)

### Community 13 - "Formlar ve veri arayüzü"
Cohesion: 0.20
Nodes (16): api (setDoc/del/newId adaptörü), cariForm, csvIndir, ekstre (cari statement), firmaForm, hareketForm, #main click data-act dispatcher, shKaynak (stock movement source) (+8 more)

### Community 14 - "Firma açma ve kayıt uygulama"
Cohesion: 0.23
Nodes (16): firmaAc (open company, set role/screens), kapiKapat, katDuzeltModal (category-correction file modal), kayitUygula (rows to state), renderSonra (deferred render), sbHata, Supabase table kayitlar (collections store), topluYaz (bulk write rows) (+8 more)

### Community 15 - "Ortak stok havuzu"
Cohesion: 0.16
Nodes (16): firmaYokFiltre, _ortak (shared stock pool state), ortakRozet, pzFarkSay, pzStokAcikPz, satilanAdet, satisKapaliMi, satRozet (+8 more)

### Community 16 - "Fatura aktarımı"
Cohesion: 0.19
Nodes (15): efatGecerli, efatKayit, efatSenk (Trendyol e-Faturam sync), FAT_ALAN (invoice import column spec), fatAktarSecenek, fatTamamla, faturaAktarSecim, faturaExcelModal (+7 more)

### Community 17 - "Fatura PDF ve görüntüleme"
Cohesion: 0.16
Nodes (14): e-Fatura bridge (EFK local service), fatSecim, faturaGorModal, faturaPdfAl, faturaSatirExcel, faturaWhatsapp, faturaXml, fpdfArkaPlan (+6 more)

### Community 18 - "Pazaryeri kategori eşleme"
Cohesion: 0.15
Nodes (15): pzEsKaydet (serialized mapping save), pzEslesmeHtml (category/brand mapping table), pzKatEslesModal, pzKatOner (category suggestion), pzMarkaEslesModal, pzOE (auto-match state), pzOEAraHtml, pzOECalis (background auto-match scan) (+7 more)

### Community 19 - "Tedarik ve kargo etiketi"
Cohesion: 0.14
Nodes (15): pzKargoEtiket, pzKargoRenk, pzRozet (marketplace badge), pzTedarikEkle (add to supplier draft order), pzTedForm, pzTedSatirEs, pzTedTaslakNot, pzToplamaModal (picking list modal/page) (+7 more)

### Community 20 - "Cari toplu işlemler"
Cohesion: 0.16
Nodes (14): abBildEsitle, cariKullanimSay, cariSecim (toplu cari seçimi), cariTopluSil, cariTopluTur, Supabase tablosu: kayitlar, mAksiyon, mobilCerceve (telefon uygulama çerçevesi) (+6 more)

### Community 21 - "Ana sayfa pazaryeri özeti"
Cohesion: 0.23
Nodes (13): _anaPzYukle (pazaryeri sipariş okuma), anaPzYukle, PZ_SIRA (pazaryeri listesi), pzBugunKargoKpi, pzGecikenListe, pzGecikmis, pzGecikenHtml, pzKargoDegisDugme (+5 more)

### Community 22 - "Firmalar arası aktarım"
Cohesion: 0.21
Nodes (13): aktarKod, digerFirmaYukle, firmaAktarModal, firmaKodYukle, ortakHepsi, ortakHesapla, ortakKanal, ortakOlay (+5 more)

### Community 23 - "Pazaryeri fiyat çarpanı"
Cohesion: 0.18
Nodes (12): pzAmzEk, pzCarpanliFiyat, pzEk, pzFsHucre, pzFsListe, pzFsMetin, pzPF, pzPk (+4 more)

### Community 24 - "Ana sayfa ciro ve KPI"
Cohesion: 0.20
Nodes (12): anaCiroHtml, _anaPz (pazaryeri anasayfa önbelleği), anaPzKartlar, donemOzet, kpi, money, pzTeslim cache, pzTeslimUygula (+4 more)

### Community 25 - "Toplama listesi eksikleri"
Cohesion: 0.20
Nodes (10): pzEksigeAt, pzEksikDugme, pzSatirEksigeAt, pzSatirEksikDugme, pzSatirTopAnahtar, pzSipEksikte, pzSipTopAnahtarlar, pzTopIsaretYaz (+2 more)

### Community 26 - "Fatura silme ve stok"
Cohesion: 0.20
Nodes (11): faturaKayitlariniSil, gercekStok, KOLEKSIYONLAR, pzAmzKokAsin, pzAmzKokHarita, pzHbKokHarita, pzKokIlanHarita, pzKokIlanVar (+3 more)

### Community 27 - "Kâr hesabı"
Cohesion: 0.25
Nodes (11): KAR_PZ (marketplace expense defaults), karAyar, karBagla (Kâr view event binding), karBaremler, karFiyatBul (target-profit price solver), karHesapla (profit calculator), karKargo, karMinAdet (+3 more)

### Community 28 - "Ortak önbellek"
Cohesion: 0.25
Nodes (11): Supabase table ortak_onbellek, pzAmzIslYukle, pzOrtak (shared cache), pzTopBirles (newest-wins merge of picking marks), pzTopDegisti, pzTopOrtakCek, pzTopOrtakGonder, Supabase ortak_onbellek (shared per-firm cache: amz-isleme, toplama-isaret, tyGorselZaman) (+3 more)

### Community 29 - "Bildirimler"
Cohesion: 0.22
Nodes (10): anaUrunPanelleri, bildAc, bildGorulen, bildGuncelle, bildListe, gunEkle, kargoFisModal, pzKargoBekler (+2 more)

### Community 30 - "Hızlı düzenleme"
Cohesion: 0.27
Nodes (8): _frBuyuk (large price change check), frDuzenKaydet (save inline edit), hizliDuzenle (quick stock/price edit modal), pzAltKimlik, pzFsSeciliModal (selected products price/stock push modal), pzFsSiraya (enqueue price/stock sends), pzIlanStokKodu, pzTekModal (single-marketplace price/stock modal)

### Community 31 - "İlan durumu"
Cohesion: 0.22
Nodes (10): pzAltKodlar, pzFsHataUygula (roll back rejected sends), pzIlanDurum (listing state per marketplace), pzIlanFiltre, pzIlanHazirla, pzIlanOrtakCek, pzIlanYaz, pzKodEsleme (+2 more)

### Community 32 - "Stok sayım ve hareket"
Cohesion: 0.22
Nodes (10): sayimForm (stock count form), sipBekliyor, sipStokGeldi, stokDurum, stokHareketForm (stock in/out form), stokKendi, stokMiktar, urunlerExcel (export products to xlsx) (+2 more)

### Community 33 - "Toplu iptal"
Cohesion: 0.25
Nodes (7): pzHSec (bulk-selection set), pzHSecBar, pzHSecilen, pzIptalDugme, pzIptalEdilir, pzSatirIptalDugme, pzTopluIptalModal (bulk order cancel)

### Community 34 - "İlan okuma/gönderme"
Cohesion: 0.29
Nodes (8): pzIlan (listing status state), pzIlanBilgi, pzIlanKaldir, pzIlanOku, pzIlanOrtakGonder, pzIlanSakla, pzIlanSeciliOku, pzIlanYeni

### Community 35 - "Fiyat eşitleme raporu"
Cohesion: 0.33
Nodes (7): frDuzenAc (inline cell editor), frEsAc (bulk price equalize panel), frEsOnizle (bulk price equalize preview), frHataHtml, pzFiyatRaporModal (price/stock difference report), pzFsHata (last rejection reason), pzFsSirada (item queued?)

### Community 36 - "Mağaza ve otomatik kontrol"
Cohesion: 0.29
Nodes (7): Supabase RPC pazaryeri_hesap_durum, pzIlanRozet, pzMagazaYukle, pzOtoKontrol (auto order follow-up), pzOtoSatir, pzStokOtoDegistir, pzUrunLink

### Community 37 - "Ürün açma takibi"
Cohesion: 0.33
Nodes (7): pzAcCalis (send product-open to marketplaces), pzAcDurumHtml, pzAcKaydet (persist pzUrunAc status), pzAcTakip (poll product-open results), pzCiz (render marketplace panel in product card), pzOzYukle (load category attributes), Supabase storage bucket urun-gorsel

### Community 38 - "Pazaryeri fatura ve plan"
Cohesion: 0.29
Nodes (6): pzAdEs, pzFaturaAdi, pzFaturaMutabakat, pzOtoOku, pzPlanUygula, pzTySiparisOzet

### Community 39 - "Cari bakiye kuralı"
Cohesion: 0.40
Nodes (5): cariBakiye, kasaBanka, kasaKartlarHtml, r2, TYPES (hareket türleri)

### Community 40 - "Sipariş işleme alma"
Cohesion: 0.40
Nodes (6): pzAmzIsl (Amazon processing marks state), pzAmzIslIsaretle, pzAsamaUy, pzIslemeAl (mark orders as processing), pzIslemeAlinir, pzIslemede

### Community 41 - "Pazaryeri raporu"
Cohesion: 0.33
Nodes (6): pzRapor (all-marketplaces report state), pzRaporAc, pzRaporGetir, pzRaporHtml, pzRaporOzet, pzSiparisleriOku

### Community 42 - "Tedarikçi B2B arama"
Cohesion: 0.33
Nodes (6): Supabase edge function TD_FONK (supplier price scraper), tdBarkodSade (strip barcode letter prefix, GTIN check), tdCanliGetir, tdFonk (supplier B2B function call), tdHizliAra (live supplier B2B search overlay), tdSepetPenceresi

### Community 43 - "Excel/Yengeç aktarımı"
Cohesion: 0.50
Nodes (5): AKTARIM_KAYNAK (import sources), idUret (random id), yengecAktarModal, yengecHazirBildir, yengecPlan (import matching plan)

### Community 44 - "Yönlendirme ve ekran yetkisi"
Cohesion: 0.50
Nodes (5): altMenuAc, ekranAcik, firmaEkran (personel ekran kısıtı), personelUygula, setView (hash yönlendirme)

### Community 45 - "Kargo ve toplama"
Cohesion: 0.40
Nodes (5): KARGO_TEK (carrier name normalization), pzKargoAdi, pzTopIsaret, pzToplamaHesap (picking list computation), pzTopYerel

### Community 46 - "Ürün resimleri"
Cohesion: 0.50
Nodes (5): pzAdetResim, pzAmzResim, pzAmzResimGetir, pzAmzResimler, pzUrunResim

### Community 47 - "Hakediş ve kesinti"
Cohesion: 0.60
Nodes (5): pzHakedisHarita, pzIslemTuru, pzKayitHakedis, pzKayitKesinti, pzKayitYon

### Community 48 - "Ajanda formu"
Cohesion: 0.50
Nodes (4): AJ_TUR / AJ_HAZIR / OD_HAZIR presets, ajandaForm, ajSagKapat, ajSagMenu (context menu)

### Community 49 - "Banka formu"
Cohesion: 0.67
Nodes (4): bankaForm(), fmtIban(), Supabase table bankalar, vBankalar()

### Community 50 - "Ortak stok biçimi"
Cohesion: 0.50
Nodes (3): fmtMiktar, ortakBekler, stokYaz

### Community 51 - "Tedarik düğmeleri"
Cohesion: 0.50
Nodes (4): pzSatirTedDugme, pzTedAraBilgi, pzTedDugme, pzTedDugmeHtml

### Community 52 - "Sipariş aşamaları"
Cohesion: 0.67
Nodes (3): PZ_ASAMA (order stage tabs), pzAsamaHtml, pzSayfala (order list pagination)

### Community 53 - "Cari temizleme"
Cohesion: 0.67
Nodes (3): pzCariAdaylari, pzCariTemizle, pzCariTemizleEkrani

### Community 54 - "İade gösterimi"
Cohesion: 0.67
Nodes (3): pzIadeHtml, pzIadeKargoHtml, pzIadeResimLink

### Community 55 - "Satır kâr ve tutar"
Cohesion: 0.67
Nodes (3): pzSatirKar, pzSatirTutar, pzUrunStokHtml

## Ambiguous Edges - Review These
- `sayiOku` → `urunForm`  [AMBIGUOUS]
  index.html · relation: semantically_similar_to

## Knowledge Gaps
- **251 isolated node(s):** `Dark theme (prefers-color-scheme / data-theme)`, `Login gate (#kapi)`, `Modal root (#modalRoot, .modal/.overlay)`, `Mobile action sheet (#mSheet)`, `Toplama listesi CSS (.tp-tablo, .tp-dugmeler)` (+246 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 288 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **69 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `api (setDoc/del/newId adaptörü)` connect `Formlar ve veri arayüzü` to `Stok sayım ve hareket`, `Ürün açma takibi`, `Banka ve cari işlemleri`, `Ajanda`, `Pazaryeri ayar ve iade`, `Firma açma ve kayıt uygulama`, `Ajanda formu`, `Fatura aktarımı`, `Tedarik ve kargo etiketi`, `Firmalar arası aktarım`, `Kâr hesabı`, `Hızlı düzenleme`?**
  _High betweenness centrality (0.264) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `pzFaturalandir` (e.g. with `e-Faturam local bridge (efkIstek)` and `pzOtoFatTestGonder`) actually correct?**
  _`pzFaturalandir` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Dark theme (prefers-color-scheme / data-theme)`, `Login gate (#kapi)`, `Modal root (#modalRoot, .modal/.overlay)` to the rest of the system?**
  _251 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Arayüz kabuğu ve menüler` be split into smaller, more focused modules?**
  _Cohesion score 0.06346153846153846 - nodes in this community are weakly interconnected._
- **Why does `pzSiparisPlan (order→ledger plan)` connect `Barkod ve kimlikler` to `e-Fatura köprüsü`, `Personel avans ve maaş`?**
  _High betweenness centrality (0.152) - this node is a cross-community bridge._
- **Should `e-Fatura köprüsü` be split into smaller, more focused modules?**
  _Cohesion score 0.06646825396825397 - nodes in this community are weakly interconnected._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `sayiOku` and `urunForm`?**
  _Edge tagged AMBIGUOUS (relation: semantically_similar_to) - confidence is low._