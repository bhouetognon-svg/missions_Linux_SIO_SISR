# Mission 01 – Premiers pas dans le terminal

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Explorateur | ★ | 20 min | 20/12/2026 | ✅ Fait · ⬜ Validé |

## 🎯 Objectif
Se repérer dans l'arborescence Linux et obtenir de l'aide sur une commande.

## 🛠️ Réalisation pas à pas

### Étape 1 – Afficher le répertoire courant
```bash
pwd
```
Résultat : `/home/mj_etudiante`

### Étape 2 – Lister le dossier personnel (format détaillé, fichiers cachés)
```bash
ls -alh
```
`-a` affiche les fichiers cachés, `-l` le format détaillé, `-h` les tailles lisibles.

### Étape 3 – Se déplacer
```bash
cd /etc
cd /var/log
cd
```
`cd` seul ramène directement au dossier personnel.

### Étape 4 – Aide sur `ls` et tri par date
```bash
man ls
ls -lt /etc | head
```
L'option qui trie par date de modification est **`-t`** (le plus récent en premier).

### Étape 5 – Informations système
```bash
whoami
hostname
grep PRETTY_NAME /etc/os-release
```
- Utilisateur : `mj_etudiante`
- Nom de la machine : `debian`
- Distribution : `PRETTY_NAME="Debian GNU/Linux 13 (trixie)"`

## 📸 Preuve
![Mission 01](../captures/m01-preuve.png)

## ✅ Critère de réussite
- Chemin absolu du dossier personnel : `/home/mj_etudiante`
- Option de tri par date : `-t`
- Nom de la machine : `debian`
- Version de la distribution : `Debian GNU/Linux 13 (trixie)`

## ⚠️ Difficultés rencontrées
- J'ai d'abord tapé `cd /etc/var/log` alors que j'étais déjà dans `/etc` : erreur, car `/var/log` est sous la racine `/`, pas sous `/etc`. Il faut un chemin absolu commençant par `/`.
- J'ai tapé `cd ls -lt /etc` : erreur `trop d'arguments`, car `cd` attend un seul dossier. La commande `ls` s'écrit seule.

## 💡 Ce que j'ai retenu
- Un chemin absolu commence par `/`, un chemin relatif part du dossier courant.
- `cd` seul ramène au dossier personnel.
- `man commande` donne l'aide, `/mot` permet d'y chercher, `q` pour quitter.
