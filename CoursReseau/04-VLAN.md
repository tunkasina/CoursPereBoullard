# Séance 4 — VLANs & Router-on-a-stick

## 1. Objectifs de la séance
- Comprendre la segmentation de niveau 2 (couche liaison) grâce aux VLANs (Virtual Local Area Networks - IEEE 802.1Q).
- Configurer des ports d'accès (Access) et des ports interconnectés (Trunk) sur des switches Cisco.
- Mettre en œuvre le routage inter-VLAN (Router-on-a-stick) avec un routeur unique et des sous-interfaces.
- Prouver l'isolation des flux de niveau 2.

---

## 2. Déroulement Pédagogique

### Étape A : Passage au Tableau (Conception)
1. **Rappel théorique (15 min) :**
   - Qu'est-ce qu'un domaine de broadcast ? Pourquoi saturer un switch avec tous les PCs du même réseau pose problème ?
   - Principe des VLANs : étiquetage (tagging) des trames Ethernet (en-tête 802.1Q).
   - Différence entre port **Access** (pour les machines) et port **Trunk** (pour transporter plusieurs VLANs entre switches/routeur).
   - Concept du *Router-on-a-stick* : une seule interface physique divisée en sous-interfaces virtuelles.
2. **Exercice au tableau :**
   - Schéma de 2 switches interconnectés, répartissant les machines entre le VLAN 10 (Admin) et le VLAN 20 (Production).
   - Représentation du routeur connecté en Trunk.

### Étape B : Réalisation Pratique (Salle 103)
1. **TP4.1 — 1 Switch, 2 VLANs :**
   - Création des VLANs 10 et 20 sur un switch.
   - Affectation des ports d'accès.
   - Vérification : un PC du VLAN 10 ne peut pas pinguer un PC du VLAN 20 (isolation L2).
2. **TP4.2 — 2 Switches reliés par un Trunk :**
   - Configuration du port d'interconnexion en mode Trunk (802.1Q).
   - Vérification de la propagation des VLANs.
3. **TP4.3 — Router-on-a-stick :**
   - Configuration des sous-interfaces sur le routeur (`FastEthernet0/0.10` et `FastEthernet0/0.20`).
   - Association du tag 802.1Q (`encapsulation dot1Q`).
   - Test de communication inter-VLAN à travers le routeur.

---

## 3. Configurations Techniques

### A. Configuration des VLANs sur un Switch Cisco
```cisco
enable
configure terminal

! Création des VLANs
vlan 10
 name Administration
vlan 20
 name Production

! Configuration des ports d'accès
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10

interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20

! Configuration du port Trunk (vers un autre switch ou un routeur)
interface FastEthernet0/24
 switchport mode trunk
```

### B. Configuration du Router-on-a-stick
```cisco
enable
configure terminal

! L'interface physique doit être levée mais sans adresse IP
interface FastEthernet0/0
 no shutdown

! Sous-interface pour le VLAN 10
interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

! Sous-interface pour le VLAN 20
interface FastEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

### C. Commandes de Vérification
```cisco
show vlan brief         ! Liste les VLANs et les ports associés
show interfaces trunk   ! Vérifie l'état et les VLANs autorisés sur les trunks
show ip route           ! Vérifie la présence des sous-réseaux connectés via les sous-interfaces
```

---

## 4. Pièges Fréquents & Troubleshooting
1. **Oubli du mode Trunk** sur le port du switch relié au routeur : le trafic taggé sera rejeté.
2. **Oubli du `no shutdown`** sur l'interface physique du routeur : les sous-interfaces resteront down.
3. **Erreur de syntaxe dans l'encapsulation** : `encapsulation dot1Q 10` (le numéro doit correspondre exactement à l'ID du VLAN).
4. **Passerelle manquante** sur les postes clients : pour joindre un autre VLAN, le PC doit obligatoirement pointer vers l'adresse IP de la sous-interface du routeur.
