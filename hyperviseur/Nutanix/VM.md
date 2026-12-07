---
title: Créations de VM
description: 
published: 1
date: 2026-12-07T21:02:16.968Z
tags: 
editor: markdown
dateCreated: 2026-12-07T20:49:41.357Z
---

# créer des VM (Windows Server et Rocky Linux)

> Objectif : créer sur le cluster **LAB-NTNX** deux VM de test représentatives d'une production, qui serviront ensuite à tester la **migration vers vSphere avec Veeam**.
{.is-info}

---

# Présentation

## Les deux VM du lab

Les deux VM sont volontairement différentes, pour couvrir les cas qui posent le plus souvent problème lors d'une migration :

| | WS-NUTA | Rocky-NUTA |
|---|---|---|
| Système | Windows Server 2022 (Desktop Experience) | Rocky Linux 10.3 (minimal) |
| Adresse IP | 192.168.50.160 | 192.168.50.161 |
| vCPU / RAM | 2 / 4 Go | 2 / 2 Go |
| Démarrage | **UEFI** | **Legacy BIOS** |
| Disque système | 40 Go, bus **SCSI** | 30 Go, bus **SCSI** |
| CD-ROM | 2 × SATA (ISO Windows + ISO VirtIO) | 1 × SATA (ISO Rocky) |
| Drivers | VirtIO à installer manuellement | VirtIO inclus dans le noyau Linux |
| Fuseau horaire (Prism) | Europe/Paris (heure locale) | UTC |

Masque `255.255.255.0`, passerelle et DNS `192.168.50.2` pour les deux.

## Notions utiles

| Notion | Explication |
|---|---|
| **Image Service** | Bibliothèque d'ISO et de disques du cluster (équivalent d'un dossier d'ISO sur un datastore VMware). On y importe les ISO une fois, puis on les « clone » dans les CD-ROM des VM. |
| **VirtIO** | Drivers paravirtualisés utilisés par AHV (KVM) pour le disque, le réseau, la mémoire… Équivalent de PVSCSI / vmxnet3 chez VMware. **Windows ne les contient pas** : il faut les fournir pendant l'installation. Linux les a déjà. |
| **NGT** (Nutanix Guest Tools) | Équivalent des VMware Tools. Utilisé notamment pour les snapshots cohérents (et donc par Veeam). |
| **Subnet** | Réseau des VM, rattaché à un virtual switch (`vs0`). Équivalent d'un portgroup. |
| **IPAM** | Option qui laisse AHV distribuer les IP (DHCP interne). Désactivée ici : les IP sont fixes. |

---

# 1. Créer le réseau des VM

Les réglages du cluster sont dans **Settings** : icône ⚙️ en haut à droite, ou menu déroulant du haut > **Settings**.

![Menu déroulant de Prism Element](/nutanix/vm-01-menu-settings.png)

**Settings > Network Configuration > Create Subnet** :

| Champ | Valeur |
|---|---|
| Subnet Name | `VM-LAN` |
| Virtual Switch | `vs0` |
| VLAN ID | `0` (pas de VLAN dans le lab) |
| Enable IP address management | **décoché** |

![Création du subnet VM-LAN](/nutanix/vm-02-create-subnet.png)

---

# 2. Importer les ISO dans l'Image Service

## Les ISO nécessaires

| ISO | Source |
|---|---|
| Windows Server 2022 (évaluation 180 jours) | Microsoft Evaluation Center |
| Rocky Linux 10.3 minimal | rockylinux.org |
| **virtio-win** (ici version 0.1.302) | fedorapeople.org (*virtio-win direct-downloads / stable*), projet Fedora / Red Hat |

> En production Nutanix, on utilise généralement le paquet officiel **Nutanix VirtIO** (portal.nutanix.com > Downloads > AHV > VirtIO). Le paquet **virtio-win** de Fedora fait le même travail et suffit pour le lab.
{.is-info}

## Envoyer les ISO

