# devoir_docker_compose
C'est un exercice en groupe de 3 personnes que l'ensiegnanat de l'UE : Virtualisation, Cloud Computing et Conteneurisation nous a donné pour comprendre comment utiliser docker compose

## Membres du groupe 10
- POUTH Lucien
- ABADA Cyrielle-Lisette
- NINKAM Noémie

## 1. Objectif
Portail web du campus accessible même si l'un des deux serveurs web s'arrête, plus une interface Adminer pour consulter MariaDB.
Cinq services : `gateway` (Nginx, reverse proxy), `web-a` et `web-b` (même image `portail-campus:1.0`), `adminer`, `db` (MariaDB, volume `db_data`).

#2. Schéma d'architecture
```mermaid
flowchart LR
  U["Navigateur / curl"] -->|"127.0.0.1:8080"| G["gateway (Nginx)"]
  G -->|web_net| A["web-a"]
  G -->|web_net| B["web-b"]
  G -->|admin_net| AD["adminer"]
  AD -->|data_net| DB[("db MariaDB")]
  DB --- V[("volume db_data")]
```

Réseaux : web_net (gateway, web-a, web-b), admin_net (gateway, adminer), data_net (adminer, db). Seul gateway publie un port.
## 3. Démarrage (depuis un clone)
```bash
git clone <URL_DEPOT> && cd <DOSSIER>
cp .env.example .env          # puis adapter les mots de passe si besoin
docker compose config -q      # valide le fichier (aucune sortie = OK)
docker compose build web-a    # construit portail-campus:1.0 (web-b réutilise cette image)
docker compose up -d
docker compose ps
docker compose exec gateway nginx -t
```
Adresses : http://localhost:8080/ · http://db.localhost:8080/ · http://localhost:8080/sante
(Si `db.localhost` ne s'ouvre pas : ajouter `127.0.0.1 db.localhost` au fichier hosts.)
Connexion Adminer : système MySQL, serveur `db`, utilisateur/mot de passe du `.env`, base `campus`.
