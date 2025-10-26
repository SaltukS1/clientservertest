# TCP Tabanlı İstemci-Sunucu Mesaj ve Dosya İletimi (Python)

Bu proje, aynı ağdaki birden fazla bilgisayarın TCP üzerinden bir sunucuya bağlanarak mesaj ve dosya (.txt, .jpg, .pdf vb.) göndermesini sağlar. Sunucu gelen mesaj ve dosyaları diğer istemcilere yayınlar (broadcast).

## Özellikler
- Aynı anda birden fazla istemci (threading)
- Metin mesajı gönderimi ve yayın
- Dosya gönderimi (ikili dosya desteği) ve yayın
- Sunucuda `received/`, istemcide `downloads/` klasörüne otomatik kaydetme

## Kurulum
- Python 3.8+ önerilir
- Ek paket gerektirmez (standart `socket`, `threading`, `os`)

## Çalıştırma
### Sunucu
```bash
python server.py 0.0.0.0 65432
```
- `0.0.0.0` ile tüm arayüzlerde dinler; portu dilediğiniz gibi değiştirebilirsiniz.
- Örnek: `python server.py 10.111.1.110 65432`

### İstemci
```bash
python client.py <sunucu_ip> <port>
```
- Örnek: `python client.py 10.111.1.110 65432`

İstemci çalıştığında menüden şu işlemler yapılabilir:
- `m`: Mesaj gönder
- `f`: Dosya gönder (dosya yolu sorulur)
- `q`: Çıkış

## Protokol
İletişim, basit ve sağlam bir çerçevelemeyle yapılır:
- Mesaj: `MSG|<metin>\n`
- Dosya: `FILE|<dosya_adi>|<bayt_sayisi>\n` ardından dosyanın baytları

Bu sayede ikili dosyalar güvenle iletilir ve ayrıştırma TCP parçalanmalarına karşı dayanıklıdır.

> Not: Raporunuzdaki `[DOSYA]dosya_adı|<dosya içeriği>` örneği, metin içeriklerinde çalışsa da ikili dosyalar için kararsızdır. Bu nedenle burada boyut bilgisini içeren `FILE|...|size` başlığı tercih edilmiştir. Gerekirse her iki formatı da destekleyecek şekilde genişletilebilir.

## Dizinler
- Sunucuda alınan dosyalar: `received/`
- İstemcide alınan dosyalar: `downloads/`
- Aynı ada sahip birden fazla dosya geldiğinde otomatik numaralandırılır.

## İpuçları
- Sunucu ve istemci aynı ağda olmalıdır; Windows Güvenlik Duvarı veya antivirüs engellemiyorsa portu açın.
- Sunucu IP ve port bilgilerini doğru girin; `ipconfig` ile IP adresinizi öğrenebilirsiniz.
- Büyük dosyalarda gönderim süresi ağ hızına bağlıdır.

## Test Senaryosu
1. Sunucuyu başlatın (ör: `python server.py 10.111.1.110 65432`).
2. İki istemciyi farklı makinelerde başlatın (ör: `python client.py 10.111.1.110 65432`).
3. İstemci A’dan bir mesaj gönderin; İstemci B’de görüntülenmelidir.
4. İstemci A’dan bir dosya gönderin; sunucunun `received/` ve İstemci B’nin `downloads/` klasöründe kaydedilmelidir.

## Geliştirme Önerileri
- İstemci kimliği (takma ad) eklenip mesajlara dahil edilebilir.
- Basit bir GUI eklenebilir.
- Şifreli (TLS) iletişim ve kimlik doğrulama eklenebilir..