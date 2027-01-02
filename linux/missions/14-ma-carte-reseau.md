# Mission 14 – Ma carte réseau

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Réseau | ★★ | 30 min | 02/01/2027 | ✅ Fait · ⬜ Validé |

## 🎯 Objectif
Relever la configuration réseau de la machine et tester la connectivité, couche par couche.

## 🛠️ Réalisation pas à pas
```bash
ip a                                     # 1. interfaces, adresse IPv4, masque, MAC
ip route                                 # 2. passerelle par défaut
cat /etc/resolv.conf                     # 3. serveur DNS
ping -c 4 172.16.218.133                 # 4. ma propre interface
ping -c 4 172.16.218.2                   #    la passerelle
ping -c 4 8.8.8.8                        #    une adresse sur Internet
ping -c 4 debian.org                     #    un nom (teste aussi le DNS)
```

## 📊 Résultats
| Élément | Valeur |
|---|---|
| Interface | `ens33` |
| IPv4 / masque | `172.16.218.133/24` |
| MAC | `00:0c:29:8d:c8:0a` |
| Passerelle | `172.16.218.2` |
| DNS | `172.16.218.2` |
| Ping interface | OK (0 % de perte) |
| Ping passerelle | OK (0 % de perte) |
| Ping 8.8.8.8 | OK (0 % de perte) |
| Ping debian.org | OK (0 % de perte) |

## 📸 Preuves
![Configuration réseau](../captures/m14-preuve1.png)
![Les quatre tests de connectivité](../captures/m14-preuve2.png)

## ✅ Critère de réussite
Tableau rempli et cohérent ✔ · explication : si le ping vers `8.8.8.8` marche mais pas celui vers `debian.org`, la connexion à Internet fonctionne et le problème vient très probablement de la résolution des noms (DNS).

## ⚠️ Difficultés rencontrées
- Mes premiers tests ne couvraient ni ma propre interface ni la passerelle : je les ai refaits dans l'ordre.

## 💡 Ce que j'ai retenu
- Tester du plus proche au plus lointain permet de situer la panne.
- `/24` correspond au masque `255.255.255.0`.
