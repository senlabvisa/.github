# Sen Lab Visa

**Laboratoires virtuels STEM pour les élèves du Sénégal** — accessibles, interactifs, fonctionnels hors-ligne.

---

## La mission

Démocratiser l'accès à l'expérimentation scientifique au Sénégal en remplaçant les laboratoires physiques inexistants ou sous-équipés par une plateforme web (PWA) de simulations virtuelles, alignée sur le programme officiel et accessible hors-ligne sur smartphone bas de gamme.

## L'écosystème — 11 repos

```
                  Browser (élève / professeur / admin)
                              |
                              v   port 13050
                +-----------------------------+
                |  sen-lab-web (Next.js PWA)  |
                +-----------------------------+
                              |
                              v   port 3010
                +-----------------------------+
                |  sen-lab-gateway (NestJS)   |
                +-----------------------------+
                              |
        +---------+-----------+-----------+---------+----------+
        v         v           v           v         v          v
     [auth]   [users]    [schools]   [classes] [simulations] [attempts]
                              |
                              v
                          PostgreSQL
```

| Repo | Rôle |
|---|---|
| [`sen-lab-infra`](https://github.com/senlabvisa/sen-lab-infra) | **Point d'entrée** — orchestration Docker, scripts, documentation |
| [`sen-lab-web`](https://github.com/senlabvisa/sen-lab-web) | Frontend PWA (Next.js 14, Tailwind, Framer Motion) |
| [`sen-lab-gateway`](https://github.com/senlabvisa/sen-lab-gateway) | API Gateway HTTP |
| [`sen-lab-auth-service`](https://github.com/senlabvisa/sen-lab-auth-service) | Authentification JWT (argon2id) |
| [`sen-lab-users-service`](https://github.com/senlabvisa/sen-lab-users-service) | Utilisateurs, 4 rôles, import CSV |
| [`sen-lab-schools-service`](https://github.com/senlabvisa/sen-lab-schools-service) | Établissements scolaires |
| [`sen-lab-classes-service`](https://github.com/senlabvisa/sen-lab-classes-service) | Classes et assignations TP |
| [`sen-lab-simulations-service`](https://github.com/senlabvisa/sen-lab-simulations-service) | Catalogue de TP |
| [`sen-lab-attempts-service`](https://github.com/senlabvisa/sen-lab-attempts-service) | Tentatives et scores |
| [`sen-lab-analytics-service`](https://github.com/senlabvisa/sen-lab-analytics-service) | XP, badges, dashboards |
| [`sen-lab-shared-types`](https://github.com/senlabvisa/sen-lab-shared-types) | DTOs TypeScript partagés |

## Démarrer en 4 commandes

**Version actuelle : [v1.0.0](https://github.com/senlabvisa/sen-lab-infra/releases/tag/v1.0.0)** — 87 TP en 3D, atlas anatomique, démarrage simplifié, compatible Windows. La même étiquette est posée sur les 11 dépôts.

Prérequis : [Docker Desktop](https://www.docker.com/products/docker-desktop/) installé **et lancé**, et Git. Dans un dossier vide :

```bash
mkdir senlabvisa && cd senlabvisa
git clone https://github.com/senlabvisa/sen-lab-infra.git
./sen-lab-infra/scripts/bootstrap.sh
./up.sh
```

`bootstrap.sh` clone les 10 autres dépôts côte à côte ; `./up.sh` construit et lance toute la stack (5 à 15 minutes la première fois). Ouvre ensuite **http://localhost:13050** et connecte-toi avec `lycee-limamou/moussa` / `moussa123`.

Pour récupérer les dernières modifications de tous les dépôts : `./sen-lab-infra/scripts/bootstrap.sh` puis `./up.sh`.

**Un script échoue chez toi (Windows sans bash, par exemple) ?** Tout se fait aussi avec Git et Docker seuls, en une commande `docker compose` et sans fichier `.env` : suis la [méthode manuelle](https://github.com/senlabvisa/sen-lab-infra#si-les-scripts-ne-marchent-pas--la-méthode-manuelle), commandes Windows (PowerShell) comprises.

Le guide complet (comptes de test, commandes, dépannage) est dans le README de [`sen-lab-infra`](https://github.com/senlabvisa/sen-lab-infra).

> Ne clone pas un dépôt isolé : aucun ne se lance seul.

## Ancrage local

Chaque TP est conçu autour d'un contexte sénégalais concret pour rendre la science palpable :

- **Loi d'Ohm** (3ème) — Compteur Woyofal de la maison et résistance d'une LED
- **Photosynthèse** (4ème) — Élodée des mares du Saloum
- **Théorème de Pythagore** (4ème) — La corde 3-4-5 du maçon de Thiès

## Contribuer

- **Développeurs** : choisis un repo, fork, ouvre une PR vers `main`
- **Enseignants STEM** : propose un scénario de TP ancré dans ta réalité de classe
- **Designers** : nous cherchons des illustrateurs scientifiques

## Contact

**Sérigne Saliou Faye** — sesaf1998@gmail.com — Université Alioune Diop de Bambey (UADB)
