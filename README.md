### Ödev 2
- Tech İstanbul Chatbot ve Konuşma AI Geliştirme Bootcamp'in ikinci hafta ödevi kapsamında, Telegram'da doğal Türkçe mesajlarla stok sorgulama, 
satış, iade ve stok güncelleme işlemleri yapılabilen yapay zekâ destekli mini ERP asistanı geliştirdik. Google Gemini kullanıcı isteğini yorumladı; JavaScript geçerlilik ve stok kontrollerini yaptı; n8n iş akışını yönetti; Google Sheets ürünleri ve başarılı hareketleri sakladı; Telegram sonucu kullanıcıya iletti. Ödevin sekiz mesajlık zorunlu akışını tamamlayarak Klavye 9, Mouse 8, Monitör 6 stoklarına ve dört başarılı hareket kaydına ulaştık.
> <img width="557" height="768" alt="telegram" src="https://github.com/user-attachments/assets/e10b0af9-f0ac-4d39-85d8-400494c25890" />

### Ödev 3 | Odoo ERP RAG Assistant
Tech İstanbul Chatbot ve Konuşma AI Geliştirme Bootcamp kapsamında geliştirilen bu proje, Odoo ERP 19.0 satın alma süreçleri hakkında kaynaklara dayalı Türkçe yanıtlar üreten bir RAG chatbot uygulamasıdır.

Projede workflow otomasyonu ve chatbot yapısı için n8n, yerel dil modeli olarak Ollama (`qwen3.5:4b`), metinlerin vektörel temsili için `bge-m3` embedding modeli ve vektör veritabanı olarak Supabase + pgvector kullanılmıştır. RAG mimarisi sayesinde kullanıcı sorularına yanıt üretmeden önce ilgili dokümanlar üzerinde anlamsal arama yapılmaktadır.

Bilgi tabanı, Odoo'nun dört resmî dokümanından hazırlanan Türkçe içeriklerden oluşmaktadır. Bu içerikler teklif talepleri (RFQ), satın alma siparişleri (PO), mal kabul işlemleri, tedarikçi faturaları ve üçlü eşleştirme süreçlerini kapsamaktadır.

Proje, Document Indexing ve RAG Chatbot olmak üzere iki ayrı n8n workflow'undan oluşmaktadır. Document Indexing, dokümanların işlenerek vektör veritabanına aktarılmasını sağlarken RAG Chatbot, kullanıcı sorularıyla ilişkili doküman parçalarını getirerek kaynak bağlantılarıyla birlikte yanıt oluşturmaktadır. Bilgi tabanında bulunmayan konularda ise chatbotun bilgi uydurmaması hedeflenmiştir.

Projede kullanılan içerikler [Odoo 19.0 resmî dokümantasyonundan](https://www.odoo.com/documentation/19.0/) uyarlanmış olup CC BY-SA 4.0 lisansı kapsamında kullanılmıştır. Bu proje, Odoo S.A. ile resmî bağlantısı bulunmayan, bağımsız ve ticari olmayan bir eğitim çalışmasıdır.

> <img width="946" height="628" alt="02_chatbot_kaynakli_giris" src="https://github.com/user-attachments/assets/ed7472a9-4783-4908-b80b-6df7351f27cd" />

> <img width="1264" height="738" alt="02_chatbot_kaynakli_yanit_soru_1" src="https://github.com/user-attachments/assets/15db7618-93f7-48ee-88f0-762585fde813" />

> <img width="1248" height="739" alt="02_chatbot_kaynakli_yanit_soru_2" src="https://github.com/user-attachments/assets/88a27dd2-3d39-4aeb-afbf-e119eb7e0add" />

> <img width="1252" height="738" alt="02_chatbot_kaynakli_yanit_soru_3" src="https://github.com/user-attachments/assets/7557ac2c-b933-40b9-b567-e8fa0266d2fd" />



