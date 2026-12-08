# Changelog - Configuration VPS

## Version 3.1 - 2026-12-08

### 🐛 Correction : articles de blog non publiés

#### Cause
- Le build Docker échouait avec `ENOSPC: no space left on device` lors de `npm ci`.
- Le disque `/` était saturé à 100% (166M libres), principalement à cause du build cache Docker (2.31 GB).
- Conséquence : le code était bien mis à jour sur le VPS (`git reset --hard`), mais l'image Docker n'était pas reconstruite. Le conteneur servait donc l'ancienne version du site sans les nouveaux articles.

#### Correctif
- Purge du build cache Docker : 2.31 GB récupérés.
- Disque `/` : 100% → 86% (2.9G libres).
- Relance du déploiement `vps-auto-deploy.sh deploy` : build réussi, conteneurs redémarrés.
- Les 6 articles sont désormais visibles sur le blog en ligne.

#### Prévention
- Le build cache Docker doit être purgé régulièrement (`docker builder prune -f`).
- Surveiller l'espace disque avant chaque déploiement automatique.

---

## Version 3.0 - 2026-11-13

### 🔒 Durcissement sécurité

#### SSH
- **PasswordAuthentication désactivé** : `yes` → `no` (fichier `/etc/ssh/sshd_config` et drop-in `/etc/ssh/sshd_config.d/60-cloudimg-settings.conf`)
- **Port SSH corrigé** : `Port 2222` → `Port 22` (le port 2222 n'était pas appliqué, sshd écoutait déjà sur 22 via socket-activation)

#### Fail2ban
- **Installé et activé** : fail2ban v1.0.2
- **Jail sshd** : bantime 1h, findtime 10m, maxretry 5, backend systemd
- **Service** : activé au démarrage (`systemctl enable fail2ban`)

#### Firewall
- **UFW** : ports 8080 et 4327 fermés (`ufw deny`)
- **Docker DOCKER-USER** : règles DROP ajoutées pour bloquer l'accès externe aux ports internes 3000 (havana-stones) et 4327 (physio-site) via l'interface `ens3`
- Les sites restent accessibles via nginx (80/443) uniquement

### 💾 Ressources

#### Disque
- **Nettoyage Docker** : build cache purgé (2.59 GB récupérés), 8 images dangling supprimées
- **Nettoyage logs** : journal systemd réduit à 200M (675.9M récupérés), logs btmp/syslog/auth/ufw/kern tronqués
- **Résultat** : disque `/` passé de 96% (883M libres) à 86% (2.9G libres)

#### Swap
- **Swap 2G créé** : `/swapfile` ajouté à `/etc/fstab`
- Aucun swap n'existait auparavant

### ⬆️ Mises à jour

- **nodejs** : 24.13.0 → 24.22.3
- **pm2-ubuntu.service** : redémarré après mise à jour nodejs

### ⚠️ Points restants

- **Ubuntu 23.04 EOL** : migration vers 24.04 LTS requise (hors périmètre de cette intervention)

---

## Version 2.0 - 2025-01-28

### 🔄 Changements majeurs

#### Configuration Docker Compose
- **Port externe modifié** : `3000` → `8080` (mapping: `8080:4327`)
- **Port interne inchangé** : `4327` (application Astro)
- **Health check** : Maintenant sur `http://localhost:4327/`

#### Configuration Nginx
- **Proxy pass corrigé** : `http://localhost:3000` → `http://physiotherapie-site:4327`
- **Images statiques** : `alias /home/ubuntu/physio-site/dist/client/images/` → `proxy_pass http://physiotherapie-site:4327/images/`
- **Communication via réseau Docker** : Nginx communique maintenant directement avec le conteneur Astro via le réseau Docker `physio-network`

#### Architecture mise à jour
```
Ancien flux :
Client → Nginx (80/443) → localhost:3000 → Container Astro (4327)

Nouveau flux :
Client → Nginx (80/443) → Réseau Docker → Container Astro (4327)
```

### ✨ Nouveaux fichiers

#### [`vps-deploy.sh`](vps-deploy.sh:1)
- Script de déploiement automatisé avec Docker Compose
- Vérification des prérequis (Docker, Docker Compose)
- Arrêt des conteneurs existants
- Construction des images Docker
- Démarrage des conteneurs
- Vérification de l'état et affichage des logs
- Test d'accessibilité du site
- Messages colorés pour une meilleure lisibilité

#### [`VPS_DEPLOYMENT.md`](VPS_DEPLOYMENT.md:1)
- Guide rapide de déploiement VPS
- Instructions pour le premier déploiement
- Instructions pour les mises à jour
- Commandes utiles
- Architecture détaillée
- Dépannage

### 📝 Documentation mise à jour

#### [`VPS_DOCKER_GUIDE.md`](VPS_DOCKER_GUIDE.md:1)
- Architecture VPS mise à jour avec les nouveaux ports
- Flux de requêtes corrigé
- Configuration Nginx mise à jour pour les commandes dans le conteneur
- Section d'accès au site mise à jour (port 8080)
- Section de dépannage mise à jour (port 8080)
- Résumé rapide mis à jour
- Ajout du script `vps-deploy.sh` comme méthode recommandée

### 🔧 Avantages de la nouvelle configuration

1. **Communication directe via réseau Docker** : Plus fiable et plus performant
2. **Port 8080** : Évite les conflits avec les ports standards
3. **Script de déploiement automatisé** : Simplifie les mises à jour
4. **Documentation améliorée** : Plus claire et complète
5. **Meilleure isolation** : Chaque conteneur a son propre port interne

### 🚀 Instructions de déploiement

#### Premier déploiement
```bash
ssh ubuntu@83.228.219.249
mkdir -p ~/app && cd ~/app
git clone -b dev https://github.com/kimo59sncf/site-vitrine-physio-astro.git physio-site
cd physio-site
chmod +x vps-deploy.sh
./vps-deploy.sh
```

#### Mise à jour
```bash
ssh ubuntu@83.228.219.249
cd ~/app/physio-site
git pull origin dev
./vps-deploy.sh
```

### 🌐 Accès au site

- **IP directe** : `http://83.228.219.249:8080`
- **Domaine HTTP** : `http://physiokbnyon.ch`
- **Domaine HTTPS** : `https://physiokbnyon.ch`

### 📊 Ports utilisés

| Port | Utilisation | Description |
|------|-------------|-------------|
| 80 | Nginx | HTTP (public) |
| 443 | Nginx | HTTPS (public) |
| 8080 | Container Astro | Port externe (mapping: 8080:4327) |
| 4327 | Container Astro | Port interne (application Astro) |

### ⚠️ Notes importantes

- Le port `3000` n'est plus utilisé
- Le port `8080` remplace le port `3000` pour l'accès direct
- La communication entre Nginx et Astro se fait maintenant via le réseau Docker
- Les images statiques sont servies par le conteneur Astro via Nginx

### 🐛 Résolution de problèmes

Si vous rencontrez des problèmes après la mise à jour :

1. Vérifiez que les conteneurs sont en cours d'exécution :
   ```bash
   docker-compose ps
   ```

2. Consultez les logs :
   ```bash
   docker-compose logs -f
   ```

3. Redémarrez les conteneurs :
   ```bash
   docker-compose restart
   ```

4. Si nécessaire, faites un rebuild complet :
   ```bash
   docker-compose down
   docker system prune -a -f
   docker-compose up -d --build
   ```

---

## Version 1.0 - Date initiale

Configuration initiale avec :
- Port externe : 3000
- Proxy pass : localhost:3000
- Images statiques : alias vers `/home/ubuntu/physio-site/dist/client/images/`
