# Mission 02 – Construire son laboratoire

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Explorateur | ★ | 20 min | 29/12/2026 | ✅ Fait · ⬜ Validé |

## 🎯 Objectif
Créer une arborescence de travail et comprendre chemins absolus et relatifs.

## 🛠️ Réalisation pas à pas

### Étape 1 – Créer `labo` et ses 4 sous-dossiers en une commande
```bash
mkdir -p ~/labo/{docs,sauvegardes,scripts,tmp}
```
`-p` crée les dossiers avec leurs parents, et les accolades `{a,b,c}` fabriquent plusieurs noms d'un coup.

### Étape 2 – Créer les 3 fichiers vides
```bash
touch ~/labo/docs/{rapport.txt,notes.txt,todo.txt}
```
(Voir « Difficultés » : j'avais d'abord écrit `note.txt`.)

### Étape 3 – Chemin relatif
```bash
cd ~/labo/docs
cd ../scripts/
```
`..` remonte au dossier parent (`labo`), puis on descend dans `scripts`.

### Étape 4 – Chemin absolu
```bash
cd /home/mj_etudiante/labo/docs/
```
Un chemin absolu commence par `/` et fonctionne depuis n'importe où.

### Étape 5 – Arborescence récursive
```bash
ls -R ~/labo/
```
`tree` n'est pas installé (il le sera à la mission 11), j'ai donc utilisé `ls -R` (et `find`).

## 📸 Preuves
![Création de l'arborescence](../captures/m02-preuve1.png)
![Correction de notes.txt et arborescence](../captures/m02-preuve2.png)

## ✅ Critère de réussite
- L'affichage récursif montre 4 sous-dossiers (docs, sauvegardes, scripts, tmp) et 3 fichiers dans `docs` (notes.txt, rapport.txt, todo.txt).
- Chemin relatif utilisé : `cd ../scripts/`
- Chemin absolu utilisé : `cd /home/mj_etudiante/labo/docs/`

## ⚠️ Difficultés rencontrées
- J'ai créé `note.txt` au lieu de `notes.txt` : corrigé avec `mv note.txt notes.txt`.
- `tree` : « commande introuvable », car le paquet n'est pas installé ; remplacé par `ls -R` et `find`.
- Au début, j'avais créé `labo` avec quatre `mkdir` séparés ; refait en une seule commande comme demandé.

## 💡 Ce que j'ai retenu
- `mkdir -p` et les accolades permettent de créer une arborescence en une commande.
- `..` désigne le dossier parent ; un chemin relatif part du dossier courant, un chemin absolu part de `/`.
- `mv` sert aussi à renommer un fichier.
