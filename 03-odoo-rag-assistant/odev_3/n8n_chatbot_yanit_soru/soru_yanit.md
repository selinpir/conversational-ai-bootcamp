>Merhaba

Merhaba! Odoo ERP 19.0 satın alma süreçleri konusunda size yardımcı olmaktan memnuniyet duyuyorum.

Satın alma süreçleriyle ilgili neler hakkında bilgi sahibi olmak istersiniz? Örneğin:

Teklif talebi (RFQ) süreçleri
Satın alma siparişi (PO) oluşturma
Mal kabul prosedürleri
Fatura kontrol politikaları
Tedarikçi faturaları ve ödeme süreçleri
Diğer satın alma alanındaki talimatlar
Hangi konuyla daha detaylı bilgi almayı tercih edersiniz?

>Odoo'da satın alma siparişi nasıl oluşturulur?

Odoo 19.0'da satın alma siparişi (Purchase Order - PO) oluşturmak için öncelikle Teklif Talebi (RFQ) hazırlanır. Tedarikçiyle fiyat ve teslim koşulları netleştiğinde, bu RFQ onaylanarak aktif bir satın alma siparişine dönüştürülebilir.

Satın Alma Siparişi Oluşturma Adımları:

Purchase > Orders > Requests for Quotation ekranına gidin.
New butonuna tıklayarak yeni bir teklif talebi oluşturun.
Tedarikçi bilgilerini girin ve Products sekmesinden ürünleri ve miktarları ekleyin.
Ürün kartlarında tedarikçi fiyatlarının önceden tanımlı olması, teklif satırlarının otomatik doldurulmasını kolaylaştırır.
RFQ onaylandıktan sonra, bu işlem aktif bir Satın Alma Siparişi (PO) olarak sisteme dönüştürülür.
Bu süreçte satın alma siparişinin doğrudan oluşturulması için ayrı bir adım belirtilmemektedir; ancak mevcut dokümanlara göre, teklif talebi onaylandığında otomatik olarak satın alma siparişi oluşur.

Kaynak:

Başlık: Teklif Talepleri (Requests for Quotation, RFQ)
URL: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/manage_deals/rfq.html

>Odoo'da üçlü eşleştirme (3-way matching) nedir ve hangi belgeler karşılaştırılır?

Odoo ERP'de üçlü eşleştirme (3-way matching), satın alma süreçlerinde tutarlılığı sağlamak için kullanılan bir kontrol mekanizmidir. Bu yöntemde aşağıdaki üç belge karşılaştırılır:

Satın Alma Siparişi (Purchase Order - PO): Tedarikçiye sipariş verilen miktar ve fiyat bilgisi.
Mal Kabul (Goods Receipt): Teslim edilen ürünlerin fiziksel miktarı ve tarihi.
Tedarikçi Faturası (Vendor Invoice): Tedarikçiden alınan faturadaki tutar ve detaylar.
Kullanım Şartı: Bu özellik, fatura kontrol politikalarında "Received quantities" (Teslim Edilen Miktar) seçeneğinin aktif olduğunda kullanılır. Bu durumda, faturanın miktarı, satın alma siparişindeki miktarla ve mal kabul edilmiş miktarla eşleşmelidir.

Etkinleştirme: Üçlü eşleştirme özelliği Satın Alma (Purchase) > Ayarlar (Settings) > Fatura Bölümü (Invoicing) menüsünden etkinleştirilebilir. Bu ayar, fatura taslaklarının otomatik olarak ilgili siparişle eşleştirilmesini ve tutarsızlıkların "Exception" olarak işaretlenmesini sağlar.

>Odoo şirketinin 2030 yılındaki kesinleşmiş toplam geliri kaç eurodur?

Bu bilgi mevcut dokümanlarda bulunmuyor.
