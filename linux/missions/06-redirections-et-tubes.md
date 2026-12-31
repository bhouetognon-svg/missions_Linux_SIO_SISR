# Mission 06 – Redirections et tubes

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Explorateur | ★★ | 30 min | 31/12/2026 | ✅ Fait · ⬜ Validé |

## 🎯 Objectif
Enchaîner des commandes et envoyer leurs résultats dans des fichiers.

## 🛠️ Réalisation pas à pas
```bash
ls /etc > ~/labo/docs/liste-etc.txt                       # 1. sortie dans un fichier (écrase)
date >> ~/labo/docs/liste-etc.txt                         # 2. ajout à la fin (sans effacer)
ls /dossier-imaginaire 2> ~/labo/docs/erreurs.txt         # 3. seulement les erreurs (flux 2)
cut -d: -f1,7 /etc/passwd                                 # 4. 1er et 7e champs : utilisateur et shell
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -rn       # 5. classement des shells
history | tail -n 10                                      # 6. 10 dernières commandes
```
Vérifications :
```bash
tail -n 3 ~/labo/docs/liste-etc.txt     # se termine par la date
cat ~/labo/docs/erreurs.txt             # contient le message d'erreur
```

## 📊 Résultats
- Fin de `liste-etc.txt` : la date `jeu. 31 déc. 2026 10:20:24 CET`.
- `erreurs.txt` : `ls: impossible d'accéder à '/dossier-imaginaire': Aucun fichier ou dossier de ce nom`.
- Classement des shells : `/usr/sbin/nologin` (20 comptes), `/bin/bash` (2), `/bin/sync` (1), `/bin/false` (1).

## 📸 Preuves
![Redirections et cut](../captures/m06-preuve1.png)
![Chaîne de commandes, historique et vérifications](../captures/m06-preuve2.png)

## ✅ Critère de réussite
`liste-etc.txt` se termine par la date ; `erreurs.txt` contient le message d'erreur ; la chaîne de commandes produit un classement des shells.

## ⚠️ Difficultés rencontrées
- Après `ls /etc > fichier`, rien ne s'affiche à l'écran : tout part dans le fichier, il faut le relire avec `cat` ou `tail` pour vérifier.

## 💡 Ce que j'ai retenu
- `>` écrase, `>>` ajoute, `2>` ne capture que les erreurs, `|` branche la sortie d'une commande sur l'entrée de la suivante.
- Dans la chaîne, `sort` vient **avant** `uniq -c`, car `uniq` ne regroupe que les lignes consécutives ; le dernier `sort -rn` classe du plus grand nombre au plus petit.
