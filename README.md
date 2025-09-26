# [EN]🌐 DorukNet Internship Projects - Network and Network Security
---
This repository contains the projects and practical scenarios I conducted in the fields of **Network** and **Network Security** during my internship at **DorukNet**, held between **August 18 and September 12, 2025**.

Throughout the internship, I reinforced my theoretical background with practical scenarios and had the opportunity to closely experience network security solutions, especially at the **ISP (Internet Service Provider) level**.

### 🌟 Areas of Focus

My work is primarily organized under the following three main topics:

#### 📁 1. Core Networking Configurations and Addressing

This section focuses on the fundamental technologies that form the backbone of modern network designs.

| Topic | Description | Files |
| :--- | :--- | :--- |
| **VLAN, Access and Trunk** | The concept of **VLAN (Virtual Local Area Network)** for network segmentation, and the working principles and configurations of **Access** and **Trunk** ports. | `VLAN,Access-Trunk, NAT, Casting (ENG).pdf`, `VLAN.pkt` (Packet Tracer) |
| **NAT and Casting** | Implementation of **NAT (Network Address Translation)** technology (Static/Dynamic), concepts of Public/Private IP, and types of **Broadcast/Multicast**. | `VLAN,Access-Trunk, NAT, Casting (ENG).pdf` |

#### 📁 2. Link Aggregation and High Availability

Technologies used to increase network bandwidth, provide load balancing, and maximize redundancy.

| Topic | Description | Files |
| :--- | :--- | :--- |
| **LACP, LAG, Port Channel** | The core logic, modes, and implementation of **LACP (Link Aggregation Control Protocol)**, **LAG (Link Aggregation Group)**, and **Port Channel** in **Core-Distribution Switch** connections. | `LACP-LAG Port Channel (ENG).pdf`, `LACP, LAG , Port Channel.pkt` (Packet Tracer) |
| **Subnet Conflict Analysis** | Detailed insights on a critical **subnet conflict** error encountered during the practical application and its impact on routing/ARP mechanisms. | `LACP-LAG-Port Channel.pdf` (The big mistake and my conclusion section - *referring to the file that has the content*) |

#### 📁 3. DDoS Attack Detection and Mitigation

The most advanced security solutions and strategies used against cyber threats in an ISP infrastructure.

| Topic | Description | Files |
| :--- | :--- | :--- |
| **FastNetMon and Stormwall** | Real-time traffic analysis and attack detection with **FastNetMon**, followed by the examination of mechanisms for redirecting traffic to the **Stormwall** scrubbing center. Attack types like **UDP/TCP/ICMP Flood**. | `DDoS Attacks Detection and Mitigation - Fastnetmon, Stormwall (ENG).pdf` |
| **RTBH and BGP Redirection** | Mitigation strategy: **RTBH (Remotely Triggered Black Hole)** filtering (Destination-Based and Source-Based) and BGP redirection mechanisms. | `DDoS Attacks Detection and Mitigation - Fastnetmon, Stormwall (ENG).pdf` |
| **System Diagrams** | Network schematics illustrating the integration flow of FastNetMon with the Edge Router and goBGP, along with the general network topology. | `Network_Diagram_Edge_Router_StormWall_Fastnetmon.jpg`, `Fastnetmon-Edge Router- ISP goBGP Entegration Flow [ENG].png` |

<img width="1364" height="770" alt="image" src="https://github.com/user-attachments/assets/7abfea94-2a3f-4ad1-953e-b0887898336f" />

<img width="3097" height="1680" alt="image" src="https://github.com/user-attachments/assets/9695f51b-cdd1-4b4a-a413-ae94eab07a4b" />

---

### 🚀 Internship Takeaways

This internship not only developed my skills in using simulation tools but also provided me with the opportunity to practice in scenarios a live ISP environment and learn the methods for securing high-traffic networks.

### 👤 Author

