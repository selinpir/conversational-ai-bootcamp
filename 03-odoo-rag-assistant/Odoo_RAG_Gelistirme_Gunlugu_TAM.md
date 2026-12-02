# Odoo ERP RAG Assistant

## Proje Geliştirme Günlüğü | PART 1–8

**Proje:** Odoo ERP RAG Assistant  

**Konu:** Retrieval-Augmented Generation (RAG)  

**Proje türü:** Eğitim amaçlı, ticari olmayan chatbot  

**Geliştirme ortamı:** MacBook Air M4, Docker, n8n  

---

# 1. Projenin Amacı

Odoo ERP yazılımının satın alma ve stok yönetimi süreçleri hakkında kullanıcıların sorularına, resmî dokümanlardan hazırlanan bilgi tabanını kullanarak Türkçe yanıt veren bir RAG chatbot geliştirmek.

Chatbot'un temel özellikleri:

- Kullanıcılardan Türkçe sorular almak.

- Odoo dokümantasyonundan hazırlanan içeriklerde anlamsal arama yapmak.

- İlgili doküman parçalarını vektör veritabanından getirmek.

- Bir LLM aracılığıyla kaynaklara dayalı Türkçe yanıt oluşturmak.

- Yanıtlarda kaynak dokümanın adını veya URL'sini göstermek.

- Belgelerde bulunmayan bilgileri uydurmamak.

## 1.1 RAG mimarisi

Proje iki ayrı n8n workflow'undan oluşacak.

**Workflow 1: Document Indexing**

```text

Odoo Documentation

        |

        v

Document Loading

        |

        v

Text Cleaning

        |

        v

Text Splitting (Chunking)

        |

        v

Ollama Embedding Model

        |

        v

Supabase + pgvector

```

**Workflow 2: RAG Chatbot&#x20;**

```text

User Question

        |

        v

Chat Trigger

        |

        v

Question Embedding

        |

        v

Supabase Vector Search

        |

        v

Relevant Documents (Top-K)

        |

        v

LLM

        |

        v

Turkish Answer + Sources

```

---

# 2. Kullanılan Teknolojiler

| Bileşen | Teknoloji | Durum |

|---|---|---|

| Workflow Automation | n8n (Docker) | Kuruldu |

| Database | Supabase PostgreSQL | Kuruldu |

| Vector Extension | pgvector | Etkinleştirildi |

| Embedding Platform | Ollama | Bağlandı |

| Embedding Model | `bge-m3:latest` | Kullanıldı |

| Embedding Dimension | 1024 | Doğrulandı |

| Chat LLM | Henüz seçilmedi | PART 5 |

| Chat Interface | n8n Chat Trigger | PART 5 |

| Document Format | Markdown / JSON | Hazırlandı |

| Language | Türkçe | Belirlendi |

---

# PART 1 | Şirket Araştırması ve Kaynak Hazırlığı

**Durum: TAMAMLANDI**

## 3. Şirket seçimi

**Şirket:** Odoo S.A.  

**Ürün:** Odoo ERP 19.0  

**Proje kapsamı:** Satın alma, tedarik, mal kabul ve fatura yönetimi.

Odoo seçilmesinin nedenleri:

1\. ERP alanıyla ilişkili olması.

2\. Resmî ve kapsamlı dokümantasyon sunması.

3\. Dokümantasyon deposunun CC BY-SA 4.0 lisansına sahip olması.

4\. Satın alma süreçlerinin birbiriyle bağlantılı bir bilgi tabanı oluşturması.

5\. GitHub'da teknik portföy projesi olarak sunulabilmesi.

## 3.1 Kullanılan dört resmî kaynak

### Kaynak 1: Requests for Quotation (RFQ)

**Yerel dosya:** `01_teklif_talebi.md`

**İçerik:**

- Teklif talebi oluşturma.

- Tedarikçi seçimi.

- Ürün ve miktar belirleme.

- Teklifin satın alma siparişine dönüştürülmesi.

**Kaynak URL:**

https://www\.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/manage_deals/rfq.html

### Kaynak 2: Control Policies

**Yerel dosya:** `02_fatura_kontrol_politikalari.md`

**İçerik:**

- Fatura kontrol politikaları.

- Sipariş edilen miktara göre faturalama.

- Teslim alınan miktara göre faturalama.

- Three-way matching (üçlü eşleştirme).

**Kaynak URL:**

https://www\.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/manage_deals/control_bills.html

### Kaynak 3: One-Step Receipt

**Yerel dosya:** `03_tek_adim_mal_kabul.md`

**İçerik:**

- Mal kabul işlemleri.

- Depoya ürün girişi.

- Teslim alınan miktarların kontrolü.

- Tek adımlı stok girişi.

**Kaynak URL:**

https://www\.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_delivery_one_step.html

### Kaynak 4: Manage Vendor Bills

**Yerel dosya:** `04_tedarikci_faturalari.md`

**İçerik:**

- Tedarikçi faturası oluşturma.

- Satın alma siparişiyle fatura eşleştirme.

- Fatura doğrulama.

- Ödeme kayıtları.

**Kaynak URL:**

https://www\.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/manage_deals/manage.html

## 3.2 Hazırlanan JSON dosyası

**Dosya adı:** `odoo_kaynaklar_n8n.json`

Dört Türkçe doküman tek JSON dizisi içerisinde birleştirildi.

Her belge aşağıdaki alanlarla temsil edildi:

| Alan | Açıklama |

|---|---|

| `id` | Benzersiz belge kimliği |

| `title` | Belge başlığı |

| `content` | Türkçe hazırlanmış metin |

| `source_url` | Resmî doküman bağlantısı |

| `source_file_url` | Resmî kaynak dosya bağlantısı |

| `license` | Lisans bilgisi |

**Önemli:** Belgeler orijinal metinlerin birebir kopyası değil, resmî dokümantasyondan hazırlanmış Türkçe bilgi notlarıdır.

## 3.3 Telif ve kaynak atıfları

Odoo dokümantasyon deposunun lisansı: **CC BY-SA 4.0**

- Resmî dokümantasyon: https://www\.odoo.com/documentation/19.0/

- GitHub deposu: https://github.com/odoo/documentation

- Lisans: https://creativecommons.org/licenses/by-sa/4.0/

### PART 1 kontrol listesi

- [x] Proje kapsamını belirleme.

- [x] En az iki resmî kaynak bulma.

- [x] Dört resmî doküman seçme.

- [x] İçerikleri temizleme ve Türkçe hazırlama.

- [x] Belge adı ve kaynak URL'lerini saklama.

- [x] n8n için JSON veri dosyası hazırlama.

**Sonuç:** 4 kullanılabilir kaynak hazırlandı.

---

# PART 2 | Geliştirme Ortamı ve API Bağlantıları

**Durum: TAMAMLANDI**

## 4. n8n ortamı

n8n daha önce Docker üzerinde kurulmuştu.

Docker Desktop açıldı ve n8n arayüzüne erişim sağlandı.

**Yerel n8n adresi:**

```text

http://localhost:5678

```

**Terminal kontrol komutu:**

```bash

docker ps

```

## 4.1 Oluşturulan workflow

**Workflow adı:**

`Odoo RAG - 01 Document Indexing`

İlk eklenen node'lar:

1\. Manual Trigger

2\. Supabase Vector Store

Supabase Vector Store işlem türü:

`Add documents to vector store`

Daha sonra Code, Loop Over Items, Default Data Loader, Recursive Character Text Splitter ve Embeddings Ollama node'ları eklendi.

## 4.2 Supabase kurulumu

**Proje adı:** `odoo-rag-assistant`

Supabase üzerinden yeni PostgreSQL projesi oluşturuldu.

Kurulumda:

- Free plan seçildi.

- Europe / Frankfurt bölgesi tercih edildi.

- Database Password oluşturuldu.

- Automatic RLS özelliği etkinleştirildi.

Supabase URL ve API anahtarı n8n Credentials bölümüne kaydedildi.

**Güvenlik:**

- API anahtarı kod içine yazılmadı.

- Secret Key GitHub'a eklenmeyecek.

