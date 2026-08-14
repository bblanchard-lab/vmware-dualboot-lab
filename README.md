# Dual Boot Windows 10 & Ubuntu sur VMware Workstation

Projet pratique d'installation et de configuration d'un environnement virtuel en dual-boot (Windows 10 et Ubuntu 22.04 LTS) sur un seul disque virtuel dans VMware Workstation Pro.

---

## Aperçu du projet

L'objectif de ce lab était de monter un poste de travail virtuel hybride capable de démarrer soit sous Windows 10, soit sous Ubuntu. Cela permet de centraliser les deux environnements sur une seule VM plutôt que de multiplier les machines virtuelles sur l'hyperviseur, tout en manipulant le fonctionnement des partitions et du chargeur d'amorçage GRUB.

---

## Configuration de la VM

- Hyperviseur : VMware Workstation Pro
- Firmware : UEFI
- Disque virtuel : 90 Go (NVMe)
  - Partition Windows 10 : ~39 Go (NTFS)
  - Partition Ubuntu 22.04 : ~51 Go (ext4)
- Ressources : 4 Go RAM / 2 vCPUs

---

## Étapes de réalisation

### 1. Préparation du disque et installation de Windows 10
1. Création de la machine virtuelle avec le firmware configuré en UEFI.
2. Démarrage sur l'ISO de Windows 10.
3. Lors du choix des partitions, création manuelle d'une partition de 38.9 Go pour Windows.
4. Conservation des 50.9 Go restants en espace non alloué (*Unallocated Space*) pour Linux.
5. Installation complète de Windows 10 sur sa partition.

### 2. Configuration du Dual-Boot avec Ubuntu 22.04 LTS
1. Montage de l'ISO d'Ubuntu dans le lecteur CD/DVD virtuel.
2. Démarrage de la VM via l'option Power On to Firmware de VMware afin de forcer le boot sur le lecteur CD/DVD.
3. Lancement de l'assistant d'installation d'Ubuntu.
4. Sélection de l'option *« Install Ubuntu alongside Windows Boot Manager »*.
5. L'installeur a automatiquement ciblé l'espace non alloué de 50.9 Go et configuré le système de fichiers `ext4`.

### 3. Finalisation et vérifications
1. Au redémarrage, le menu GRUB prend le relais et propose le choix entre Ubuntu et Windows Boot Manager.
2. Test de démarrage réussi sur les deux systèmes d'exploitation.
3. Installation des outils d'intégration VM :
   - Windows : VMware Tools
   - Ubuntu : `open-vm-tools-desktop` (`sudo apt install open-vm-tools-desktop`)
4. Prise d'un **snapshot** de la VM propre pour pouvoir y revenir en cas de besoin.

---

## Notes et retours d'expérience

- Priorité de boot dans VMware : Lorsque Windows est déjà installé, VMware a tendance à passer outre le lecteur CD virtuel au démarrage. L'accès direct au firmware (*Power On to Firmware*) est la méthode la plus rapide pour forcer le boot sur l'ISO d'Ubuntu.
- Partitionnement : L'utilisation du mode UEFI simplifie la cohabitation entre le secteur de boot Windows et GRUB sur le même disque.