* **Alperen Gültekin** - Intern Student
* **Internship Dates:** 18.08.2025 – 12.09.2025
* **LinkedIn** [https://www.linkedin.com/in/alperen-g%C3%BCltekin-4aa514205/]


# [TR] 🌐 DorukNet Staj Projeleri - Ağ ve Ağ Güvenliği
---
Bu depo, **18 Ağustos - 12 Eylül 2025** tarihleri arasında **DorukNet**'te gerçekleştirdiğim staj süresince **Network** ve **Ağ Güvenliği** alanlarında yaptığım çalışmaları ve uygulamalı senaryoları içermektedir.

Staj süresince hem teorik altyapımı uygulamalı senaryolarla pekiştirdim hem de özellikle **ISP (İnternet Servis Sağlayıcı) seviyesindeki** ağ güvenliği çözümlerini yakından deneyimleme fırsatı buldum.

### 🌟 Çalışma Alanları

Çalışmalarım temel olarak aşağıdaki üç ana başlık altında toplanmıştır:

#### 📁 1. Temel Ağ Yapılandırmaları ve Adresleme

Bu kısım, modern ağ tasarımlarının omurgasını oluşturan temel teknolojiler üzerine odaklanmaktadır.

| Konu | Açıklama | Dosyalar |
| :--- | :--- | :--- |
| **VLAN, Access ve Trunk** | Ağ segmentasyonu için **VLAN (Virtual Local Area Network)** kavramı ve **Access** ile **Trunk** portlarının çalışma prensipleri ve yapılandırmaları. | `VLAN,Access-Trunk, NAT, Casting.pdf`, `VLAN.pkt` (Packet Tracer) |
| **NAT ve Casting** | **NAT (Network Address Translation)** teknolojisinin (Statik/Dinamik) uygulanması, Public/Private IP kavramları ve **Broadcast/Multicast** türleri. | `VLAN,Access-Trunk, NAT, Casting.pdf` |

#### 📁 2. Link Birleştirme ve Yüksek Erişilebilirlik

Ağdaki bant genişliğini artırmak, yük dengelemesi sağlamak ve yedekliliği maksimize etmek için kullanılan teknolojiler.

| Konu | Açıklama | Dosyalar |
| :--- | :--- | :--- |
| **LACP, LAG, Port Channel** | **LACP (Link Aggregation Control Protocol)**, **LAG (Link Aggregation Group)** ve **Port Channel**'ın temel mantığı, modları ve **Core-Distribution Switch** bağlantılarında uygulamaları. | `LACP-LAG-Port Channel.pdf`, `LACP, LAG , Port Channel.pkt` (Packet Tracer) |
| **Alt Ağ Çakışması Analizi** | Uygulama sırasında karşılaşılan kritik bir **alt ağ (subnet)** çakışması hatası ve bunun yönlendirme/ARP mekanizmalarına etkileri üzerine detaylı çıkarımlar. | `LACP-LAG-Port Channel.pdf` (Hata ve Çıkarımım bölümü) |

#### 📁 3. DDoS Saldırıları Tespiti ve Önlenmesi

ISP altyapısında siber tehditlere karşı kullanılan en gelişmiş güvenlik çözümleri ve stratejileri.

| Konu | Açıklama | Dosyalar |
| :--- | :--- | :--- |
| **FastNetMon ve Stormwall** | **FastNetMon** ile anlık trafik analizi ve saldırı tespiti, ardından trafiği **Stormwall** scrubbing merkezine yönlendirme mekanizmalarının incelenmesi. **UDP/TCP/ICMP Flood** gibi saldırı türleri. | `DDoS Attacks Detection and Mitigation - Fastnetmon, Stormwall.pdf` |
| **RTBH ve BGP Yönlendirme** | Saldırı hafifletme stratejisi olarak **RTBH (Remotely Triggered Black Hole)** filtering (Destination-Based ve Source-Based) ve BGP ile yönlendirme (Redirection) mekanizmaları. | `DDoS Attacks Detection and Mitigation - Fastnetmon, Stormwall.pdf` |
| **Sistem Diyagramları** | FastNetMon'un Edge Router ve goBGP ile entegrasyon akışını ve genel ağ topolojisini gösteren şemalar. | `Network_Diagram_Edge_Router_StormWall_Fastnetmon.jpg`, `Fastnetmon-Edge Router- ISP goBGP Entegration Flow.png` |

<img width="1364" height="770" alt="image" src="https://github.com/user-attachments/assets/7abfea94-2a3f-4ad1-953e-b0887898336f" />

<img width="3097" height="1680" alt="image" src="https://github.com/user-attachments/assets/626f3cc5-8dc4-48b6-8486-e5f3c27ebf7c" />

---

### 🚀 Staj Kazanımları

Bu staj süreci, bana sadece simülasyon araçlarını kullanma yeteneği kazandırmakla kalmadı, aynı zamanda canlı ISP ortamında pratik yapma ve yüksek trafikli ağların güvenliğini sağlama yöntemlerini öğrenme imkanı sundu.

### 👤 Yazar

* **Alperen Gültekin** - Stajyer Öğrenci
* **Staj Tarihleri:** 18.08.2025 – 12.09.2025

* **LinkedIn** [https://www.linkedin.com/in/alperen-g%C3%BCltekin-4aa514205/]

