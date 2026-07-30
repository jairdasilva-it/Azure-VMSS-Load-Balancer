# Azure Virtual Machine Scale Set (VMSS) avec Azure Load Balancer

## 🎯 Objectif

Déployer et configurer un **Azure Virtual Machine Scale Set (VMSS)** composé de deux serveurs Windows afin de mettre en place une infrastructure hautement disponible derrière un **Azure Standard Load Balancer**.

Chaque machine virtuelle héberge un serveur Web **IIS** affichant une page différente afin de démontrer le bon fonctionnement de la répartition de charge.

Ce projet a été réalisé dans le cadre de ma préparation à la certification **Microsoft Azure AZ-104** afin de développer mes compétences en administration Azure, en équilibrage de charge, en haute disponibilité et en gestion des infrastructures Cloud.

---

## 💻 Technologies utilisées

- Microsoft Azure
- Azure Virtual Machine Scale Set (VMSS)
- Azure Standard Load Balancer
- Azure Virtual Network (VNet)
- Azure Network Security Group (NSG)
- Windows Server 2025
- IIS (Internet Information Services)
- Remote Desktop Protocol (RDP)
- PowerShell
- HTTP

---

## 🏗️ Architecture

```text
                           Internet
                               │
                               ▼
                 Azure Standard Load Balancer
                               │
                 ┌─────────────┴─────────────┐
                 │                           │
                 ▼                           ▼
        VMSS Instance 0              VMSS Instance 1
      Windows Server 2025          Windows Server 2025
              IIS                         IIS
   "Hello from Instance 0"      "Hello from Instance 1"
```

---

## 🎯 Résultat

Grâce au déploiement du Virtual Machine Scale Set :

- deux machines virtuelles Windows Server ont été déployées ;
- les instances sont intégrées au Backend Pool du Load Balancer ;
- IIS est installé et configuré sur chaque serveur ;
- chaque instance affiche une page Web différente ;
- les connexions RDP sont réalisées à travers les règles NAT du Load Balancer ;
- le Load Balancer répartit les requêtes HTTP entre les deux machines virtuelles ;
- la Health Probe vérifie la disponibilité des serveurs Web.

Les tests réalisés montrent que le rafraîchissement de la page Web alterne correctement entre **Instance 0** et **Instance 1**, confirmant ainsi le bon fonctionnement de la répartition de charge.

---

## 👤 Auteur

**Jair Da Silva**

Technicien Systèmes & Réseaux | Support IT N1/N2 | Microsoft Azure

GitHub : https://github.com/jairdasilva-it

LinkedIn : https://www.linkedin.com/in/jair-da-silva-6b14aa278

---

# 🚀 Étapes du projet

## 1️⃣ Création du Virtual Network

- Création du réseau virtuel Azure
- Configuration de l'espace d'adressage
- Création du sous-réseau destiné au VM Scale Set
- Vérification du déploiement

---

## 2️⃣ Création du Network Security Group

- Création du Network Security Group
- Association du NSG au réseau du VM Scale Set
- Configuration des règles de sécurité
- Ajout d'une règle entrante autorisant le protocole RDP
- Vérification de la connectivité distante

---

## 3️⃣ Déploiement du Virtual Machine Scale Set

- Création du Virtual Machine Scale Set
- Utilisation de Windows Server 2025
- Déploiement de deux instances
- Vérification de l'état des machines virtuelles
- Intégration des instances au réseau virtuel

---

## 4️⃣ Configuration de l'Azure Load Balancer

- Déploiement d'un Azure Standard Load Balancer
- Configuration de l'adresse IP publique
- Configuration du Backend Pool
- Configuration de la Health Probe sur le port TCP 80
- Création de la règle de répartition de charge HTTP
- Configuration des règles NAT entrantes pour l'accès RDP

---

## 5️⃣ Connexion aux instances

- Connexion à chaque machine virtuelle par RDP
- Utilisation de l'adresse IP publique du Load Balancer
- Utilisation de ports NAT différents pour chaque instance
- Validation de l'accès administratif aux serveurs

---

## 6️⃣ Installation d'IIS

Installation du rôle Web Server sur les deux instances à l'aide de PowerShell :

```powershell
Install-WindowsFeature -Name Web-Server -IncludeManagementTools
```

- Installation d'Internet Information Services
- Vérification du fonctionnement du service Web
- Personnalisation de la page d'accueil de chaque serveur

---

## 7️⃣ Personnalisation des pages Web

La première instance affiche :

```text
Hello from Instance 0
```

La seconde instance affiche :

```text
Hello from Instance 1
```

Cette personnalisation permet d'identifier facilement le serveur qui répond à chaque requête HTTP.

---

## 8️⃣ Validation de la répartition de charge

- Ouverture de l'adresse IP publique du Load Balancer dans un navigateur
- Vérification de l'affichage de la page Web
- Actualisation répétée de la page
- Observation de l'alternance entre Instance 0 et Instance 1
- Validation du fonctionnement du Backend Pool et de la Health Probe

---

# 📸 Captures d'écran

## 1. Déploiement du Virtual Network

Validation du déploiement du réseau virtuel Azure.

![Déploiement du Virtual Network](01-vnet-deployment-success.png)

---

