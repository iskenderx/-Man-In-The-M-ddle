# 🛡️ Network Security & Man-in-the-Middle (MitM) Lab

Bu depo, siber güvenlik ve penetrasyon testleri eğitimim kapsamında **izole sanal makine (VM) ortamında** gerçekleştirdiğim ağ güvenliği ve Ortadaki Adam (MitM) saldırı simülasyonlarını, ağ trafiği analizlerini ve savunma yöntemlerini içermektedir.

> ⚠️ **Yasal Uyarı:** Bu projedeki tüm testler ve uygulamalar yalnızca eğitim amacıyla, tamamen kendi kontrolümdeki izole sanal ağ ortamında gerçekleştirilmiştir.

## 🖥️ Lab Mimarisi
* **Saldırgan Makine:** Kali Linux (`DRAGON`)
* **Hedef Sistem(ler):** Windows / Linux Sanal Makineler
* **Ağ Yapılandırması:** İzole NAT Network / Host-Only Adapter
* **Kullanılan Araçlar:** Wireshark, Ettercap, Bettercap, Arpspoof, Nmap

## 🧪 Uygulanan Senaryolar ve Analizler
1. **Ağ Trafiği İzleme ve Paket Analizi:** Wireshark ve *Promiscuous Mode* kullanarak ağ üzerindeki paketlerin yakalanması ve filtreleme teknikleri.
2. **ARP Poisoning (ARP Zehirlenmesi):** IP Forwarding yapılandırması ile ağ geçidi ve hedef cihaz arasındaki trafiğe dahil olma.
3. **HTTP Packet Sniffing & SSL Strip:** Şifrelenmemiş ve zayıf yapılandırılmış trafik üzerindeki veri akışının analizi ve HSTS mekanizmasının incelenmesi.
4. **DNS & DHCP Spoofing:** Sahte DNS yanıtları ve Rogue DHCP sunucu senaryoları ile ağ yönlendirme zafiyetlerinin testi.

## 🛡️ Tespit ve Korunma Yöntemleri (Blue Team Perspektifi)
* **Dynamic ARP Inspection (DAI):** Switch seviyesinde sahte ARP paketlerinin engellenmesi.
* **HTTPS & HSTS Zorunluluğu:** Veri iletiminin uçtan uca şifrelenmesi.
* **DHCP Snooping:** Yetkisiz DHCP sunucularının ağa dahil olmasının önlenmesi.
* **Ağ İzleme:** Anormal ARP trafiği ve MAC adresi çakışmalarının IDS/IPS sistemleriyle tespiti.

## 📸 Uygulama Ekran Görüntüleri
<img width="537" height="190" alt="Ekran görüntüsü 2026-12-06 013854" src="https://github.com/user-attachments/assets/2a7c326e-0e45-4237-b01e-1d3ce4200d10" />
<img width="1912" height="1033" alt="Ekran görüntüsü 2026-12-06 014244" src="https://github.com/user-attachments/assets/98eb889a-9290-4799-99a4-e1993f45bc13" />
<img width="1919" height="1036" alt="Ekran görüntüsü 2026-12-06 014306" src="https://github.com/user-attachments/assets/bbb6f966-cf0c-44f3-bfa3-755c67474ca2" />
<img width="1919" height="1034" alt="Ekran görüntüsü 2026-12-06 014445" src="https://github.com/user-attachments/assets/239f7c7e-dc47-45ec-9096-0c289400a77c" />

