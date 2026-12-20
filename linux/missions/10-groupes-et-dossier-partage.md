# Mission 10 – Groupes et dossier partagé

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Gardien | ★★★ | 35 min | ../../.... | ⬜ Fait · ⬜ Validé |

## 🎯 Objectif
Mettre en place un dossier partagé réservé à un service.

## 📋 Consignes
- [ ] Créer le groupe `compta` et y ajouter alice et bob.
- [ ] Créer `/srv/compta` (propriétaire root, groupe compta).
- [ ] Régler les droits : groupe compta tout faire, autres aucun accès, héritage du groupe (setgid).
- [ ] En alice, créer `/srv/compta/budget.txt` ; en bob, y ajouter une ligne.
- [ ] Avec ton compte (hors groupe), tenter d'entrer dans `/srv/compta`.

## 🛠️ Réalisation pas à pas

### Étape 1
> Créer le groupe `compta` et y ajouter alice et bob.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 1](../captures/m10-e1.png)`

**Explication (avec mes mots) :** …

### Étape 2
> Créer `/srv/compta` (propriétaire root, groupe compta).

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 2](../captures/m10-e2.png)`

**Explication (avec mes mots) :** …

### Étape 3
> Régler les droits : groupe compta tout faire, autres aucun accès, héritage du groupe (setgid).

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 3](../captures/m10-e3.png)`

**Explication (avec mes mots) :** …

### Étape 4
> En alice, créer `/srv/compta/budget.txt` ; en bob, y ajouter une ligne.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 4](../captures/m10-e4.png)`

**Explication (avec mes mots) :** …

### Étape 5
> Avec ton compte (hors groupe), tenter d'entrer dans `/srv/compta`.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 5](../captures/m10-e5.png)`

**Explication (avec mes mots) :** …

## ✅ Critère de réussite
`ls -ld /srv/compta` → `drwxrws--- root compta` ; budget.txt du groupe compta ; « Permission denied » pour ton compte.

**Preuve(s) :** capture(s) `captures/m10-preuve.png` …

## ⚠️ Difficultés rencontrées et solutions
- …

## 💡 Ce que j'ai retenu
- …

## 🔗 Sources consultées
- man …, `--help`, site …
