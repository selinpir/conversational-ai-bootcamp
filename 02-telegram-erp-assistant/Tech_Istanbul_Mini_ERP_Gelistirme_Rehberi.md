# Tech İstanbul Mini ERP: Telegram ile Yapay Zekâ Destekli Stok Yönetimi

> **Uçtan uca geliştirme notları**  
> Program: Tech İstanbul, Chatbot ve Konuşma AI Geliştirme Bootcamp  
> Çalışma: 2. hafta ödevi, Telegram ile Yapay Zekâ Destekli Stok Yönetimi  
> Ortam: MacBook (macOS), Docker Desktop üzerinde self-hosted n8n  
> Durum: Zorunlu sekiz mesajlık akış tamamlandı; stoklar ve hareket kayıtları beklenen değerlerle doğrulandı.

Bu belge, projeyi geliştirirken **gerçekten izlediğimiz adımları**, kullandığımız ayarları, karşılaştığımız sorunları ve bunları nasıl çözdüğümüzü başlangıçtan teslim hazırlığına kadar anlatır. Kişisel Telegram ID'si, Google Sheets dosya ID'si, API anahtarları ve geçici Cloudflare adresi bu belgede bilerek paylaşılmadı.

## 1. Ödevin amacı ve gereksinimleri

Amaç, Telegram'a günlük Türkçe ile gönderilen depo ve satış taleplerini işleyen bir mini ERP asistanı oluşturmaktı. Bir dil modeli (LLM) mesajın **niyetini, ürününü ve miktarını** yorumlayacak; gerçek stok değerini **Google Sheets** sağlayacak; stok hesaplama ve doğrulama **n8n/JavaScript** tarafında yapılacak; sonuç Telegram'a gönderilecekti.

İstenen akış:

```text
Telegram Bot
    |
    v
n8n + LLM (Google Gemini)
    |
    v
Google Sheets (products / movements)
    |
    v
Telegram yanıtı
```

İşlevler:

- Mevcut stoğu sorgulamak.
- Satışta stoktan düşmek.
- İade ve mal girişinde stoğa eklemek.
- Stoğu belirtilen sayıya doğrudan ayarlamak.
- Önceki mesajda belirtilen ürünü bağlamdan hatırlamak.
- Ürün, miktar veya işlem belirsizse açıklama istemek.
- Stok negatife düşecekse işlemi reddetmek.
- **Yalnızca başarılı stok değişikliklerini** `movements` sekmesine kaydetmek.
- Yetkisiz Telegram kullanıcılarının bot üzerinden değişiklik yapmasını önlemek.

**Teslim tarihi notu:** Ödev PDF'sinde 5 Kasım 2026 saat 15.59 yazıyordu; teslim platformunun ekranında ise **3 Kasım 2026 saat 16.00** görünüyordu. Çalışmayı daha erken olan platform tarihine göre planladık.

## 2. Teknolojiler ve görevleri

| Teknoloji | Projedeki görevi |
|---|---|
| Telegram + BotFather | Mesajların alınması ve yanıtların gönderilmesi |
| n8n (self-hosted) | İş akışındaki bütün adımların yönetilmesi |
| Docker Desktop | n8n'in yerel ve kalıcı biçimde çalıştırılması |
| Cloudflare Quick Tunnel | Telegram webhook'unun yerel n8n'e HTTPS üzerinden ulaşması |
| Google Gemini | Türkçe mesajdan işlem/ürün/miktar çıkarımı |
| Simple Memory | Aynı Telegram sohbetinin önceki ürün bağlamının tutulması |
| JavaScript (Code node) | Gerçek stok kontrolü, aritmetik, doğrulama ve yanıt oluşturma |
| Google Sheets | Ürün stokları ve başarılı hareketlerin tutulması |
| Google Cloud OAuth2 | n8n'in Google Sheets'e yetkili erişimi |

**Önemli tasarım kararı:** LLM'ye stok miktarını hesaplatmadık veya uydurtmadık. LLM yalnızca kullanıcının ne istediğini yorumladı. Sayısal doğruluk ve iş kuralları JavaScript ile kontrol edildi, gerçek değerler Google Sheets'ten okundu.

## 3. Ön hazırlık: n8n kurulumu (1. hafta ödevi)

İkinci hafta ödevine başlamadan önce, birinci hafta kapsamında:

1. MacBook'ta Docker Desktop kurduk ve Docker Engine'i çalışır hâle getirdik.
2. n8n'in self-hosted sürümünü bir Docker konteynerinde çalıştırdık.
3. Tarayıcıdan `http://localhost:5678` adresiyle n8n arayüzüne girdik.
4. İlk kullanıcı hesabını oluşturduk.
5. `Manual Trigger → Edit Fields (Set)` iş akışını kurduk.
6. `message = Merhaba Tech Istanbul!` ve `student = [Ad Soyad]` alanlarıyla iş akışını çalıştırıp çıktı aldık.
7. İş akışını kaydedip JSON olarak dışa aktardık; Docker yeniden başlatılınca kayıtların korunduğunu doğruladık.

**Not:** Birinci hafta n8n'i ilk kez oluşturan `docker run` komutunu bu konuşmada yeniden doğrulamadık. Bu nedenle burada bilinmeyen bir ilk kurulum komutu uydurulmuyor. İkinci haftada doğruladığımız ve kullandığımız Docker ayarları aşağıdaki bölümlerde yer alıyor.

## 4. Google Sheets başlangıç verilerinin hazırlanması

Google Sheets'te **`Mini_ERP`** adlı bir çalışma kitabı oluşturduk. İki sekme kullandık.

### 4.1. `products`

| sku | product_name | stock |
|---|---|---:|
| P001 | Klavye | 10 |
| P002 | Mouse | 5 |
| P003 | Monitör | 0 |

Sütun adlarını ve ürün kodlarını değiştirmedik. `sku`, ürünün benzersiz kimliği olarak kullanıldı.

### 4.2. `movements`

İlk başta sadece şu sütun başlıkları vardı; veri satırı yoktu:

```text
operation, sku, quantity, before, after, status, source_text
```

Alanların anlamları:

