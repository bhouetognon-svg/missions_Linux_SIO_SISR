# Mission 12 – Surveiller les processus

| Zone | Niveau | Durée prévue | Date de réalisation | Statut |
|---|---|---|---|---|
| Mécanicien | ★★ | 25 min | 02/01/2027 | ✅ Fait · ⬜ Validé |

## 🎯 Objectif
Observer ce qui tourne sur la machine et arrêter un processus.

## 🛠️ Réalisation pas à pas
```bash
ps aux | head -n 5                       # 1. processus et colonne PID
sleep 900 &                              # 2. lancer en arrière-plan
jobs
pgrep -a sleep                           # 3. retrouver le PID : première façon
ps aux | grep "[s]leep"                  #    seconde façon
kill %1                                  #    arrêt propre (SIGTERM)
ps aux | grep "[s]leep"                  #    plus rien
htop                                     # 4. Shift+M pour trier par mémoire, q pour quitter
free -h                                  # 5. mémoire
df -h /                                  #    disque
uptime                                   #    durée de fonctionnement
```

## 📊 Résultats
- `sleep 900` : PID 2800, puis arrêté.
- Processus le plus gourmand en mémoire : `systemd-journald` (PID 431, 1,6 %).
- Relevés du 01/01/2027 : mémoire totale 1,9 Gio, libre 940 Mio (disponible 1,6 Gio).
- Disque `/` : 1,6 Go utilisés sur 19 Go (10 %).
- Machine allumée depuis 8 h 11.

## 📸 Preuves
![Lancement et arrêt du sleep](../captures/m12-preuve1.png)
![htop trié par mémoire](../captures/m12-preuve2.png)
![Mémoire, disque et durée](../captures/m12-preuve3.png)

## ✅ Critère de réussite
Le `sleep` n'apparaît plus dans `ps` ✔ · mémoire, disque et durée relevés ✔

## ⚠️ Difficultés rencontrées
- Le tri par défaut de `htop` est sur le CPU : il faut appuyer sur Shift+M pour trier par mémoire.

## 💡 Ce que j'ai retenu
- `&` lance une commande en arrière-plan ; `%1` désigne la tâche n° 1.
- `kill` demande un arrêt propre ; `kill -9` force l'arrêt et se garde pour les processus bloqués.
