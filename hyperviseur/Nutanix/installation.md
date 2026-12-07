---
title: Nutanix CE : présentation et installation
description: 
published: 1
date: 2026-12-07T19:09:53.112Z
tags: 
editor: markdown
dateCreated: 2026-12-07T19:09:53.112Z
---

# Nutanix CE : présentation et installation

## Qu'est-ce que Nutanix ?

Nutanix est une solution d'**hyperconvergence (HCI)** : calcul, stockage et réseau sont regroupés dans des serveurs standards (des **nœuds**), sans baie de stockage SAN. Le stockage local de chaque nœud est mis en commun et présenté comme un stockage partagé pour tout le cluster.

| Composant | Rôle |
|---|---|
| **AHV** | L'hyperviseur de Nutanix (basé sur KVM), équivalent d'ESXi chez VMware. Gratuit. |
| **CVM** (Controller VM) | Une VM présente sur **chaque nœud**. Elle gère le stockage (lecture/écriture, réplication, compression, déduplication…). C'est le cœur de Nutanix. |
| **AOS** | Le système d'exploitation qui tourne dans les CVM (ici **AOS 6.8.1**). |
| **DSF** (Distributed Storage Fabric) | Le stockage distribué formé par tous les disques des nœuds. |
| **Prism Element** | L'interface web d'administration d'un cluster (équivalent de la console vCenter pour un cluster). |
| **Prism Central** | Interface de gestion de plusieurs clusters (optionnelle, équivalent de vCenter multi-sites). |
| **Storage Container** | Équivalent d'un datastore VMware. |
| **RF (Replication Factor)** | Nombre de copies des données : RF1 = 1 copie, RF2 = 2 copies sur 2 nœuds différents, RF3 = 3 copies. |

### Comparaison avec VMware vSphere

| VMware vSphere | Nutanix |
|---|---|
| ESXi | AHV |
| vCenter | Prism Element / Prism Central |
| Datastore | Storage Container |
| vSAN | DSF (via les CVM) |
| VMware Tools | NGT (Nutanix Guest Tools) |
| vmxnet3 / PVSCSI | Drivers VirtIO |
| Portgroup | Subnet (sur un Virtual Switch `vs0`) |

## Nutanix Community Edition (CE)

**Nutanix CE** est la version gratuite de Nutanix, destinée aux labs et à l'apprentissage. La version utilisée ici est la **CE 2.1** :

- **AOS 6.8.1** inclus, AHV `20230302.101026`
- Le code AOS/AHV est le **même que la version commerciale**, donc représentatif d'une production
- Mise à jour possible via **LCM**
- Compatible avec Prism Central commercial

**Limites de CE :**

| Limite | Détail |
|---|---|
| Nombre de nœuds | **1, 3 ou 4 nœuds**. Un cluster **2 nœuds n'est pas possible** en CE (il nécessite un Witness et une licence commerciale). |
| Compte | Un **compte NEXT** (gratuit) est obligatoire pour activer le cluster. |
| Internet | Le cluster doit pouvoir joindre Internet (activation + remontée de télémétrie). |
| Support | Aucun support officiel, uniquement le forum communautaire. |

## Architecture du lab

La production à migrer est un cluster Nutanix **2 nœuds**. Comme CE n'accepte pas 2 nœuds et que la RAM disponible est limitée, le lab est monté sur **un seul nœud**. Pour tester une migration Veeam, c'est suffisant : ce qui compte, ce sont les VM, les drivers et le réseau, pas la résilience du cluster.

Le nœud Nutanix est une **VM imbriquée (nested)** dans VMware Workstation :

```mermaid
flowchart TB
  subgraph PC["PC Windows 11 - AMD Ryzen 5 5500 - 80 Go RAM"]
    subgraph WS["VMware Workstation 17.6 - VMnet8 NAT 192.168.50.0/24"]
      subgraph N1["VM NTNX-CE-N1 : AHV 192.168.50.150"]
        CVM["CVM 192.168.50.151<br/>Prism :9440"]
        VM1["VM de test Linux / Windows"]
      end
      VEEAM["VM Veeam B&R"]
      ESX["ESXi / vSphere (cible)"]
    end
  end
  N1 -- "Sauvegarde AHV" --> VEEAM
  VEEAM -- "Instant Recovery / restauration" --> ESX
```