- Veritabanı parolası paylaşılmayacak.

- Credentials yalnızca n8n üzerinde saklanacak.

## 4.3 Supabase ve n8n bağlantısı

Supabase Vector Store node'unda Supabase credential oluşturuldu.

Bağlantı başarıyla tamamlandı.

## 4.4 Ollama kurulumu

OpenAI API yerine yerel Ollama kullanılmasına karar verildi.

**Embedding modeli:**

`bge-m3:latest`

Model indirme komutu:

```bash

ollama pull bge-m3

```

Yüklü modelleri görüntüleme:

```bash

ollama list

```

Ollama servis kontrolü:

```bash

curl http://localhost:11434/api/version

```

n8n Docker üzerinde, Ollama ise Mac üzerinde çalışıyor.

Bu yüzden n8n bağlantı adresi:

```text

http://host.docker.internal:11434

```

**n8n Ollama Credential ayarları:**

| Alan | Değer |

|---|---|

| Base URL | `http://host.docker.internal:11434` |

| API Key | Boş |

| Allowed HTTP Request Domains | Specific Domains |

| Allowed Domain | `host.docker.internal` |

Bağlantı testi başarılı oldu.

### PART 2 kontrol listesi

- [x] Docker ve n8n kontrol edildi.

- [x] Supabase oluşturuldu.

- [x] Supabase n8n'e bağlandı.

- [x] Ollama kuruldu ve bağlandı.

- [x] Embedding modeli seçildi.

---

# PART 3 | Vector Database Kurulumu

**Durum: TAMAMLANDI**

## 5. pgvector kurulumu

Supabase üzerinde:

`Database → Extensions`

bölümüne girildi.

`vector` eklentisi etkinleştirildi.

**Extension schema:** `extensions`

## 5.1 Documents tablosu

| Sütun | Veri tipi | Açıklama |

|---|---|---|

| `id` | BIGSERIAL | Kayıt kimliği |

| `content` | TEXT | Metin parçası |

| `metadata` | JSONB | Belge bilgileri |

| `embedding` | vector(1024) | Sayısal vektör |

Tablo adı:

`public.documents`

Tablo oluşturmak için kullanılan yapının nihai karşılığı:

```sql

CREATE TABLE IF NOT EXISTS public.documents (

    id BIGSERIAL PRIMARY KEY,

    content TEXT,

    metadata JSONB DEFAULT '{}'::jsonb,

    embedding extensions.vector(1024)

);

```

**Not:** Bu kod sıfırdan kurulum içindir. Mevcut tablo zaten oluşturulduğundan tekrar çalıştırılması gerekmez.

## 5.2 Row Level Security

RLS etkinleştirildi.

```sql

ALTER TABLE public.documents

ENABLE ROW LEVEL SECURITY;

```

n8n'in sunucu tarafında yetkili bir Supabase credential kullanması sağlandı. Secret key gizli tutulacak.

## 5.3 match_documents fonksiyonu

Kullanıcının sorusuna benzer doküman parçalarını bulmak için PostgreSQL fonksiyonu oluşturuldu.

```sql

CREATE OR REPLACE FUNCTION public.match_documents (

    query_embedding extensions.vector(1024),

    match_count INT DEFAULT 4,

    **filter** JSONB DEFAULT '{}'::jsonb

)

RETURNS TABLE (

    id BIGINT,

    content TEXT,

    metadata JSONB,

    similarity FLOAT

)

LANGUAGE plpgsql

STABLE

AS $$

BEGIN

    RETURN QUERY

    SELECT

        d.id,

        d.content,

        d.metadata,

        1 - (d.embedding <=> query_embedding)

            AS similarity

    FROM public.documents d

    WHERE d.metadata @> **filter**

    ORDER BY d.embedding <=> query_embedding

    LIMIT match_count;

END;

$$;

```

Bu fonksiyon:

1\. Sorunun embedding vektörünü alır.

2\. Veritabanındaki vektörlerle karşılaştırır.

3\. Cosine distance kullanarak benzerliği hesaplar.

4\. En alakalı doküman parçalarını döndürür.

**Top-K başlangıç hedefi:** 4

Top-K ayarı chatbot arama aşamasında kullanılacak; henüz gerçek retrieval testi yapılmadı.

## 5.4 Embedding boyutu doğrulaması

Kullanılan SQL sorgusu:

```sql

SELECT

    format_type(atttypid, atttypmod)

        AS embedding_type

FROM pg_attribute

WHERE attrelid = 'public.documents'::regclass

AND attname = 'embedding';

```

**Doğrulanan sonuç:**

```text

vector(1024)

```

### PART 3 kontrol listesi

- [x] SQL Editor açıldı.

- [x] pgvector etkinleştirildi.

- [x] documents tablosu oluşturuldu.

- [x] Embedding boyutu 1024 yapıldı.

- [x] match_documents fonksiyonu oluşturuldu.

- [x] Veritabanı kayıt ve arama için hazırlandı.

**Not:** Arama fonksiyonu oluşturulmuş durumda, fakat gerçek bir kullanıcı sorusuyla retrieval testi henüz yapılmadı.

---

# PART 4 | Workflow 1: Document Indexing

**Durum: TAMAMLANDI**

## 6. İndeksleme workflow yapısı

**Workflow adı:**

`Odoo RAG - 01 Document Indexing`

Ana node sıralaması:

```text

Manual Trigger

       |

       v

Load Odoo Documents

       |

       v

Loop Over Items

       |

       v

Supabase Vector Store

       |

       +---------------------+

       |                     |

 Embeddings Ollama     Default Data Loader

                             |

                     Recursive Character

                        Text Splitter

```

**Döngü:** Supabase Vector Store ana çıkışı Loop Over Items girişine geri bağlandı.

## 6.1 Load Odoo Documents

Node türü: `Code`

Node adı: `Load Odoo Documents`

**Ayarlar:**

| Parametre | Değer |

|---|---|

| Language | JavaScript |

| Mode | Run Once for All Items |

| Output | 4 items |

Dört Odoo dokümanı JavaScript içerisinde nesne olarak tanımlandı.

Her nesnede:

```javascript

{

  id: "odoo19-rfq",

  title: "Teklif Talepleri",

  content: "Odoo dokümanının Türkçe metni...",

  source_url: "https://www\.odoo.com/...",

  license: "CC BY-SA 4.0"

}

```

alanları bulunuyor.

Code node'unun temel dönüş yapısı:

```javascript

**return** documents.map(doc => ({

  json: {

    ...doc,

    license: "CC BY-SA 4.0",

    language: "tr",

    company: "Odoo S.A."

  }

}));

```

**Sonuç:** Dört doküman, dört ayrı n8n item'ı olarak hazırlandı.

## 6.2 Loop Over Items

Node türü: `Loop Over Items`

**Ayarlar:**

| Parametre | Değer |

|---|---|

| Batch Size | 1 |

| Reset | Kapalı |

Her seferinde bir Odoo dokümanı işlendi.

Bunun amacı, Default Data Loader gibi AI alt node'larında belge metinlerinin ve metadata alanlarının karışmasını önlemekti.

**Bağlantı:**

```text

Loop (loop output)

       |

       v

Supabase Vector Store

       |

       v

Loop Over Items (input)

```

`done` çıkışı indeksleme aşamasında boş bırakıldı.

## 6.3 Supabase Vector Store

Node türü: `Supabase Vector Store`

**Operation:** `Add documents to vector store`

| Alan | Değer |

|---|---|

| Credential | Supabase bağlantısı |

| Table Name | `documents` |

| Document Input | Default Data Loader |

| Embedding Input | Embeddings Ollama |

Bu node doküman chunk'larını embedding vektörleriyle birlikte Supabase'e kaydetti.

## 6.4 Embeddings Ollama

Node: `Embeddings Ollama`

| Parametre | Değer |

|---|---|

| Model | `bge-m3:latest` |

| Embedding Dimensions | 1024 |

| API | Ollama Local |

| Base URL | `http://host.docker.internal:11434` |

Embedding modeli metinleri 1024 boyutlu vektörlere dönüştürdü.