**Settings > General > Image Configuration > + Upload Image**, pour chaque ISO :

| Champ | Valeur |
|---|---|
| Name | `Rocky10`, `VirtIO`, `Windows Serveur…` |
| Image Type | **ISO** |
| Storage Container | `default-container-…` |
| Image Source | **Upload a file** |

> L'envoi passe par le navigateur : ne pas fermer l'onglet Prism avant la fin de la barre de progression.
{.is-warning}

L'image est utilisable quand son état passe à **ACTIVE** :

![Images Rocky10 et Windows Server actives](/nutanix/vm-03-images-iso.png)

![Les trois ISO actives, dont VirtIO](/nutanix/vm-04-images-virtio.png)

---

# 3. VM Windows Server (WS-NUTA)

## 3.1 Créer la VM

Menu **VM** > **+ Create VM**.

**General Configuration / Compute Details :**

| Champ | Valeur |
|---|---|
| Name | `WS-NUTA` (nommée « Windows serveur test » sur les captures) |
| Timezone | **Europe/Paris** : Prism recommande l'heure locale pour Windows, UTC pour Linux |
| vCPU(s) | 2 |
| Number of Cores per vCPU | 1 |
| Memory | 4 GiB |

![Création de la VM Windows : configuration générale](/nutanix/vm-05-win-general.png)

**Boot Configuration :** **UEFI**, sans Secure Boot.

**Disks :**

1. Le **CD-ROM** déjà présent : ✏️ > Operation **Clone from Image Service**, Bus Type **SATA**, Image **Windows Serveur…** > Update.
2. **+ Add New Disk** : un second **CD-ROM** pour les drivers :

| Champ | Valeur |
|---|---|
| Type | CD-ROM |
| Operation | Clone from Image Service |
| Bus Type | **SATA** |
| Image | VirtIO |

![Ajout du CD-ROM VirtIO](/nutanix/vm-07-win-cdrom-virtio.png)

3. **+ Add New Disk** : le disque système :

| Champ | Valeur |
|---|---|
| Type | DISK |
| Operation | Allocate on Storage Container |
| Bus Type | **SCSI** |
| Storage Container | default-container-… |
| Logical Size | 40 GiB |

![Ajout du disque système SCSI de 40 Go](/nutanix/vm-08-win-disque-scsi.png)

![UEFI et les deux CD-ROM SATA](/nutanix/vm-06-win-boot-uefi-disques.png)

> Avec un démarrage **UEFI**, préférer le bus **SATA** pour les CD-ROM (l'IDE n'est pas compatible avec Secure Boot).
{.is-info}

**Network Adapters (NIC) :** **+ Add New NIC** > Subnet **VM-LAN**.

![Carte réseau sur VM-LAN](/nutanix/vm-09-win-nic.png)

Cliquer sur **Save**.

## 3.2 Démarrer la VM

Dans **VM > Table**, clic droit sur la VM (ou sélection puis boutons en bas) > **Power on**, puis **Launch Console**.

![Démarrage de la VM](/nutanix/vm-10-win-power-on.png)

![La VM Windows tourne à côté de la CVM](/nutanix/vm-11-liste-vm.png)

> Appuyer sur une touche dès que **« Press any key to boot from CD or DVD »** s'affiche. Si le message est raté, faire **Power Cycle** et recommencer.
{.is-warning}

## 3.3 Installer Windows

1. Langue, format et clavier : **Français**.

![Choix de la langue](/nutanix/vm-12-win-setup-langue.png)

2. Édition **Windows Server 2022 Standard Evaluation (Desktop Experience)**, installation **Personnalisée**.
3. À l'écran **« Où voulez-vous installer le système d'exploitation ? »**, **aucun disque n'apparaît**. C'est normal : Windows ne contient pas le driver du contrôleur VirtIO SCSI de Nutanix.

![Aucun disque détecté](/nutanix/vm-13-win-aucun-disque.png)