### Plan d'adressage

Réseau : **192.168.50.0/24**, passerelle et DNS **192.168.50.2** (passerelle NAT de VMware Workstation).

| Élément | Adresse IP |
|---|---|
| Hôte AHV | 192.168.50.150 |
| CVM (et Prism) | 192.168.50.151 |
| Data Services IP (iSCSI, nécessaire pour Veeam) | 192.168.50.152 |
| Proxy Veeam AHV | 192.168.50.153 |
| VM de test Linux | 192.168.50.160 |
| VM de test Windows | 192.168.50.161 |

> La plage DHCP de VMnet8 doit être réduite (par exemple **.100 à .140**) pour ne pas entrer en conflit avec les adresses fixes à partir de .150.
{.is-warning}

---

# Installation

## 1. Prérequis

### Matériel

| Ressource | Minimum CE | Utilisé dans ce lab |
|---|---|---|
| CPU | 4 cœurs, virtualisation (VT-x / AMD-V) | 8 vCPU |
| RAM | **32 Go** (la CVM en consomme environ 20 Go) | 32 Go (44 à 48 Go conseillés pour avoir de la place pour les VM) |
| Disque boot hyperviseur | 32 Go | 32 Go |
| Disque CVM (SSD) | 200 Go | 200 Go |
| Disque données | 500 Go | 500 Go |

Les disques sont en **thin provisioning** : au départ, l'installation n'occupe qu'environ 80 à 100 Go réels sur le disque du PC.

### Télécharger l'ISO

L'ISO se télécharge sur le forum **NEXT** de Nutanix (connexion avec le compte NEXT) : *Discussion Forum > Download Community Edition*.

![Page de téléchargement de Nutanix CE 2.1](/nutanix/install-01-telechargement-ce.png)

Fichier utilisé : `phoenix.x86_64-fnd_5.6.1_patch-aos_6.8.1_ga.iso` (environ 6,6 Go).

> La page indique d'utiliser **Rufus 3.21** : c'est uniquement pour une installation sur **clé USB** (serveur physique). Pour une VM, l'ISO se monte directement.
{.is-info}

## 2. Préparer Windows (virtualisation imbriquée)

Nutanix AHV est un hyperviseur : il doit tourner dans une VM qui **expose la virtualisation matérielle** (nested virtualization). Sous Windows 11, cela ne fonctionne pas si Hyper-V ou la sécurité basée sur la virtualisation (VBS) sont actifs.

1. **Paramètres > Confidentialité et sécurité > Sécurité Windows > Sécurité de l'appareil > Isolation du noyau** : désactiver **Intégrité de la mémoire**.
2. Dans PowerShell **en administrateur** :

```powershell
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All,VirtualMachinePlatform,HypervisorPlatform -NoRestart
bcdedit /set hypervisorlaunchtype off
```

3. Redémarrer le PC.

> WSL2, Docker Desktop, Windows Sandbox et Hyper-V ne fonctionnent plus tant que ces options sont désactivées. Pour revenir en arrière : `bcdedit /set hypervisorlaunchtype auto` et réactiver les fonctionnalités.
{.is-warning}

## 3. Configurer le réseau VMware Workstation

**Edit > Virtual Network Editor > Change Settings**, puis sélectionner **VMnet8 (NAT)** :

| Paramètre | Valeur |
|---|---|
| Subnet IP | 192.168.50.0 |
| Subnet mask | 255.255.255.0 |
| NAT Settings > Gateway IP | 192.168.50.2 |
| DHCP Settings | de 192.168.50.100 à 192.168.50.140 |

## 4. Créer la VM du nœud

**File > New Virtual Machine > Custom (advanced)** :

| Écran | Choix |
|---|---|
| Hardware compatibility | La plus récente |
| Installation | **I will install the operating system later** |
| Guest OS | **Linux > CentOS 7 64-bit** (ou Red Hat Enterprise Linux 7/8 64-bit) |
| Nom | `NTNX-CE-N1` |
| Processors | 1 processeur × **8 cœurs** |
| Memory | **32 Go** minimum |
| Network | **NAT** (VMnet8) |
| I/O Controller | **LSI Logic** |
| Disk type | **SCSI** |
| Disque | 32 Go, *Store as a single file*, **sans** *Allocate all disk space now* |

