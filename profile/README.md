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

## Démarrage en 1 commande

```bash
git clone https://github.com/senlabvisa/sen-lab-infra.git
cd sen-lab-infra && cat README.md
```

Le README de [`sen-lab-infra`](https://github.com/senlabvisa/sen-lab-infra) explique en détail comment cloner les 11 repos puis lancer toute la stack via Docker en une seule commande (`./up.sh`).

À la fin du démarrage, le frontend est accessible sur **http://localhost:13050**.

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
