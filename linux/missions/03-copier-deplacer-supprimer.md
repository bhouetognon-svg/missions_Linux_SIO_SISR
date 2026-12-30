# Mission 03 – Copier, déplacer, supprimer

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Explorateur | ★ | 25 min | 30/12/2026 | ✅ Fait · ⬜ Validé |

## 🎯 Objectif
Manipuler fichiers et dossiers en toute sécurité.

## 🛠️ Réalisation pas à pas
```bash
cp ~/labo/docs/rapport.txt ~/labo/sauvegardes/rapport.bak   # 1. copie sous un autre nom
mv ~/labo/docs/todo.txt ~/labo/docs/a-faire.txt             # 2. renommer
mv ~/labo/docs/notes.txt ~/labo/tmp/                        # 3. déplacer
cp -r ~/labo/docs/ ~/labo/docs-copie                        # 4. copier un dossier (-r)
rm -ri ~/labo/docs-copie/                                   # 5. supprimer avec confirmation (-i)
rmdir ~/labo/tmp/                                           # 6. erreur attendue : dossier non vide
rm -r ~/labo/tmp/                                           #    suppression correcte
```
- `cp` a besoin de `-r` pour copier un dossier.
- `rm -i` demande une confirmation pour chaque fichier ; `rm` n'a pas de corbeille.
- **Erreur de `rmdir`** : `rmdir : impossible de supprimer '/home/mj_etudiante/labo/tmp/' : Le dossier n'est pas vide`. `rmdir` ne supprime que les dossiers **vides** ; `tmp` contenait un fichier, il faut `rm -r`.

## 📸 Preuves
![Copies, déplacements, suppressions](../captures/m03-preuve1.png)
![Erreur de rmdir puis suppression avec rm -r](../captures/m03-preuve2.png)

## ✅ Critère de réussite
`labo` contient `docs` (rapport.txt, a-faire.txt), `scripts` et `sauvegardes` (rapport.bak) ; plus de `tmp` ni de `docs-copie`.

## ⚠️ Difficultés rencontrées
- J'ai interrompu ma première commande `rmdir` par erreur (Ctrl+C) : je l'ai refaite sur un dossier non vide pour lire le message.
- `tree` n'est pas installé : j'ai utilisé `find` et `ls -R`.
- `docs` contient aussi `test-recent.txt`, un fichier créé à la mission 05 pour tester `find -mmin`.

## 💡 Ce que j'ai retenu
- `rm -i` pour éviter les erreurs ; `rmdir` ne marche que sur un dossier vide ; `rm -r` supprime un dossier et son contenu.