- `operation`: `sell`, `add` veya `set`.
- `sku`: İşlemin yapıldığı ürün kodu.
- `quantity`: Kullanıcının belirttiği işlem miktarı.
- `before`: İşlem öncesi stok.
- `after`: İşlem sonrası stok.
- `status`: Başarılı işlemlerde `success`.
- `source_text`: Telegram'da gönderilen özgün mesaj.

Sorgular ve başarısız istekler burada başarılı stok hareketi olarak kaydedilmez.

## 5. Telegram botunun oluşturulması

1. Telegram'da resmî **@BotFather** hesabını açtık: <https://t.me/BotFather>.
2. `/newbot` komutunu gönderdik.
3. Botun görünen adını ve `bot` ile biten benzersiz kullanıcı adını belirledik.
4. BotFather'ın ürettiği token'ı yalnızca n8n credential alanına girmek üzere güvenli şekilde sakladık.
5. Telegram'da botu açıp `/start` gönderdik.

**Güvenlik:** Bot token'ı GitHub'a, ekran görüntülerine veya raporlara eklenmez. Token paylaşılmışsa BotFather üzerinden yenilenmelidir.

## 6. Telegram Trigger ve ilk n8n iş akışı

n8n'de **`Tech Istanbul - Mini ERP`** adlı yeni bir workflow açtık.

1. `Add first step` menüsünden `Telegram` aradık.
2. **On message** tetikleyicisini (`Telegram Trigger`) seçtik.
3. `Credential for Telegram API → Create new credential` bölümüne BotFather token'ını girdik.
4. `Trigger On = Message` ayarladık.
5. Test için Telegram'dan bir mesaj göndermeyi planladık.

Yerel n8n yalnızca `localhost` üzerinde çalıştığı için Telegram'ın webhook isteği doğrudan ulaşamadı. HTTPS tüneli gerekliydi.

## 7. Cloudflare Quick Tunnel ile HTTPS bağlantısı

Mac Terminal'de önce aracı kurduk:

```bash
brew install cloudflared
```

Ardından n8n'in yerel portuna geçici bir tünel açtık:

```bash
cloudflared tunnel --url http://localhost:5678
```

Çıktıda `https://...trycloudflare.com` biçiminde bir adres oluştu. Bu gerçek adresi rapora yazmıyoruz; tünel her yeniden başlatıldığında değişebilir.

- Cloudflare'ın çalıştığı Terminal penceresini açık bıraktık.
- Docker Desktop'ı açık tuttuk.
- Cloudflare adresini tarayıcıda açarken güvenlik uyarısı gördük. Uyarıyı atlatmak yerine n8n arayüzünü **`http://localhost:5678`** üzerinden kullanmaya devam ettik.
- Tünelin asıl amacı **Telegram'ın webhook isteğinin n8n'e ulaşmasıydı**, n8n editörünü genel internette kullanmak değildi.

> **Güvenlik uyarısı:** Quick Tunnel, n8n'in arayüzünü de internetten erişilebilir kılabilir. Güçlü n8n kimlik doğrulaması kullanın, tüneli sadece gerektiği süre açık tutun ve ödevden sonra kapatın. Bu kurulum, kalıcı üretim ortamı güvenliği sağlamaz.

## 8. Docker konteynerini inceleme ve yedek alma

Önce çalışan konteyneri listeledik:

```bash
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Ports}}'
```

Konteyner adının **`n8n`**, portunun **5678** olduğunu gördük.

Kalıcı veri alanını kontrol ettik:

```bash
docker inspect n8n --format '{{range .Mounts}}{{.Type}} -> {{.Destination}} (volume: {{.Name}}){{println}}{{end}}'
```

Sonuç:

```text
volume -> /home/node/.n8n (volume: n8n_data)
```

Bu bilgi önemliydi: İş akışlarımız ve n8n verilerimiz `n8n_data` adlı kalıcı Docker volume içinde tutuluyordu.

Docker Compose etiketi için kontrol yaptık:

```bash
docker inspect n8n --format '{{index .Config.Labels "com.docker.compose.project"}}'
```

Değer boş döndü; konteynerin Compose projesiyle ilişkili olduğuna dair bir işaret yoktu.

Bir Terminal komutunu eksik tırnakla yazdığımızda `quote>` istemi çıktı. **`Ctrl + C`** ile komutu iptal edip normal Terminal istemine döndük.

Mevcut ortam değişkenlerinin sadece **adlarını** görmek için şunu kullandık:

```bash
docker inspect n8n --format '{{range .Config.Env}}{{println .}}{{end}}' | cut -d= -f1
```

Başlangıçta webhook değişkeni tanımlı değildi.

### 8.1. Kalıcı verilerin yedeği

Konteyneri durdurduk:

```bash
docker stop n8n
```

Docker volume'unu salt okunur bağlayarak yedek aldık:

```bash
docker run --rm \
  -v n8n_data:/data:ro \
  -v "$HOME":/backup \
  alpine sh -c \
  'tar -czf /backup/n8n_backup.tar.gz -C /data .'
```

Dosyayı kontrol ettik:

```bash
ls -lh ~/n8n_backup.tar.gz
```

Yedek dosyasının yaklaşık **464 KB** olduğu görüldü. Bu sayı yalnızca dosyanın oluştuğunu gösterir; ihtiyaç hâlinde arşivin açılabilirliği ayrıca doğrulanmalıdır. **Bu yedeği GitHub'a yüklemiyoruz; içinde hassas n8n verileri olabilir.**

### 8.2. Eski konteyneri koruyarak yeniden başlatma

Önce mevcut konteyneri yeniden adlandırdık:

```bash
docker rename n8n n8n_old
```

Cloudflare HTTPS adresini yeni Terminal'de bir değişkene aldık (adres bu belgede gösterilmiyor):

```bash
read "TUNNEL_URL?Cloudflare HTTPS adresini yapıştır: "
```

Ardından aynı kalıcı volume ve mevcut Docker imajını kullanarak yeni konteyner oluşturduk:

