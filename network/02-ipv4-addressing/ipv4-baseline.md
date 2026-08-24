# IPv4 Addressing Baseline

## Temel Yapı

Bir IPv4 yapılandırması üç temel bilgiden oluşur:

- IP adresi: Cihazın mantıksal adresi
- Prefix uzunluğu: Yerel ağ ile cihaz bölümünü ayırır
- Default gateway: Diğer ağlara giden paketlerin teslim edildiği router

## Güvenli Gözlem

| Alan | Gözlem |
|---|---|
| Aktif arayüz | Wi-Fi/Ethernet |
| IPv4 adresi | Maskelendi |
| Prefix uzunluğu | Gözlemlendi |
| Default gateway | Yapılandırılmış |
| Adres türü | Private/Public olarak sınıflandırıldı |

## Güvenlik Açısından Çıkarım

IP yapılandırması incelenerek cihazın hangi ağa bağlı olduğu,
hangi router üzerinden dış ağlara ulaştığı ve DHCP kaynaklı olası
adresleme sorunları anlaşılabilir.

Public raporlarda gerçek IP, gateway, DNS veya MAC adresleri
paylaşılmamalıdır.