![Choix du système invité dans Workstation](/nutanix/install-02-workstation-guest-os.png)

> Sur cette capture, « Other » est sélectionné : il faut choisir **Linux** puis **CentOS 7 64-bit** ou **Red Hat Enterprise Linux 7 64-bit**.
{.is-warning}

### Compléter le matériel (Customize Hardware)

![Matériel de la VM après l'assistant](/nutanix/install-03-vm-materiel.png)

1. **Processors** : cocher **Virtualize Intel VT-x/EPT or AMD-V/RVI**. C'est indispensable.

![Activation de la virtualisation imbriquée](/nutanix/install-04-vm-processeurs-vtx.png)

2. **Add > Hard Disk > SCSI** : ajouter un disque de **200 Go** (futur disque CVM).
3. **Add > Hard Disk > SCSI** : ajouter un disque de **500 Go** (futur disque de données).
4. **CD/DVD** : *Use ISO image file* avec l'ISO phoenix, et cocher **Connect at power on**.
5. Supprimer **USB Controller** et **Sound Card** (inutiles).

![Les 3 disques SCSI : 32, 200 et 500 Go](/nutanix/install-05-vm-disques.png)

| Disque | Taille | Fichier | Futur rôle |
|---|---|---|---|
| scsi0:0 | 32 Go | NTNX-CE-N1.vmdk | Boot de l'hyperviseur AHV |
| scsi0:1 | 200 Go | NTNX-CE-N1-0.vmdk | CVM |
| scsi0:2 | 500 Go | NTNX-CE-N1-1.vmdk | Données |

## 5. Modifier le fichier .vmx

Certains réglages ne sont pas disponibles dans l'interface de Workstation. Il faut les ajouter dans le fichier de configuration de la VM.

1. Cliquer sur **OK** dans les paramètres de la VM, puis **fermer l'onglet de la VM** dans Workstation (sinon Workstation écrase les modifications).
2. Ouvrir `NTNX-CE-N1.vmx` avec le Bloc-notes.

![Dossier de la VM](/nutanix/install-06-dossier-vm.png)

3. Ajouter à la fin du fichier :

```ini
disk.EnableUUID = "TRUE"
scsi0:1.virtualSSD = "1"
scsi0:2.virtualSSD = "0"
firmware = "bios"
```

| Ligne | Rôle |
|---|---|
| `disk.EnableUUID` | Donne un **numéro de série** aux disques. Nutanix CE l'exige pour identifier les disques. |
| `scsi0:1.virtualSSD = "1"` | Le disque de 200 Go est présenté comme un **SSD** (la CVM doit être sur un SSD). |
| `scsi0:2.virtualSSD = "0"` | Le disque de 500 Go est présenté comme un disque rotatif. |
| `firmware = "bios"` | Démarrage en BIOS legacy. |

La ligne `vhv.enable = "TRUE"` (virtualisation imbriquée) est déjà présente si la case VT-x/AMD-V a été cochée.

4. Enregistrer, puis **fermer et rouvrir Workstation** pour qu'il relise le fichier.

## 6. Lancer l'installeur

Démarrer la VM (**Power on**). L'ISO démarre, récupère une adresse temporaire en DHCP, puis charge l'installeur.

![Démarrage sur l'ISO phoenix](/nutanix/install-07-boot-iso.png)

Au bout de quelques minutes, l'installeur **Nutanix Community Edition Installer - AOS 6.8.1** s'affiche.

### Rôle des disques

L'installeur attribue un rôle à chaque disque :

| Lettre | Rôle |
|---|---|
| **H** | Hypervisor boot (AHV) |
| **C** | CVM boot |
| **D** | Data (stockage des VM) |

Par défaut, il a placé la CVM sur le disque de 500 Go et les données sur celui de 200 Go :

![Rôles des disques par défaut (à corriger)](/nutanix/install-08-installeur-disques-defaut.png)

Pour corriger : se placer sur la ligne avec les **flèches**, puis appuyer sur **`c`** pour sdb (200 Go) et sur **`d`** pour sdc (500 Go). La touche **`R`** remet les choix par défaut.

![Rôles des disques corrigés](/nutanix/install-09-installeur-disques-corriges.png)

Résultat attendu : `Hypervisor Boot: ['sda'], CVM Boot: ['sdb'], Data: ['sdc']`

> Workstation présente les 3 disques comme des **SSD**, malgré `virtualSSD = "0"`. Le nœud est donc « all-flash » : le tiering SSD/HDD ne sera pas visible, ce qui n'a pas d'importance pour tester une migration.
{.is-info}

### Paramètres réseau

| Champ | Valeur |
|---|---|
| Host IP Address | 192.168.50.150 |
| CVM IP Address | 192.168.50.151 |
| Subnet Mask | 255.255.255.0 |
| Gateway | 192.168.50.2 |

Puis **Next Page** :

- Faire défiler l'EULA **jusqu'en bas**, sinon l'acceptation n'est pas prise en compte.
- Cocher **I accept the end user license agreement**.
- Cocher **Create single-node cluster** (et renseigner le DNS `192.168.50.2` si le champ est proposé).
- **Start**.

### Déroulement de l'installation

L'installeur extrait les paquets, prépare les disques, puis lance une VM interne (qemu) qui installe AHV :

![Installation de l'hyperviseur en cours](/nutanix/install-10-installation-hyperviseur.png)

> L'écran peut rester figé longtemps sur `[30/2430] Hypervisor installation in progress` : l'affichage ne se rafraîchit pas toujours. Compter **30 à 60 minutes**, et surtout **désactiver la mise en veille du PC** pendant l'installation (une veille met la VM en pause) :
> `powercfg /change standby-timeout-ac 0`
{.is-warning}

À la fin, l'installeur demande de retirer le média et de redémarrer. Déconnecter l'ISO dans Workstation (**Settings > CD/DVD** : décocher *Connected* et *Connect at power on*) puis redémarrer.

## 7. Premier démarrage et création du cluster

Après le redémarrage, l'hôte AHV affiche son invite de connexion. Le nom du nœud est généré automatiquement (ici `NTNX-8a0f309b-A`).

![Invite de connexion de l'hôte AHV](/nutanix/install-11-ahv-login.png)

Attendre 10 à 15 minutes que la CVM démarre, puis vérifier depuis le PC :

```powershell
ping 192.168.50.150
ping 192.168.50.151
```

### Comptes par défaut

| Machine | IP | Utilisateur | Mot de passe par défaut |
|---|---|---|---|
| Hôte AHV | 192.168.50.150 | `root` | `nutanix/4u` |
| CVM (SSH) | 192.168.50.151 | `nutanix` | `nutanix/4u` |
| Prism (web) | https://192.168.50.151:9440 | `admin` | `Nutanix/4u` (N majuscule) |

> Le compte `nutanix` n'existe que sur la **CVM** (.151). Une connexion `ssh nutanix@192.168.50.150` (l'hôte AHV) est refusée.
{.is-warning}

### Vérifier l'état du cluster

```powershell
ssh nutanix@192.168.50.151
```

```bash
cluster status
```

Si l'installation a été interrompue avant la fin, le cluster n'est pas créé :

```
CRITICAL MainThread cluster:3241 Cluster is currently unconfigured. Please create the cluster.
```

Dans ce cas, Prism est inaccessible (`ERR_CONNECTION_REFUSED`) : la CVM répond, mais les services ne tournent pas.

![Prism inaccessible tant que le cluster n'est pas créé](/nutanix/install-12-prism-connexion-refusee.png)

### Créer le cluster à la main

Depuis la CVM :

```bash
cluster -s 192.168.50.151 --redundancy_factor=1 --cluster_name=LAB-NTNX --dns_servers=192.168.50.2 create
```

| Option | Rôle |
|---|---|
| `-s 192.168.50.151` | IP de la (ou des) CVM du cluster |
| `--redundancy_factor=1` | RF1, obligatoire avec un seul nœud |
| `--cluster_name=LAB-NTNX` | Nom du cluster |
| `--dns_servers=192.168.50.2` | Serveur DNS |

La création prend 10 à 20 minutes. Vérifier ensuite avec `cluster status` que tous les services sont **UP**.

> Pour un cluster de 3 nœuds, on installe les 3 nœuds **sans** cocher *Create single-node cluster*, puis on lance une seule fois depuis une CVM : `cluster -s <cvm1>,<cvm2>,<cvm3> --redundancy_factor=2 create`
{.is-info}

## 8. Accès à Prism et activation

Ouvrir **https://192.168.50.151:9440** (penser au `https://` et au port `:9440`), accepter l'avertissement de certificat.

![Page de connexion Prism Community Edition](/nutanix/install-13-prism-login.png)

1. Se connecter avec `admin` / `Nutanix/4u`.
2. Choisir un nouveau mot de passe admin.
3. Saisir les identifiants du **compte NEXT** : l'**adresse e-mail** et le mot de passe du compte utilisé pour télécharger l'ISO.

![Activation avec le compte NEXT](/nutanix/install-14-next-credentials.png)

> En cas de « Bad Credentials » avec les bons identifiants, vérifier que la CVM accède à Internet : `ping -c 3 8.8.8.8` et `nslookup my.nutanix.com` depuis la CVM.
{.is-info}

## 9. Tableau de bord

Le cluster **LAB-NTNX** est opérationnel :

![Tableau de bord Prism après l'installation](/nutanix/install-15-prism-dashboard.png)

### Alertes normales après l'installation

| Alerte | Explication | Action |
|---|---|---|
| Data Resiliency : **Critical** | Un seul nœud, donc une seule copie des données (RF1) | Aucune, normal en mono-nœud |
| CVM rebooted | Redémarrages pendant l'installation | *Resolve* dans Alerts |
| Host is using default password | Mots de passe par défaut | Les changer (voir ci-dessous) |
| Cluster Service pithos restarting frequently | Redémarrages de service au premier démarrage | Surveiller |

## 10. Configuration de base après l'installation

**Changer les mots de passe par défaut :**

- Sur la CVM (`ssh nutanix@192.168.50.151`) : `passwd`
- Sur l'hôte AHV (`ssh root@192.168.50.150`) : `passwd root`, `passwd admin`, `passwd nutanix`

**Dans Prism** (⚙️ en haut à droite) :

| Réglage | Emplacement | Valeur |
|---|---|---|
| Data Services IP | Cluster Details > iSCSI Data Services IP | 192.168.50.152 (**obligatoire pour Veeam**) |
| NTP | NTP Servers | fr.pool.ntp.org |
| Réseau des VM | Network Configuration > Create Subnet | `VM-LAN`, vSwitch `vs0`, VLAN 0, sans IPAM |

---

# Problèmes rencontrés

| Symptôme | Cause | Solution |
|---|---|---|
| Installation figée sur `Hypervisor installation in progress` | Affichage non rafraîchi, et PC passé en **veille** (VM mise en pause) | Désactiver la veille ; attendre ; consulter `/tmp/installer_vm.log` (Alt+F2, `root` / `nutanix/4u`) |
| Prism inaccessible (`ERR_CONNECTION_REFUSED`) | Cluster non créé (installation interrompue) | `cluster status` puis `cluster ... create` |
| La page ne s'ouvre pas / recherche Google | Adresse tapée sans `https://` et sans `:9440`, ou IP de l'hôte (.150) au lieu de la CVM (.151) | Utiliser `https://192.168.50.151:9440` |
| `Permission denied` en SSH | Connexion `nutanix@` sur l'hôte AHV (.150) | `nutanix@` sur la CVM (.151), `root@` sur l'hôte |
| CVM placée sur le disque de 500 Go | Choix par défaut de l'installeur | Corriger avec les touches `c` et `d` |
| Tous les disques vus en SSD | Comportement de Workstation | Sans impact pour le lab |
| Modifications du .vmx perdues | VM encore ouverte dans Workstation | Fermer l'onglet ou Workstation avant d'éditer le .vmx |

---

# Suite

- Création de VM sur Nutanix (import des ISO, drivers VirtIO, NGT)
- Installation et configuration de Veeam pour Nutanix AHV
- Migration de VM de Nutanix vers vSphere et problèmes rencontrés