```bash
docker run -d \
  --name n8n \
  -p 127.0.0.1:5678:5678 \
  -e N8N_WEBHOOK_URL="${TUNNEL_URL%/}/" \
  -e N8N_PROXY_HOPS=1 \
  -e TZ=Europe/Istanbul \
  -e GENERIC_TIMEZONE=Europe/Istanbul \
  -v n8n_data:/home/node/.n8n \
  "$(docker inspect n8n_old --format '{{.Image}}')"
```

> Bu bir **yeniden yapılandırma kaydıdır**, her ortamda çalıştırılması gereken genel bir komut değildir. Başka bir bilgisayarda kullanmadan önce konteyner adlarını, volume'u, tüneli ve yedek durumunu kontrol edin. Komutu çalışan konteyner üstünde gelişigüzel tekrar etmeyin.

`docker ps` çıktısında yeni `n8n` konteynerinin çalıştığını ve `127.0.0.1:5678` portuna bağlandığını gördük. Eski veri alanını koruduğumuz için önceki işlerimize erişebildik.

**Değişken adı:** Bu projede `N8N_WEBHOOK_URL` ve `N8N_PROXY_HOPS=1` kullandık. n8n belgelerine göre yeni sürümlerde `N8N_WEBHOOK_URL`, eski `WEBHOOK_URL` değişkeninin yerini alır. Kaynak: <https://docs.n8n.io/hosting/configuration/configuration-examples/webhook-url/>

## 9. Telegram mesajının n8n'e ulaştığını doğrulama

1. n8n arayüzünde Telegram Trigger düğümüne döndük.
2. `Listen for test event` / `Test step` ile dinlemeyi başlattık.
3. Telegram botuna `Klavye stoğu ne kadar?` yazdık.
4. Düğümün OUTPUT kısmında `message.text` ile `message.chat.id` alanlarını gördük.
5. Sonra `Options → Restrict to User IDs` alanını ekleyip **kendi Telegram kullanıcı ID'mizi** girdik.
6. Yeniden mesaj göndererek kısıtlı kullanıcıdan gelen mesajların ulaştığını doğruladık.

Gerçek kullanıcı ID'si bu dokümana yazılmamıştır. Bu kısıtlama, ödevin 'yetkisiz kişilerin stok değiştirmesini engelleyin' şartı için kullanıldı.

## 10. Google Cloud ve Google Sheets OAuth bağlantısı

`Get Row(s) in sheet` düğümünü ekledik, fakat ilk aşamada `Document` ve `Sheet` listeleri görünmüyordu. Google hesabının n8n'e yetkilendirilmesi gerekiyordu.

### 10.1. Google Cloud projesi ve API'ler

1. Google Cloud Console'da **`Stok Takip Bot`** adlı bir proje oluşturduk.
2. **Google Sheets API**'yi etkinleştirdik.
3. **Google Drive API**'yi etkinleştirdik. Google Sheets dosyasının n8n'de bulunabilmesi için bu da gerekliydi.

Bağlantılar:

- <https://console.cloud.google.com/apis/library>
- <https://console.cloud.google.com/apis/library/drive.googleapis.com>

### 10.2. OAuth izin ekranı

Google Auth Platform üzerinden:

1. `App name = Stok Takip Bot` belirledik.
2. Kullanıcı destek/iletişim e-postasını ayarladık.
3. `Audience = External` seçtik.
4. Uygulamayı `Testing` modunda tuttuk.
5. `Audience → Test users` alanına Sheets dosyasına erişen kendi Google hesabımızı ekledik.

### 10.3. OAuth Client ID

`Clients → Create Client` ile:

- `Application type = Web application`
- `Name = n8n Mini ERP`
- `Authorized JavaScript origins`: boş
- `Authorized redirect URIs`: n8n'in gönderdiği OAuth callback adresi

İlk denemede yerel adresi ekledik:

```text
http://localhost:5678/rest/oauth2-credential/callback
```

Ancak n8n tünel yapılandırması nedeniyle Google'a Cloudflare alan adını içeren farklı bir callback gönderiyordu. Bunu hata çözümü aşamasında düzelttik.

### 10.4. n8n credential ayarı

1. `Google Sheets → Get Row(s)` düğümünden `Create new credential` açtık.
2. Google Cloud'dan alınan **Client ID** ve **Client Secret** değerlerini yalnızca credential alanlarına girdik.
3. `Allowed HTTP Request Domains` için **None** seçtik; Google Sheets'in yerleşik düğümünü kullandığımızdan genel HTTP Request düğümlerine bu credential ile istek izni vermemiz gerekmiyordu.
4. `Sign in with Google` akışını tamamladık.
5. Google erişim izinlerini onayladık.

### 10.5. OAuth sırasında yaşadığımız hatalar

**Hata 401: `invalid_client`**

- Google istemciyi tanıyamadı.
- Client ID ve Client Secret değerlerini Google Cloud'daki doğru OAuth istemcisinden tekrar kopyaladık.
- Düzelttiğimizde bir sonraki OAuth aşamasına geçtik.

**Hata 400: `redirect_uri_mismatch`**

- Google Cloud'daki callback adresi ile n8n'in gerçekten gönderdiği adres aynı değildi.
- Google hata ayrıntılarındaki `redirect_uri` değerini kontrol ettik.
- Cloudflare üzerinden gönderilen **tam HTTPS callback adresini** `Authorized redirect URIs` listesine ekledik.
- Yeniden giriş yapınca Google Sheets bağlantısı kuruldu.

> **Dikkat:** Geçici Cloudflare adresi değişirse OAuth callback ve Telegram webhook yapılandırması yeniden ayarlanmak zorunda kalabilir. Google OAuth için yerel `localhost` callback'i de mümkündür; önemli olan **n8n'in gerçekten gönderdiği değerle** Google Cloud kaydının birebir aynı olmasıdır.

Resmî referans: <https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/>

## 11. Google Sheets verilerini okuma

Telegram Trigger'ın arkasına **Google Sheets → Get Row(s) in sheet** düğümünü ekledik:

| Alan | Değer |
|---|---|
| Resource | Sheet Within Document |
| Operation | Get Row(s) |
| Document | Mini_ERP |
| Sheet | products |
| Credential | Yetkilendirdiğimiz Google hesabı |

