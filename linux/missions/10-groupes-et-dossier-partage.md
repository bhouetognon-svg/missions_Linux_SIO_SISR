# Mission 10 – Groupes et dossier partagé

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Gardien | ★★★ | 35 min | 01/01/2027 | ✅ Fait · ⬜ Validé |

## 🎯 Objectif
Mettre en place un dossier partagé réservé à un service, comme en entreprise.

## 🛠️ Réalisation pas à pas
```bash
sudo groupadd compta                     # 1. créer le groupe et y ajouter alice et bob
sudo usermod -aG compta alice
sudo usermod -aG compta bob
sudo mkdir -p /srv/compta                # 2. dossier appartenant à root et au groupe compta
sudo chown root:compta /srv/compta
sudo chmod 2770 /srv/compta              # 3. tout pour le groupe, rien pour les autres, setgid
su - alice                               # 4. alice crée le fichier
touch /srv/compta/budget.txt
exit
su - bob                                 #    bob ajoute une ligne
echo "Ligne ajoutée par bob" >> /srv/compta/budget.txt
exit
ls /srv/compta                           # 5. avec mon compte : Permission non accordée
ls -ld /srv/compta                       #    vérifications
sudo ls -l /srv/compta/budget.txt
```

## 📊 Résultats
- `ls -ld /srv/compta` : `drwxrws--- root compta`.
- `budget.txt` : propriétaire `alice`, groupe `compta`, droits `-rw-rw-r--`.
- Mon compte reçoit « Permission non accordée ».

## 📸 Preuves
![Commandes de création du groupe et du dossier](../captures/m10-preuve1.png)
![Ajout d'une ligne par bob](../captures/m10-preuve2.png)
![Droits du dossier et refus d'accès](../captures/m10-preuve3.png)

## ✅ Critère de réussite
`drwxrws--- root compta` ✔ · `budget.txt` appartient au groupe `compta` ✔ · accès refusé à mon compte ✔

## ⚠️ Difficultés rencontrées
- Avec mon compte, je ne pouvais pas vérifier `budget.txt` : il a fallu utiliser `sudo ls -l`.

## 💡 Ce que j'ai retenu
- Le `2` de `2770` active le bit setgid : les fichiers créés dans le dossier prennent le groupe `compta`.
- `usermod -aG` ajoute un groupe sans retirer les autres.
