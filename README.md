# Cisco Port Security & Layer 2 Defense Lab

## Proje Özeti ve Teorik Altyapı

Bu proje, Cisco Packet Tracer ortamında bir yerel alan ağındaki (LAN) fiziksel port güvenliğini sağlamak amacıyla gerçekleştirilmiştir.

### Port Güvenliği (Port Security) Nedir?
En temel tabiriyle Port Security, bir switch'in fiziksel portuna (arayüzüne) **hangi cihazların (MAC adreslerinin)** ve **kaç adet cihazın** bağlanabileceğini belirlediğimiz bir Layer 2 (Veri Bağı Katmanı) güvenlik önlemidir. İzinsiz bir cihaz ağa bağlandığında anahtar cihaz (switch) duruma anında müdahale eder.

### Kurumsal Ağlarda Neden Kullanılır?
1. **İzinsiz Cihazların (Rogue Devices) Engellenmesi:** Çalışanların şirket ağına kişisel veya potansiyel olarak zararlı (virüslü) cihazlarını bağlamasını engeller.
2. **Mini-Switch / Hub Kullanımının Önüne Geçilmesi:** Kullanıcıların ağ bağlantılarını çoğaltmak için dışarıdan getirdikleri cihazlar ağda döngülere (loop) sebep olabilir. Port başına cihaz limiti konularak bu durum önlenir.
3. **MAC Flooding Saldırılarını Durdurma:** Saldırganların switch'in MAC adres tablosunu (CAM Table) doldurup onu aptal bir hub gibi davranmaya zorlamasını engeller.
4. **Anomali Tespiti ve Loglama:** İhlal anında üretilen Syslog mesajları, siber güvenlik operasyon merkezlerinde (SOC) toplanarak ağdaki tehditlerin anında tespit edilmesini sağlar.

### İhlal (Violation) Modları
* **Shutdown (Bu projede kullanılmıştır):** En güvenli ve varsayılan moddur. İhlal anında switch portu tamamen kapatır (`err-disabled` durumuna düşer) ve log atar.
* **Restrict:** Port açık kalır ancak yetkisiz cihazın veri paketleri çöpe atılır (drop). Yetkili cihaz portu kullanmaya devam edebilir. İhlal sayacını artırır ve log atar.
* **Protect:** Restrict ile aynı çalışır ancak **log atmaz** ve sayacı artırmaz. Güvenlik olaylarını izlemeyi zorlaştırdığı için kurumsalda pek tercih edilmez.

---

## Ağ Topolojisi

* **Switch:** 1 adet Cisco Catalyst 2960.
* **Yetkili Cihazlar:** Kurumsal ağ masalarındaki yasal 4 adet bilgisayar (PC0, PC1, PC2, PC3).
* **Saldırgan/Yabancı Cihaz:** Ağa izinsiz dahil olmaya çalışan 1 adet Laptop (Laptop0).

![Topology](./topology.png)

---

## Yapılandırma (Configuration) Adımları

Kurumsal switch üzerinde tüm erişim portlarını (Fa0/1-24) kapsayacak şekilde Sticky MAC (ilk görülen MAC adresini dinamik öğrenip kalıcı kaydetme) ve Shutdown ihlal modu yapılandırılmıştır:

```ios
Switch> enable
Switch# configure terminal
Switch(config)# interface range fastEthernet 0/1-24
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport port-security
Switch(config-if-range)# switchport port-security maximum 1
Switch(config-if-range)# switchport port-security mac-address sticky
Switch(config-if-range)# switchport port-security violation shutdown
Switch(config-if-range)# end
Switch# write memory
```

---

## Doğrulama ve İhlal Testi (Verification & Testing)

### 1. Güvenli Adreslerin Öğrenilmesi
Yetkili cihazlardan veri iletimi sağlandıktan sonra, Switch'in MAC adres tablosunda bu adreslerin `STATIC` (Sticky sayesinde) olarak hafızaya kazındığı doğrulanmıştır:

```text
Switch# show mac-address-table
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0001.6416.3a7a    STATIC      Fa0/1
   1    000b.be58.dca2    STATIC      Fa0/2
```

### 2. İhlal Senaryosu ve Güvenlik Logları
Fa0/1 portundaki yetkili cihaz çıkarılıp yerine yabancı Laptop takıldığında, Switch'in tespit mekanizması devreye girmiş ve portu kilitleyerek aşağıdaki SOC loglarını üretmiştir:

```text
%PM-4-ERR_DISABLE: psecure-violation error detected on Fa0/1, putting Fa0/1 in err-disable state.
%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address 0001.6313.2A8C on port FastEthernet0/1.
```

### 3. İhlal Sonrası Port Durumu Sorgulama
Olaydan sonra portun durumu incelendiğinde `Secure-shutdown` moduna geçtiği ve 1 adet güvenlik ihlali (`Security Violation Count: 1`) kaydedildiği net bir şekilde gözlemlenmiştir:

```text
Switch# show port-security interface fastEthernet 0/1
Port Security              : Enabled
Port Status                : Secure-shutdown
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : 0001.6313.2A8C:1
Security Violation Count   : 1
```

---

## Kurtarma ve Resetleme (Recovery) Adımları

İhlale sebep olan yabancı cihaz sökülse bile kapatılan port kendi kendine açılmaz. Sistemin tekrar işlevsel hale gelmesi için bir ağ yöneticisinin portu manuel olarak kapatıp (`shutdown`) yeniden açması (`no shutdown`) gerekir:

```ios
Switch# configure terminal
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# shutdown
%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to administratively down

Switch(config-if)# no shutdown
%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to up
```