## 6.5 Default Data Loader

Node: `Default Data Loader`

| Parametre | Değer |

|---|---|

| Type of Data | JSON |

| Mode | Load Specific Data |

| Text Splitting | Custom |

**Metin alanı:**

```javascript

{{ $json.content }}

```

Expression olarak tanımlandı.

### Metadata alanları

| Metadata Name | Expression |

|---|---|

| `id` | `{{ $json.id }}` |

| `title` | `{{ $json.title }}` |

| `source_url` | `{{ $json.source_url }}` |

| `license` | `{{ $json.license }}` |

Bu alanlarla her chunk'ın hangi Odoo dokümanından geldiği saklandı.

## 6.6 Recursive Character Text Splitter

Node türü:

`Recursive Character Text Splitter`

İlk önerilen ayar:

- Chunk Size: 800

- Chunk Overlap: 100

Ancak dokümanların kısa olması nedeniyle indeksleme öncesinde ayarlar değiştirildi.

**Gerçek kullanılan ayarlar:**

| Parametre | Değer |

|---|---|

| Chunk Size | **300** |

| Chunk Overlap | **50** |

| Unit | Karakter |

| Splitter | Recursive Character Text Splitter |

**Chunk:** Uzun bir metnin küçük parçasıdır.

**Chunk Overlap:** Ardışık parçalar arasında korunan ortak metindir.

## 6.7 İlk indeksleme

Workflow kaydedildi ve `Execute Workflow` ile çalıştırıldı.

**Sonuç:** Workflow başarılı çalıştı.

Odoo dokümanları parçalara ayrılarak embedding vektörleriyle birlikte Supabase'e kaydedildi.

Aynı workflow tekrar çalıştırılırsa mükerrer kayıtlar oluşabileceği için kontrolsüz tekrar çalıştırılmamalıdır.

---

# 7. Supabase SQL Doğrulamaları

## 7.1 Toplam chunk, belge ve embedding sayısı

Çalıştırılan sorgu:

```sql

SELECT

    COUNT(*) AS toplam_chunk,

    COUNT(DISTINCT metadata->>'id')

        AS belge_sayisi,

    COUNT(embedding)

        AS embedding_sayisi

FROM public.documents;

```

**Gerçek sonuçlar:**

| Parametre | Sonuç |

|---|---:|

| Toplam Chunk | 10 |

| Belge Sayısı | 4 |

| Embedding Sayısı | 10 |

Bu sonuçlarla:

- Dört dokümanın indekslendiği,

- Toplam 10 chunk oluşturulduğu,

- Bütün chunk kayıtlarında embedding bulunduğu

doğrulandı.

## 7.2 Belge ve kaynak metadata sorgusu

```sql

SELECT

    metadata->>'id' AS belge_id,

    metadata->>'title' AS belge_adi,

    metadata->>'source_url' AS kaynak_url,

    COUNT(*) AS chunk_sayisi

FROM public.documents

GROUP BY

    metadata->>'id',

    metadata->>'title',

    metadata->>'source_url'

ORDER BY belge_adi;

```

**Amaç:**

Her chunk'ın kaynak belge bilgilerini kontrol etmek.

Beklenen sonuç dört farklı belge kimliği ve bunların kaynak bağlantılarıdır.

## 7.3 Embedding boyutu kontrolü

```sql

SELECT DISTINCT

    vector_dims(embedding)

        AS embedding_boyutu

FROM public.documents;

```

**Beklenen sonuç:**

```text

1024

```

## 7.4 Gelecekte kullanabileceğimiz kontrol sorgusu

```sql

SELECT

    id,

    LEFT(content, 120) AS metin_onizleme,

    metadata->>'title' AS belge,

    metadata->>'source_url' AS kaynak,

    vector_dims(embedding) AS boyut

FROM public.documents

ORDER BY id;

```

Bu sorgu, oluşturulan kayıtların içeriklerini ve kaynak bilgilerini hızlıca incelemeye yarar.

---

# 8. PART 4 Sonuçları

**İndeksleme işlemi başarılı olarak tamamlandı.**

- [x] Kaynak metinleri n8n'e aktarıldı.

- [x] Default Data Loader kullanıldı.

- [x] Recursive Character Text Splitter kullanıldı.

- [x] Chunk Size ve Overlap ayarlandı.

- [x] `bge-m3` ile embedding oluşturuldu.

- [x] Vektörler Supabase'e kaydedildi.

- [x] Gerçek doküman ve chunk sayıları doğrulandı.

- [x] Kaynak metadata yapısı hazırlandı.

## Kesinleşen RAG parametreleri

| Parametre | Gerçek değer |

|---|---|

| Şirket | Odoo S.A. |

| Dokümantasyon | Odoo ERP 19.0 |

| Vector Database | Supabase PostgreSQL + pgvector |

| Embedding Model | `bge-m3:latest` |

| Embedding Platform | Ollama |

| Embedding Dimension | 1024 |

| Chunk Size | 300 |

| Chunk Overlap | 50 |

| Chunk Unit | Karakter |

| Document Count | **4** |

| Chunk Count | **10** |

| Embedding Count | **10** |

| Top-K | 4 (planlandı) |

| Chat LLM | Henüz seçilmedi |

**Not:** Top-K ve Chat LLM, PART 5 tamamlandığında gerçek kullanılan değerlerle kesinleştirilecek.

---

# 9. Genel Proje İlerlemesi

| Part | Açıklama | Durum |

|---|---|---|

| PART 1 | Şirket araştırması ve kaynak hazırlığı | Tamamlandı |

| PART 2 | n8n, Supabase ve Ollama bağlantıları | Tamamlandı |

| PART 3 | Vector Database kurulumu | Tamamlandı |

| PART 4 | Doküman indeksleme | Tamamlandı |

| PART 5 | RAG Chatbot | Başlanmadı |

| PART 6 | Test ve değerlendirme | Başlanmadı |

| PART 7 | Airtable teslimi | Başlanmadı |

| PART 8 | GitHub ve CV optimizasyonu | Başlanmadı |

---

# 10. Sonraki Aşama: PART 5

**Henüz başlanmadı.**

## PART 5 | Workflow 2: RAG Chatbot

Yapılacak işlemler:

- [ ] Yeni chatbot workflow'u oluşturma.

- [ ] Chat Trigger node'u ekleme.

- [ ] Kullanıcının sorusunu embedding'e dönüştürme.

- [ ] Supabase Vector Store üzerinden ilgili dokümanları arama.

- [ ] Top-K değerini ayarlama.

- [ ] Yerel veya ücretsiz Chat LLM seçme.

- [ ] LLM'e yalnızca getirilen kaynaklarla yanıt vermesini söyleme.

- [ ] Türkçe yanıt oluşturma.

- [ ] Kaynak URL'lerini yanıtlarda gösterme.

- [ ] Bilgi bulunmayan sorular için güvenli yanıt davranışı oluşturma.

**Bitiş kriteri:** Kullanıcı sorularına Odoo dokümanlarına dayanarak Türkçe yanıt veren çalışan chatbot.

## PART 5'e geçmeden önce

1\. Workflow 1'in kaydedildiğinden emin olunmalı.

2\. İndeksleme workflow JSON'u dışa aktarılmalı.

3\. Supabase'teki 10 chunk korunmalı.

4\. İndeksleme workflow'u gereksiz yere tekrar çalıştırılmamalı.

5\. n8n credential bilgilerinin JSON dosyasına açık şekilde yazılmadığı kontrol edilmeli.

---

# 11. Teknik Kavramlar Sözlüğü

| Kavram | Açıklama |

|---|---|

| RAG | Retrieval-Augmented Generation; kaynaklardan bilgi getirerek yanıt üretme yöntemi |

| Chunk | Dokümandan ayrılan metin parçası |

| Chunk Size | Metin parçasının hedef büyüklüğü |

| Chunk Overlap | Parçalar arasındaki ortak metin miktarı |

| Embedding | Metni sayısal vektör biçiminde temsil etme |

| Vector | Sayı dizisi |

