# AGENTS.md

Guide pour les agents de code (Claude Code, Codex, etc.) travaillant sur TractorTracker.
Pour l'installation et le déploiement détaillés, voir [README.md](README.md).

## Projet

Suivi GPS d'un tracteur agricole via un tracker **Ticatag** : position actuelle, historique sur carte,
heures travaillées par jour, notification push à la reprise d'activité. Une seule machine pour l'instant,
mais le modèle est multi-machines.

Langue : **français** (UI, messages de log, commits, échanges).

## Stack

| Partie | Techno |
|---|---|
| Backend | .NET 10, ASP.NET Core Web API (contrôleurs), Serilog |
| Données | EF Core + Npgsql + PostGIS (NetTopologySuite, SRID 4326) |
| Frontend | Vue 3 + TypeScript, Pinia, PrimeVue 4 (Aura, dark), OpenLayers, Chart.js |
| Push | WebPush (VAPID) |
| Infra | Docker Compose sur VPS, nginx-proxy + Let's Encrypt |

## Architecture

Clean Architecture, dépendances dirigées vers le domaine :

```
src/
  TractorTracker.Domain/          Entités (Machine, PositionRecord, PushSubscription) + interfaces de repositories
  TractorTracker.Application/     Use cases (GetCurrentPosition, GetPositionHistory, GetDailyWorkHours) + DTOs
  TractorTracker.Infrastructure/  AppDbContext, configurations EF, repositories, PushNotificationService
  TractorTracker.Api/             Program.cs, contrôleurs (Machines, Push, Webhook), AppOptions
frontend/src/
  api/machineApi.ts               Appels HTTP (axios)
  stores/machineStore.ts          État Pinia
  components/                     TrackerMap, MapFilters, WorkHoursChart, SettingsPanel
  views/DashboardView.vue         Page unique
```

Règles :
- Le Domain ne référence rien d'autre. L'Application ne connaît que le Domain.
- Les nouveaux use cases s'enregistrent dans `Program.cs`, les services d'infra dans `DependencyInjection.cs`.
- La configuration applicative passe par `AppOptions` (section `App`, surchargée par variables d'env `App__...`).

## Flux de données

- **Webhook Ticatag** `POST /api/webhook/ticatag`, événement `location_changed`. La machine est retrouvée par
  `device.serial_number` = `Machine.TrackerDeviceId`. Le JSON brut est loggé (si `EnableWebhookRawLog`).
- Le webhook répond toujours `200 OK`, même sur payload invalide ou appareil inconnu (on logge, on n'échoue pas,
  pour éviter les rejeux Ticatag).
- Si l'écart avec la position précédente dépasse `InactivityThresholdHours`, une notification push est envoyée.
- Les endpoints de lecture ciblent la machine `App:MachineId` (variable `MACHINE_ID` du `.env` en prod).
- Le critère « travail actif » est volontairement simple (tout déplacement compte). Ne pas l'affiner sans décision.

## Pièges connus (dates et fuseaux)

- **VPS en UTC.** Côté C#, ne jamais utiliser `ToLocalTime()` pour un affichage : convertir explicitement avec
  `TimeZoneInfo.FindSystemTimeZoneById("Europe/Paris")`.
- **Frontend :** ne pas utiliser `toISOString().substring(0, 10)` pour obtenir une date du jour (décalage UTC+1/+2).
  Construire `YYYY-MM-DD` depuis `getFullYear()/getMonth()/getDate()`. Les bornes envoyées à l'API restent en ISO UTC.
- Les dates saisies utilisent le `DatePicker` PrimeVue (locale française globale dans `main.ts`, lundi en premier jour).
  Pas de `<input type="date">`.

## Commandes

```bash
# Backend
dotnet build
dotnet run --project src/TractorTracker.Api          # http://localhost:5204

# Migration EF (appliquées automatiquement au démarrage)
dotnet ef migrations add <Nom> -p src/TractorTracker.Infrastructure -s src/TractorTracker.Api

# Frontend
cd frontend && npm install && npm run dev            # http://localhost:5173
npm run build                                        # inclut vue-tsc (type-check)
```

Il n'y a **pas de tests automatisés**. Vérifier au minimum `dotnet build` et `npm run build` avant de livrer,
et tester les changements d'UI dans le navigateur.

## Docker / déploiement

- `docker-compose.yml` : services `api` (réseaux `cedpich-db` + interne) et `frontend` (nginx, proxy `/api/`).
- Base PostGIS externe : conteneur `cedpich-postgis-db`, non géré par ce dépôt.
- Healthcheck API : `curl` sur `/health` (curl est installé dans l'image runtime pour ça).
- Mise à jour sur le VPS : `git pull && docker compose up -d --build`.
- Secrets uniquement dans `.env` (jamais commité). Ne jamais régénérer les clés VAPID : cela invalide toutes
  les souscriptions push.

## Façon de travailler

- **Expliquer avant d'agir** pour tout choix non trivial (infra, Docker, nouvelle dépendance, changement d'approche) :
  présenter les options et une recommandation, puis attendre la décision. Les corrections évidentes et locales
  peuvent être faites directement.
- Vérifier les faits (image de base, endpoints existants, code réel) avant de conclure.
- Commits : Conventional Commits en français, ex. `feat(map): ...`, `fix(docker): ...`, `fix(notif): ...`.
  Ne commiter / pousser que sur demande.
- Pas de refactor ou d'abstraction au-delà de la demande. Commentaires rares et courts.
