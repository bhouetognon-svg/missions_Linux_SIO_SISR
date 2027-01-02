# Mission 11 – Installer des logiciels avec apt

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Mécanicien | ★ | 20 min | 01/01/2027 | ✅ Fait · ⬜ Validé |

## 🎯 Objectif
Gérer les paquets : mettre à jour, chercher, installer, supprimer.

## 🛠️ Réalisation pas à pas
```bash
sudo apt update                          # 1. mettre à jour la liste des paquets
sudo apt upgrade                         #    installer les nouvelles versions
apt search tree                          # 2. chercher un paquet et lire sa description
apt show tree
sudo apt install -y tree htop curl       # 3. installer en une seule commande
which tree                               # 4. première vérification
dpkg -l tree                             #    seconde vérification : « ii »
tree ~/labo
apt list --upgradable                    # 5. paquets pouvant être mis à jour
sudo apt remove -y htop                  # 6. désinstaller puis réinstaller
sudo apt install -y htop
```

## 📊 Résultats
- `dpkg -l tree` indique `ii`, version 2.2.1-1.
- `tree ~/labo` : 4 répertoires et 8 fichiers.
- `apt list --upgradable` n'affiche aucun paquet après la mise à jour.
- `htop` a été supprimé puis réinstallé.

## 📸 Preuves
![apt update et apt upgrade](../captures/m11-preuve1.png)
![Description du paquet tree](../captures/m11-preuve2.png)
![Historique avec l'installation](../captures/m11-preuve3.png)
![Vérification et utilisation de tree](../captures/m11-preuve4.png)
![Suppression de htop](../captures/m11-preuve5.png)
![Réinstallation de htop](../captures/m11-preuve6.png)

## ✅ Critère de réussite
`tree ~/labo` fonctionne ✔ · `dpkg -l tree` indique `ii` ✔ · explication : `apt update` rafraîchit le catalogue des paquets, `apt upgrade` installe les nouvelles versions. Le premier se lance avant le second.

## ⚠️ Difficultés rencontrées
- `apt search tree` renvoie une très longue liste : il faut la parcourir page par page.

## 💡 Ce que j'ai retenu
- `apt show` permet de lire la description d'un paquet avant de l'installer.
- `apt remove` désinstalle un paquet ; `dpkg -l` permet de vérifier son état.