4. **Charger un pilote > Parcourir** > CD **virtio-win-0.1.302** > dossier du driver de stockage pour la bonne version de Windows > **OK**.

![Choix du dossier du pilote sur le CD VirtIO](/nutanix/vm-14-win-charger-pilote.png)

| Version de Windows | Dossier (virtio-win 0.1.302) |
|---|---|
| Windows Server 2016 | `amd64\2k16` |
| Windows Server 2019 | `amd64\2k19` |
| Windows Server 2022 | `amd64\2k22` |
| Windows Server 2025 | `amd64\2k25` |

> L'organisation des dossiers dépend de la version de l'ISO VirtIO. Sur d'anciennes versions, le chemin est du type `vioscsi\2k22\amd64`. Si la liste des pilotes reste vide, essayer un autre dossier ou décocher « Masquer les pilotes non compatibles ».
{.is-info}

5. Sélectionner **Red Hat VirtIO SCSI pass-through controller** > **Suivant**. Le disque de 40 Go apparaît :

![Le disque de 40 Go est maintenant visible](/nutanix/vm-15-win-disque-visible.png)

6. Sélectionner le disque > **Suivant**, attendre la fin de l'installation, puis définir le mot de passe **Administrateur**.

> La console web de Prism gère mal les caractères spéciaux en AZERTY. Pour le premier mot de passe, rester sur des lettres et des chiffres, puis le changer ensuite (ou via le Bureau à distance).
{.is-warning}

![Bureau de Windows Server](/nutanix/vm-16-win-bureau.png)

## 3.4 Installer les drivers VirtIO

Sans ces drivers, Windows n'a **pas de réseau** (le driver réseau NetKVM n'est pas inclus).

Explorateur > **Ce PC > Lecteur de CD (E:) virtio-win-0.1.302** > à la racine, lancer **`virtio-win-guest-tools.exe`** (ou `virtio-win-gt-x64.msi`) > accepter la licence > **Install**.

![Installation des virtio-win guest tools](/nutanix/vm-17-win-virtio-guest-tools.png)

Ce paquet installe le réseau (NetKVM), le ballooning mémoire, le stockage, la console série, l'agent QEMU, etc. La connexion à la console peut se couper quelques secondes pendant l'installation de la carte réseau.

## 3.5 Configurer le réseau

Paramètres réseau > **Modifier les options d'adaptateur** > **Ethernet** > Propriétés > **IPv4** :

| Champ | Valeur |
|---|---|
| Adresse IP | 192.168.50.160 |
| Masque | 255.255.255.0 |
| Passerelle | 192.168.50.2 |
| DNS | 192.168.50.2 |

![Vérification avec ipconfig](/nutanix/vm-18-win-ipconfig.png)

Vérification :

```powershell
ipconfig
ping 192.168.50.2
ping 8.8.8.8
```

Renommer ensuite la machine en `WS-NUTA` (Gestionnaire de serveur > Serveur local), redémarrer, et activer le **Bureau à distance** si besoin.

---

# 4. VM Rocky Linux (Rocky-NUTA)

## 4.1 Créer la VM

Menu **VM** > **+ Create VM** :

| Champ | Valeur |
|---|---|
| Name | `Rocky-NUTA` |
| Timezone | **UTC** (recommandé pour Linux) |
| vCPU(s) / Cores per vCPU | 2 / 1 |
| Memory | 2 GiB |
| Boot Configuration | **Legacy BIOS**, ordre de démarrage par défaut (CD-ROM, Disk, Network) |

![Nom de la VM Rocky](/nutanix/vm-19-rocky-general.png)

![Démarrage en Legacy BIOS](/nutanix/vm-21-rocky-boot-bios.png)

**Disks :**

1. **CD-ROM** existant : ✏️ > Clone from Image Service > Bus **SATA** > Image **Rocky10** > Update.

