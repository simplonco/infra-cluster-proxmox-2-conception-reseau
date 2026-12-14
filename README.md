---
title: "Cluster Proxmox 2 - Conception Réseau"
description: "Concevoir et configurer des réseaux séparés (administration, stockage, VM, cluster, migration) dans un cluster Proxmox VE."
show_toc: true
---

## Introduction

Bienvenue dans cette ressource consacrée à la conception réseau dans un environnement de cluster Proxmox.

![](images/conception-reseau-illustration.png)

## 🎯 Objectifs

- ✅ Comprendre l'importance de la segmentation réseau dans les clusters d'hyperviseurs
- ✅ Configurer des réseaux séparés pour l'administration du cluster et l'accès aux VMs

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "Cluster Proxmox 1 - Déploiement"](https://simplonco.github.io/infra-cluster-proxmox-1-deploiement/)

Assure-toi aussi de disposer d'un cluster Proxmox à 3 nœuds opérationnels.

---

## 💭 Contextualisation

Lors de la création de notre cluster (ressource [Cluster Proxmox 1 - Déploiement](https://simplonco.github.io/infra-cluster-proxmox-1-deploiement/)), nous avons volontairement laissé de côté la question de la conception réseau.

***Pourquoi ?***

Afin de mettre en évidence certaines problématiques.

Avant d'aborder ces problématiques, il est nécessaire d'aborder un point technique, celui de la séparation des flux.

Lorsque tu conçois une architecture réseau dans un environnement purement physique, se pose très vite la question de la segmentation réseau et de zones de confiance pour des raisons évidentes de performances, de fiabilité, d'évolution et de sécurité.

Dans un environnement de cluster d'hyperviseurs, les mêmes questions se posent : quels sont mes besoins en termes de séparation de flux réseau et comment les mettre en œuvre.

Cette ressource a pour but d'aborder ces notions de conception d'architecture réseau dans les environnements de cluster d'hyperviseurs.

> En entreprise, la conception réseau d'un cluster d'hyperviseurs doit faire l'objet d'une réflexion minutieuse.
>
> Cette conception du réseau joue un rôle crucial dans la performance, la sécurité et la gestion efficace des ressources.
>
> Comme dans un environnement physique, il est essentiel de séparer différents types de trafic pour optimiser la fonctionnalité et sécuriser le système.

### Problématique actuelle

Dans notre infrastructure de cluster Proxmox actuelle, l'ensemble du trafic réseau, qu'il soit de gestion (l'administration du cluster) ou de données (le réseau des machines virtuelles ou des conteneurs), transite par une seule interface physique :

![](images/architecture-actuelle-interface-unique.png)

Cependant, cette organisation pose plusieurs problèmes :

1. **Sécurité** : Le trafic d'administration inclut des données sensibles telles que la configuration de l'hyperviseur, les opérations de maintenance, et d'autres commandes critiques. Si ce trafic est compromis, tout le système peut l'être.
2. **Performance** : Un seul adaptateur réseau pourrait devenir un goulot d'étranglement si toutes les données transitent par celui-ci, réduisant ainsi la performance de l'ensemble du système.
3. **Fiabilité** : En cas de défaillance de l'adaptateur réseau unique, toutes les communications seraient interrompues, paralysant potentiellement plusieurs machines virtuelles et opérations d'administration.

Afin de respecter les bonnes pratiques en ce qui concerne les clusters d'hyperviseurs, il est nécessaire de séparer certains flux de données dans des réseaux dédiés, le plus souvent accompagnés de redondance au niveau des cartes réseau physiques (bonding) et au niveau des commutateurs physiques qui relient les différents nœuds du cluster, ou encore l'espace de stockage distant...

**Guide de l'ANSSI**  
L'ANSSI a publié en avril 2024 un guide sur la sécurisation d'une infrastructure VMware.  
Même si ce guide concerne une autre solution que celle étudiée, il n'en reste pas moins très instructif, et certaines bonnes pratiques ou certains concepts s'appliqueront aussi à notre infrastructure clusterisée Proxmox.  
[https://cyber.gouv.fr/sites/default/files/document/anssi-fondamentaux-securisation_infrastructure_vmware_v1-0.pdf](https://cyber.gouv.fr/sites/default/files/document/anssi-fondamentaux-securisation_infrastructure_vmware_v1-0.pdf)
{:.alert-info}

Les réseaux à créer peuvent être :

* **Management/gestion** : connectivité entre les nœuds du cluster, Active Directory, DNS, la gestion du cluster, le monitoring et logging...
* **Cluster** : utilisé pour les communications de cluster inter-nœuds (dans notre cas Corosync)
* **Migration à chaud** : utilisé pour la migration en temps réel des machines virtuelles entre les nœuds du cluster
* **Stockage** : utilisé pour les échanges entre les nœuds et le stockage partagé
* **VM** : utilisé pour la connectivité des machines virtuelles et du réseau physique. Si les VM doivent être dans différentes zones de confiance, segmentation en réseaux différents à l'aide de ports trunk pour faire transiter plusieurs VLANs sur un seul câble physique (les commutateurs physiques seront alors configurés en conséquence).

Voilà à quoi pourrait ressembler une architecture de cluster d'hyperviseurs (seulement 2 nœuds sont représentés pour une raison de lisibilité) :

![](images/exemple-architecture-cluster.png)

* La redondance réseau est assurée par une stack de commutateurs et du bonding au niveau des cartes réseau de chaque nœud
* L'administration du cluster s'effectue depuis un réseau isolé
* Un réseau dédié pour le stockage des VM dans un stockage partagé
* Un réseau est dédié au cluster, c'est-à-dire à l'échange des données entre les nœuds
* Un trunk est configuré sur les commutateurs, ainsi que sur les cartes servant aux différentes machines virtuelles

> Lorsqu'on effectue la conception réseau dans un environnement virtualisé, il faut avoir une bonne capacité d'abstraction, mais surtout, une organisation très rigoureuse : l'architecture se conçoit d'abord sur le papier !!!

---

## 🔧 Mise en pratique

Pour notre laboratoire de test, nous allons modifier la conception réseau afin de disposer de 3 réseaux :

* Un réseau dédié à l'administration du cluster (vmbr0)
* Un réseau bridge réservé aux machines virtuelles (vmbr1)
* Un réseau de stockage (pour une future ressource)

**AVANT :**

![](images/schema-reseau-avant.png)

**APRÈS :**

![](images/schema-reseau-apres.png)

> À ce stade de ton cursus d'apprentissage, tu devrais être en capacité de connaître les principales différences entre les types de carte réseau virtuelle, nous ne reviendrons donc pas sur ces concepts.

Le réseau bridge d'administration est déjà défini, il s'agit de la **vNIC vmbr0**.

Il te faudra ajouter 2 cartes réseau virtuelles sur chacun de tes nœuds Proxmox (`ens35` et `ens36` dans l'image ci-dessus).

→ Une de ces cartes servira pour les machines virtuelles (`ens36`)  
→ L'autre carte servira pour créer un réseau de stockage dans une prochaine ressource (`ens35`)

Comme nous travaillons dans un environnement virtuel, il est très aisé de réaliser cette action. Mais attention, cela rajoute une bonne dose de complexité !

Dans ce contexte, prépare une note sur les types de carte réseau à ajouter (bridge ? host only ? LAN segment ? NAT ?) ainsi que le plan d'adressage que tu comptes utiliser pour chacun des réseaux à déployer (administration, réseau de stockage et machines virtuelles).

Pour notre cas, un tableau préparatif pourrait ressembler à ceci :

| Nœud | Carte physique | Type de carte    | Adresse IPv4   | Carte virtuelle | Adresse IPv4   | Commentaire        |
| ----- | -------------- | ---------------- | -------------- | --------------- | -------------- | ------------------ |
| PVE1  | ens33          | bridge           |                | vmbr0           | 10.10.10.45/24 | Management Network |
|       | ens35          | vmnet10 (Custom) | 10.10.11.45/24 |                 |                | Storage Network    |
|       | ens36          | bridge           |                | vmbr1           | dhcp           | VM Network         |
| PVE2  | ens33          | bridge           |                | vmbr0           | 10.10.10.46/24 | Management Network |
|       | ens35          | vmnet10 (Custom) | 10.10.11.46/24 |                 |                | Storage Network    |
|       | ens36          | bridge           |                | vmbr1           | dhcp           | VM Network         |
| PVE3  | ens33          | bridge           |                | vmbr0           | 10.10.10.47/24 | Management Network |
|       | ens35          | vmnet10 (Custom) | 10.10.11.47/24 |                 |                | Storage Network    |
|       | ens36          | bridge           |                | vmbr1           | dhcp           | VM Network         |

Nous sommes dans un laboratoire, dans un environnement virtualisé. De ce fait, certaines considérations sur le type de carte réseau n'ont pas vraiment de sens, comme le fait de déployer des cartes de type bridge dans le réseau de management et de machines virtuelles. Logiquement, ces 2 cartes seront sur le même réseau physique...

Mais on doit s'accommoder de ce genre de contrainte dans notre cas de figure.

![](images/schema-cartes-reseau-labo.png)

### À considérer

Dans un cluster d'hyperviseurs, il est crucial de déployer des cartes réseau portant le même nom sur tous les hyperviseurs pour garantir une configuration cohérente et simplifier la gestion du réseau.

Lors de la migration d'une VM, Proxmox tente de reconfigurer automatiquement les interfaces réseau de la VM pour qu'elles correspondent à l'environnement réseau du nœud de destination.

Si les noms des cartes réseau ne sont pas les mêmes, Proxmox pourrait ne pas être capable de mapper correctement les interfaces réseau, résultant en une configuration réseau incorrecte ou incomplète pour la VM migrée.

La configuration d'une machine virtuelle se trouve dans `/etc/pve/qemu-server/<VMID>.conf`.

Il ne s'agit rien de plus que de la transcription de la configuration indiquée en graphique, dans l'onglet `Matériel` de ta machine virtuelle :

![](images/vm-onglet-materiel.png)

Par exemple, pour la machine virtuelle avec un `ID 100` (commande lancée sur le nœud `pve1`) :

```bash
cat /etc/pve/qemu-server/100.conf
```

Sortie :

```text
agent: 1
boot: order=scsi0;net0
cores: 1
cpu: x86-64-v2-AES
memory: 1024
meta: creation-qemu=8.1.5,ctime=1723153699
name: Deb12Core
net0: virtio=BC:24:11:B8:C4:AD,bridge=vmbr1
numa: 0
ostype: l26
scsi0: local-lvm:vm-100-disk-0,format=raw,iothread=1,size=5G
scsihw: virtio-scsi-single
smbios1: uuid=cdbbdf87-e17a-4328-bce1-20a4a191a19c
sockets: 1
vmgenid: a5c58c69-2e05-4bcf-a0ac-3c580bbbfafb
```

On voit bien qu'à la ligne commençant par `net0`, il est déclaré l'utilisation d'une carte réseau de type `bridge` portant le nom de `vmbr1`.

Ce fichier de configuration sera utilisé par le nœud de destination lors d'une migration.

De plus, utiliser le même nom de carte réseau à travers les hyperviseurs permet de standardiser les scripts de configuration.  
Sinon, les scripts ou les solutions d'automatisation qui se basent sur des noms de cartes réseau pour déployer des configurations ou pour monitorer l'état du réseau devront être adaptés pour chaque nœud, réduisant ainsi l'efficacité des opérations automatisées et augmentant la charge de travail.

### Configuration des réseaux

Lors de l'installation, Proxmox est venu "mapper" la première carte réseau physique avec la carte réseau virtuelle `vmbr0`. Il s'agit d'un pont ou bridge :

![](images/vmbr0-par-defaut.png)

Si tu rajoutes 2 autres cartes réseau à ton nœud Proxmox, elles seront visibles depuis la GUI :

![](images/nouvelles-cartes-reseau-gui.png)

#### Réseau de stockage

Pour le réseau de stockage, nous n'avons pas besoin de réaliser de "mappage" avec une carte réseau virtuelle de type `vmbr`, car aucune VM ne devra s'accrocher dessus.

On peut donc configurer une adresse statique directement sur une carte réseau physique, comme on le ferait avec une machine Debian traditionnelle, depuis le fichier `/etc/network/interfaces` (ici sur le nœud `pve1`) :

```bash
cat /etc/network/interfaces
```

Sortie :

```text
auto lo
iface lo inet loopback

# Management Network
allow-hotplug ens33
iface ens33 inet manual

# Storage Network
allow-hotplug ens35
iface ens35 inet static
        address 10.10.11.45/24

# Bridge
auto vmbr0
iface vmbr0 inet static
        address 10.10.10.45/24
        gateway 10.10.10.254
        bridge-ports ens33
        bridge-stp off
        bridge-fd 0
```

Si tu es attentif, tu auras alors remarqué qu'il n'y a pas de gateway ni de serveur DNS déclarés pour ce réseau de stockage.

En effet, il s'agit d'un réseau dédié seulement à une communication entre des nœuds Proxmox et le stockage distant. Aucune trame ne sortira de ce sous-réseau.  
De plus, nous n'avons pas besoin de résoudre des noms de domaine à partir de ce réseau.

De ce fait, indiquer une passerelle ou une adresse de serveur DNS ne sert à rien !

Résultat depuis la GUI, après avoir actualisé la page :

![](images/reseau-stockage-ens35.png)

La carte réseau "physique" `ens35` dispose bien d'une adresse IPv4 dans notre réseau prévu pour la communication avec le stockage distant.

#### Réseau de VM

Pour créer le réseau des VM, nous allons créer un pont entre la carte réseau physique `ens36` et la carte réseau virtuelle `vmbr1` (que nous allons créer au passage) :

![](images/creer-linux-bridge.png)

Renseigne le nom de la carte réseau virtuelle à créer dans le champ `Nom`, renseigne le nom de la carte réseau physique avec laquelle tu veux effectuer le "mappage" dans le champ `Ports du pont (bridge)`, ici `ens36`, et renseigne un commentaire :

![](images/formulaire-vmbr1.png)

Remarque qu'il n'est pas nécessaire de configurer les paramètres IP sur cette interface virtuelle.

En effet, cette dernière est une interface de type switch et, comme dans un switch physique, il n'est pas nécessaire d'attribuer une adresse IP à une interface de switch.

En revanche, on pourrait très bien configurer cette interface virtuelle comme une interface NAT, et donc lui attribuer une adresse IP, qui deviendrait l'adresse IP de passerelle pour les machines virtuelles rattachées à cette carte.

Mais ceci est une autre histoire, et nous n'allons pas utiliser cette configuration ici.

Enfin, clique sur `Appliquer la configuration` :

![](images/appliquer-configuration.png)

La carte réseau "physique" `ens36` a bien été mappée/pontée avec la carte réseau virtuelle `vmbr1`.

Il est fortement conseillé de renseigner le champ `Commentaire` pour chaque carte réseau, en cliquant sur la carte en question, puis sur le menu `Éditer` :

![](images/editer-commentaire-carte.png)

N'oublie pas de réaliser cette configuration sur tous tes nœuds Proxmox ! En adaptant bien sûr l'adressage IP d'après ta propre organisation.
{:.alert-warning}

### Vérification

1. Si tu disposes d'une machine virtuelle sur un des nœuds, modifie sa configuration réseau afin d'utiliser la `vNIC vmbr1` :

    ![](images/vm-carte-reseau-vmbr1.png)

    Effectue un test de connectivité en lançant un ping sur une adresse Internet ou autre.

2. Depuis un terminal sur un de tes nœuds, envoie un ping sur l'adresse IP du réseau d'administration des autres nœuds, il doit aboutir.

Si le ping n'aboutit pas, il se peut que tu te sois emmêlé les pinceaux entre les cartes physiques, les cartes virtuelles, l'adressage... Vérifie bien chaque point en utilisant tes notes ou ton schéma.  
Il se peut aussi que les cartes de tes hyperviseurs ne soient pas "UP". Une petite commande `ifup <carte>` permet de les démarrer logiquement. Tu peux aussi rajouter l'instruction `allow-hotplug <carte>` dans ton fichier de configuration `/etc/network/interfaces`.
{:.alert-info}

Voilà, la conception du réseau de ton cluster est terminée.

Le schéma de ton infrastructure doit ressembler à ceci :

![](images/schema-infrastructure-reseau.png)

---

## 🌍 Pour aller plus loin

Dans cette section, nous allons créer un réseau dédié au cluster et un réseau dédié à la migration.

**Ces manipulations sont facultatives pour cette ressource, mais cela s'avère être un bon exercice pour manipuler les réseaux de ton cluster et comprendre un peu mieux les interactions entre les nœuds.**

### Organisation

Comme cité précédemment, l'organisation est le maître mot de toute configuration réussie.

Comme notre cluster est virtualisé, il est très facile de s'emmêler les pinceaux entre les différentes cartes et ce que l'on souhaite réaliser.

Voici un tableau qui permet de s'organiser au mieux pour réaliser ces configurations. Réaliser ce genre de document est primordial en entreprise.

| PVE1 |                   |                  |                   |       |       |                |                    |
| ---- | ----------------- | ---------------- | ----------------- | ----- | ----- | -------------- | ------------------ |
|      | Network Adapter   | Bridged          | 00:0C:29:81:90:FF | ens33 | vmbr0 | 10.10.10.45/24 | Management Network |
|      | Network Adapter 2 | Custom (VMnet10) | 00:0C:29:81:90:09 | ens35 |       | 10.10.11.45/24 | Storage Network    |
|      | Network Adapter 3 | Bridged          | 00:0C:29:81:90:13 | ens36 | vmbr1 |                | VM Network         |
|      | Network Adapter 4 | Custom (VMnet12) | 00:0C:29:81:90:1D | ens37 |       | 10.10.12.45/24 | Cluster Network    |
|      | Network Adapter 5 | Custom (VMnet13) | 00:0C:29:81:90:27 | ens38 |       | 10.10.13.45/24 | Migration Network  |
| PVE2 |                   |                  |                   |       |       |                |                    |
|      | Network Adapter   | Bridged          | 00:0C:29:8C:B8:54 | ens33 | vmbr0 | 10.10.10.46/24 | Management Network |
|      | Network Adapter 2 | Custom (VMnet10) | 00:0C:29:8C:B8:5E | ens35 |       | 10.10.11.46/24 | Storage Network    |
|      | Network Adapter 3 | Bridged          | 00:0C:29:8C:B8:68 | ens36 | vmbr1 |                | VM Network         |
|      | Network Adapter 4 | Custom (VMnet12) | 00:0C:29:8C:B8:72 | ens37 |       | 10.10.12.46/24 | Cluster Network    |
|      | Network Adapter 5 | Custom (VMnet13) | 00:0C:29:8C:B8:7C | ens38 |       | 10.10.13.46/24 | Migration Network  |
| PVE3 |                   |                  |                   |       |       |                |                    |
|      | Network Adapter   | Bridged          | 00:0C:29:CC:42:2C | ens33 | vmbr0 | 10.10.10.47/24 | Management Network |
|      | Network Adapter 2 | Custom (VMnet10) | 00:0C:29:CC:42:36 | ens34 |       | 10.10.11.47/24 | Storage Network    |
|      | Network Adapter 3 | Bridged          | 00:0C:29:CC:42:40 | ens35 | vmbr1 |                | VM Network         |
|      | Network Adapter 4 | Custom (VMnet12) | 00:0C:29:CC:42:4A | ens38 |       | 10.10.12.47/24 | Cluster Network    |
|      | Network Adapter 5 | Custom (VMnet13) | 00:0C:29:CC:42:54 | ens39 |       | 10.10.13.47/24 | Migration Network  |

Ajoute les cartes réseau à tes nœuds, puis configure-les avant de passer à la suite.

**PVE 1 :**

![](images/pve1-configuration-reseau.png)

**PVE 2 :**

![](images/pve2-configuration-reseau.png)

**PVE 3 :**

![](images/pve3-configuration-reseau.png)

### Réseau dédié au cluster

Nous avons indiqué comme bonne pratique qu'il est nécessaire de déployer un réseau spécialement pour la fonctionnalité de cluster, c'est-à-dire pour que **Corosync** maintienne une certaine stabilité entre les nœuds du cluster.

**Corosync** est très sensible aux fluctuations de latence, il nécessite un **réseau fiable** avec des latences inférieures à 5 millisecondes entre tous les nœuds pour fonctionner de manière fiable.

Actuellement et par défaut, le réseau utilisé pour cette fonctionnalité est le même que celui d'administration.

On aurait pu, lors de la création du cluster, utiliser les commandes `pvecm` plutôt que l'interface GUI, et indiquer alors un réseau spécifique pour le cluster : [Cluster Manager](https://pve.proxmox.com/wiki/Cluster_Manager).

Pour mettre en place ce réseau dédié, nous allons nous appuyer sur la documentation de Proxmox :

**Cluster Network**  
Tu trouveras ici le lien vers la documentation Proxmox pour réaliser cette configuration :  
[https://pve.proxmox.com/pve-docs/chapter-pvecm.html#_cluster_network](https://pve.proxmox.com/pve-docs/chapter-pvecm.html#_cluster_network)
{:.alert-info}

Avant de procéder à la modification, vérifie le réseau utilisé par le cluster (ici depuis le nœud `pve1`) :

```bash
pvecm status
```

Sortie :

```text
Cluster information
-------------------
Name:             LABOWILDER
Config Version:   3
Transport:        knet
Secure auth:      on

Quorum information
------------------
Date:             Thu Aug 15 09:22:24 2024
Quorum provider:  corosync_votequorum
Nodes:            3
Node ID:          0x00000001
Ring ID:          1.194
Quorate:          Yes

Votequorum information
----------------------
Expected votes:   3
Highest expected: 3
Total votes:      3
Quorum:           2
Flags:            Quorate

Membership information
----------------------
    Nodeid      Votes Name
0x00000001          1 10.10.10.45 (local)
0x00000002          1 10.10.10.46
0x00000003          1 10.10.10.47
```

Le réseau utilisé par Corosync est indiqué dans la section `Membership information`.

Sur un des nœuds du cluster, il suffit d'ouvrir le fichier `/etc/pve/corosync.conf` et de remplacer toutes les adresses des propriétés `ring0_addr` de tous les nœuds par les nouvelles adresses.

Dans un cluster Proxmox VE, le répertoire `/etc/pve` est synchronisé entre tous les nœuds du cluster.

Ainsi, si l'on modifie un fichier présent dans ce répertoire sur un des nœuds, la modification sera propagée sur tous les nœuds.

Cela est rendu possible car Proxmox utilise un système de fichiers de cluster `pmxcfs` pour distribuer de manière transparente la configuration du cluster à tous les nœuds du cluster.

Dans notre cas, le fichier `/etc/pve/corosync.conf` ressemble à cela (affiché depuis le nœud `pve1`) :

```bash
cat /etc/pve/corosync.conf
```

Sortie :

```text
logging {
  debug: off
  to_syslog: yes
}

nodelist {
  node {
    name: pve1
    nodeid: 1
    quorum_votes: 1
    ring0_addr: 10.10.12.45
  }
  node {
    name: pve2
    nodeid: 2
    quorum_votes: 1
    ring0_addr: 10.10.12.46
  }
  node {
    name: pve3
    nodeid: 3
    quorum_votes: 1
    ring0_addr: 10.10.12.47
  }
}

quorum {
  provider: corosync_votequorum
}

totem {
  cluster_name: LABOWILDER
  config_version: 3
  interface {
    linknumber: 0
  }
  ip_version: ipv4-6
  link_mode: passive
  secauth: on
  version: 2
}
```

Ensuite, sur chaque nœud (`pve1`, `pve2` et `pve3`), redémarre le service Corosync :

```bash
systemctl restart corosync.service
```

Puis vérifie la prise en compte du réseau dans la communication du cluster (ici depuis le nœud `pve1`) :

```bash
pvecm status
```

Sortie :

```text
Cluster information
-------------------
Name:             LABOWILDER
Config Version:   3
Transport:        knet
Secure auth:      on

Quorum information
------------------
Date:             Thu Aug 15 09:24:34 2024
Quorum provider:  corosync_votequorum
Nodes:            3
Node ID:          0x00000001
Ring ID:          1.1a5
Quorate:          Yes

Votequorum information
----------------------
Expected votes:   3
Highest expected: 3
Total votes:      3
Quorum:           2
Flags:            Quorate

Membership information
----------------------
    Nodeid      Votes Name
0x00000001          1 10.10.12.45 (local)
0x00000002          1 10.10.12.46
0x00000003          1 10.10.12.47
```

Les modifications ont bien été prises en compte, Corosync utilise désormais les adresses en `10.10.12._` pour la communication inter-nœuds.

### Réseau dédié à la migration

Tu peux aussi créer un réseau spécifiquement réservé à la fonctionnalité de migration des machines virtuelles et des conteneurs.

Par défaut, Proxmox VE utilise le réseau sur lequel la communication du cluster a lieu pour envoyer le trafic de migration.

Mais tu peux modifier ce comportement en modifiant le fichier `/etc/pve/datacenter.cfg` sur un des nœuds comme ceci :

```bash
cat /etc/pve/datacenter.cfg
```

Sortie :

```text
# use dedicated migration network
migration: secure,network=10.10.13.0/24
```

Il s'agit ici d'indiquer une adresse de réseau, et non d'interface !
{:.alert-warning}

Comme pour la configuration de Corosync, cette configuration est à réaliser seulement sur un nœud, et sera propagée aux autres nœuds immédiatement.

Pour info, la définition du paramètre `secure` permet de chiffrer les échanges lors de la migration (chiffrement AES), mais impacte les performances car elle nécessite une puissance de calcul importante.

Tu peux faire un test de migration pour valider la configuration.

Dans la capture d'écran ci-dessous, on voit bien que le réseau utilisé pour la migration est celui qui a été configuré :

![](images/migration-reseau-dedie.png)

### MAJ Schéma d'architecture

Nouveau schéma d'architecture :

![](images/schema-architecture-mise-a-jour.png)

---

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Quel est l'objectif principal de la segmentation réseau dans un cluster d'hyperviseurs ?", "options": ["Minimiser l'utilisation du CPU sur les serveurs", "Faciliter l'installation de nouvelles applications", "Améliorer la sécurité et les performances", "Réduire le coût du matériel réseau"], "correct": 2}, {"question": "Quelle technologie est utilisée pour isoler les différents types de trafic réseau dans un cluster Proxmox ?", "options": ["Proxy servers", "VLANs", "Virtual routers", "Firewalls"], "correct": 1}, {"question": "Quel type de réseau est typiquement dédié à la gestion du cluster Proxmox ?", "options": ["Réseau de stockage", "Réseau client", "Réseau de management", "Réseau public"], "correct": 2}, {"question": "Pourquoi est-il important d'avoir des noms de carte réseau cohérents lors de la migration des VMs dans un cluster ?", "options": ["Pour augmenter la vitesse de migration", "Pour assurer une configuration réseau correcte après la migration", "Pour réduire la consommation de bande passante des serveurs"], "correct": 1}, {"question": "Quelle affirmation est vraie concernant le réseau de migration à chaud dans Proxmox ?", "options": ["Il est utilisé exclusivement pour la sauvegarde des données", "Il connecte le cluster aux clients externes", "Il facilite la migration des machines virtuelles entre les nœuds sans interruption", "Il est le seul réseau qui permet l'accès à Internet"], "correct": 2}, {"question": "Quel problème peut survenir si le réseau d'administration du cluster est compromis ?", "options": ["Les machines virtuelles peuvent fonctionner plus lentement", "Les données sensibles et la configuration de l'hyperviseur peuvent être exposées", "La migration à chaud des VMs devient impossible"], "correct": 1}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

---

## 💪 Challenge

Pour ce challenge, ta mission est simplement de mettre en place l'architecture réseau abordée dans cette ressource :

* Un réseau dédié à l'administration du cluster
* Un réseau bridge réservé aux machines virtuelles
* Un réseau de stockage

Documente ensuite ton travail dans un document de type traitement de texte comportant :

* Le schéma de l'infrastructure réseau de ton cluster (depuis un logiciel de diagramme ou même un schéma dessiné à la main)
* Un plan d'adressage sous forme de tableau
* Les captures d'écran de la configuration réseau de chaque nœud, comme ceci :

![](images/exemple-configuration-reseau-noeud.png)

### 🧐 Critères de réussite

* Le schéma est compréhensible et pertinent
* Le plan d'adressage est cohérent et détaillé
* La configuration réseau des différents nœuds du cluster correspond bien à la configuration indiquée dans ton schéma et ton tableau
