# Séance 3 — NAT & PAT (Network Address Translation)

## 1. Objectifs de la séance
- Comprendre la pénurie d'adresses IPv4 et la nécessité de séparer les réseaux privés (RFC 1918) des réseaux publics.
- Distinguer NAT Statique, NAT Dynamique (Pool) et NAT Surchargé (PAT - Port Address Translation / Overload).
- Configurer le NAT sur un routeur Cisco pour interconnecter un réseau d'entreprise et un FAI (ISP).
- Vérifier les tables de traduction NAT.

---

## 2. Déroulement Pédagogique

### Étape A : Passage au Tableau (Conception)
1. **Rappel théorique (15 min) :**
   - Adressage IP privé vs public.
   - Comment un paquet d'un réseau privé (`192.168.x.x`) peut-il naviguer sur Internet (`199.10.x.x`) ?
   - Explication de la traduction d'adresse (Source NAT) et de port (PAT / Overload).
2. **Exercice au tableau :**
   - Schéma avec LAN Entreprise A (`192.168.1.0/24`), Routeur NAT, Réseau FAI (ISP `199.10.2.0/24`) et Serveur Web public.
   - Définition des interfaces `inside` (interne) et `outside` (externe).

### Étape B : Réalisation Pratique (Salle 103)
1. **Topologie sur Packet Tracer :**
   - Mise en place du LAN, du routeur frontalier (NAT) et du cloud FAI.
2. **Configuration des interfaces NAT :**
   - Marquer les interfaces locales avec `ip nat inside` et l'interface vers le FAI avec `ip nat outside`.
3. **Mise en œuvre du NAT Statique & Dynamique (Overload) :**
   - Configuration d'une IP publique fixe pour un serveur interne.
   - Configuration d'un pool d'IPs publiques avec `overload` pour les postes du LAN.
4. **Vérification :**
   - Test de ping / accès web depuis le LAN vers le FAI.
   - Analyse avec `show ip nat translations`.

---

## 3. Plan d'Adressage de l'Exercice NAT

| Zone | Réseau / Plage | Rôle |
|------|----------------|------|
| Entreprise A | `192.168.1.0/24` | LAN interne de l'entreprise |
| Plage Publique A | `199.10.1.8/29` | IPs publiques allouées pour le NAT |
| Réseau FAI (ISP) | `199.10.2.0/24` | WAN / Internet (DNS sur `.4`, passerelle `.254`) |

---

## 4. Configurations Techniques

### A. Marquage des Interfaces
```cisco
enable
configure terminal

interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 ip nat inside
 no shutdown

interface Serial0/0/0
 ip address 199.10.2.1 255.255.255.0
 ip nat outside
 no shutdown
```

### B. NAT Statique (Pour un serveur interne accessible de l'extérieur)
```cisco
! Traduit l'IP privée du serveur web vers une IP publique fixe
ip nat inside source static 192.168.1.4 199.10.1.9
```

### C. NAT Dynamique avec Surcharge (PAT / Overload pour les postes)
```cisco
! 1. Définition des postes autorisés via une ACL
access-list 1 permit 192.168.1.0 0.0.0.255

! 2. Définition du pool d'adresses publiques
ip nat pool ENT-A 199.10.1.11 199.10.1.14 netmask 255.255.255.248

! 3. Association ACL + Pool avec PAT (overload)
ip nat inside source list 1 pool ENT-A overload
```

### D. Commandes de Vérification
```cisco
show ip nat translations      ! Affiche la table active des correspondances IP/Port
show ip nat statistics        ! Statistiques d'utilisation du NAT
debug ip nat detailed         ! Suivi détaillé des traductions en temps réel
```

---

## 5. Pièges Fréquents & Troubleshooting
1. **Oubli des commandes `ip nat inside` / `ip nat outside`** sur les bonnes interfaces : sans cela, le routeur ignore le trafic à traduire.
2. **Inversion des rôles** dans la règle statique : `ip nat inside source static <IP_Privée> <IP_Publique>`.
3. **Oubli du mot-clé `overload`** : si le nombre d'IPs du pool est inférieur au nombre de machines du LAN, la traduction échouera dès la deuxième machine simultanée.
4. **Route par défaut manquante** vers le FAI : le routeur NAT doit savoir où envoyer les paquets sortants (`ip route 0.0.0.0 0.0.0.0 Serial0/0/0`).
