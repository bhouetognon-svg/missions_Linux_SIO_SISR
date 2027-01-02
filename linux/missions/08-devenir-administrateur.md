# Mission 08 – Devenir administrateur

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Gardien | ★★ | 20 min | 31/12/2026 | ✅ Fait · ⬜ Validé |

## 🎯 Objectif
Comprendre la différence entre root, `su` et `sudo`, et obtenir les droits d'administration.

## 🛠️ Réalisation pas à pas
```bash
sudo whoami                              # 1. échec : « sudo : commande introuvable » (sudo n'est pas installé)
su -                                     #    passer root (mot de passe de root)
apt update && apt install sudo           #    installer sudo (en root)
usermod -aG sudo mj_etudiante            # 2. ajouter mon compte au groupe sudo (en root)
exit                                     #    revenir à mon compte, puis se reconnecter
id                                       # 3. le groupe 27(sudo) apparaît
sudo whoami                              #    répond : root
sudo -l                                  # 4. (ALL : ALL) ALL
cat /etc/shadow                          # 5. Permission non accordée
sudo cut -d: -f1 /etc/shadow             #    avec sudo : liste des noms de comptes
```

### Différences entre `su` et `sudo`
- `su -` : on devient root avec le **mot de passe de root**, et on reste root tant qu'on n'a pas tapé `exit`.
- `sudo commande` : on exécute **une seule commande** en root avec **son propre mot de passe**, et `sudo` la trace dans les journaux.

## 📊 Résultats
- `id` affiche `27(sudo)` parmi mes groupes.
- `sudo whoami` répond `root`.
- `sudo -l` : `(ALL : ALL) ALL`, j'ai tous les droits via `sudo`.
- `cat /etc/shadow` sans `sudo` : refusé. Avec `sudo` : lisible.

## 📸 Preuves
![su - en échec](../captures/m08-preuve1.png)
![su - réussi, prompt root](../captures/m08-preuve2.png)
![Installation de sudo](../captures/m08-preuve3.png)
![id, sudo whoami, sudo -l](../captures/m08-preuve4.png)
![/etc/shadow refusé sans sudo, noms de comptes avec sudo](../captures/m08-preuve5.png)

## ✅ Critère de réussite
`sudo whoami` répond `root` ✔ · `id` affiche le groupe `sudo` ✔ · explication : on évite de travailler connecté en root car une erreur n'a aucun garde-fou (tout est permis), alors que `sudo` limite les droits à une commande et laisse une trace dans les journaux.

## ⚠️ Difficultés rencontrées
- `sudo` n'était pas installé (Debian minimale) : « commande introuvable ».
- `su -` échouait : je ne connaissais plus le mot de passe root. Je l'ai réinitialisé depuis GRUB : édition de l'entrée de démarrage avec `rw init=/bin/sh`, puis `mount -o remount,rw /`, `passwd root` et `sync`. Le clavier est en QWERTY à ce stade.
- `usermod` introuvable en simple utilisateur : il est dans `/usr/sbin`, un dossier absent du `PATH` d'un utilisateur normal. Avec `su -`, le `PATH` de root le contient.
- Le groupe `sudo` n'est pris en compte qu'à la connexion suivante : il faut se déconnecter puis se reconnecter.
- Une première saisie de mon mot de passe dans `sudo` a été refusée (« Désolé, essayez de nouveau »), faute de frappe.
- La mise à jour des paquets a aussi installé un nouveau noyau, actif après le redémarrage.

## 💡 Ce que j'ai retenu
- `/etc/shadow` n'est lisible que par root : c'est là que se trouvent les empreintes des mots de passe.
- Éviter de travailler en root : une seule faute de frappe peut casser le système.
- `su -` = devenir root ; `sudo` = une commande en root, avec trace.
