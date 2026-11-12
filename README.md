### Ödev 2
- Tech İstanbul Chatbot ve Konuşma AI Geliştirme Bootcamp'in ikinci hafta ödevi kapsamında, Telegram'da doğal Türkçe mesajlarla stok sorgulama, 
satış, iade ve stok güncelleme işlemleri yapılabilen yapay zekâ destekli mini ERP asistanı geliştirdik. Google Gemini kullanıcı isteğini yorumladı; JavaScript geçerlilik ve stok kontrollerini yaptı; n8n iş akışını yönetti; Google Sheets ürünleri ve başarılı hareketleri sakladı; Telegram sonucu kullanıcıya iletti. Ödevin sekiz mesajlık zorunlu akışını tamamlayarak Klavye 9, Mouse 8, Monitör 6 stoklarına ve dört başarılı hareket kaydına ulaştık.
> <img width="557" height="768" alt="telegram" src="https://github.com/user-attachments/assets/e10b0af9-f0ac-4d39-85d8-400494c25890" />

### Ödev 3 | Odoo ERP RAG Assistant

Tech İstanbul Chatbot ve Konuşma AI Geliştirme Bootcamp kapsamında geliştirilen, **Odoo ERP 19.0** satın alma süreçleri hakkında kaynaklara dayalı Türkçe yanıtlar üreten RAG chatbot projesidir.

#### Kullanılan Teknolojiler
- **n8n:** Workflow otomasyonu ve chatbot
- **Ollama:** Yerel LLM (`qwen3.5:4b`)
- **Embedding:** `bge-m3`
- **Supabase + pgvector:** Vektör veritabanı
- **RAG:** Doküman tabanlı anlamsal arama

#### Proje Kapsamı
Odoo'nun dört resmî dokümanından hazırlanan Türkçe içerikler kullanılmıştır:

- Teklif talepleri (RFQ)
- Satın alma siparişleri (PO)
- Mal kabul işlemleri
- Tedarikçi faturaları ve üçlü eşleştirme

Proje iki n8n workflow'undan oluşur: **Document Indexing** ve **RAG Chatbot**.

Chatbot, ilgili doküman parçalarını getirerek kaynak bağlantılarıyla yanıt oluşturur. Bilgi tabanında bulunmayan sorularda bilgi uydurmaması hedeflenmiştir.

#### Kaynak ve Lisans
Dokümantasyon: https://www.odoo.com/documentation/19.0/

Odoo dokümantasyonundan uyarlanan içerikler **CC BY-SA 4.0** lisansı kapsamında kullanılmıştır.

**Not:** Bu proje bağımsız, ticari olmayan bir eğitim çalışmasıdır. Odoo S.A. ile resmî bağlantısı bulunmamaktadır.

> <img width="946" height="628" alt="02_chatbot_kaynakli_giris" src="https://github.com/user-attachments/assets/ed7472a9-4783-4908-b80b-6df7351f27cd" />

> <img width="1264" height="738" alt="02_chatbot_kaynakli_yanit_soru_1" src="https://github.com/user-attachments/assets/15db7618-93f7-48ee-88f0-762585fde813" />

> <img width="1248" height="739" alt="02_chatbot_kaynakli_yanit_soru_2" src="https://github.com/user-attachments/assets/88a27dd2-3d39-4aeb-afbf-e119eb7e0add" />

> <img width="1252" height="738" alt="02_chatbot_kaynakli_yanit_soru_3" src="https://github.com/user-attachments/assets/7557ac2c-b933-40b9-b567-e8fa0266d2fd" />