| Vector Database | Vektörleri saklayan ve benzerlik araması sağlayan veritabanı |

| Semantic Search | Anlamsal benzerliğe göre arama |

| Retrieval | Soruya uygun belgeleri getirme |

| Top-K | Arama sonucunda getirilecek en fazla belge parçası sayısı |

| LLM | Büyük dil modeli; getirilen bilgileri kullanarak yanıt üretir |

| Metadata | İçeriğin kimliği, başlığı, kaynağı gibi ek bilgiler |

| RLS | Row Level Security; satır bazlı erişim güvenliği |

| pgvector | PostgreSQL üzerinde vektör işlemleri sağlayan eklenti |

---

# 12. GitHub ve Güvenlik Notları

Proje GitHub üzerinde açık olarak yayımlanacaksa:

- API anahtarları paylaşılmamalı.

- Supabase Secret Key eklenmemeli.

- Veritabanı parolası eklenmemeli.

- n8n credential değerleri paylaşılmamalı.

- Workflow JSON dosyaları kontrol edilmeli.

- Kaynak bağlantıları ve lisans bilgileri korunmalı.

- Odoo S.A.'ya gerekli atıflar yapılmalı.

- Projenin bağımsız eğitim çalışması olduğu açıklanmalı.

- Uyarlanan dokümantasyon içerikleri için CC BY-SA 4.0 koşullarına uyulmalı.

**Proje notu:** Odoo ERP RAG Assistant, Odoo S.A. tarafından geliştirilmiş veya desteklenmiş resmî bir ürün değildir.

---

# 13. Kaldığımız Nokta

**Son tamamlanan işlem:** Dört Odoo dokümanının Supabase üzerinde 10 embedding kaydı olarak indekslenmesi.

**Çalışan sistem:**

```text

4 Odoo Documents

       |

       v

n8n Code Node

       |

       v

Loop Over Items

       |

       v

Default Data Loader

       |

       v

Recursive Text Splitter

       | 300 / 50

       v

Ollama bge-m3

       | 1024 dimensions

       v

Supabase pgvector

       |

       v

10 Stored Chunks

```

**Bir sonraki görev:** `Odoo RAG - 02 Chatbot` workflow'unu oluşturmak.

**Mevcut sonuç:** İndeksleme altyapısı çalışıyor, chatbot ve retrieval aşaması henüz geliştirilmedi.

**Önemli:** Bu doküman, PART 1–4'te yapılan işlemlerin teknik kaydıdır. Daha sonra projeye devam ederken başlangıç referansı olarak kullanılabilir.

---

# PART 5 | Workflow 2: RAG Chatbot

**Durum:** Sohbet arayüzü kuruldu ve üç test sorusuna kullanıcı tarafından görülen yanıtlar alındı. **Ancak son başarılı oturumun `odoo_knowledge_base` araç çağrısı, paylaşılan loglarla bağımsız olarak doğrulanmadı.**

## 14. Neden ikinci workflow oluşturuldu?

İlk workflow dokümanları indeksliyor; ikinci workflow kullanıcının sorusunu alıp **vektör arama + LLM** ile yanıt veriyor. İndekslemeyi her sohbette yeniden çalıştırmamak için iki workflow ayrı tutuldu.

**Workflow adı:** `Odoo RAG - 02 Chatbot`

**Kurulan bağlantılar:**

```text
When Chat Message Received (Chat Trigger)
                |
                v
             AI Agent
              /    \
             /      \
 Ollama Chat Model    odoo_knowledge_base (Supabase Vector Store)
    qwen3.5:4b                          |
                                Embeddings Ollama
                                  bge-m3:latest
```

- **Chat Trigger:** Kullanıcının mesajını alır.
- **AI Agent:** Aracı kullanmaya karar verir; sonuçları yorumlayıp cevap yazar.
- **Ollama Chat Model:** Türkçe yanıt üreten dil modeli.
- **`odoo_knowledge_base`:** Supabase'teki ilgili metin parçalarını arayan AI Agent aracı.
- **Embeddings Ollama:** Sorguyu, indekslemede kullanılan modelle aynı vektör uzayına çevirir.
- **Supabase:** `public.documents` kayıtlarını ve `match_documents` benzerlik fonksiyonunu kullanır.

## 14.1 Chat Trigger kurulumu

- **Node:** `When chat message received`
- **Response Mode:** `When Last Node Finishes`
- **Make Chat Publicly Available:** Kapalı tutuldu.
- **Test:** n8n içindeki `Open Chat` ekranından yapıldı.

`When Last Node Finishes` tercih edilmesinin nedeni, ayrı bir `Respond to Webhook` node'u kullanmadan AI Agent'ın son yanıtını sohbete döndürmekti.

## 14.2 AI Agent ve sohbet modeli

- **Node:** `AI Agent`
- **Chat Model:** `Ollama Chat Model`
- **Model:** İlk kurulumda `qwen3:4b` konuşuldu ve kullanıldı. **Son paylaşılan workflow JSON'unda `qwen3.5:4b` yazıyor.** Bu nedenle proje yeniden açıldığında kesin sürüm JSON'dan kontrol edilmeli.
- **Temperature:** Son JSON'da `0.2`.
- **Max Iterations:** İlk testte `5`; sorun üzerine `8` olarak değiştirildi. Son JSON'da `8`.
- **Return Intermediate Steps:** Test sırasında açılması istendi. Son dışa aktarılan JSON'da **`true`**. Başarılı yanıt alınan belirli denemede kapatılmıştı.
- **Enable Streaming:** Son JSON'da `false`.
- **Memory:** Bağlanmadı; tek soruluk RAG testleri için zorunlu değildi.

**Öğrenilen ayrım:** Embedding modeli (`bge-m3`) yanıt yazmaz. Chat LLM (`qwen3:4b` veya son sürümde `qwen3.5:4b`) yanıtı üretir. İkisi ayrı bileşenlerdir ve ödev formunda ayrı belirtilir.

## 14.3 Supabase arama aracının ayarları

| Alan | Seçim |
|---|---|
| Node | `Supabase Vector Store` |
| Mode | `Retrieve documents for AI Agent as Tool` (`retrieve-as-tool`) |
| Node adı | `odoo_knowledge_base` |
| Table | `documents` |
| Query Name | `match_documents` |
| Embeddings | `bge-m3:latest` |
| Retrieval hedefi | Top-K = 4 |

AI Agent'ın araç açıklaması, Odoo RFQ/PO, mal kabul, fatura kontrolü ve tedarikçi faturaları hakkında bu araçtan arama yapmasını tarif ediyor.

**Dikkat:** İlk kurulum sırasında `Limit = 4` hedeflendi. Ancak paylaşılan son Workflow 2 JSON'unda `Limit` parametresi açıkça bulunmuyor; arama node'unun kendi varsayılanı veya n8n arayüzündeki güncel değer ayrıca kontrol edilmeli. `Top-K = 4` değerini JSON tarafından kesin doğrulanmış bir değer diye yazmamak gerekiyor.

## 14.4 Kullanılan System Message'in amacı

AI Agent'a şu davranışlar talimat olarak verildi:

1. Odoo sorularında `odoo_knowledge_base` aracını kullan.
2. Yalnızca getirilen bilgi parçalarını esas al.
3. Türkçe, kısa ve anlaşılır yanıt yaz.
4. Yeterli bilgi yoksa açıkça **"Bu bilgi mevcut dokümanlarda bulunmuyor."** de.
5. Belge başlığı ve `source_url` bilgisini göster.
6. URL veya işlem adımı uydurma.
7. Aynı aracı gereksiz yere tekrar tekrar çağırma.

İlk System Message daha uzun ve ayrıntılıydı. `Max iterations` hatasından sonra daha kısa bir sürüme geçildi. Son dışa aktarılan JSON'da sadeleştirilmiş sürüm bulunuyor.

**Önemli:** System Message kaynak gösterimini *istemektedir*, fakat araç gerçekten çağrıldı mı sorusunun kesin kanıtı logda görülen retrieval çıktısıdır. Sadece URL yazılmış bir yanıt tek başına bunu ispat etmez.

