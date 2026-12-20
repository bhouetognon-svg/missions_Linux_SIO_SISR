# Mission 17 – Enquête dans les journaux

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Admin | ★★ | 30 min | ../../.... | ⬜ Fait · ⬜ Validé |

## 🎯 Objectif
Retrouver des événements dans les journaux système.

## 📋 Consignes
- [ ] Lister `/var/log` et repérer les journaux de nginx.
- [ ] Visiter ta page depuis l'hôte, retrouver ta visite (IP, date, page) dans le journal d'accès nginx.
- [ ] Afficher les messages du journal systemd concernant nginx.
- [ ] Ouvrir un 2e terminal suivant le journal en direct ; dans le 1er, saisir un mauvais mot de passe avec `su - alice`. Observer.
- [ ] Afficher uniquement les messages de niveau « erreur » ou plus graves depuis le dernier démarrage.

## 🛠️ Réalisation pas à pas

### Étape 1
> Lister `/var/log` et repérer les journaux de nginx.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 1](../captures/m17-e1.png)`

**Explication (avec mes mots) :** …

### Étape 2
> Visiter ta page depuis l'hôte, retrouver ta visite (IP, date, page) dans le journal d'accès nginx.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 2](../captures/m17-e2.png)`

**Explication (avec mes mots) :** …

### Étape 3
> Afficher les messages du journal systemd concernant nginx.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 3](../captures/m17-e3.png)`

**Explication (avec mes mots) :** …

### Étape 4
> Ouvrir un 2e terminal suivant le journal en direct ; dans le 1er, saisir un mauvais mot de passe avec `su - alice`. Observer.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 4](../captures/m17-e4.png)`

**Explication (avec mes mots) :** …

### Étape 5
> Afficher uniquement les messages de niveau « erreur » ou plus graves depuis le dernier démarrage.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 5](../captures/m17-e5.png)`

**Explication (avec mes mots) :** …

## ✅ Critère de réussite
Ligne de ta visite dans access.log + ligne d'échec d'authentification (heure et utilisateur).

**Preuve(s) :** capture(s) `captures/m17-preuve.png` …

## ⚠️ Difficultés rencontrées et solutions
- …

## 💡 Ce que j'ai retenu
- …

## 🔗 Sources consultées
- man …, `--help`, site …
