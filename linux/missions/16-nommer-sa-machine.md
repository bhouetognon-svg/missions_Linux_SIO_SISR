# Mission 16 – Nommer sa machine

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Réseau | ★★ | 20 min | ../../.... | ⬜ Fait · ⬜ Validé |

## 🎯 Objectif
Changer le nom d'hôte et créer une résolution de noms locale.

## 📋 Consignes
- [ ] Afficher le nom d'hôte actuel avec `hostnamectl`.
- [ ] Renommer la machine `srv-labo` et mettre à jour `/etc/hosts`.
- [ ] Ajouter dans `/etc/hosts` le nom `web.labo` vers l'IP de la VM.
- [ ] Vérifier la résolution de `web.labo` (getent, ping) puis `curl http://web.labo`.
- [ ] Bonus : faire de même sur l'hôte (fichier hosts) et ouvrir `http://web.labo` dans le navigateur.

## 🛠️ Réalisation pas à pas

### Étape 1
> Afficher le nom d'hôte actuel avec `hostnamectl`.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 1](../captures/m16-e1.png)`

**Explication (avec mes mots) :** …

### Étape 2
> Renommer la machine `srv-labo` et mettre à jour `/etc/hosts`.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 2](../captures/m16-e2.png)`

**Explication (avec mes mots) :** …

### Étape 3
> Ajouter dans `/etc/hosts` le nom `web.labo` vers l'IP de la VM.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 3](../captures/m16-e3.png)`

**Explication (avec mes mots) :** …

### Étape 4
> Vérifier la résolution de `web.labo` (getent, ping) puis `curl http://web.labo`.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 4](../captures/m16-e4.png)`

**Explication (avec mes mots) :** …

### Étape 5
> Bonus : faire de même sur l'hôte (fichier hosts) et ouvrir `http://web.labo` dans le navigateur.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 5](../captures/m16-e5.png)`

**Explication (avec mes mots) :** …

## ✅ Critère de réussite
Prompt `srv-labo` (nouvelle session), `getent hosts web.labo` renvoie ton IP, curl affiche ta page.

**Preuve(s) :** capture(s) `captures/m16-preuve.png` …

## ⚠️ Difficultés rencontrées et solutions
- …

## 💡 Ce que j'ai retenu
- …

## 🔗 Sources consultées
- man …, `--help`, site …
