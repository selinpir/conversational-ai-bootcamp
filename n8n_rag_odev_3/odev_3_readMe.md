### Odoo RAG Projesi 

### Sorumluluk Reddi ve Kaynak Atıfları

Bu proje, n8n ve bir vektör veritabanı kullanılarak Retrieval-Augmented Generation (RAG) teknolojisinin uygulanmasını göstermek amacıyla geliştirilmiş, bağımsız ve ticari olmayan bir eğitim projesidir.

Projede kullanılan dokümantasyon içerikleri, Odoo S.A.'nın resmî dokümantasyonundan alınmış olup **Creative Commons Atıf-AynıLisanslaPaylaş 4.0 Uluslararası (CC BY-SA 4.0)** lisansı kapsamında kullanılmaktadır.

**Kaynaklar:**
- **Resmî dokümantasyon:** https://www.odoo.com/documentation/19.0/
- **Kaynak deposu:** https://github.com/odoo/documentation
- **Lisans:** https://creativecommons.org/licenses/by-sa/4.0/

Lisans kapsamındaki dokümantasyon üzerinde yapılan ve kamuya açık olarak paylaşılan uyarlamalar belirtilmekte ve ilgili CC BY-SA 4.0 lisans koşullarına uygun şekilde yayımlanmaktadır.

Bu proje, Odoo S.A. ile herhangi bir resmî bağlantıya sahip değildir. Odoo S.A. tarafından geliştirilmemiş, onaylanmamış veya desteklenmemiştir.

#
-  Embedding, bir metnin anlamını sayılara dönüştürme işlemidir.
- Vektör, embedding işleminin sonucunda ortaya çıkan sayı dizisidir.
- Vektör veritabanı, bu sayı dizilerini saklayan ve benzer olanları bulmamızı sağlayan sistemdir.
- Chunk, uzun bir dokümanın küçük metin parçalarına bölünmüş hâlidir.
- Chunk Overlap ise parçaların birbirleriyle biraz örtüşmesidir. Böylece iki parça arasında kalan önemli bir cümlenin bağlamını kaybetme olasılığımız azalır.
- Retrieval, kullanıcının sorusuyla en ilgili metin parçalarını veritabanından bulup getirmektir.
- *Embedding modeli yanıt yazmaz, metnin sayısal temsilini oluşturur. LLM ise bu temsillerden aramayla bulunan metinleri kullanarak yanıt üretir.*