# Séance 1 — DHCP et Relais DHCP

## 1. Objectifs de la séance
- Comprendre le fonctionnement du protocole DHCP (Dynamic Host Configuration Protocol) au niveau OSI (ports UDP 67/68, messages DORA : Discover, Offer, Request, ACK).
- Configurer un serveur DHCP sous Linux (`isc-dhcp-server`).
- Configurer un agent relais DHCP (`ip helper-address`) sur un routeur Cisco pour interconnecter des sous-réseaux isolés.
- Mettre en œuvre la topologie de la salle 103 (4 sous-réseaux /26).

---

## 2. Déroulement Pédagogique

### Étape A : Passage au Tableau (Conception)
1. **Rappel théorique (15 min) :**
   - Comment un client sans adresse IP contacte-t-il le réseau ? (Broadcast `255.255.255.255` sur le port 67).
   - Pourquoi un routeur bloque-t-il le broadcast par défaut ?
   - Présentation de la topologie de la Salle 103 (4 rangées = 4 sous-réseaux).
2. **Exercice au tableau :**
   - Les étudiants viennent dessiner le schéma de la salle, placer le serveur DHCP dans le Groupe 1 et les routeurs intermédiaires.
   - Calcul des masques et des plages d'adresses IP pour chaque sous-réseau.

### Étape B : Réalisation Pratique (Salle 103)
1. **Brassage et Câblage :**
   - Connexion des PCs aux switches par rangée.
   - Connexion des switches aux interfaces des routeurs Cisco 1841.
   - Câblage du lien inter-routeurs vers le routeur central.
2. **Configuration Routeurs Cisco :**
   - Attribution des adresses IP des interfaces locales.
   - Configuration de l'agent relais (`ip helper-address`).
3. **Configuration Serveur DHCP (Debian) :**
   - Installation et paramétrage de `isc-dhcp-server`.
   - Édition de `/etc/dhcp/dhcpd.conf`.
4. **Vérification :**
   - Capture de trafic Wireshark pour observer les échanges DORA.

---

## 3. Plan d'Adressage — Salle 103

| Sous-réseau / Groupe | Plage IP | Passerelle (Gateway) | Rôle |
|----------------------|----------|----------------------|------|
| `192.168.1.0/26`     | `.1 - .62` | `.1`                 | Groupe 1 (Serveur DHCP sur `.62`) |
| `192.168.1.64/26`    | `.65 - .126` | `.65`              | Groupe 2 |
| `192.168.1.128/26`   | `.129 - .190` | `.129`            | Groupe 3 |
| `192.168.1.192/26`   | `.193 - .254` | `.193`            | Groupe 4 |

Routeur central : interconnecte les 4 groupes via `192.168.2.0/24`.

---

## 4. Configurations Techniques

### A. Configuration d'une interface routeur Cisco (Passerelle & Relay)
```cisco
enable
configure terminal

! Interface vers le sous-réseau du Groupe 2
interface FastEthernet0/0
 ip address 192.168.1.65 255.255.255.192
 no shutdown
 ! Redirection des requêtes DHCP vers le serveur central
 ip helper-address 192.168.1.62

! Interface vers le routeur central
interface FastEthernet0/1
 ip address 192.168.2.2 255.255.255.0
 no shutdown
```

### B. Configuration du Serveur DHCP (Debian - `/etc/dhcp/dhcpd.conf`)
```dhcp
default-lease-time 600;
max-lease-time 7200;
authoritative;

option domain-name "salle103.local";
option domain-name-servers 192.168.1.1, 192.168.1.65;

subnet 192.168.1.0 netmask 255.255.255.192 {
  range 192.168.1.10 192.168.1.50;
  option routers 192.168.1.1;
}

subnet 192.168.1.64 netmask 255.255.255.192 {
  range 192.168.1.70 192.168.1.110;
  option routers 192.168.1.65;
}
```

---

## 5. Pièges Fréquents & Troubleshooting
1. **Oubli de `no shutdown`** sur les interfaces routeur.
2. **`ip helper-address` mal placé** : doit être positionné sur l'interface *côté client*, et non côté serveur.
3. **VM en mode NAT** sous VirtualBox/Proxmox : le serveur DHCP ne recevra pas les broadcasts de la salle. Utiliser impérativement le mode **Bridge (Pont)**.
4. **Service DHCP arrêté** : vérifier avec `sudo systemctl status isc-dhcp-server`.