![CD-ROM avec l'ISO Rocky10](/nutanix/vm-20-rocky-cdrom.png)

2. **+ Add New Disk** : DISK > Allocate on Storage Container > **SCSI** > **30 GiB**.

![CD-ROM SATA et disque SCSI de 30 Go](/nutanix/vm-22-rocky-disques.png)

> Pas besoin de CD VirtIO : le noyau Linux contient déjà les drivers VirtIO (disque et réseau).
{.is-info}

**Network Adapters (NIC) :** **+ Add New NIC** > **VM-LAN**. Puis **Save**, **Power on** et **Launch Console**.

## 4.2 Installer Rocky Linux

Au menu de démarrage, choisir **Install Rocky Linux 10**.

> **Rocky Linux 10 (comme RHEL 10) exige un processeur compatible x86-64-v3** (AVX2). Dans un lab imbriqué (Workstation > AHV > VM), ces instructions ne sont pas toujours transmises. Si l'installeur affiche « This hardware is not supported » ou redémarre en boucle, utiliser Rocky Linux 9. **Dans ce lab (AMD Ryzen 5 5500), Rocky 10 démarre sans problème.**
{.is-warning}

Dans l'installeur (Anaconda) :

| Section | Réglage |
|---|---|
| Langue | Français (France) |
| Clavier | Français (azerty) |
| Destination de l'installation | Disque de 30 Go, partitionnement **automatique** |
| Sélection de logiciels | Installation minimale |
| Réseau et nom d'hôte | Carte **activée**, nom d'hôte `rocky-nuta`, IPv4 **manuel** : `192.168.50.161/24`, passerelle et DNS `192.168.50.2` |
| Mot de passe root | Défini, connexion SSH root autorisée (lab) |

> Dans ce lab, la carte réseau s'appelle **`ens7`** (le nom dépend de l'emplacement PCI de la carte). Lors d'une migration vers VMware, ce nom change (souvent `ens192`) et la configuration IP peut ne plus s'appliquer.
{.is-info}

Lancer l'installation :

![Installation de Rocky Linux en cours](/nutanix/vm-23-rocky-installation.png)

Redémarrer à la fin.

## 4.3 Vérifications

Depuis la console ou en SSH (`ssh rocky@192.168.50.161`).

**Adresse IP :**

```bash
[rocky@rocky-nuta ~]$ ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens7             UP             192.168.50.161/24 fe80::1d90:2d2:af79:2352/64
```

**Connexion à Internet :**

```bash
[rocky@rocky-nuta ~]$ ping -c 2 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=128 time=7.72 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=128 time=7.02 ms

--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 7.022/7.372/7.722/0.350 ms
```

**Connexions NetworkManager :**

```bash
[rocky@rocky-nuta ~]$ nmcli con show
NAME   UUID                                  TYPE      DEVICE
ens7   32155c2d-7c01-3afd-b185-250c7ccdd947  ethernet  ens7
lo     619d1bf1-e1fc-464d-a412-75871d98144d  loopback  lo
```

**Drivers présents dans l'initramfs** (point clé pour la migration) :

```bash
[rocky@rocky-nuta ~]$ sudo lsinitrd | grep -E "virtio|vmw_|mptspi|mptsas"
-rw-r--r--   1 root  root  16676 Aug 21 02:00 usr/lib/modules/6.12.0-264.16.1.el10_3.x86_64/kernel/drivers/block/virtio_blk.ko.xz
-rw-r--r--   1 root  root  19552 Aug 21 02:00 usr/lib/modules/6.12.0-264.16.1.el10_3.x86_64/kernel/drivers/char/virtio_console.ko.xz
-rw-r--r--   1 root  root  56200 Aug 21 02:00 usr/lib/modules/6.12.0-264.16.1.el10_3.x86_64/kernel/drivers/net/virtio_net.ko.xz
-rw-r--r--   1 root  root  12608 Aug 21 02:00 usr/lib/modules/6.12.0-264.16.1.el10_3.x86_64/kernel/drivers/scsi/virtio_scsi.ko.xz
drwxr-xr-x   2 root  root      0 Aug 21 02:00 usr/lib/modules/6.12.0-264.16.1.el10_3.x86_64/kernel/drivers/virtio
-rw-r--r--   1 root  root  22216 Aug 21 02:00 usr/lib/modules/6.12.0-264.16.1.el10_3.x86_64/kernel/drivers/virtio/virtio_mem.ko.xz
-rwxr-xr-x   1 root  root    212 May  1  2025 var/lib/dracut/hooks/cmdline/95-parse-virtiofs.sh
-rwxr-xr-x   1 root  root    636 May  1  2025 var/lib/dracut/hooks/pre-mount/99-mount-virtiofs.sh
```

