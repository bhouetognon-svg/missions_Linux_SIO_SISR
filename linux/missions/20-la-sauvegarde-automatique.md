# Mission 20 – Mission finale : la sauvegarde automatique

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Admin | ★★★ | 45 min | ../../.... | ⬜ Fait · ⬜ Validé |

## 🎯 Objectif
Réunir tes compétences : un script de sauvegarde lancé par cron.

## 📋 Consignes
- [ ] Écrire `~/labo/scripts/sauvegarde.sh` : archive `.tar.gz` datée de `~/labo/docs` dans `~/labo/sauvegardes` + ligne « date : sauvegarde OK » dans `sauvegarde.log`.
- [ ] Le rendre exécutable et le tester à la main.
- [ ] Le programmer avec `crontab` toutes les 5 minutes.
- [ ] Après 10 à 15 min, vérifier plusieurs archives et plusieurs lignes de log.
- [ ] Modifier la planification : du lundi au vendredi à 18 h.
- [ ] Bonus : ajouter la suppression des archives de plus de 7 jours.

## 🛠️ Réalisation pas à pas

### Étape 1
> Écrire `~/labo/scripts/sauvegarde.sh` : archive `.tar.gz` datée de `~/labo/docs` dans `~/labo/sauvegardes` + ligne « date : sauvegarde OK » dans `sauvegarde.log`.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 1](../captures/m20-e1.png)`

**Explication (avec mes mots) :** …

### Étape 2
> Le rendre exécutable et le tester à la main.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 2](../captures/m20-e2.png)`

**Explication (avec mes mots) :** …

### Étape 3
> Le programmer avec `crontab` toutes les 5 minutes.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 3](../captures/m20-e3.png)`

**Explication (avec mes mots) :** …

### Étape 4
> Après 10 à 15 min, vérifier plusieurs archives et plusieurs lignes de log.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 4](../captures/m20-e4.png)`

**Explication (avec mes mots) :** …

### Étape 5
> Modifier la planification : du lundi au vendredi à 18 h.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 5](../captures/m20-e5.png)`

**Explication (avec mes mots) :** …

### Étape 6
> Bonus : ajouter la suppression des archives de plus de 7 jours.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 6](../captures/m20-e6.png)`

**Explication (avec mes mots) :** …

## ✅ Critère de réussite
≥ 2 archives datées créées par cron, `sauvegarde.log` rempli, `crontab -l` affiche `0 18 * * 1-5`.

**Preuve(s) :** capture(s) `captures/m20-preuve.png` …

## ⚠️ Difficultés rencontrées et solutions
- …

## 💡 Ce que j'ai retenu
- …

## 🔗 Sources consultées
- man …, `--help`, site …
