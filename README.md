# JARVIS ONE Eko

**Türkçe sesli komutlarla çalışan ücretsiz Windows asistanı** &nbsp; · &nbsp; Sürüm 2.1.1 &nbsp; · &nbsp; Windows 10 ve 11 x64

JARVIS ONE Eko ile bilgisayarına Türkçe komut verebilir, yerel yapay zekâyla sohbet edebilir ve sık kullandığın işlemleri tek bir pencereden yönetebilirsin. Uygulama, sohbet ve konuşma tanıma modellerini kendi bilgisayarında çalıştırır.

Örneğin “Jarvis, YouTube’da Mars belgeseli listele” de. Başlıkları karşılaştırdıktan sonra “Jarvis, ikinci videoyu aç” demen yeterli. Tarayıcı açıldığında JARVIS küçülür. İşin bittiğinde “Jarvis, geri gel” diyerek paneli tekrar öne getirebilirsin.

**[Windows sürümünü indir](https://github.com/Emrededikya/Jarvis-Lira-Atlas/releases/tag/v2.1.1)** · [Kurulum](#kurulum) · [Komutlar](#komutlar) · [Ses ve mikrofon](#mikrofon) · [Sorun giderme](#sorunlar) · [İletişim](#iletisim)

![Eko ana ekranında satış hesabı, Türkçe komut alanı ve sistem ölçümleri](eko-dashboard.png)

*Eko 2.1.1 ekran görüntüleri örnek verilerle alındı.*

## Jarvis, Lira ve Atlas

Panelin altındaki üç karakterden birine tıklayarak ses profilini ve robotun görünümünü değiştirebilirsin. Üç profil de aynı komutları kullanır.

| Karakter | Ses profili | Geçiş komutu |
| --- | --- | --- |
| **Jarvis** | Daha kalın ve derin | Jarvis, ana sese geç |
| **Lira** | Daha yumuşak, kadın sesine ayarlı | Jarvis, ikinci sese geç |
| **Atlas** | Belirgin elektronik efektli | Jarvis, Atlas sesine geç |

Lira veya Atlas seçiliyken de çağrı sözcüğü **Jarvis** olarak kalır. “Jarvis, sesini dinlet” diyerek seçtiğin profili deneyebilirsin. Duyduğun ses, bilgisayarında kurulu Türkçe seslere ve seçtiğin ses motoruna göre değişebilir.

## Kurulum

[Sürüm sayfasında](https://github.com/Emrededikya/Jarvis-Lira-Atlas/releases/tag/v2.1.1) **Assets** bölümünü aç. İlk kurulum için aşağıdaki iki dosyayı da aynı klasöre indir. GitHub’ın oluşturduğu `Source code` arşivleri uygulamayı içermez.

| Dosya | Boyut | İçerik |
| --- | ---: | --- |
| [Jarvis-One-Eko-2.1.1.exe](https://github.com/Emrededikya/Jarvis-Lira-Atlas/releases/download/v2.1.1/Jarvis-One-Eko-2.1.1.exe) | 592 MB | Uygulama, Türkçe konuşma tanıma ve çalışma ortamı |
| [qwen35-2b.gguf](https://github.com/Emrededikya/Jarvis-Lira-Atlas/releases/download/v2.1.1/qwen35-2b.gguf) | 2,01 GB | Bilgisayarda çalışan sohbet modeli |

1. İki indirmenin de tamamlanmasını bekle. Model dosyasının adı tam olarak `qwen35-2b.gguf` olmalı. Windows aynı dosyayı ikinci kez indirince adına `(1)` ekleyebiliyor.
2. `Jarvis-One-Eko-2.1.1.exe` dosyasına çift tıkla. İlk açılışta uygulama dosyaları hazırlanır ve model kontrol edilir. GGUF dosyasını ayrıca açman gerekmez.
3. Panel açıldığında komut satırına **Saat kaç?** yaz. Ardından **7 çarpı 8 kaç eder?** diye sorarak yerel modeli dene.
4. Sesle kullanmak istersen mikrofon menüsünü aç. İlk denemede aşağıdaki adımları izle.

İndirme ve ilk kurulum için toplam **6 GB boş alan** ayırmanı öneririm. 8 GB veya daha fazla RAM ve güncel Microsoft Edge önerilir. Chrome da desteklenir. Harici ekran kartına, ayrı bir Python veya Ollama kurulumuna, üyeliğe ya da API anahtarına ihtiyaç duymazsın. İndirdiğin iki dosyayı saklarsan eksik bileşenler yeniden hazırlanabilir.

> **Dosya kontrolü** &nbsp; Bu sürümün Windows kod imzası yok. Dosya bütünlüğünü kontrol etmek için indirdiğin klasörde PowerShell aç ve aşağıdaki komutu çalıştır. İki çıktıyı [SHA256SUMS.txt](SHA256SUMS.txt) ile karşılaştır. Değerlerden biri farklıysa dosyayı çalıştırma.

```powershell
Get-FileHash -Algorithm SHA256 -Path .\Jarvis-One-Eko-2.1.1.exe, .\qwen35-2b.gguf | Format-List Path,Hash
```

<a id="mikrofon"></a>

## Mikrofonu ilk kez ayarlarken

Mikrofon simgesinin yanındaki menüden konuştuğun aygıtı seç. Birkaç kelime söyle ve seviye göstergesinin hareket ettiğini kontrol et. Bir kulaklıkla harici mikrofon aynı anda takılıysa bu adım özellikle işe yarar.

Yerel Türkçe dinlemeyi aç. Motor hazır olduğunda **“Jarvis, Not Defteri’ni aç”** de. Eko her çağrıda bir komut alır. Bir sonraki işlem için tekrar “Jarvis” diye seslen. Yazıyla komut verirken doğrudan istediğini yazabilirsin.

<a id="komutlar"></a>

## Komutlar

| Yapmak istediğin | Söyleyebileceğin komut |
| --- | --- |
| Windows uygulamasını açmak | Jarvis, hesap makinesini aç |
| İndirilen bir PDF’yi bulmak | Jarvis, indirilenlerde teklif.pdf dosyasını aç |
| Varsayılan tarayıcıda aramak | Jarvis, YouTube’da Mars belgeseli ara |
| Uygulamada sonuçları karşılaştırmak | Jarvis, YouTube’da Mars belgeseli listele |
| Uygun bir videoya gitmek | Jarvis, YouTube’da Mars belgeseli oynat |
| Sonuçlar arasında geçmek | Jarvis, sonraki video |
| Paneli geri çağırmak | Jarvis, geri gel |
| Bir sayaç kurmak | Jarvis, 7 dakika çay sayacı başlat |
| Başka bir şehirdeki saati öğrenmek | Jarvis, Londra’da saat kaç |
| İşlemci ve belleği kontrol etmek | Jarvis, sistem durumu |
| Kaydedilen kısayollara bakmak | Jarvis, hafıza |

**Bir dosya açarken** klasör ve dosya adını birlikte söyle. JARVIS, Masaüstü, Belgeler, İndirilenler, Resimler ve Videolar klasörlerinin ilk düzeyinde arama yapar. Birden fazla eşleşme varsa sonuçlardan seçim yapabilirsin. Bu özellik bilgisayardaki panelden çalışır.

**Bir video açarken** “ara” tarayıcıdaki arama sayfasına gider. “Listele” sonuçları panelde gösterir. “Oynat” başlığa uygun bir video bulabilirse izleme sayfasını açar. Sonuçlar doğrulanamazsa arama sayfasında kalabilir. Videonun otomatik başlayıp başlamaması siteye ve tarayıcı ayarlarına bağlıdır.

<details>
<summary>Numaralı video sonuçlarını gör</summary>

![Eko panelinde başlık, kanal ve süreyle sıralanan üç örnek sonuç](eko-select.png)

</details>

### Satış hesabına bir örnek

Bir ürünü 320 TL’ye alıp 500 TL’ye satıyorsun. Müşteri 12 adet istiyor. Yüzde 10 indirim yaptığında ve satış üzerinden yüzde 5 komisyon ödediğinde elinde ne kalır?

Komut kutusuna **Maliyet 320 satış 500 adet 12 indirim 10 komisyon 5** yaz.

| Hesap | Tutar |
| --- | ---: |
| İndirimli satış | 5.400 TL |
| Toplam ürün maliyeti | 3.840 TL |
| Komisyon | 270 TL |
| **Kalan tutar** | **1.290 TL** |

Bu örnekte kargo, vergi ve diğer giderler hesaba katılmadı.

## Eko sürümünün kapsamı

Eko ücretsizdir ve süre sınırı yoktur. Yerel sohbet, Türkçe sesli komutlar, hafıza, satış hesabı, dünya saati, bilgisayar ölçümleri ve telefon eşleştirme bu sürümde yer alır. Aynı anda bir sayaç çalıştırabilir ve komut başına bir pilot adımı uygulayabilirsin.

Kesintisiz eller serbest konuşma, birden çok adımı tek komutta yürütme, belge ve görsel analizi Eko’da kapalıdır. Normal ve Pro seçenekleri panelde karşılaştırma amacıyla görünebilir. Bu dağıtım yalnızca Eko olarak çalışır.

<details>
<summary>Eko, Normal ve Pro karşılaştırmasını gör</summary>

![Uygulamadaki sürüm karşılaştırması](eko-plans.png)

</details>

## Telefonla kullanma

Windows uygulamasını açık bırak. Android telefonunu veya iPhone’unu bilgisayarla aynı güvenilir ağa bağla. Bilgisayardaki telefon simgesinden cihaz adı, erişim süresi ve izin düzeyi seç. Panelin gösterdiği eşleştirme adımlarını izle.

Sadece ölçümlere bakmak için **Yalnız izle** yeterli. Komutları bilgisayar yürütür. Telefonda mikrofon kullanırken tarayıcı sayfasını ön planda tut. Telefonun ekranı kilitlendiğinde dinleme kesilebilir. Bağlantı kodunu başkalarıyla paylaşma.

## Gizlilik ve internet kullanımı

- Yerel modelle sohbet ve yerel Türkçe konuşma tanıma bilgisayarda çalışır. İnternet kesildiğinde bu işlevleri kullanmaya devam edebilirsin.
- Hava durumu için seçilen konumun koordinatları hava durumu hizmetine iletilir. Web aramalarında yazdığın veya söylediğin sorgu ilgili siteye gider.
- Çevrimiçi bir ses seçersen okunacak metin ilgili ses hizmetine iletilebilir. İsteğe bağlı ücretli servislerin kendi kullanım koşulları geçerlidir.
- Telefonla verdiğin sesli komutların kısa ses parçaları eşleştirdiğin bilgisayara gider. Kullanmadığın bağlantıları kapat.
- Hafızaya kaydettiğin bilgileri **Hafıza** bölümünden inceleyebilir ve silebilirsin. Parola, kart bilgisi ve doğrulama kodlarını kaydetme.

<a id="sorunlar"></a>

## Sorun giderme

<details>
<summary>Model dosyası bulunamadı uyarısı alıyorum</summary>

Dosya Gezgini’nde dosya uzantılarını görünür yap. EXE ile GGUF dosyalarının aynı klasörde olduğunu kontrol et. Modelin tam boyutu 2.012.012.448 bayttır. Kısmi indirmelerde dosya adının sonunda tarayıcının geçici uzantısı kalabilir.

</details>

<details>
<summary>Mikrofon seçili ama Jarvis sesimi duymuyor</summary>

Windows ayarlarında mikrofon erişimini ve masaüstü uygulamalarının mikrofon iznini kontrol et. Uygulamadaki **Mikrofonu test et** seçeneğini kullan. Seviye hareket etmiyorsa diğer ses girişini dene. Hareket ediyorsa Türkçe dinleme motorunun hazır olmasını bekle ve “Jarvis, saat kaç?” diye tek cümlede söyle.

</details>

<details>
<summary>İlk yanıt geç geliyor veya panel açılmıyor</summary>

İlk çalıştırmada model hazırlanırken diskin ve işlemcinin yükü artabilir. Boş disk alanına bak, Edge veya Chrome’un kurulu olduğunu doğrula ve açık bir JARVIS penceresi varsa kapatıp tekrar dene. Büyük dosyaları yeniden indirmeden önce sağlama değerlerini karşılaştır.

</details>

<details>
<summary>Sesli yanıt alamıyorum ama yazı geliyor</summary>

Panelde ses çıkışının açık olduğuna bak. Windows’un varsayılan çıkış aygıtını kontrol et. Yerel sesli okuma için bilgisayarında bir Türkçe Windows sesi bulunması gerekebilir.

</details>

## [Sürüm 2.1.1](SURUM-NOTLARI.md)

Tarayıcıya geçerken tam ekran panelin küçülmesi, sesle geri çağırma ve numaralı video seçimi bu sürümde yer alır. Süresi dolmuş aramanın yeniden tetiklenmesi ve geç gelen yanıtın sonradan tarayıcı açması da düzeltildi.

Bu depo Windows dağıtımı ve kullanım belgeleri içindir. Uygulamanın kullandığı üçüncü taraf bileşenlerin bildirimlerine [buradan](BILESENLER.txt) ulaşabilirsin. Ayrıntılı lisans dosyaları kurulumun `Motor` ve `Runtime` klasörlerinde yer alır.

<a id="iletisim"></a>

## İletişim

<emre.ekinci37@hotmail.com>

Bir sorun bildirirken Windows sürümünü, Eko sürümünü, verdiğin komutu ve ne olduğunu yaz. Örneğin “Windows 11, Eko 2.1.1. ‘Jarvis, saat kaç?’ dediğimde seviye çubuğu hareket ediyor ama ekranda metin belirmiyor.” Bir ekran görüntüsü eklersen kişisel bilgileri ve eşleştirme kodlarını gizle.