`Execute step` çalıştırınca `P001`, `P002`, `P003` ürünlerinin doğru stoklarla listelendiğini doğruladık. Bu düğüm **yalnızca veri okur**, stok değiştirmez.

## 12. AI Agent, Gemini, Memory ve Think Tool

### 12.1. AI Agent

Telegram Trigger ile `Get Row(s)` arasına **AI Agent** ekledik. Gelen Telegram mesajını Prompt alanına taşıdık:

| Alan | Değer |
|---|---|
| Source for Prompt (User Message) | Define below |
| Prompt (Expression) | `{{ $json.message.text }}` |

### 12.2. Gemini model bağlantısı

1. AI Agent'ın **Chat Model** bağlantısına `Google Gemini Chat Model` ekledik.
2. Google AI Studio üzerinden bir Gemini API anahtarı oluşturduk: <https://aistudio.google.com/apikey>.
3. Anahtarı n8n'deki Gemini credential alanına girdik.
4. `Allowed HTTP Request Domains = None` seçtik.
5. Model menüsünden o sırada seçtiğimiz `models/gemini-3.5-flash-lite` değerini kullandık (paylaşılan iş akışı kopyasında bu isim görünüyor). Model adlarının ve ücretsiz kotaların zamanla değişebileceğini göz önünde bulundurun.

**Google Sheets OAuth kimliği ile Gemini API anahtarı iki ayrı bağlantıdır.**

### 12.3. Simple Memory

AI Agent'ın **Memory** girişine `Simple Memory` ekledik:

| Alan | Değer |
|---|---|
| Session ID | Define below / Custom Key |
| Session Key | `{{ $('Telegram Trigger').first().json.message.chat.id.toString() }}` |
| Context Window Length | 10 |

Bu sayede şu iki mesaj aynı sohbet içinde ilişkilendirilebildi:

```text
Klavye stoğu ne kadar?
2 tane perakende satış oldu.
```

İkinci mesaj ürün adını tekrar söylemese bile bağlamdaki Klavye ürününün kullanılmasını hedefledik.

### 12.4. Think Tool

AI Agent'ın **Tool** girişine `Think Tool` ekledik. Bu araç, AI Agent'ın isteği değerlendirmesine yardımcı olur; ürün stoklarını kendisi değiştirmez.

## 13. Gemini System Message

AI Agent içinde `Options → Add Option → System Message` alanını ekleyerek aşağıdaki çalışma kurallarını tanımladık. Bu metin, kullandığımız promptun işlevini ve örneklerini koruyan proje notudur.

```text
Sen, Mini ERP stok yönetim sistemi için Türkçe mesajları
 yorumlayan bir yapay zekâ asistanısın.

GÖREVİN:
Kullanıcının Telegram mesajındaki işlemi, ürünü ve
miktarı belirleyerek yapılandırılmış JSON üretmek.

DESTEKLENEN İŞLEMLER:
- query: Mevcut stok miktarını sorgulama
- sell: Satış nedeniyle stok azaltma
- add: İade veya yeni mal girişi nedeniyle stok artırma
- set: Stok miktarını belirtilen değere ayarlama
- clarify: Eksik veya belirsiz bilgileri sorma

ÜRÜNLER:
- P001: Klavye
- P002: Mouse
- P003: Monitör

KURALLAR:
1. Kullanıcının doğal Türkçe ifadelerini yorumla.
2. Ürün açıkça belirtilmemişse konuşma hafızasındaki
   son kesin olarak belirtilmiş ürünü kullan.
3. Ürün belirlenemiyorsa tahmin etme, açıklama iste.
4. Satış, iade ve mal girişlerinde miktar pozitif tam sayı olmalıdır.
5. Set işleminde miktar sıfır veya pozitif tam sayı olabilir.
6. Stok sorgulamasında quantity null olmalıdır.
7. Tanınmayan ürün açıkça belirtilmişse adını koru;
   sku değerini null yap. Ürün uydurma.
8. Stok değerlerini asla tahmin etme.
9. Stok hesaplama veya güncelleme yapma.
10. İşlemin başarılı olduğunu iddia etme.
11. Yalnızca geçerli JSON döndür.

ÇIKTI FORMATI:
{
  "operation": "query",
  "sku": "P001",
  "product_name": "Klavye",
  "quantity": null,
  "needs_clarification": false,
  "question": null
}

Belirsizlik varsa operation = "clarify" olsun ve
question alanında Türkçe açıklayıcı soru bulunsun.
```

Test mesajı:

```text
Klavye stoğu ne kadar?
```

Gemini'nin ürettiği ve doğru olarak kontrol ettiğimiz yapı:

```json
{
  "operation": "query",
  "sku": "P001",
  "product_name": "Klavye",
  "quantity": null,
  "needs_clarification": false,
  "question": null
}
```

Gemini'nin stok sayısını bilmesine gerek yoktu: yalnızca sorguyu `query` ve ürünü `P001` olarak yorumladı.

## 14. JavaScript ile Stok Hesaplayıcı

**Google Sheets Get Row(s)** düğümünden sonra `Code` düğümünü ekledik:

- `Language = JavaScript`
- `Mode = Run Once for All Items`
- Düğüm adı: **`Stok Hesaplayıcı`** (ilk oluşturulduğunda `Code` idi).

Bu kodun görevi:

1. AI Agent'ın JSON metnini ayrıştırmak.
2. Gerçek ürünleri Google Sheets çıktısından bulmak.
3. Eksik/yanlış istekleri ayıklamak.
4. Sorguysa stok miktarını döndürmek.
5. Satış, iade veya `set` işleminde `before` ve `after` hesaplamak.
6. Yetersiz stokta yazma aşamasına geçmemek.
7. Başarılı değişiklikleri `pending_write` olarak sonraki düğüme aktarmak.

### 14.1. Hesaplayıcı kodu

Aşağıdaki sürüm, geliştirmede kullandığımız temel kodu ve **çalışan sistem için sonradan uyguladığımız `row_number` düzeltmesini** birleştirir. Paylaşılan eski dışa aktarım kopyasında bu son satır bilgisi bulunmadığından, bunu son çalışan sürümünüzün n8n ekranıyla doğrulayın.

