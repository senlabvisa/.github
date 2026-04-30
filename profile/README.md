# 🧪 Sen Lab Visa

> **Laboratoires virtuels STEM** pour les élèves du Sénégal — accessibles, interactifs, hors-ligne.

[![Stack](https://img.shields.io/badge/stack-NestJS_+_Next.js_+_Postgres-8B5CF6)](https://github.com/senlabvisa/sen-lab-infra)
[![License](https://img.shields.io/badge/license-MIT-green)](https://github.com/senlabvisa)
[![Phase](https://img.shields.io/badge/phase-0_(MVP)-blue)](https://github.com/senlabvisa/sen-lab-infra#-roadmap)

---

## 🎯 La mission

**Démocratiser l'accès à l'expérimentation scientifique** au Sénégal en remplaçant les laboratoires physiques inexistants ou sous-équipés par une plateforme web (PWA) de simulations virtuelles, alignée sur le programme officiel et accessible **hors-ligne** sur smartphone bas de gamme.

## 🏛️ L'écosystème — 11 repos

```
                  ┌─── sen-lab-web (PWA Next.js)
                  │
                  ▼
            sen-lab-gateway
                  │
   ┌──────────────┼──────────────┐
   ▼              ▼              ▼
auth · users · schools · classes · simulations · attempts · analytics
                  │
                  ▼
            PostgreSQL
```

| Repo | Rôle |
|---|---|
| [`sen-lab-infra`](https://github.com/senlabvisa/sen-lab-infra) | 🏗️ Orchestration Docker · **point de départ** |
| [`sen-lab-web`](https://github.com/senlabvisa/sen-lab-web) | 🎨 Frontend PWA (Next.js 14 + Framer Motion) |
| [`sen-lab-gateway`](https://github.com/senlabvisa/sen-lab-gateway) | 🚪 API Gateway HTTP |
| [`sen-lab-auth-service`](https://github.com/senlabvisa/sen-lab-auth-service) | 🔐 Authentification JWT |
| [`sen-lab-users-service`](https://github.com/senlabvisa/sen-lab-users-service) | 👥 Utilisateurs (4 rôles) |
| [`sen-lab-schools-service`](https://github.com/senlabvisa/sen-lab-schools-service) | 🏫 Établissements scolaires |
| [`sen-lab-classes-service`](https://github.com/senlabvisa/sen-lab-classes-service) | 🎓 Classes & assignations TPs |
| [`sen-lab-simulations-service`](https://github.com/senlabvisa/sen-lab-simulations-service) | 🧪 Catalogue de TPs |
| [`sen-lab-attempts-service`](https://github.com/senlabvisa/sen-lab-attempts-service) | 🎯 Tentatives & scores |
| [`sen-lab-analytics-service`](https://github.com/senlabvisa/sen-lab-analytics-service) | 📊 XP, badges, dashboards |
| [`sen-lab-shared-types`](https://github.com/senlabvisa/sen-lab-shared-types) | 📦 DTOs TypeScript partagés |

## 🚀 Démarrage en 1 commande

```bash
git clone https://github.com/senlabvisa/sen-lab-infra.git
cd sen-lab-infra && cat README.md         # suit les instructions
```

→ Postgres + 7 microservices + gateway + frontend en **2 min** sur **http://localhost:13050**.

## 🇸🇳 Ancrage local

Chaque TP est conçu autour d'un **contexte sénégalais concret** :

- **Loi d'Ohm** (3ème) → Compteur Woyofal de la maison + LED
- **Photosynthèse** (4ème) → Élodée des mares du Saloum
- **Théorème de Pythagore** (4ème) → La corde 3-4-5 du maçon de Thiès

## 🤝 Contribuer

- 👨‍💻 **Devs** : choisis un repo, fork, PR
- 👩‍🏫 **Enseignants STEM** : propose un scénario de TP ancré dans ta réalité de classe
- 🎨 **Designers** : on cherche des illustrateurs scientifiques

## 📧 Contact

**Sérigne Saliou Faye** — sesaf1998@gmail.com — UADB
