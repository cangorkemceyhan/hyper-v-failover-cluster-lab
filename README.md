# Hyper-V Failover Cluster Lab

Windows Server 2022 üzerinde, VMware Workstation içinde kurulmuş **iki node'lu Hyper-V Failover Cluster** laboratuvarı. Ortak depolama, DC üzerindeki **iSCSI Target Server** ile sağlanır. Quorum için **Disk Witness**, sanal makine depolaması için **Cluster Shared Volume (CSV)** kullanılır.

## İçindekiler

1. [Mimari](#mimari)
2. [Kullanılan teknolojiler](#kullanılan-teknolojiler)
3. [Lab topolojisi](#lab-topolojisi)
4. [Ağ planı](#ağ-planı)
5. [Uygulama adımları](#uygulama-adımları)
6. [Karşılaşılan sorunlar ve çözümler](#karşılaşılan-sorunlar-ve-çözümler)
7. [Sınırlamalar ve gelecek çalışmalar](#sınırlamalar-ve-gelecek-çalışmalar)
8. [Öğrendiklerim](#öğrendiklerim)

## Mimari

```mermaid
flowchart TB
  subgraph HOST["Windows 11 Host - VMware Workstation"]
    DC["DC<br/>Windows Server 2022<br/>192.168.20.100<br/>AD DS - canceyhan.com<br/>iSCSI Target Server"]
    STG[("DC E: diski<br/>Quorum 1 GB - Disk Witness<br/>ClusterVolume 200 GB - CSV")]
    subgraph CL["FOCLUSTER - Failover Cluster"]
      H1["HYPER1<br/>Hyper-V Node 1<br/>MAN 192.168.20.102"]
      H2["HYPER2<br/>Hyper-V Node 2<br/>MAN 192.168.20.104"]
    end
    VM["Test VM<br/>CSV uzerinde"]
  end
  DC --- STG
  STG ---|"iSCSI"| H1
  STG ---|"iSCSI"| H2
  H1 <-->|"MAN 192.168.20.0/24"| H2
  H1 <-->|"SAN 192.168.21.0/24"| H2
  H1 <-->|"HB 1.1.1.0/24"| H2
  H1 --- VM
```

## Kullanılan teknolojiler

- VMware Workstation (Windows 11 ana bilgisayar)
- Windows Server 2022
- Active Directory Domain Services (`canceyhan.com`)
- iSCSI Target Server ve iSCSI Initiator
- Hyper-V
- Failover Clustering (Disk Witness, Cluster Shared Volume)
- PowerShell

## Lab topolojisi

| VM | Rol | IP (yönetim ağı) |
|---|---|---|
| DC | Domain Controller, iSCSI Target Server | 192.168.20.100 |
| HYPER1 | Hyper-V node 1, küme üyesi | 192.168.20.102 |
| HYPER2 | Hyper-V node 2, küme üyesi | 192.168.20.104 |

- Küme adı: `FOCLUSTER`
- Depolama (DC üzerinde, `E:\iSCSIVirtualDisks`):
  - `Quorum.vhdx` (1 GB): Disk Witness in Quorum
  - `ClusterVolume.vhdx` (200 GB): Cluster Shared Volume
- iSCSI hedefleri: `quorum` ve `clustervolume` (erişim izni: HYPER1 ve HYPER2)

## Ağ planı

Her node'da ayrı ağ kartları kullanıldı:

| Ağ | Alt ağ | Cluster kullanımı | Amaç |
|---|---|---|---|
| MAN | 192.168.20.0/24 | Cluster and Client | Yönetim, domain ve istemci erişimi |
| SAN | 192.168.21.0/24 | Kapalı (None) | Depolama için ayrılmış ağ |
| HB | 1.1.1.0/24 | Cluster Only | Node'lar arası heartbeat |

HYPER1'de ayrıca internet erişimi için VMware NAT kartı bulunur. Heartbeat ağı lab içinde izole olduğu için çalışır, ancak `1.1.1.0/24` genel (public) bir aralıktır. Gerçek bir ortamda `10.x.x.x` gibi özel bir aralık seçilmelidir.

Ağları ayırmanın nedeni: depolama trafiği yönetimi yavaşlatmasın, heartbeat paketleri yoğun trafikte kaybolup gereksiz failover'a yol açmasın ve küme ile depolama trafiği istemci ağından izole olsun.

## Uygulama adımları

### 1. Ağ yapılandırması (HYPER1)

Her node'da Management, Cluster, HeartBeat ve VMware NAT kartları ve Hyper-V sanal anahtarı (`vEthernet (EXT)`) oluşturuldu.

![Network Connections](screenshots/01-network-connections.png)

### 2. iSCSI Target Server (DC)

DC üzerinde iki sanal iSCSI diski (`Quorum.vhdx`, `ClusterVolume.vhdx`) oluşturuldu ve ayrı hedeflere (`quorum`, `clustervolume`) bağlandı. Hedeflere sadece HYPER1 ve HYPER2'nin IP'leri erişebilir.

![iSCSI Virtual Disks](screenshots/02-iscsi-virtual-disks.png)

### 3. iSCSI Initiator (HYPER1 ve HYPER2)

Node'lar iSCSI hedeflerine bağlandı. Her iki hedef de **Connected** durumda.

![iSCSI Initiator](screenshots/03-iscsi-initiator.png)

### 4. Disk hazırlığı

Bağlanan diskler Disk Management'ta göründü. `ClusterVolume` dosya sistemi **CSVFS** olarak görünür, bu diskin CSV olarak kullanıldığını gösterir.

![Disk Management](screenshots/04-disk-management.png)

### 5. Failover Cluster ve depolama

İki node ile `FOCLUSTER` oluşturuldu. 1 GB'lık disk **Disk Witness in Quorum**, 200 GB'lık disk **Cluster Shared Volume** olarak atandı. CSV sayesinde diske her iki node da aynı anda erişebilir (`C:\ClusterStorage\Volume1`).

![Cluster Disks](screenshots/05-cluster-disks.png)

### 6. Küme ağları

Failover Cluster Manager, üç ağı (MAN, SAN, HB) ayrı ayrı tanıdı ve rollerini yukarıdaki plana göre atadı.

![Cluster Networks](screenshots/06-cluster-networks.png)

### 7. Sanal makine rolü

Hyper-V'de bir test sanal makinesi oluşturuldu, diski CSV üzerine yerleştirildi ve küme rolü olarak eklendi.

## Karşılaşılan sorunlar ve çözümler

Aşağıdakiler laboratuvar sırasında gerçekten yaşadığım sorunlardır.

### 1. VMware: "Virtualized Intel VT-x/EPT is not supported on this platform"

- **Belirti:** Hyper-V rolü kurulacak VM açılırken uyarı çıktı, VM açılmadı.
- **Neden:** Windows 11'in Sanallaştırma Tabanlı Güvenliği (VBS) hipervizörü kendi üzerine almıştı. `systeminfo` çıktısında "A hypervisor has been detected" yazıyordu.
- **Çözüm:**
  1. Çekirdek yalıtımı > Bellek bütünlüğünü kapattım
  2. `bcdedit /set hypervisorlaunchtype off`
  3. `reg add "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard" /v EnableVirtualizationBasedSecurity /t REG_DWORD /d 0 /f`
  4. Yeniden başlatma sonrası `systeminfo`: "Virtualization-based security: Not enabled" ve "VM Monitor Mode Extensions: Yes"
  5. VM ayarlarında "Virtualize Intel VT-x/EPT" kutusunu işaretledim

### 2. iSCSI diskleri yeniden başlatma sonrası listeden kayboldu

- **Belirti:** Server Manager'da "There are no iSCSI virtual disks". Import denemesi "A virtual disk with that file path already exists" hatası verdi.
- **Teşhis:** `Get-IscsiVirtualDisk` çıktısında diskler kayıtlıydı ama **Status: Error**. Hedefler ve LUN eşleşmeleri sağlamdı. Sebep, açılışta iSCSI Target servisinin `E:` sürücüsü hazır olmadan dosyaları açmaya çalışmasıydı.
- **Çözüm:**
  ```powershell
  Restart-Service WinTarget
  Get-IscsiVirtualDisk | Select Path, Status
  ```
  Durum Error → NotConnected → Connected oldu, node'lar yeniden bağlandı.
- **Önlem:** Açılış sırası: önce DC, `E:` hazır olunca HYPER1 ve HYPER2. Kalıcı çözüm olarak servis başlangıç türü "Automatic (Delayed Start)" yapılabilir.

### 3. Cluster sihirbazı: "The node cannot be contacted"

- **Neden:** Eklenmek istenen node (HYPER2) kapalıydı. Sihirbaz her node'a ağ üzerinden bağlanıp kontrol yapar.
- **Çözüm:** Node'u açıp `ping` ve DNS çözümlemesini doğruladıktan sonra tekrar ekledim.

### 4. Disk, Cluster Shared Volume olarak görünmüyordu

- **Belirti:** 200 GB'lık disk "Available Storage" durumundaydı.
- **Çözüm:** Disk > **Add to Cluster Shared Volumes**. Disk yolu `C:\ClusterStorage\Volume1` oldu.

## Sınırlamalar ve gelecek çalışmalar

- Ana bilgisayarın RAM kapasitesi sınırlı olduğu için DC, HYPER1 ve HYPER2 aynı anda yüksek kaynakla çalıştırılamadı. Bu yüzden **Live Migration ve failover testi bu repoda gösterilmemiştir.**
- Test VM'ine işletim sistemi kurulumu tamamlanmadı.
- Planlanan sonraki adımlar:
  - RAM'i artırıp (ya da VM kaynaklarını azaltıp) HYPER2'yi aynı anda çalıştırmak
  - Test VM'ine işletim sistemi kurup Live Migration yapmak, taşıma sırasında `ping -t` ile paket kaybını ölçmek
  - Cluster Validation raporunu eklemek
  - iSCSI Target servisi için gecikmeli başlatma (Delayed Start) ayarı

## Öğrendiklerim

- Failover Cluster'ın temel bileşenleri: node, quorum (Disk Witness), ortak depolama ve CSV
- iSCSI Target ve Initiator mantığı, hedef (target) ve LUN eşleştirme
- Heartbeat, depolama ve yönetim trafiğini ayrı ağlara bölmenin nedenleri
- Nested virtualization ve Windows VBS'nin VMware ile ilişkisi
- Sorun giderirken `systeminfo`, `bcdedit`, `reg`, `Get-IscsiVirtualDisk`, `Restart-Service` gibi araçları kullanmak

## İletişim

**Can Görkem Ceyhan**

- GitHub: [cangorkemceyhan](https://github.com/cangorkemceyhan)
- LinkedIn: [cangorkemceyhan](https://www.linkedin.com/in/cangorkemceyhan)
