# TCP/IP Baseline Observation

## Amaç

Bir HTTPS bağlantısını TCP/IP katmanları boyunca gözlemlemek ve
katmanlı ağ sorun giderme yaklaşımını uygulamak.

## TCP/IP Katmanları

| Katman | Görevi | Örnekler |
|---|---|---|
| Application | Uygulamalar arasındaki iletişim | DNS, HTTP, HTTPS |
| Transport | Servisler arasındaki teslimat | TCP, UDP, portlar |
| Internet | Adresleme ve yönlendirme | IPv4, IPv6 |
| Network Access | Yerel ağdaki veri aktarımı | Ethernet, Wi-Fi, MAC |

## Gözlemler

| Kontrol | Katman | Sonuç |
|---|---|---|
| `ping 127.0.0.1` | Internet/IP | Başarılı |
| `Get-NetIPConfiguration` | Internet/IP | Yapılandırılmış |
| `Resolve-DnsName example.com -Type A` | Application/DNS | Başarılı |
| `Resolve-DnsName does-not-exist.invalid` | Application/DNS | Beklenen hata alındı |
| `Test-NetConnection example.com -Port 443` | Transport/TCP | Başarılı |
| `curl.exe -I https://example.com` | Application/HTTPS | HTTP cevabı alındı |

## İletişim Akışı

1. DNS, `example.com` alan adını bir IP adresine çevirdi.
2. IP katmanı hedef cihazı belirledi.
3. TCP, hedef cihazdaki `443` portuna bağlantı kurdu.
4. HTTPS üzerinden HTTP isteği gönderildi.
5. Sunucu bir HTTP durum koduyla cevap verdi.

## IP ve Port Farkı

IP adresi, iletişimin hangi cihaza gönderileceğini belirler.

Port numarası, verinin hedef cihazdaki hangi uygulama veya servise
teslim edileceğini belirler.

Örneğin:

- Port 443: HTTPS
- Port 80: HTTP
- Port 22: SSH

## Katmanlı Sorun Giderme

DNS sorgusu başarılı fakat TCP 443 testi başarısızsa:

- Alan adı çözümleme çalışmaktadır.
- Sorun TCP bağlantısında veya hedef porta giden ağ yolunda olabilir.
- Firewall bağlantıyı engelliyor olabilir.
- Sunucudaki HTTPS servisi çalışmıyor olabilir.
- Hedef port dinlenmiyor olabilir.

## Güvenlik Açısından Çıkarım

Ağ sorunu incelenirken doğrudan uygulamanın hatalı olduğu
varsayılmamalıdır. Yerel bağlantı, IP yapılandırması, DNS, TCP portu
ve uygulama katmanı ayrı ayrı kontrol edilmelidir.

Public bir repoya gerçek IP adresi, MAC adresi, DNS sunucusu,
kullanıcı bilgisi, parola, token veya iş yeri sistem bilgileri
eklenmemelidir.