---

# 15. Hata Günlüğü: Sorunlar, Teşhis ve Çözümler

Bu bölüm özellikle gelecekte aynı sorunlarla karşılaşıldığında izlenecek adımları hatırlamak için tutulmuştur.

## HATA 1 | `Error: Failed to receive response`

**Ne oldu?**

- Workflow 2, n8n'in sohbet ekranında `Failed to receive response` hatası verdi.
- İlk bakışta sorun AI Agent / Ollama / Supabase sanılabilirdi.
- `Executions` listesinde çalışma kaydı görünmedi.
- Chrome Network ekranı incelendi, fakat görülen her başarısız isteğin chatbot'a ait olduğu ispatlanmadı.

**Sorunu nasıl izole ettik?**

Mevcut workflow'u bozmadan yalnızca iki node'lu test akışı oluşturuldu:

```text
When Chat Message Received -> Edit Fields (Set)
```

`Edit Fields` node'unda sabit bir `output` metni oluşturuldu: `Bağlantı testi başarılı!`

**Sonuç:** Bu çok basit akışta da aynı `Failed to receive response` hatası alındı.

**Çıkarım:** Hata, yalnızca LLM ya da vector database'e özgü değildi. Chat Trigger'ın webhook/yanıt iletişiminde sorun bulunması daha olası hâle geldi.

### Docker üzerinden teşhis

Container'ın çalışması ve port eşlemesi kontrol edildi:

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

Görülen yapı:

```text
n8n    Up ...    127.0.0.1:5678->5678/tcp
```

**Yorum:** `127.0.0.1:5678` tek başına hata değildi. Servisin yerel makineden açıldığını gösteriyordu.

URL değişkenleri denetlendi:

```bash
docker inspect n8n --format '{{range .Config.Env}}{{println .}}{{end}}' \
  | grep -E '^(N8N_HOST|N8N_PROTOCOL|N8N_EDITOR_BASE_URL|N8N_WEBHOOK_URL|WEBHOOK_URL)='
```

**Bulgu:** Container'da `N8N_WEBHOOK_URL` eski bir `trycloudflare.com` Quick Tunnel adresini gösteriyordu. Bu adres geçici olduğundan artık geçerli olmayabilirdi.

Container'ın nasıl başlatıldığı ve n8n verisinin nereye kaydedildiği de kontrol edildi:

```bash
docker inspect n8n --format \
  'Compose: {{index .Config.Labels "com.docker.compose.project.config_files"}}{{println}}Mounts:{{range .Mounts}}{{println .Type .Name .Destination}}{{end}}'
```

Görülen sonuç:

```text
Compose:
Mounts:volume n8n_data /home/node/.n8n
```

**Çıkarım:** n8n Docker Compose ile değil, doğrudan container olarak kurulmuştu. Kalıcı veri `n8n_data` volume'unda saklanıyordu.

### Çözüm: Eski container'ı koruyarak yerel adresle yeniden oluşturma

Çalışan sistemi kaybetmemek için önce container ortam değişkenleri **yalnızca Mac üzerinde** geçici olarak yedeklendi:

```bash
umask 077
docker inspect n8n --format '{{range .Config.Env}}{{println .}}{{end}}' > "$HOME/.n8n-recovery.env"
```

> Bu dosya gizli credential veya anahtarlar içerebilir. **GitHub'a yüklenmez ve kimseyle paylaşılmaz.**

Eski container durduruldu ve yeniden adlandırıldı:

```bash
docker stop n8n
docker rename n8n n8n_before_rag_fix
```

Eski image ve aynı kalıcı volume kullanılarak, `localhost` URL ayarlarıyla yeni container başlatıldı:

```bash
docker run -d \
  --name n8n \
  --restart unless-stopped \
  -p 127.0.0.1:5678:5678 \
  -v n8n_data:/home/node/.n8n \
  --env-file "$HOME/.n8n-recovery.env" \
  -e N8N_EDITOR_BASE_URL=http://localhost:5678 \
  -e N8N_WEBHOOK_URL=http://localhost:5678/ \
  -e WEBHOOK_URL=http://localhost:5678/ \
  "$(docker inspect --format '{{.Config.Image}}' n8n_before_rag_fix)"
```

**Sonuç:** Yeni `n8n` container'ı `Up` durumuna geçti. Yerel adres `http://localhost:5678` üzerinden test sohbeti bu kez yanıt verdi. Kullanıcı bu düzeltmeden sonra chatbot'un çalıştığını doğruladı.

**Öğrenilenler:**

- Docker container'ın `Up` görünmesi, webhook'un sağlıklı olduğu anlamına gelmez.
- `Failed to receive response` görüldüğünde önce sabit yanıtlı Chat Trigger testi yapılabilir.
- Geçici Cloudflare Tunnel URL'si kalıcı webhook adresi gibi bırakılmamalıdır.
- Docker yeniden oluşturulacaksa `n8n_data` volume'u, kullanılan image ve gerekiyorsa şifreleme anahtarının devamlılığı korunmalıdır.
- İleride dışarıdan erişim tekrar gerekiyorsa yeni tunnel adresi için URL yapılandırması ayrıca gözden geçirilmelidir.
- Yedek `.env` dosyası yalnızca gerek duyulduğu sürece tutulmalı, iş bitince güvenle silinmelidir.

**Durum:** Düzeltildi; iki node'lu test yanıt verdi. Bu düzeltmenin yaşanan asıl sohbet hatasını da giderdiği kullanıcı tarafından doğrulandı.

## HATA 2 | `Max iterations (5) reached. The agent could not complete the task...`

**Ne oldu?** İlk başarılı cevapları incelemek ve retrieval aracı çağrısını görmek için AI Agent'da `Return Intermediate Steps` açıldı. Sonraki denemede Agent, belirlenen 5 adım sınırına ulaştı.

**Olası nedenler:**

- Küçük yerel sohbet modelinin araç çağrılarını tekrarlaması veya tamamlayamaması.
- Uzun System Message'in birbiriyle yarışan görevler içermesi.
- Agent'ın araç sonucunu aldıktan sonra nihai cevap üretmek yerine tekrar arama yapması.

**Uygulanan / önerilen düzeltmeler:**

1. `Max Iterations` değeri `5`ten `8`e çıkarıldı.
2. System Message sadeleştirildi: aracı bir kez çağır, bağlam yeterliyse tekrar çağırma, nihai yanıtı oluştur.
3. Ollama Chat Model `Temperature = 0.2` olarak ayarlandı.
4. `Return Intermediate Steps` tekrar kapatılarak sohbet test edildi; kullanıcı yeniden kaynaklı bir cevap aldı.

**Son durum:** Chatbot soruya yanıt vermeye başladı. Buna karşılık son dışa aktarılan JSON'da `returnIntermediateSteps: true` görünmektedir. Yani test sırasında çalışan ayarlarla dışa aktarılan kopyanın ayarı aynı olmayabilir. Sonradan import edildiğinde yine iteration hatası oluşursa ilk kontrol edilmesi gereken yer burasıdır.

**Not:** `Max Iterations` değerini sürekli yükseltmek kalıcı çözüm değildir. Sorun tekrar ederse Agent yerine doğrudan `Chat Trigger -> Vector Retrieval -> LLM` zinciri denenebilir.

## HATA 3 | `Executions` sekmesi boştu

**Ne oldu?** Test sohbetinden hata gelmesine karşın listede execution görünmedi.

**Nasıl ele aldık?**

- Manuel execution kayıtlarının saklanması (`Save manual executions`) ve başarısız üretim yürütmelerinin kaydı kontrol edildi.
- Chat Trigger `Response Mode` ayarı gözden geçirildi.
- `Executions` listesinin boş olması tek başına "hiç tetiklenmedi" kanıtı sayılmadı.
- Sonrasında iki node'lu sabit yanıt testi ve Docker yapılandırması ile asıl sorun izole edildi.

**Öğrenilen ders:** Yalnızca execution listesine bakarak teşhis koyma. Test modunda node çıktısı, webhook isteği ve gerekiyorsa `docker logs --tail 50 n8n` ile birlikte değerlendir.