```javascript
const raw = $('AI Agent').first().json.output;
const message = $('Telegram Trigger').first().json.message;
const products = $input.all().map(item => item.json);

let intent;

try {
  const cleaned = typeof raw === 'string'
    ? raw.trim()
        .replace(/^```(?:json)?\s*/i, '')
        .replace(/\s*```$/, '')
    : raw;

  intent = typeof cleaned === 'string'
    ? JSON.parse(cleaned)
    : cleaned;
} catch {
  return [{ json: {
    status: 'error',
    reply: 'Mesaj yorumlanamadı. Tekrar dener misin?'
  }}];
}

const result = {
  operation: intent.operation,
  sku: intent.sku,
  quantity: intent.quantity,
  source_text: message.text,
  chat_id: message.chat.id
};

if (intent.needs_clarification || intent.operation === 'clarify') {
  return [{ json: {
    ...result,
    status: 'clarify',
    reply: intent.question || 'Hangi ürünü kastediyorsun?'
  }}];
}

const product = products.find(p => p.sku === intent.sku);

if (!product) {
  return [{ json: {
    ...result,
    status: 'not_found',
    reply: 'Ürün bulunamadı.'
  }}];
}

const before = Number(product.stock);

if (!Number.isInteger(before) || before < 0) {
  throw new Error('Google Sheets stok değeri geçersiz.');
}

if (intent.operation === 'query') {
  return [{ json: {
    ...result,
    product_name: product.product_name,
    before,
    status: 'query',
    reply: `${product.product_name} stoğu: ${before} adet.`
  }}];
}

const op = intent.operation;
const qty = Number(intent.quantity);

if (!['sell', 'add', 'set'].includes(op) ||
    intent.quantity === null ||
    !Number.isInteger(qty) ||
    (op === 'set' ? qty < 0 : qty <= 0)) {
  return [{ json: {
    ...result,
    status: 'invalid',
    reply: 'Geçerli bir işlem ve miktar belirtmelisin.'
  }}];
}

const after = op === 'sell' ? before - qty
            : op === 'add' ? before + qty
            : qty;

if (after < 0) {
  return [{ json: {
    ...result,
    before,
    status: 'rejected',
    reply: `Yetersiz stok. Mevcut: ${before} adet.`
  }}];
}

return [{ json: {
  ...result,
  product_name: product.product_name,
  row_number: product.row_number,
  quantity: qty,
  before,
  after,
  status: 'pending_write',
  planned_reply: `${product.product_name}: ${before} → ${after}`
}}];
```

**Kritik kontrol:** `row_number` değerini kodda sabit `2`, `3` veya `4` olarak yazmadık; Google Sheets Get Row(s) çıktısındaki ürün satırından aldık. Kodun önizlemesinde `undefined` görünüyorsa satır numarası kaynak düğümden gelmiyordur.

### 14.2. Kodun çıktı durumları

| Durum | Anlamı | Stok yazılır mı? |
|---|---|---|
| `query` | Mevcut stok sorgusu | Hayır |
| `clarify` | Eksik veya belirsiz istek | Hayır |
| `not_found` | Ürün bulunamadı | Hayır |
| `invalid` | Geçersiz miktar veya işlem | Hayır |
| `rejected` | Yetersiz stok | Hayır |
| `pending_write` | Hesaplanan değişiklik yazılmayı bekliyor | Evet, sonraki dalda |

## 15. IF düğümü ve iki farklı yol

Code düğümünden sonra **IF** ekledik:

| Alan | Ayar |
|---|---|
| Value 1 (Expression) | `{{ $json.status }}` |
| Operation | is equal to |
| Value 2 | `pending_write` |

n8n sürümümüzde ayrıca ayrı bir `Type` alanı bulunmuyordu; karşılaştırmanın String/eşitlik olmasını kontrol ettik.

- **True:** Değişiklik hesaplandı, Google Sheets'e yazılması gerekiyor.
- **False:** Sorgu, reddedilen işlem, bulunamayan ürün veya açıklama isteği; Telegram'a doğrudan yanıt döner.

```text
                             +--> True  --> Update Row --> Append Row --> Telegram yanıtı
Stok Hesaplayıcı --> IF ----|
                             +--> False -------------------------------> Telegram yanıtı
```

## 16. Sorgu ve hata yanıtını Telegram'a gönderme (False)

IF düğümünün **False** çıkışına `Telegram → Send a text message` ekledik.

| Alan | Expression |
|---|---|
| Chat ID | `{{ $('Telegram Trigger').first().json.message.chat.id }}` |
| Text | `{{ $json.reply }}` |

İlk denemede `Bad request - please check your parameters` hatası aldık. Hata ayıklamak için:

1. Chat ID'yi doğrudan Telegram Trigger'dan alacak şekilde ayarladık.
2. Text alanına geçici olarak düz `Test başarılı!` yazdık.
3. Telegram'da test mesajı gelince Chat ID ve gönderim bağlantısının çalıştığını gördük.
4. Ardından Text alanını `{{ $json.reply }}` hâline getirdik.
5. `Klavye stoğu ne kadar?` sorusuna **`Klavye stoğu: 10 adet.`** yanıtı döndü.

Bu aşamada stok yalnızca okunuyordu.

## 17. Products stok güncelleme (True)

IF düğümünün **True** çıkışına `Google Sheets → Update Row` ekledik:

| Alan | Ayar |
|---|---|
| Resource | Sheet Within Document |
| Operation | Update Row |
| Document | Mini_ERP |
| Sheet | products |
| Mapping Column Mode | Map Each Column Manually |
| `stock` | `{{ $('Stok Hesaplayıcı').first().json.after }}` |

### 17.1. İlk deneme neden çalışmadı?

Başlangıçta **`Column to Match On = sku`** kullandık ve `sku` için `P001`, `stock` için `8` önizlemelerini doğru gördük. Buna rağmen:

- `Update Row` yeşil görünüyordu.
- **`No output data returned`** bildirimi vardı.
- `products` sayfasında Klavye stoğu hâlâ 10'du.
- `movements` satırı oluşmuyordu.

Bunun nedeni, mevcut yapılandırmada güncellenecek satırın eşleştirilememesiydi. `Always Output Data` özelliğini açıp hatayı gizlemedik; önce gerçekten satır güncellemesini çözdük.

### 17.2. Uyguladığımız düzeltme: `row_number`

1. `Get Row(s)` düğümünde ürünün `row_number` alanını kontrol ettik.
2. `Stok Hesaplayıcı` kodunun son dönüş nesnesine `row_number: product.row_number` ekledik.
3. `Update Row` düğümünde **Column to Match On = `row_number`** seçtik.
4. `row_number (using to match)` alanını şu ifadeye bağladık:

```javascript
{{ $('Stok Hesaplayıcı').first().json.row_number }}
```

5. `stock` alanını yine `{{ $('Stok Hesaplayıcı').first().json.after }}` olarak bıraktık.
6. Kontrollü denemede Klavye stoğu **10'dan 8'e düştü**.

**Çok önemli sürüm notu:** Sohbete daha sonra yapıştırılan dışa aktarım metninde `Update Row` hâlâ `sku` ile eşleşiyor ve hesaplayıcıda `row_number` yer almıyor. Bu muhtemelen eski bir export. **Teslim ve GitHub için n8n'deki son çalışan workflow'u yeniden Save → Download ile indirmek gerekir.** Eski metni 'son çalışan JSON' diye yayımlamayın.

## 18. Başarılı hareketi `movements` sekmesine yazma

**Update Row** düğümünün ardından **Google Sheets → Append Row** ekledik:

| Alan | Ayar |
|---|---|
| Operation | Append Row |
| Document | Mini_ERP |
| Sheet | movements |
| Mapping Column Mode | Map Each Column Manually |

Alanlar:

| Sütun | Değer |
|---|---|
| `operation` | `{{ $('Stok Hesaplayıcı').first().json.operation }}` |
| `sku` | `{{ $('Stok Hesaplayıcı').first().json.sku }}` |
| `quantity` | `{{ $('Stok Hesaplayıcı').first().json.quantity }}` |
| `before` | `{{ $('Stok Hesaplayıcı').first().json.before }}` |
| `after` | `{{ $('Stok Hesaplayıcı').first().json.after }}` |
| `status` | `success` (düz metin) |
| `source_text` | `{{ $('Stok Hesaplayıcı').first().json.source_text }}` |

Bir sorgu testinden sonra `after` önizlemesinde **kırmızı `undefined`** gördük. Bu, sorgu için `after` alanının üretilmemesinden kaynaklanıyordu. Append Row yalnızca **IF True** yolunda çalışacağı için gerçek değişiklik testinde değer vardı. `undefined` yerine elle `0` yazmadık.

Append Row sonucunda her başarılı değişiklik için bir hareket kaydı oluştu.

## 19. Başarılı güncelleme yanıtını Telegram'a gönderme

`Append Row` arkasına ikinci `Telegram → Send a text message` ekledik. Düğümü **`Telegram - Stok Güncelleme Yanıtı`** olarak adlandırdık.

| Alan | Expression |
|---|---|
| Chat ID | `{{ $('Telegram Trigger').first().json.message.chat.id }}` |
| Text | `{{ $('Stok Hesaplayıcı').first().json.planned_reply }}` |

Böylece satışta örneğin `Klavye: 10 → 8` yanıtı verildi.

Düğümün adını değiştirme sırasında arayüzde zorlandık. Sonuç olarak bu isim **yalnızca editördeki düğüm etiketi**; mesaj metni alanına yazılmıyor ve teknik olarak zorunlu değil.

## 20. Son workflow mimarisi

```text
Telegram Trigger
  └─ AI Agent
       ├─ Google Gemini Chat Model
       ├─ Simple Memory
       └─ Think Tool
       │
       ▼
Google Sheets: Get Row(s) [products]
       │
       ▼
Code: Stok Hesaplayıcı
       │
       ▼
IF: status == pending_write
       ├─ TRUE
       │    └─ Google Sheets: Update Row [products]
       │          └─ Google Sheets: Append Row [movements]
       │                └─ Telegram: Stok Güncelleme Yanıtı
       └─ FALSE
            └─ Telegram: Send a text message
```

### Örnek veri akışı

Telegram mesajı:

```text
2 tane perakende satış oldu.
```

Gemini'nin konuşma bağlamıyla çıkardığı niyet:

```json
{
  "operation": "sell",
  "sku": "P001",
  "product_name": "Klavye",
  "quantity": 2,
  "needs_clarification": false,
  "question": null
}
```

JavaScript hesaplaması:

```json
{
  "operation": "sell",
  "sku": "P001",
  "quantity": 2,
  "before": 10,
  "after": 8,
  "status": "pending_write",
  "planned_reply": "Klavye: 10 → 8"
}
```

Sonuç: Google Sheets'te **P001 stoğu 8** olur, başarılı satış `movements` sekmesine yazılır, bot Telegram'da **Klavye: 10 → 8** yanıtını verir.

## 21. Zorunlu sekiz mesajlık test

Ödevde verilen testten önce:

1. `products` stoklarını tekrar **Klavye 10, Mouse 5, Monitör 0** yaptık.
2. `movements` tablosunda başlıklar dışındaki eski hareket satırlarını temizledik.
3. Her test mesajını sırayla, n8n Test Workflow'u hazırken gönderdik.
4. Her mesajdan sonra Telegram yanıtını ve gerektiğinde Google Sheets sonucunu kontrol ettik.

| # | Telegram mesajı | Beklenen sonuç | Hareket ekler mi? |
|---:|---|---|---|
| 1 | Klavye stoğu ne kadar? | Klavye: **10 adet** | Hayır |
| 2 | 2 tane perakende satış oldu. | Klavye: **10 → 8** | Evet, `sell` |
| 3 | 1 tane iade geldi. | Klavye: **8 → 9** | Evet, `add` |
| 4 | Şu an kaç kaldı? | Klavye: **9 adet** | Hayır |
| 5 | Mouse ürününden 3 adet yeni ürün geldi. | Mouse: **5 → 8** | Evet, `add` |
| 6 | Monitör stoğunu 6 yap. | Monitör: **0 → 6** | Evet, `set` |
| 7 | 15 tane mouse sattım. | **Yetersiz stok**, reddet | Hayır |
| 8 | Hoparlör stoğu ne kadar? | **Ürün bulunamadı** | Hayır |

Dördüncü testte Telegram yanıtı ilk anda görünmedi; daha sonra geldi. Beşinci ve altıncı testler ile reddedilen/yok ürün kontrolleri de tamamlandı.

### 21.1. Test sonunda `products`

| sku | product_name | stock |
|---|---|---:|
| P001 | Klavye | 9 |
| P002 | Mouse | 8 |
| P003 | Monitör | 6 |

### 21.2. Test sonunda `movements`

| operation | sku | quantity | before | after | status |
|---|---|---:|---:|---:|---|
| sell | P001 | 2 | 10 | 8 | success |
| add | P001 | 1 | 8 | 9 | success |
| add | P002 | 3 | 5 | 8 | success |
| set | P003 | 6 | 0 | 6 | success |

Her satırın `source_text` alanında ilgili Telegram mesajının aslı yer aldı. **4 hareket kaydı**, stok sorgularının ve başarısız işlemlerin yazılmadığını doğruladı. Kullanıcı testlerde yanlışlıkla ek Telegram mesajları gönderdi; Sheets'teki nihai değerlerin doğru olduğu tekrar kontrol edildi. Bu yüzden yeniden sıfırlama yapmadık.

## 22. Teslim dosyalarının hazırlanması

Ödev, Airtable üzerinden **tek ZIP** istedi. İçinde dört dosya bulunmalı:

```text
Odev2_AdSoyad.zip
├── workflow.json
├── products.csv
├── movements.csv
└── telegram.png
```

### 22.1. `workflow.json`

1. n8n'de son çalışan workflow'u aç.
2. **Save** ile kaydet.
3. Üç nokta `...` menüsünden **Download** ile dışa aktar.
4. Dosyayı `workflow.json` adıyla sakla.
5. Dosyayı açıp özellikle **`row_number` düzeltmesinin mevcut olduğunu** kontrol et.

### 22.2. `products.csv`

Google Sheets'te `Mini_ERP → products` sekmesini seçip:

**Dosya → İndir → Virgülle ayrılmış değerler (.csv)**

İndirilen dosyayı `products.csv` olarak adlandır.

Beklenen içerik:

```csv
sku,product_name,stock
P001,Klavye,9
P002,Mouse,8
P003,Monitör,6
```

### 22.3. `movements.csv`

Aynı işlemi `movements` sekmesi için yap; dosyayı `movements.csv` adlandır. **Başlıkla birlikte beş satır** olmalı: dört hareket + bir başlık satırı.

İndirilen CSV'yi Excel'de açınca Türkçe karakterler bozulmuş göründü. Dosyayı **VS Code** ile açtığımızda karakterler doğru görünüyordu; bu nedenle kaynak veriyi değiştirmedik. CSV dosyasını Excel'den yeniden kodlayıp kaydetmek yerine orijinal indirilen dosyayı koruduk.

### 22.4. `telegram.png`

1. Telegram Desktop'ta botla yapılan konuşmayı aç.
2. Zorunlu sekiz mesaj ve yanıtlarının mümkün olduğunca okunabilir görünmesini sağla.
3. Mac'te `Cmd + Shift + 4` ile ekran görüntüsü al.
4. Dosyayı `telegram.png` olarak kaydet.

Fazladan deneme mesajlarını, test sonucunu yanlış temsil etmeden düzenle; görüntüde gerçekten gerçekleşmeyen bir işlem varmış gibi gösterme.

### 22.5. ZIP oluşturma

Mac Finder'da dört dosyanın bulunduğu klasörü aç, dosyaları seç ve **Sıkıştır (Compress)** ile tek ZIP üret. Dosya adı ödevin istediği biçimde `Odev2_AdSoyad.zip` olmalı. ZIP'i açıp içinde doğru dört dosyanın bulunduğunu kontrol et.

## 23. Teslim ve GitHub güvenliği

Ödevin açık şartı şuydu: **Bot token'ı, OAuth secret, parola ve API anahtarlarını paylaşma; yetkisiz kişilerin bot üzerinden stok değiştirmesini engelle.**

İncelediğimiz paylaşılan workflow metninde doğrudan **API token'ı, OAuth Client Secret veya parola görünmüyordu**. Fakat şu tanımlayıcılar vardı:

- Telegram `additionalFields.userIds`: gerçek Telegram kullanıcı ID'si.
- Google Sheets `documentId.value`: gerçek dosya ID'si.
- `cachedResultUrl`: gerçek Google Sheets bağlantısı.
- Düğümlerde `webhookId`.
- `meta.instanceId`.

Bunların tümü parola değildir; buna rağmen **herkese açık GitHub kopyasında anonimleştirilmesi** uygundur.

### 23.1. Tech İstanbul teslimi

- Gerçek token, API anahtarı, OAuth secret veya parola koyma.
- Çalışan iş akışı, hesaplama kodu, düğümler ve bağlantılar korunsun.
- Telegram Trigger'ın **Restrict to User IDs** kuralı işlevini korusun.
- Kişisel veri içeren `pinData` veya örnek mesaj çıktıları varsa temizlensin.
- Gerçek `workflow.json` dosyasının **son çalışan sürüm** olduğundan emin ol.

### 23.2. GitHub sürümü

Ayrı bir `workflow-public.json` üret:

1. Credential referanslarını ve varsa yanlışlıkla sabit yazılan anahtarları temizle.
2. Telegram kullanıcı ID'sini örnek bir değerle değiştir; kısıtlama mantığını kaldırma.
3. Gerçek Sheets ID'si ve `cachedResultUrl` değerlerini anonimleştir.
4. Gereksiz `webhookId`, `meta.instanceId` ve kişisel `pinData` verilerini temizle.
5. `nodes`, `connections`, gerekli `parameters`, JavaScript ve System Message'ı koru.
6. Gerçek token, `.env`, `n8n_backup.tar.gz`, OAuth secret veya özel hesap dosyalarını hiçbir zaman repoya koyma.

Yayımlanan sürümde bağlantılar yeniden tanımlanmadan iş akışının çalışmayabileceğini README'de belirt. Token'ları metin içinde `YOUR_API_KEY` gibi örneklerle göstermek **gerçek değeri silmenin** yerini tutmaz; tüm dosyada arama yap.

JSON doğrulaması için Terminal'de şu komut kullanılabilir:

```bash
python3 -m json.tool workflow-public.json > /dev/null
```

Komut sessizce tamamlanırsa dosya sözdizimsel olarak geçerli JSON'dur. Bu test, iş akışının n8n'de işlevsel olduğunu tek başına kanıtlamaz.

## 24. Karşılaştığımız sorunlar ve çözümleri: hızlı başvuru

| Sorun | Kök neden / bulgu | Çözüm |
|---|---|---|
| `quote>` Terminal istemi | Kapatılmamış tırnak | `Ctrl + C` ile komutu iptal etme |
| Telegram Trigger mesaj alamıyor | Yerel n8n adresine Telegram doğrudan erişemiyor | Cloudflare HTTPS tüneli, webhook ayarları |
| Cloudflare sayfası güvenlik uyarısı | Genel HTTPS adresine tarayıcıdan erişimde uyarı | Uyarıyı aşmadan n8n'i yerel adresten kullanma |
| Sheets Document/Sheet boş | Google OAuth bağlantısı eksik | Cloud projesi, Sheets/Drive API, OAuth bağlantısı |
| `401 invalid_client` | Client ID/Secret eşleşmiyor | Bilgileri doğru OAuth istemcisinden yeniden alma |
| `400 redirect_uri_mismatch` | Google'daki callback ile gönderilen URL farklı | `redirect_uri`'yi Google Cloud'a birebir ekleme |
| Telegram `Bad request` | Chat ID veya mesaj metni yapılandırması | Chat ID'yi Trigger'dan alma, sabit mesajla test |
| `after = undefined` | Son örnek sorguydu; `after` yoktu | Değişiklik işlemi için veri oluşmasını bekleme |
| Update Row `No output data` | Satır eşleştirmesi başarısız | `row_number` bilgisini taşıyıp onunla eşleştirme |
| Dördüncü testte hemen yanıt yok | İlk anda Telegram yanıtı görünmedi | Mevcut çalıştırmayı inceleme; yanıt daha sonra geldi |
| CSV Türkçe karakterleri bozuk görünüyor | Açan uygulamanın encoding yorumu | VS Code'da UTF-8 içeriğini kontrol etme |
| Son export eski görünüyor | İncelenen dosyada eski `sku` eşleştirmesi | n8n'den son çalışan workflow'u yeniden indirme |

## 25. Teknik değerlendirme ve iyileştirme fırsatları

**Başardığımız temel iş:** Kullanıcının doğal Türkçe mesajı yorumlandı; ürünün gerçek stoğu okundu; izin verilen stok işlemi hesaplandı; güncelleme ve kayıt tamamlandı; sonuç Telegram'a iletildi. Bağlam hafızasıyla ürün adı tekrar edilmeden işlem yapılabildi.

**Bu bir ödev/MVP çalışmasıdır.** Kurumsal ERP veya üretim kalitesinde tam bir stok muhasebesi sistemi olduğunu iddia etmiyoruz. İleride geliştirilmesi gereken noktalar:

- Google Sheets güncellemesi ile `movements` kaydı **tek bir atomik işlem değildir**. İlk işlem başarılı olup ikinci işlem hata verebilir. Üretim ortamında işlem kimliği, yeniden deneme/idempotency ve tutarlılık mekanizması gerekir.
- Aynı ürüne eşzamanlı iki mesaj gelirse veri yarışması yaşanabilir. Eşzamanlılık kontrolü veya gerçek veritabanı düşünülebilir.
- Basit konuşma hafızası uzun süreli/kalıcı bağlam garantisi vermez; belirsiz mesajlarda açıklama isteme kuralı korunmalıdır.
- Güncellemeden sonra stok satırını **yeniden okuyarak doğrulamak**, başarılı yanıtı sadece doğrulanmış yazımdan sonra vermek daha sağlam olur.
- Telegram kullanıcı ID kısıtlamasına ek olarak işlem günlüğü, daha ayrıntılı hata yönetimi ve hız sınırları eklenebilir.
- Kalıcı ve güvenli dağıtım için geçici Quick Tunnel yerine erişim korumalı, yönetilen bir HTTPS altyapısı kullanılmalıdır.

## 26. Kısa proje özeti

**Tech İstanbul Chatbot ve Konuşma AI Geliştirme Bootcamp'in ikinci hafta ödevi kapsamında**, Telegram'da doğal Türkçe mesajlarla stok sorgulama, satış, iade ve stok güncelleme işlemleri yapılabilen yapay zekâ destekli mini ERP asistanı geliştirdik. Google Gemini kullanıcı isteğini yorumladı; JavaScript geçerlilik ve stok kontrollerini yaptı; n8n iş akışını yönetti; Google Sheets ürünleri ve başarılı hareketleri sakladı; Telegram sonucu kullanıcıya iletti. Ödevin sekiz mesajlık zorunlu akışını tamamlayarak **Klavye 9, Mouse 8, Monitör 6** stoklarına ve **dört başarılı hareket kaydına** ulaştık.

---

**Yararlanılan resmî kaynaklar:**

- n8n belgeleri: <https://docs.n8n.io/>
- n8n reverse proxy / webhook URL: <https://docs.n8n.io/hosting/configuration/configuration-examples/webhook-url/>
- n8n Google OAuth2 bağlantısı: <https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/>
- Telegram BotFather: <https://t.me/BotFather>
- Google AI Studio: <https://aistudio.google.com/apikey>

> Bu dosya tamamlanan çalışma sürecinin dokümantasyonudur. Tek başına çalıştırılabilir `workflow.json` dosyasının yerine geçmez.
