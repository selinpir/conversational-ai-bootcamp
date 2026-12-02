# Conversational AI Bootcamp

Tech İstanbul Chatbot ve Konuşma AI Geliştirme Bootcamp kapsamında geliştirdiğim beş uygulamalı proje: workflow automation, ERP entegrasyonu, RAG ve AI agents.

## 01 | n8n Introduction
Docker üzerinde self-hosted n8n kurulumu ve Manual Trigger / Edit Fields node'larıyla temel bir otomasyon akışı.

**Teknolojiler:** n8n, Docker, macOS

```mermaid
flowchart LR
    A[Manual Trigger] --> B[Edit Fields] --> C[JSON Output]
```

[Proje dosyaları](01-introduction/)

## 02 | Telegram ERP Assistant
Türkçe Telegram mesajlarıyla stok sorgulama, satış, iade ve mal girişi işlemlerini gerçekleştiren mini ERP asistanı. Stok değerleri Google Sheets üzerinden yönetilir; başarılı değişiklikler hareket tablosuna kaydedilir.

**Teknolojiler:** n8n, Telegram Bot API, Google Gemini, Google Sheets, JavaScript

<img src="02-telegram-erp-assistant/n8n_telegram_odev2/telegram.png" alt="Telegram ERP asistanı test ekranı" width="650">

[Proje dosyaları](02-telegram-erp-assistant/)

## 03 | Odoo RAG Assistant
Odoo 19.0 satın alma dokümantasyonunu indeksleyen ve RFQ, PO, fatura kontrolü gibi konularda kaynaklı yanıtlar üreten yerel LLM tabanlı chatbot.

**Teknolojiler:** n8n, Ollama, Qwen 3.5, BGE-M3, Supabase, PostgreSQL, pgvector

### Workflow görselleri

![01_document_indexing_workflow](03-odoo-rag-assistant/odev_3/n8n_workflow_ss/01_document_indexing_workflow.png)

![01_rag_bot_workflow](03-odoo-rag-assistant/odev_3/n8n_workflow_ss/01_rag_bot_workflow.png)

### Chatbot testleri

<p>
  <img src="03-odoo-rag-assistant/odev_3/n8n_chatbot_yanit_soru/02_chatbot_kaynakli_giris.png" alt="02_chatbot_kaynakli_giris" width="48%">
  <img src="03-odoo-rag-assistant/odev_3/n8n_chatbot_yanit_soru/02_chatbot_kaynakli_yanit_soru_1.png" alt="02_chatbot_kaynakli_yanit_soru_1" width="48%">
</p>

<p>
  <img src="03-odoo-rag-assistant/odev_3/n8n_chatbot_yanit_soru/02_chatbot_kaynakli_yanit_soru_2.png" alt="02_chatbot_kaynakli_yanit_soru_2" width="48%">
  <img src="03-odoo-rag-assistant/odev_3/n8n_chatbot_yanit_soru/02_chatbot_kaynakli_yanit_soru_3.png" alt="02_chatbot_kaynakli_yanit_soru_3" width="48%">
</p>

[Proje dosyaları](03-odoo-rag-assistant/)

## 04 | Regional Business Discovery & RAG
Levent bölgesindeki pizzacıları Apify ile keşfeden, Tavily ile araştıran ve sonuçları Google Sheets ile RAG bilgi tabanında değerlendiren sistem. Olive's Pizzeria bağımsız işletme adayı olarak belirlendi; franchise durumu kesinleştirilemedi.

**Teknolojiler:** n8n, Apify, Tavily, Google Sheets, Supabase, pgvector, Ollama

```mermaid
flowchart LR
    A[Apify] --> B[Tavily] --> C[Doğrulama] --> D[Google Sheets]
    C -. Kaynaklı bilgi .-> E[RAG bilgi tabanı] --> F[Chatbot]
```

![Müşteri havuzu](images/04-customer-pool.png)
![Bağımsız işletme adayı](images/04-customer-pool-result.png)

[Proje dosyaları](04-regional-business-discovery/)

## 05 | Industrial Dual-Agent Assistant — Bitirme Projesi
Müşteri ve personel için ayrı Telegram botları içeren, araç kullanabilen iki AI agent geliştirildi. Sistem ürün sorgulama, teknik doküman arama, döviz kuru ve hesaplama araçlarını birleştirir; personel tarafında müşteri bilgilerine erişim yetki kontrolüyle sınırlandırılır.

**Teknolojiler:** n8n, Telegram Bot API, Ollama, Qwen 3.5, BGE-M3, Supabase, pgvector, REST API

### Workflow görselleri

![n8n_1_ss](05-industrial-dual-agent-assistant/n8n_1_ss.png)

![n8n_2_ss](05-industrial-dual-agent-assistant/n8n_2_ss.png)

![n8n_3_ss](05-industrial-dual-agent-assistant/n8n_3_ss.png)

### Chatbot testleri

<p>
  <img src="05-industrial-dual-agent-assistant/01_musteri_asistani_telegram.png" alt="01_musteri_asistani_telegram" width="48%">
  <img src="05-industrial-dual-agent-assistant/02_musteri_asistani_telegram.png" alt="02_musteri_asistani_telegram" width="48%">
</p>

<p>
  <img src="05-industrial-dual-agent-assistant/03_personel_asistani_telegram.png" alt="03_personel_asistani_telegram" width="48%">
  <img src="05-industrial-dual-agent-assistant/04_personel_asistani_telegram.png" alt="04_personel_asistani_telegram" width="48%">
</p>

[Proje dosyaları](05-industrial-dual-agent-assistant/)

---

**Kaynak ve kullanım notu:** Eğitim amaçlı projelerdir. Odoo projesindeki dokümantasyon [Odoo 19.0](https://www.odoo.com/documentation/19.0/) kaynaklıdır ve [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) koşullarına tabidir. Proje Odoo S.A. ile bağlantılı değildir. Workflow'ları çalıştırmak için kendi credentials ve servis yapılandırmalarınızı kullanın.
