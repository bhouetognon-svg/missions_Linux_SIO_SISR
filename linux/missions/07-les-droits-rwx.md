# Mission 07 – Les droits rwx

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Gardien | ★★ | 30 min | 31/12/2026 | ✅ Fait · ⬜ Validé |

## 🎯 Objectif
Lire et modifier les permissions d'un fichier (notation symbolique et octale).

## 🛠️ Réalisation pas à pas
```bash
ls -l ~/labo/docs/                                          # 1. droits des fichiers
touch ~/labo/docs/secret.txt                                # 2. créer le fichier
chmod 600 ~/labo/docs/secret.txt                            #    lecture/écriture pour moi seul
echo 'echo "Bonjour $USER" ' > ~/labo/scripts/bonjour.sh    # 3. créer le script
cd ~/labo/scripts
./bonjour.sh                                                #    refusé : Permission non accordée
chmod u+x bonjour.sh                                        #    exécutable pour le propriétaire
./bonjour.sh                                                #    affiche : Bonjour mj_etudiante
chmod 640 ~/labo/docs/rapport.txt                           # 4. rw-r----- en notation octale
umask                                                       # 5. affiche 0002
chmod 744 ~/labo/scripts/bonjour.sh                         #    rwx pour moi, lecture seule pour les autres
```

### Lire une ligne de `ls -l`
`-rw-rw-r-- 1 mj_etudiante mj_etudiante 0 29 déc. 19:40 a-faire.txt`
- `-` : type (fichier ; `d` pour un dossier)
- `rw-` : droits du **propriétaire** · `rw-` : droits du **groupe** · `r--` : droits des **autres**
- `1` : nombre de liens · `mj_etudiante` (propriétaire) · `mj_etudiante` (groupe) · `0` : taille · date · nom

### Calcul octal
r = 4, w = 2, x = 1, par catégorie. `600` = `rw-------` ; `640` = `rw-r-----` ; `744` = `rwxr--r--`.

## 📊 Résultats
- `secret.txt` : `-rw-------`
- `bonjour.sh` : `-rwxr--r--` (affiche « Bonjour mj_etudiante »)
- `rapport.txt` : `-rw-r-----`
- `umask` : **0002**

## 📸 Preuves
![Droits, script et umask](../captures/m07-preuve1.png)
![Résultats de ls -l](../captures/m07-preuve2.png)
![bonjour.sh en 744 (rwxr--r--)](../captures/m07-preuve3.png)

## ✅ Critère de réussite
`secret.txt` en `-rw-------` ✔ · `bonjour.sh` en `-rwxr--r--` et il affiche « Bonjour » suivi de mon nom ✔ · `rapport.txt` en `-rw-r-----` ✔.

## ⚠️ Difficultés rencontrées
- Faute de frappe (`.:`) avant d'exécuter le script : `commande introuvable`.
- `./bonjour.sh` a d'abord été refusé (« Permission non accordée ») : le fichier n'avait pas le droit `x`. `chmod u+x` règle le problème, pour le propriétaire seulement.
- Après `chmod u+x`, le script était en `-rwxrw-r--` et non `-rwxr--r--` : mon `umask` vaut **0002**, donc mes fichiers neufs sont créés en `rw-rw-r--` (le groupe peut écrire). J'ai corrigé avec `chmod 744`.

## 💡 Ce que j'ai retenu
- L'`umask` **retire** des droits aux fichiers créés : base 666 − umask. Avec 022 : 666 − 022 = 644 (`rw-r--r--`). Avec 002 : 664 (`rw-rw-r--`).
- Sur Debian, chaque utilisateur a un groupe à son nom, ce qui explique l'umask 002.
- `chmod u+x` agit en notation symbolique, `chmod 640` ou `744` en notation octale.
