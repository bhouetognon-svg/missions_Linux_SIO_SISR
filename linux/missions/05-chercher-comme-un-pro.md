# Mission 05 – Chercher comme un pro

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Explorateur | ★★ | 25 min | 30/12/2026 | ✅ Fait · ⬜ Validé |

## 🎯 Objectif
Retrouver des fichiers avec `find` et du texte avec `grep`.

## 🛠️ Réalisation pas à pas
```bash
find ~ -name "*.txt"                                        # 1. fichiers .txt du home
find /etc -maxdepth 1 -name "*.conf" 2>/dev/null | wc -l    # 2. .conf directement dans /etc, comptés
grep mj_etudiante /etc/passwd                               # 3. ma ligne dans /etc/passwd
grep "/bin/bash" /etc/passwd | wc -l                        # 4. comptes utilisant bash
grep -i nameserver /etc/resolv.conf                         # 5. serveur DNS
find ~ -mmin -60                                            # 6. modifiés depuis moins de 60 min
```

## 📊 Résultats
- Fichiers `.txt` : a-faire.txt, rapport.txt (et test-recent.txt, créé pour tester `-mmin`)
- Nombre de `.conf` directement dans `/etc` : **23**
- Comptes utilisant `/bin/bash` : **2** (root et mj_etudiante)
- Serveur DNS : **172.16.218.2**

## 📸 Preuves
![find et grep (le find sur /etc y montre mon erreur de syntaxe, voir Difficultés)](../captures/m05-preuve1.png)
![find /etc avec -maxdepth 1, résultat corrigé : 23](../captures/m05-preuve2.png)

## ✅ Critère de réussite
Liste des .txt, nombre de .conf dans /etc, nombre de comptes bash et adresse du serveur DNS donnés.

## ⚠️ Difficultés rencontrées
- J'avais écrit `maxdepth 1` sans tiret : `find` a répondu « maxdepth : Aucun fichier ou dossier de ce nom » et le résultat (56) était faux, car il comptait aussi les sous-dossiers. Avec `-maxdepth 1` placé avant `-name`, j'obtiens 23.
- `find ~ -mmin -60` ne renvoyait rien au départ car aucun fichier n'avait été modifié récemment ; j'ai créé `test-recent.txt` pour vérifier que la commande marche.
- Les messages « Permission non accordée » viennent de dossiers protégés de `/etc` ; on les masque avec `2>/dev/null`.

## 💡 Ce que j'ai retenu
- `find` cherche par nom, date ou profondeur ; `grep` cherche du texte (`-i` ignore la casse) ; `|` enchaîne deux commandes.
