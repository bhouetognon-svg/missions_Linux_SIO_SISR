# Mission 09 – Gérer les utilisateurs

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Gardien | ★★ | 25 min | 31/12/2026 | ✅ Fait · ⬜ Validé |

## 🎯 Objectif
Créer, inspecter, modifier et supprimer des comptes utilisateurs.

## 🛠️ Réalisation pas à pas
```bash
sudo adduser alice                       # 1. créer les comptes, avec dossier et mot de passe
sudo adduser bob
id alice                                 # 2. UID, GID et groupes
id bob
grep "^alice:" /etc/passwd               # 3. la ligne d'alice
su - alice                               # 4. devenir alice
whoami
pwd
exit
sudo adduser stagiaire                   # 5. créer puis supprimer, dossier compris
sudo deluser --remove-home stagiaire
ls -ld /home/*                           #    vérifications
id stagiaire
```

### Les 7 champs de /etc/passwd
`alice:x:1001:1001:,,,:/home/alice:/bin/bash` : nom, mot de passe (`x` = stocké dans `/etc/shadow`), UID, GID, informations (GECOS), dossier personnel, shell.

## 📊 Résultats
- alice : UID 1001, GID 1001, groupes `alice` et `users`.
- bob : UID 1002, GID 1002, groupes `bob` et `users`.
- `su - alice` : `whoami` répond `alice`, `pwd` répond `/home/alice`.
- `stagiaire` : utilisateur inexistant, plus de dossier.

## 📸 Preuves
![Création d'alice et bob](../captures/m09-preuve1.png)
![id et ligne d'alice](../captures/m09-preuve2.png)
![Connexion en alice](../captures/m09-preuve3.png)
![Création et suppression de stagiaire](../captures/m09-preuve4.png)
![Dossiers de /home et vérification](../captures/m09-preuve5.png)

## ✅ Critère de réussite
`id alice` et `id bob` fonctionnent ✔ · `/home/alice` et `/home/bob` existent ✔ · `stagiaire` n'existe plus ✔

## ⚠️ Difficultés rencontrées
- Mot de passe de bob interrompu (`Ctrl+C`) : j'ai répondu `y` à « Try again? » pour recommencer.
- Fautes de frappe (`d alice`, `udo`) : « commande introuvable ».
- `su alice` sans tiret me laissait dans `/home/mj_etudiante`.

## 💡 Ce que j'ai retenu
- `su - alice` charge l'environnement d'alice et va dans son dossier, contrairement à `su alice`.
- `deluser --remove-home` supprime le compte et son dossier.
