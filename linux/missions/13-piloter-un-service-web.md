# Mission 13 – Piloter un service web

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Mécanicien | ★★ | 35 min | 01/01/2027 | ✅ Fait · ⬜ Validé |

## 🎯 Objectif
Installer un service et le contrôler avec systemd.

## 🛠️ Réalisation pas à pas
```bash
sudo apt install -y nginx                # 1. installer et afficher l'état
systemctl status nginx
curl http://localhost                    # 2. la page répond
echo "<h1>Bénédith BTS SIO SISR </h1>" | sudo tee /var/www/html/index.html   # 3. page personnelle
curl http://localhost
sudo systemctl stop nginx                # 4. arrêter, vérifier, redémarrer
curl http://localhost
sudo systemctl start nginx
sudo systemctl disable nginx             # 5. désactiver puis réactiver le démarrage automatique
systemctl is-enabled nginx
sudo systemctl enable nginx
systemctl is-enabled nginx
systemctl list-units --type=service --state=running   # 6. services en cours
sudo reboot                              #    vérification après redémarrage
curl http://localhost
systemctl is-enabled nginx
```

## 📊 Résultats
- nginx est `active (running)` et `enabled`.
- Service arrêté : `curl` ne peut plus se connecter au port 80.
- 13 services en cours d'exécution au moment du relevé.
- Après redémarrage : la page personnelle répond et nginx est `enabled`.

## 📸 Preuves
![État du service nginx](../captures/m13-preuve1.png)
![Page personnelle](../captures/m13-preuve2.png)
![Arrêt et redémarrage](../captures/m13-preuve3.png)
![Désactivation et réactivation](../captures/m13-preuve4.png)
![Services en cours d'exécution](../captures/m13-preuve5.png)
![Après le redémarrage de la VM](../captures/m13-preuve6.png)

## ✅ Critère de réussite
Après redémarrage, `curl http://localhost` affiche ma page ✔ · `systemctl is-enabled nginx` répond `enabled` ✔

## ⚠️ Difficultés rencontrées
- J'avais oublié `echo` après `sudo` : « commande introuvable ».
- Un guillemet manquant laissait le shell en attente (`>`) : `Ctrl+C` puis correction.

## 💡 Ce que j'ai retenu
- `start` et `stop` agissent tout de suite ; `enable` et `disable` agissent au prochain démarrage.
- `sudo tee` permet d'écrire dans un fichier protégé, ce qu'une redirection `>` après `sudo` ne fait pas.