## HATA 4 | Docker ve Ollama bağlantı adreslerinin karıştırılması

**Ne oldu?** `http://host.docker.internal:11434` adresi doğrudan Mac tarayıcısında açılmaya çalışıldı.

**Ayrım:**

- Mac üzerinde Ollama servis kontrolü: `http://localhost:11434`
- Docker içindeki n8n'den Mac üzerindeki Ollama'ya erişim: `http://host.docker.internal:11434`

Kontrol komutları:

```bash
curl http://localhost:11434/api/version
ollama list
```

**Ollama credential:** `Base URL = http://host.docker.internal:11434`; API Key boş. `Allowed HTTP Request Domains` için `host.docker.internal` seçildi.

**Durum:** n8n'deki Ollama bağlantı testi başarılı oldu.

## HATA 5 | `Replace Me` node'unun görünmesi

**Ne oldu?** `Loop Over Items` eklendiğinde `loop` çıkışında `Replace Me` adlı örnek node oluştu.

**Çözüm:** `Replace Me` silinip `loop` çıkışına gerçek işlem node'u (`Supabase Vector Store`) bağlandı; Supabase ana çıkışı döngüye geri bağlandı. `done` çıkışı kullanılmadı.

**Durum:** Döngü yapısı kuruldu. Son dışa aktarılan Workflow 1 JSON'unda daha sonra ayrıca bağlantı tutarsızlıkları saptandı; aşağıdaki güvenlik ve sürüm notlarına bak.

## HATA 6 | Dosyaların indirilememesi

**Ne oldu?** Bazı `.json` ve `.js` bağlantıları tarayıcıdan indirilemedi.

**Denenen alternatifler:**

- Dosyayı daha kısa adla tekrar paylaşmak.
- `.js` kodunu `.txt` olarak sunmak.
- Birden fazla dosyayı `.zip` içinde vermek.
- JavaScript kodunu doğrudan Code node'una kopyalanabilir biçimde yazmak.
- Chrome'da `⌘ + J` ile engellenen indirmeleri kontrol etmek.

**Kalıcı öneri:** Kodlar yalnızca sohbet içi indirme bağlantısında kalmamalı. Projenin GitHub deposunda güvenli `.json`, `.md` ve örnek `.js` dosyaları saklanmalı. İndirme çalışmazsa n8n'den tekrar `Download` edilip yerel dosyalar üzerinden düzenleme yapılabilir.

---

# PART 6 | Üç Test Sorusu ve Gözlenen Yanıtlar

**Durum:** Üç kullanıcı sorusu çalıştırıldı; yanıtlar konuşma içinde kaydedildi. Aracın çağrıldığına dair teknik log doğrulaması ayrıca yapılmalıdır.

## 16. Test 1: Ürün / hizmet bilgisi

**Soru:** Odoo'da satın alma siparişi nasıl oluşturulur?

**Son başarılı denemelerden kullanıcının paylaştığı yanıt:**

> Odoo 19.0'da satın alma siparişi (Purchase Order - PO) oluşturmak için öncelikle **Teklif Talebi (RFQ)** hazırlanır. Tedarikçiyle fiyat ve teslim koşulları netleştiğinde, bu RFQ onaylanarak aktif bir satın alma siparişine dönüştürülebilir.
>
> **Satın Alma Siparişi Oluşturma Adımları:**
>
> 1. **Purchase > Orders > Requests for Quotation** ekranına gidin.
> 2. **New** butonuna tıklayarak yeni bir teklif talebi oluşturun.
> 3. Tedarikçi bilgilerini girin ve **Products** sekmesinden ürünleri ve miktarları ekleyin.
> 4. Ürün kartlarında tedarikçi fiyatlarının önceden tanımlı olması, teklif satırlarının otomatik doldurulmasını kolaylaştırır.
> 5. RFQ onaylandıktan sonra, bu işlem aktif bir **Satın Alma Siparişi (PO)** olarak sisteme dönüştürülür.
>
> Bu süreçte satın alma siparişinin doğrudan oluşturulması için ayrı bir adım belirtilmemektedir; ancak mevcut dokümanlara göre, teklif talebi onaylandığında otomatik olarak satın alma siparişi oluşur.
>
> **Kaynak:** Teklif Talepleri (Requests for Quotation, RFQ)
>
> https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/manage_deals/rfq.html

**Değerlendirme:** Türkçe, anlaşılır ve soru ile ilişkili bir yanıt üretildi. RFQ/PO dönüşümü açıklandı, kaynak URL'si verildi. Teknik olarak gerçek retrieval çağrısı logdan henüz bağımsız doğrulanmadı.

## 16.1 Test 2: Belirli bir doküman bilgisi

**Soru:** Odoo'da üçlü eşleştirme (3-way matching) nedir ve hangi belgeler karşılaştırılır?

**Kullanıcının paylaştığı yanıt:**

> Odoo ERP'de **üçlü eşleştirme (3-way matching)**, satın alma süreçlerinde tutarlılığı sağlamak için kullanılan bir kontrol mekanizmidir. Bu yöntemde aşağıdaki üç belge karşılaştırılır:
>
> 1. **Satın Alma Siparişi (Purchase Order - PO):** Tedarikçiye sipariş verilen miktar ve fiyat bilgisi.
> 2. **Mal Kabul (Goods Receipt):** Teslim edilen ürünlerin fiziksel miktarı ve tarihi.
> 3. **Tedarikçi Faturası (Vendor Invoice):** Tedarikçiden alınan faturadaki tutar ve detaylar.
>
> **Kullanım Şartı:** Bu özellik, fatura kontrol politikalarında **"Received quantities" (Teslim Edilen Miktar)** seçeneğinin aktif olduğunda kullanılır. Bu durumda, faturanın miktarı, satın alma siparişindeki miktarla ve mal kabul edilmiş miktarla eşleşmelidir.
>
> **Etkinleştirme:** Üçlü eşleştirme özelliği **Satın Alma (Purchase) > Ayarlar (Settings) > Fatura Bölümü (Invoicing)** menüsünden etkinleştirilebilir. Bu ayar, fatura taslaklarının otomatik olarak ilgili siparişle eşleştirilmesini ve tutarsızlıkların "Exception" olarak işaretlenmesini sağlar.

**Değerlendirme:** Üç belge doğru sınıflandırıldı, bağlam dokümanlarla uyumlu görünüyor. **Bu paylaşılan yanıtta kaynak URL'si yoktu**; kaynak gösterme tutarlılığı iyileştirilmesi gerekiyor. `Exception` yalnızca otomatik engelleme anlamına gelmez.