L'initramfs (noyau `6.12.0-264.16.1.el10_3`) contient **uniquement des drivers VirtIO** : `virtio_blk`, `virtio_scsi`, `virtio_net`, `virtio_console`, `virtio_mem`. **Aucun driver VMware** (`vmw_pvscsi`, `mptspi`, `mptsas`) n'est présent.

> **Conséquence probable pour la migration :** sur VMware, le disque est vu via un contrôleur PVSCSI ou LSI. Sans ces drivers dans l'initramfs, le système risque de ne pas trouver son disque au démarrage (kernel panic / dracut emergency shell).
> **Volontairement, rien n'est corrigé à ce stade** : le but du lab est de constater les problèmes pendant la migration, puis de trouver et documenter la solution.
{.is-warning}

---

# 5. Après l'installation

- **Éjecter les ISO** : VM > **Update** > ✏️ sur chaque CD-ROM > **Eject**. Garder les lecteurs CD-ROM, ils servent pour monter NGT.
- **Installer NGT** (Nutanix Guest Tools) : VM > **Manage Guest Tools** > Enable NGT + Mount Nutanix Guest Tools, puis :
  - Windows : lancer `setup.exe` depuis le CD NGT
  - Linux : `mount /dev/sr0 /mnt && python3 /mnt/installer/linux/install_ngt.py`

---

# Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| « Image Configuration » introuvable | Ce n'est pas dans le menu principal | **Settings** (⚙️) > General > Image Configuration |
| Windows : « Nous n'avons trouvé aucun lecteur » | Pas de driver VirtIO SCSI dans Windows | **Charger un pilote** depuis le CD VirtIO (`amd64\2k22`) |
| Liste de pilotes vide | Mauvais dossier de version | Choisir le dossier correspondant à la version de Windows |
| Windows sans réseau après l'installation | Driver NetKVM absent | Lancer `virtio-win-guest-tools.exe` depuis le CD VirtIO |
| La VM ne démarre pas sur le CD | Message « Press any key » raté | Power Cycle et appuyer sur une touche plus vite |
| Caractères spéciaux incorrects dans la console | Clavier AZERTY mal géré par la console web | Mot de passe simple au départ, ou Bureau à distance / SSH |

---

# Points à surveiller pour la migration vers vSphere

Ces VM ont été construites pour faire ressortir les problèmes classiques :

| VM | Point sensible | Pourquoi |
|---|---|---|
| WS-NUTA | **UEFI** | Le firmware doit être conservé à l'identique côté VMware, sinon la VM ne démarre pas |
| WS-NUTA | Drivers **VirtIO** | Sur VMware, le disque passe sur LSI SAS ou PVSCSI : risque d'écran bleu `INACCESSIBLE_BOOT_DEVICE` |
| WS-NUTA | **IP fixe** | Une nouvelle carte réseau apparaît sur VMware, l'IP fixe est perdue |
| Rocky-NUTA | **initramfs** | Il ne contient que les drivers VirtIO : risque de kernel panic au démarrage sur VMware |
| Rocky-NUTA | **Nom de la carte réseau** | `ens7` devient un autre nom sur VMware, la configuration IP ne s'applique plus |
| Les deux | NGT / VirtIO | À désinstaller après migration, puis installer les VMware Tools |