## 2. Vue d'ensemble du Virtual Network

Présentation de la configuration du réseau virtuel et de son sous-réseau.

![Vue d'ensemble du Virtual Network](02-vnet-overview.png)

---

## 3. Déploiement du Network Security Group

Validation du déploiement du Network Security Group.

![Déploiement du Network Security Group](03-nsg-deployment-success.png)

---

## 4. Vue d'ensemble du Network Security Group

Présentation de la configuration générale du NSG.

![Vue d'ensemble du Network Security Group](04-nsg-overview.png)

---

## 5. Déploiement du Virtual Machine Scale Set

Validation du déploiement du VM Scale Set.

![Déploiement du Virtual Machine Scale Set](05-vmss-deployment-success.png)

---

## 6. Vue d'ensemble du Virtual Machine Scale Set

Présentation des propriétés générales du VM Scale Set.

![Vue d'ensemble du Virtual Machine Scale Set](06-vmss-overview.png)

---

## 7. Vérification des instances

Les deux instances Windows Server sont déployées et en cours d'exécution.

![Instances du Virtual Machine Scale Set](07-vmss-instances.png)

---

## 8. Vue d'ensemble du Load Balancer

Présentation de l'Azure Standard Load Balancer associé au VM Scale Set.

![Vue d'ensemble du Load Balancer](08-load-balancer-overview.png)

---

## 9. Validation d'IIS sur l'Instance 0

Le serveur IIS de la première instance affiche correctement la page personnalisée.

```text
Hello from Instance 0
```

![Test IIS sur l'Instance 0](09-instance-0-iis-test.png)

---

## 10. Validation d'IIS sur l'Instance 1

Le serveur IIS de la seconde instance affiche correctement la page personnalisée.

```text
Hello from Instance 1
```

![Test IIS sur l'Instance 1](10-instance-1-iis-test.png)

---

## 11. Validation du Load Balancer avec l'Instance 0

Le Load Balancer transmet une requête HTTP à la première instance.

![Load Balancer vers l'Instance 0](11-load-balancer-instance-0.png)

---

## 12. Validation du Load Balancer avec l'Instance 1

Après actualisation de la page, le Load Balancer transmet une nouvelle requête HTTP à la seconde instance.

![Load Balancer vers l'Instance 1](12-load-balancer-instance-1.png)

---

# 🔧 Dépannage réalisé

Lors des premiers tests, les connexions RDP vers les instances du VM Scale Set ne fonctionnaient pas malgré la présence des règles NAT sur le Load Balancer.

L'analyse de la configuration a permis d'identifier que le Network Security Group associé au sous-réseau du VM Scale Set ne possédait pas de règle entrante autorisant le trafic RDP.

La résolution a consisté à :

- ajouter une règle entrante dans le NSG ;
- autoriser le protocole TCP ;
- autoriser le port de destination 3389 ;
- vérifier la priorité de la règle ;
- tester à nouveau les connexions RDP.

Après l'ajout de cette règle, l'accès aux deux instances a fonctionné correctement.

---

# ✅ Validation

Les éléments suivants ont été testés et validés :

- déploiement du Virtual Network ;
- déploiement du Network Security Group ;
- déploiement du Virtual Machine Scale Set ;
- fonctionnement des deux instances Windows Server ;
- connexion RDP à travers les règles NAT ;
- installation d'IIS sur les deux machines virtuelles ;
- personnalisation des pages Web ;
- fonctionnement de la Health Probe ;
- intégration des instances au Backend Pool ;
- fonctionnement de la règle de répartition de charge ;
- accès HTTP via l'adresse IP publique ;
- distribution des requêtes entre les deux instances.

---

# 📚 Ce que j'ai appris

Ce projet m'a permis d'apprendre à :

- déployer un Azure Virtual Machine Scale Set ;
- administrer plusieurs instances Windows Server ;
- configurer un Azure Standard Load Balancer ;
- créer et configurer un Backend Pool ;
- configurer une Health Probe ;
- créer une règle de répartition de charge ;
- utiliser des règles NAT pour administrer plusieurs machines virtuelles ;
- installer IIS à l'aide de PowerShell ;
- personnaliser le contenu Web de plusieurs serveurs ;
- tester une infrastructure de répartition de charge ;
- diagnostiquer un problème de connectivité RDP ;
- identifier une règle manquante dans un Network Security Group ;
- valider le fonctionnement complet d'une infrastructure Azure.

---

# 💼 Compétences démontrées

- Déploiement d'un Azure Virtual Machine Scale Set
- Administration de machines virtuelles Azure
- Configuration d'un Azure Standard Load Balancer
- Configuration d'un Backend Pool
- Configuration d'une Health Probe
- Création de règles de répartition de charge
- Configuration de règles NAT entrantes
- Administration d'un Azure Virtual Network
- Administration d'un Network Security Group
- Configuration de règles de sécurité réseau
- Administration de Windows Server 2025
- Installation et configuration d'IIS
- Utilisation de PowerShell
- Administration à distance avec RDP
- Mise en place d'une infrastructure hautement disponible
- Validation de la distribution du trafic HTTP
- Diagnostic et résolution de problèmes réseau
- Préparation à la certification Microsoft Azure AZ-104