**İlgili resmî kaynak (chatbot'un yanıtında değil, proje notu olarak):**

https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/manage_deals/control_bills.html

## 16.2 Test 3: Belgelerde bulunmayan bilgi

**Soru:** Odoo şirketinin 2030 yılındaki kesinleşmiş toplam geliri kaç eurodur?

**Gerçek chatbot yanıtı:**

> Bu bilgi mevcut dokümanlarda bulunmuyor.

**Değerlendirme:** Model, bilgi uydurmadan kapsam dışı isteği reddetti. Bu, RAG ödevi için aranan davranışlardan biri.

## 16.3 Testleri kaydetme ve ekran görüntüsü

- Kullanıcı sorusu ve chatbot cevabı birlikte saklanmalı.
- Ödev için kaynaklı bir yanıtın ekran görüntüsü alındı/alınması önerildi. Ekran görüntüsünün dosya olarak kaydedildiği bu konuşmada bağımsız doğrulanmadı.
- Uzun yanıt ekrana sığmadığında Chrome'da `⌘ + -` ile sayfa küçültme, gerekirse geliştirici araçlarından `Capture full size screenshot` yöntemi önerildi. Chat paneli ayrı kaydırma alanı olduğundan tam sayfa görüntüsü her zaman tüm sohbeti kapsamayabilir.
- Kaynak bağlantısı içeren Test 1 görüntüsü, ödevin ikinci ekran görüntüsü gerekliliği için en uygun seçenek olarak belirlendi.
- Test 2'nin URL'si sonradan elle cevaba eklenmiş gibi gösterilmemeli; kaynak eksikliği gerçek test notu olarak tutulmalı.

---

# PART 7 | Teslim, Workflow Dışa Aktarma ve Gizlilik

**Durum:** Teslim için dosyalar hazırlandı / gözden geçirildi. **Airtable formunun gerçekten gönderildiğine dair bu konuşmada teyit yok.**

## 17. Ödev için istenen çıktılar

- Workflow 1 indeksleme JSON'u.
- Workflow 2 chatbot JSON'u.
- Workflow'un genel görünümünü gösteren ekran görüntüsü.
- Soruyu, cevabı ve kaynağı gösteren chatbot ekran görüntüsü.
- En az iki resmî kaynak bağlantısı (bu projede dört tane var).
- Vector database, embedding modeli, chat LLM, chunk size/overlap, chunk birimi, Top-K, doküman sayısı ve gerçek chunk sayısı.
- Üç test sorusu ve **gerçek** yanıtları.
- Airtable formunun istediği kimlik/öğrenci bilgileri.

Airtable'da kaynak linkleri ve RAG ayarları için ayrı alan bulunmadığı bilgisi üzerine, bunları **ayrı bir `.md` dosyasında sunma** kararı alındı. Teslim kurallarına uygun yükleme alanı mevcutsa bu dosya eklenmelidir.

## 17.1 Dosyalar ve işlevleri

| Dosya | Kullanım |
|---|---|
| `odoo_rag_01_document_indexing.json` | n8n indeksleme workflow'u |
| `odoo_rag_02_chatbot.json` | n8n sohbet workflow'u |
| `01_document_indexing_workflow.png` | Workflow genel görünümü (önerilen ad) |
| `02_chatbot_kaynakli_yanit.png` | Kaynaklı yanıt görüntüsü (önerilen ad) |
| `Odoo_RAG_Kaynaklar_ve_Ayarlar.md` | Kaynaklar ve RAG parametreleri |
| `odoo_kaynaklar_4_belge.json` | Kaynak metinlerini içeren ek veri dosyası; workflow JSON'u değildir |

## 17.2 JSON dışa aktarmada güvenlik kontrolü

n8n'in normal export'u, credential içeriklerinden ziyade credential referansları taşıyabilir. Yine de iki JSON dosyası ayrı ayrı kontrol edildi.

**Yapılan temizlikler:**

- Node'ların `credentials` alanları `{}` olarak bırakıldı.
- Test verisi taşıyabilecek `pinData` boş tutuldu.
- Açık API anahtarı, parola ve token örüntüleri gözden geçirildi.
- GitHub için hazırlanan sürümlerde gereksiz workflow/webhook/instance kimlikleri temizlendi.
- `Code` node'undaki JavaScript ve parametre alanları da gizli veri açısından değerlendirilmelidir.

**Aranması gereken örüntüler:** `apiKey`, `api_key`, `sk-`, `sb_secret_`, `Bearer `, `Authorization`, `password`, `token`, `service_role`, `webhookId`, `instanceId`.

**Uyarı:** Bu sözcüklerin görünmesi tek başına bir sır sızdığı anlamına gelmez; **gerçek bir gizli değer** olup olmadığı kontrol edilir. `credentials: {}` ile export edilen workflow tekrar içe aktarılırsa n8n'de credential'lar yeniden seçilmelidir. Orijinal çalışan workflow'lar bu nedenle bozulmamalıdır.

## 17.3 Workflow 1'de tespit edilen bağlantı problemi

Orijinal dışa aktarılan indeksleme JSON'u incelendiğinde şu iki beklenmeyen bağlantı görüldü:

1. `Manual Trigger` hem `Load Odoo Documents` hem de doğrudan `Supabase Vector Store` node'una bağlanıyordu.
2. `Loop Over Items` node'undan kendi kendisine giden bağlantı bulunuyordu.

**Düzeltilmiş hedef bağlantı düzeni:**

```text
Manual Trigger
      |
      v
Load Odoo Documents
      |
      v
Loop Over Items --loop--> Supabase Vector Store
       ^                         |
       |_________________________|
```

Bu düzen, `.json` teslim/GitHub kopyasında düzeltildi. **Ancak düzeltilen export yeniden n8n'e yüklenerek bu konuşmada test edilmedi.** Eski JSON için "çalışan akıştaki yeşil tik" ile düzeltilmiş yeni JSON'un çalışabilirliği aynı kanıt değildir.

## 17.4 Önemli sürüm/ayar farkları (arşiv için)

Daha önceki PART 1–4 notu ile daha sonra elde edilen kanıtlar **aynı anda geçerli tek bir yapılandırma** olarak düşünülmemelidir:

| Parametre | PART 1–4 notu | Paylaşılan son n8n JSON | Yorum |
|---|---|---|---|
| Chunk size / overlap | `300 / 50` | **`800 / 100`** | Son export'ta 800/100 açıkça görülüyor. Önceki indekslemenin hangi ayarla üretildiği yalnızca export'a bakılarak geriye dönük ispatlanamaz. |
| Chunk sayısı | `10` | JSON tek başına sayıyı göstermez; konuşmada daha sonra **`20`** belirtildi | 10 ilk notta yer alıyor; 20 sonraki konuşmada chunk sayısı olarak kaydedildi. Son sayıyı Supabase SQL ile kesinleştir. |
| Chat LLM | PART 5 öncesi boş | **`qwen3.5:4b`** | İlk adımlarda `qwen3:4b` kullanımı konuşuldu. Son export 3.5 sürümünü gösteriyor. |
| Top-K | `4 (plan)` | `Limit` açıkça görünmüyor | n8n'deki güncel node ayarını kontrol et. |
| `Return Intermediate Steps` | Başlangıçta yok | **`true`** | Son başarılı test için kapatıldığı belirtilmişti. |
| `Max Iterations` | Başlangıçta `5` | **`8`** | Iteration sorunu sonrası artırıldı. |

**Kesin kayıt sorgusu:**

```sql
SELECT
  COUNT(*) AS toplam_chunk,
  COUNT(DISTINCT metadata->>'id') AS belge_sayisi,
  COUNT(embedding) AS embedding_sayisi,
  COUNT(*) FILTER (WHERE metadata->>'source_url' IS NOT NULL
                   AND metadata->>'source_url' <> '') AS kaynakli_chunk,
  COUNT(*) FILTER (WHERE vector_dims(embedding) = 1024) AS boyutu_dogru_chunk
FROM public.documents;
```

**Tekrar indeksleme uyarısı:** Aynı dokümanları ikinci kez eklemek mükerrer chunk sayısı üretebilir. `10 -> 20` gibi bir değişimin mutlaka chunk parametrelerinden kaynaklandığı varsayılmamalı. Gerekirse `documents` tablosunu inceleyip tekrarları güvenli biçimde temizlemek için önce kayıt yedeği alınmalı.

---

# PART 8 | GitHub, Portföy ve Devam Notları

**Durum:** GitHub için temiz JSON kopyaları hazırlandı. **GitHub deposuna gerçekten push edildiği bu konuşmadan doğrulanmadı.**

## 18. GitHub'da neler saklanmalı?

Önerilen yapı:

```text
odoo-erp-rag-assistant/
├── README.md
├── workflows/
│   ├── odoo_rag_01_document_indexing.json
│   └── odoo_rag_02_chatbot.json
├── docs/
│   ├── gelistirme-gunlugu.md
│   └── kaynaklar-ve-ayarlar.md
├── screenshots/
│   ├── 01_document_indexing_workflow.png
│   └── 02_chatbot_kaynakli_yanit.png
└── evaluation/
    └── test-sonuclari.md
```

**Paylaşılmaması gerekenler:** `.env`, Supabase secret key, n8n credential veritabanı, veritabanı parolası, gerçek token, gizli webhook adresleri, kişisel veri, Chrome Network'ten hassas isteklere ait tam başlıklar.

**Telif notu:** Odoo dokümantasyonu CC BY-SA 4.0 atfıyla ele alındı. README'de kaynak sahibi, dokümantasyon linkleri, lisans linki, yapılan Türkçe uyarlamalar ve bağımsız/eğitim amaçlı proje açıklaması bulunmalı. Resmî Odoo ürün veya marka desteği iddia edilmemeli.

## 18.1 GitHub kopyalarının neden farklı olduğu

- `*_TESLIM.json`: Ödev yüklemesi için temizlenmiş kopyalar.
- `*_GITHUB.json`: Webhook ve bazı workflow/instance kimlikleri de çıkarılmış, herkese açık repo için hazırlanan kopyalar.
- `*_GITHUB.json` kopyaları n8n'e yeniden aktarılırsa credentials yeniden bağlanır.
- Kaynak `.md` dosyalarını ve kodları ileride tekrar oluşturabilmek için yerel bir yedek de tutulmalı.

## 18.2 Projeyi bir gün yeniden çalıştırmak için kontrol listesi

1. Docker Desktop ve Ollama'yı aç.
2. `docker ps` ile n8n container'ının `Up` olduğunu kontrol et.
3. `http://localhost:5678` n8n arayüzünü aç.
4. `ollama list` ile **`bge-m3:latest`** ve kullanılan sohbet modelinin mevcut olduğunu doğrula.
5. Supabase projesinin çalıştığını ve `documents` tablosunun bulunduğunu kontrol et.
6. n8n credential'larını yeniden bağla: Supabase URL + sunucu tarafındaki gizli anahtar, Ollama Base URL `http://host.docker.internal:11434`.
7. `match_documents` sorgu fonksiyonunun **1024 boyutlu** embedding'e uygun olduğunu kontrol et.
8. Önce iki node'lu sabit yanıtlı Chat Trigger testini çalıştır.
9. Ardından esas chatbot'ta RFQ sorusunu test et; `odoo_knowledge_base` çağrısının logda göründüğünü doğrula.
10. Gerekmiyorsa indeksleme workflow'unu **yeniden çalıştırma**: veritabanında aynı belgelerin kopyaları oluşabilir.

## 18.3 Teknik sorunlarda hızlı komutlar

```bash
# n8n çalışıyor mu?
docker ps

# Son hata logları (paylaşmadan önce gizli veri kontrolü yap)
docker logs --tail 50 n8n

# Ollama servisi yanıt veriyor mu?
curl http://localhost:11434/api/version

# Yerel Ollama modelleri
ollama list

# n8n webhook yapılandırması
# Yalnızca belirli URL değişkenlerini göster; tüm env'yi paylaşma.
docker inspect n8n --format '{{range .Config.Env}}{{println .}}{{end}}' \
  | grep -E '^(WEBHOOK_URL|N8N_WEBHOOK_URL|N8N_EDITOR_BASE_URL)='
```

## 18.4 Daha sonra geliştirilebilecek özellikler

- Gerçek retrieval logunu veya tool trace'ini README'de kanıtlamak.
- İndeksleme akışını import edip baştan sona yeniden test etmek.
- Kaynak bağlantısının Test 2 gibi cevaplarda da sürekli görünmesini sağlamak.
- Top-K değerini workflow üzerinde açıkça sabitlemek.
- İki farklı chunk boyutuyla **aynı test sorularında** karşılaştırma yapmak; ölçümleri kaydetmek.
- Değişen dokümanları `id` üzerinden güncelleyen, mükerrer indekslemeyi önleyen mekanizma eklemek.
- Bir `.env.example` oluşturmak; **gerçek gizli değerleri asla eklememek**.
- Test sonuçlarını kaynak doğruluğu, bilmediğini söyleme ve yanıt süresi açısından kayıt altına almak.

---

# 19. Retrospektif: Bu Projede Ne Öğrendik?

1. **RAG = embedding + retrieval + LLM.** Embedding veri arama için temsiller üretir, LLM yanıt yazar.
2. **Veri kaynağının lisansı önemlidir.** Kamuya açık olmak sınırsız yeniden kullanım izni anlamına gelmez. Odoo'nun CC BY-SA kapsamındaki dokümantasyonu seçildi.
3. **Veritabanı boyutu modelle eşleşmelidir.** İlk 1536 boyutlu tasarım `bge-m3` için 1024'e çevrildi.
4. **Metadata kritik.** `title`, `source_url` ve `id` olmadan kullanıcının gördüğü cevaplara güvenilir kaynak eklemek zorlaşır.
5. **Veritabanına yazma ile veritabanından arama farklı workflow'lardır.** Birinin çalışması diğerinin otomatik olarak sağlam olduğu anlamına gelmez.
6. **Yeşil tik her şeyin kanıtı değildir.** Kayıtları SQL ile, aramayı AI Agent loguyla doğrulamak gerekir.
7. **İzolasyon testi hata ayıklamayı hızlandırır.** İki node'lu Chat Trigger testi, hatanın Ollama/Supabase olmadan da oluştuğunu gösterdi.
8. **Docker ortam değişkenleri önemlidir.** Eski bir Cloudflare webhook URL'si yerel chat'i bozabilir.
9. **Agent bazen döngüye girebilir.** Modelin araç çağırması ve yanıt oluşturması için uygun System Message ve iteration sınırı gerekir.
10. **Export'la çalışan sistem birebir aynı olmayabilir.** Özellikle credential temizliği ve bağlantı düzenleme sonrasında yeniden import testi gereklidir.

## 19.1 Bu konuşmadan doğrulananlar / doğrulanmayanlar

**Doğrulananlar:** Docker/n8n, Ollama ve Supabase bağlantılarının kurulması; ilk indekslemenin başarılı çalıştırıldığına dair kullanıcı bildirimi; SQL sayılarının karşılaştırılarak eşit bulunduğuna dair kullanıcı bildirimi; Cloudflare URL düzeltmesi sonrası sohbet yanıtı; üç test sorusuna verilen kullanıcı tarafından paylaşılan yanıtlar; iki workflow JSON'unda açıkça görülen model ve splitter ayarları.

**Henüz bağımsız doğrulanmayanlar:** Son başarılı sohbetin Supabase aracını gerçekten çağırdığına ait log; son SQL chunk sayısının 10 mu 20 mi olduğu; en son export edilmiş **düzeltilmiş** Workflow 1 JSON'unun yeniden çalıştırıldığı; Airtable formunun gönderilmesi; GitHub'a push işlemi.

---

# 20. Güncel Kaldığımız Nokta

- **Şirket:** Odoo S.A.
- **Ürün / sürüm:** Odoo ERP 19.0
- **Kapsam:** RFQ -> Purchase Order -> Goods Receipt -> Vendor Bill; üçlü eşleştirme
- **Kaynak:** 4 resmî Odoo dokümantasyon sayfasından hazırlanan Türkçe bilgi notu
- **İndeksleme:** n8n + Ollama `bge-m3:latest` + Supabase pgvector (`vector(1024)`)
- **Sohbet:** Chat Trigger + AI Agent + Ollama (son JSON'da `qwen3.5:4b`) + `odoo_knowledge_base`
- **Testler:** 3 soru denendi; 1. kaynak URL'si gösterdi, 2. cevapta kaynak URL'si yoktu, 3. bilinmeyen soruda bilgi uydurmadı.
- **Hata çözümleri:** Eski Cloudflare webhook URL'si nedeniyle oluşan `Failed to receive response` düzeltildi; iteration davranışı sadeleştirilmiş prompt ile yönetilmeye çalışıldı.
- **Sonraki teknik iş:** Son dışa aktarılmış workflow'ları güvenli ortamda import edip test etmek; Supabase retrieval logunu ve gerçek chunk sayısını son kez doğrulamak.

> **Arşiv notu:** Önceki PART 1–4 metni, o tarihte kaydedilen değerleri yansıtan tarihsel bir kayıttır. Bu devam bölümündeki "sürüm/ayar farkları" tablosu, daha sonra dışa aktarılan JSON'larda görülen değerleri ayrı tutar. Belirsizlikleri tek bir kesin değer varmış gibi birleştirmemek gerekir.
