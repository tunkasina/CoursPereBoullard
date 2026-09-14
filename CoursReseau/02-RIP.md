# Séance 2 — Routage Dynamique (RIP)

## 1. Objectifs de la séance
- Comprendre les limites du routage statique (maintenance, absence de tolérance aux pannes).
- Découvrir les protocoles à vecteur de distance et le protocole RIP (Routing Information Protocol v2).
- Configurer RIP sur les routeurs Cisco et analyser la convergence de la table de routage.
- Étudier le mécanisme d'ICMP Redirect.

---

## 2. Déroulement Pédagogique

### Étape A : Passage au Tableau (Conception)
1. **Rappel théorique (15 min) :**
   - Qu'est-ce qu'une table de routage ? Comment un routeur choisit-il le meilleur chemin (Métrique / Nombre de sauts) ?
   - Pourquoi le routage statique ne passe pas à l'échelle sur un grand réseau ?
   - Présentation de RIPv2 (multicast `224.0.0.9`, mise à jour toutes les 30s).
2. **Exercice au tableau :**
   - Dessiner la topologie de la salle avec les interconnexions entre routeurs.
   - Écrire au tableau les commandes de routage statique équivalentes, puis montrer comment RIP simplifie la configuration.

### Étape B : Réalisation Pratique (Salle 103)
1. **Suppression des routes statiques :**
   - Nettoyage des anciennes configurations `ip route` sur les routeurs.
2. **Activation de RIPv2 :**
   - Passage en mode configuration routeur (`router rip`).
   - Déclaration des réseaux directement connectés (`network`).
3. **Vérification de la convergence :**
   - Utilisation de `show ip route` (les routes apprises par RIP portent la lettre **R**).
   - Utilisation de `show ip protocols`.
4. **Test de résilience :**
   - Coupure d'un lien entre routeurs et observation du basculement (temps de convergence).

---

## 3. Configurations Techniques

### A. Activation de RIPv2 sur un routeur Cisco
```cisco
enable
configure terminal

router rip
 version 2
 no auto-summary
 network 192.168.1.0
 network 192.168.2.0
```

### B. Commandes de Vérification
```cisco
show ip route        ! Vérifier la présence des routes 'R'
show ip protocols    ! Affirmer les timers, métriques et interfaces RIP
debug ip rip         ! Observer les paquets de mise à jour RIP en temps réel
```

### C. Démo ICMP Redirect (Poste client Linux)
```bash
# Ajouter une route spécifique pour forcer un redirect
sudo ip route add 192.168.1.64 via 192.168.1.254

# Lancer Wireshark pour capturer les messages ICMP Redirection (Type 5)
```

---

## 4. Pièges Fréquents & Troubleshooting
1. **Oubli de `version 2`** : RIPv1 utilise du broadcast et ignore les masques de sous-réseau (VLSM). RIPv2 est obligatoire pour notre plan d'adressage /26.
2. **Oubli du `network`** : Un réseau non déclaré dans le bloc `router rip` ne sera pas annoncé aux voisins.
3. **`no auto-summary`** : Indispensable pour éviter la summarisation automatique sur les frontières de classes (classful routing).
