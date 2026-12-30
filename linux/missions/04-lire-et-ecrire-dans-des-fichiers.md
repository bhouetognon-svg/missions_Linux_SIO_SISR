# Mission 04 – Lire et écrire dans des fichiers

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Explorateur | ★ | 25 min | 30/12/2026 | ✅ Fait · ⬜ Validé |

## 🎯 Objectif
Afficher, parcourir et modifier un fichier texte en ligne de commande.

## 🛠️ Réalisation pas à pas
```bash
echo "Mon premier fichier sous Linux" > ~/labo/docs/rapport.txt   # 1. écrire sans éditeur
nano ~/labo/docs/rapport.txt                                      # 2. ajout de 2 lignes (Ctrl+O, Ctrl+X)
cat ~/labo/docs/rapport.txt                                       # 3. afficher en entier
head -n 1 ~/labo/docs/rapport.txt                                 #    première ligne
less /etc/services                                                # 4. parcourir ; recherche avec /ssh
grep -w ssh /etc/services                                         #    vérifier le port
head -n 5 /etc/passwd                                             # 5. 5 premières lignes
tail -n 3 /etc/passwd                                             #    3 dernières lignes
wc -l /etc/passwd                                                 # 6. compter les lignes
```
- SSH fonctionne sur le port **22/tcp**.
- `/etc/passwd` contient **24 lignes** ; `rapport.txt` en contient **3**.

## 📸 Preuves
![Commandes de la mission 04](../captures/m04-preuve.png)

## ✅ Critère de réussite
`rapport.txt` contient 3 lignes ; port SSH : 22 ; `/etc/passwd` : 24 lignes.

## ⚠️ Difficultés rencontrées
- Dans `less`, `/mot` lance la recherche, `n` passe au résultat suivant et `q` quitte.

## 💡 Ce que j'ai retenu
- `>` écrase un fichier, `cat` affiche tout, `head`/`tail` montrent le début/la fin, `wc -l` compte les lignes.
