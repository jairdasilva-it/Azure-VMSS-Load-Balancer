# Azure Virtual Machine Scale Set (VMSS) avec Azure Load Balancer

## 🎯 Objectif

Déployer et configurer un **Azure Virtual Machine Scale Set (VMSS)** composé de deux serveurs Windows afin de mettre en place une infrastructure **hautement disponible** derrière un **Azure Standard Load Balancer**.

Chaque machine virtuelle héberge un serveur **IIS** affichant une page différente afin de démontrer le bon fonctionnement de la répartition de charge.

Ce projet a été réalisé dans le cadre de ma préparation à la certification **Microsoft Azure AZ-104** afin de développer mes compétences en administration Azure, en haute disponibilité, en équilibrage de charge et en déploiement d'infrastructures Cloud.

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

- deux machines virtuelles Windows Server sont déployées automatiquement ;
- l'administration à distance est réalisée via les règles NAT du Load Balancer ;
- IIS est installé sur chaque serveur ;
- le Load Balancer répartit automatiquement les requêtes HTTP entre les deux machines virtuelles ;
- l'infrastructure est hautement disponible et facilement extensible.

Les tests réalisés montrent que le rafraîchissement de la page Web alterne correctement entre **Instance 0** et **Instance 1**, validant ainsi le bon fonctionnement de la répartition de charge.

---

## 👤 Auteur

**Jair Da Silva**

Technicien Systèmes & Réseaux | Support IT N1/N2 | Microsoft Azure

GitHub : https://github.com/jairdasilva-it

LinkedIn : https://www.linkedin.com/in/jair-da-silva-6b14aa278

---

# 🚀 Étapes du projet

## 1️⃣ Création du Virtual Network

- Création du Virtual Network
- Configuration du sous-réseau destiné au VM Scale Set

---

## 2️⃣ Création du Network Security Group

- Création du NSG
- Configuration des règles de sécurité
- Ajout d'une règle RDP pour l'administration des machines virtuelles

---

## 3️⃣ Déploiement du Virtual Machine Scale Set

- Déploiement d'un VM Scale Set
- Création de deux machines virtuelles Windows Server
- Vérification du bon fonctionnement des instances

---

## 4️⃣ Configuration de l'Azure Load Balancer

- Configuration du Backend Pool
- Configuration de la Health Probe
- Création de la règle de répartition de charge
- Configuration des règles NAT pour l'accès RDP

---

## 5️⃣ Installation d'IIS

- Installation du rôle Web Server (IIS)
- Personnalisation de la page Web sur chaque machine virtuelle

---

## 6️⃣ Validation de la répartition de charge

- Connexion au Load Balancer via son adresse IP publique
- Rafraîchissement de la page Web
- Vérification de l'alternance entre les deux serveurs

---

# 📸 Captures d'écran

## 1. Déploiement du Virtual Network

Création du réseau virtuel Azure.

![Virtual Network](screenshots/01-vnet-deployment-success.png)

---

## 2. Vue d'ensemble du Virtual Network

Présentation de la configuration du réseau virtuel.

![VNet Overview](screenshots/02-vnet-overview.png)

---

## 3. Déploiement du Network Security Group

Création du NSG.

![NSG Deployment](screenshots/03-nsg-deployment-success.png)

---

## 4. Vue d'ensemble du Network Security Group

Présentation de la configuration du NSG.

![NSG Overview](screenshots/04-nsg-overview.png)

---

## 5. Déploiement du Virtual Machine Scale Set

Création du VM Scale Set.

![VMSS Deployment](screenshots/05-vmss-deployment-success.png)

---

## 6. Vue d'ensemble du VM Scale Set

Présentation des paramètres généraux.

![VMSS Overview](screenshots/06-vmss-overview.png)

---

## 7. Vérification des instances

Les deux machines virtuelles sont correctement déployées.

![VMSS Instances](screenshots/07-vmss-instances.png)

---

## 8. Configuration du Load Balancer

Présentation de la configuration de l'Azure Standard Load Balancer.

![Load Balancer](screenshots/08-load-balancer-overview.png)

---

## 9. Validation d'IIS sur l'Instance 0

Le serveur Web de la première machine virtuelle fonctionne correctement.

![Instance 0](screenshots/09-instance-0-iis-test.png)

---

## 10. Validation d'IIS sur l'Instance 1

Le serveur Web de la seconde machine virtuelle fonctionne correctement.

![Instance 1](screenshots/10-instance-1-iis-test.png)

---

## 11. Validation du Load Balancer - Instance 0

Le Load Balancer redirige la requête vers l'Instance 0.

![Load Balancer Instance 0](screenshots/11-load-balancer-instance-0.png)

---

## 12. Validation du Load Balancer - Instance 1

Après actualisation de la page, le Load Balancer redirige la requête vers l'Instance 1.

![Load Balancer Instance 1](screenshots/12-load-balancer-instance-1.png)

---

# 💼 Compétences démontrées

- Déploiement d'un Azure Virtual Machine Scale Set (VMSS)
- Administration de machines virtuelles Azure
- Configuration d'un Azure Standard Load Balancer
- Configuration d'un Backend Pool
- Configuration d'une Health Probe
- Création de règles de répartition de charge
- Configuration de règles NAT pour l'accès RDP
- Administration d'un Network Security Group (NSG)
- Installation d'Internet Information Services (IIS)
- Validation d'une architecture hautement disponible
- Dépannage des règles réseau (NSG)
- Préparation à la certification Microsoft AZ-104
