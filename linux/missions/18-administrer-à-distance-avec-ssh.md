# Mission 18 – Administrer à distance avec SSH

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Admin | ★★★ | 45 min | ../../.... | ⬜ Fait · ⬜ Validé |

## 🎯 Objectif
Installer un serveur SSH, se connecter par clé et durcir la configuration.

## 📋 Consignes
- [ ] Installer OpenSSH sur la VM, vérifier que le service est actif et écoute sur le port 22.
- [ ] Depuis l'hôte, se connecter à la VM avec compte et mot de passe.
- [ ] Sur l'hôte, générer une paire de clés ed25519 et copier la clé publique sur la VM.
- [ ] Se reconnecter : aucun mot de passe de compte demandé.
- [ ] Sur la VM, interdire la connexion SSH directe de root ; vérifier la syntaxe avant de redémarrer le service.
- [ ] Retrouver dans le journal SSH ta connexion par clé.

## 🛠️ Réalisation pas à pas

### Étape 1
> Installer OpenSSH sur la VM, vérifier que le service est actif et écoute sur le port 22.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 1](../captures/m18-e1.png)`

**Explication (avec mes mots) :** …

### Étape 2
> Depuis l'hôte, se connecter à la VM avec compte et mot de passe.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 2](../captures/m18-e2.png)`

**Explication (avec mes mots) :** …

### Étape 3
> Sur l'hôte, générer une paire de clés ed25519 et copier la clé publique sur la VM.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 3](../captures/m18-e3.png)`

**Explication (avec mes mots) :** …

### Étape 4
> Se reconnecter : aucun mot de passe de compte demandé.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 4](../captures/m18-e4.png)`

**Explication (avec mes mots) :** …

### Étape 5
> Sur la VM, interdire la connexion SSH directe de root ; vérifier la syntaxe avant de redémarrer le service.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 5](../captures/m18-e5.png)`

**Explication (avec mes mots) :** …

### Étape 6
> Retrouver dans le journal SSH ta connexion par clé.

**Commande(s) utilisée(s) :**
```bash
# à compléter
```

**Résultat obtenu :**
```text
# copier la sortie du terminal
```

**Capture d'écran :** `![étape 6](../captures/m18-e6.png)`

**Explication (avec mes mots) :** …

## ✅ Critère de réussite
`ssh etudiant@IP` par clé, `ssh root@IP` refusé, journal montrant « Accepted publickey ».

**Preuve(s) :** capture(s) `captures/m18-preuve.png` …

## ⚠️ Difficultés rencontrées et solutions
- …

## 💡 Ce que j'ai retenu
- …

## 🔗 Sources consultées
- man …, `--help`, site …
