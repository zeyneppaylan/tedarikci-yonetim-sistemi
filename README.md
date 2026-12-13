# Tedarikçi Teklif, Sipariş ve Performans Yönetim Sistemi

Veritabanı Programlama dersi grup projesi.

Sistem; tedarikçilerden teklif toplanmasını, kabul edilen tekliflerin siparişe dönüştürülmesini, teslimatların takibini ve tedarikçilerin teslim süresi, kalite ve fiyat uyumuna göre puanlanmasını sağlar.

**Akış:** Teklif → Sipariş → Teslimat → Performans Değerlendirmesi

---

## Ekip ve Görev Dağılımı

| Üye | Modül | Sorumlu Olduğu Dosya |
|---|---|---|
| Zeynep | Tedarikçi ve Teklif Yönetimi | `sql/01_tedarikci_teklif.sql` |
| Furkan | Sipariş ve Teslimat Yönetimi | `sql/02_siparis_teslimat.sql` |
| Fatih | Performans ve Raporlama | `sql/03_performans.sql` |

### Zeynep – Tedarikçi ve Teklif
- **Tablolar:** Tedarikci, TedarikciIletisim, Kategori, Urun, TedarikciUrun, Teklif, TeklifKalem
- **Prosedürler:** tedarikçi ekleme/güncelleme, teklif oluşturma, teklif karşılaştırma
- **Fonksiyon:** teklif toplam tutarı
- **Trigger'lar:** süresi dolan teklifin kabulünü engelleme, kara listedeki tedarikçiye teklif engeli
- **View'lar:** aktif teklifler, ürün bazında tedarikçi listesi

### Furkan – Sipariş ve Teslimat
- **Tablolar:** Siparis, SiparisKalem, Teslimat, TeslimatKalem, Fatura, Odeme
- **Prosedürler:** tekliften sipariş oluşturma (transaction), teslimat kaydı, sipariş iptali
- **Fonksiyon:** sipariş kalan miktarı
- **Trigger'lar:** sipariş toplamını güncelleme, fazla teslimat engeli
- **View'lar:** bekleyen siparişler, geciken siparişler

### Fatih – Performans ve Raporlama
- **Tablolar:** PerformansKriteri, KaliteKontrol, TedarikciPuan, Kullanici, Rol, IslemLog
- **Prosedürler:** tedarikçi puanı hesaplama, dönemsel performans raporu
- **Fonksiyonlar:** zamanında teslim oranı, kalite skoru, fiyat uyum oranı
- **Trigger'lar:** teslimat sonrası otomatik performans kaydı, işlem log'u (audit)
- **View'lar:** tedarikçi sıralaması, aylık performans özeti
- **Ek:** kullanıcı/rol yetkileri (GRANT/REVOKE)

### Ortak Görevler
- ER diyagramı ve normalizasyon
- Uçtan uca entegrasyon testi
- Rapor ve sunum (herkes kendi modül bölümünü yazar)

---

## Klasör Yapısı

```
/docs
  er_diyagrami.png          → ER diyagramı
  rapor.pdf                 → Proje raporu
/sql
  00_kurulum.sql            → Veritabanının oluşturulması
  01_tedarikci_teklif.sql   → Zeynep
  02_siparis_teslimat.sql   → Furkan
  03_performans.sql         → Fatih
  99_test_verisi.sql        → Örnek veriler
README.md
```

---

## İsimlendirme Kuralları

| Nesne | Kural | Örnek |
|---|---|---|
| Tablo | PascalCase, tekil, Türkçe karakter yok | `Tedarikci`, `SiparisKalem` |
| Birincil anahtar | `TabloAdi` + `ID` | `TedarikciID` |
| Yabancı anahtar | Bağlandığı tablonun PK adı | `TedarikciID` |
| Stored procedure | `sp_` öneki | `sp_TeklifOlustur` |
| Fonksiyon | `fn_` öneki | `fn_KaliteSkoru` |
| View | `vw_` öneki | `vw_GecikenSiparisler` |
| Trigger | `trg_` + tablo + olay | `trg_Teslimat_Insert` |

- Türkçe karakter (ç, ğ, ı, ö, ş, ü) **kullanılmaz**.
- Her prosedür, fonksiyon ve trigger'ın başına ne yaptığını açıklayan kısa bir yorum satırı eklenir.

---

## Kurulum

**Kullanılan VTYS:** Microsoft SQL Server (MSSQL)
**Geliştirme aracı:** SQL Server Management Studio (SSMS)

Veritabanı sıfırdan kurulurken script'ler SSMS'te **sırasıyla** çalıştırılır:

1. `sql/00_kurulum.sql`
2. `sql/01_tedarikci_teklif.sql`
3. `sql/02_siparis_teslimat.sql`
4. `sql/03_performans.sql`
5. `sql/99_test_verisi.sql`

> **Not:** Her script'te prosedür, fonksiyon, view ve trigger tanımları `GO` ile ayrılır. Script'ler tekrar çalıştırılabilir olmalıdır; bu yüzden nesneler `CREATE OR ALTER` ile, tablolar ise `DROP TABLE IF EXISTS` ile oluşturulur.

---

## Çalışma Kuralları

- Çalışmaya başlamadan önce **mutlaka** `git pull` yapılır.
- Herkes ağırlıklı olarak kendi dosyasında çalışır.
- Başka bir modülün tablosunu etkileyen değişiklik (yeni foreign key, kolon değişikliği vb.) yapılmadan önce gruba haber verilir.
- Commit mesajları kısa ve açıklayıcı olur:
  - `Teklif tablolari eklendi`
  - `sp_TekliftenSiparisOlustur yazildi`
  - `Performans trigger'i duzeltildi`

---



> Bağımlılık nedeniyle beklenmemesi için Furkan ve Fatih, diğer modüllerin tabloları hazır olana kadar geçici örnek verilerle çalışabilir.
