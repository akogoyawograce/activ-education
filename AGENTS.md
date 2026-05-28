# Activ Education — AGENTS.md

## Repo structure (3 apps + seed/)

```
activ-education/
├── activ_education/          # Flutter mobile (Dart, setState only), entry: lib/main.dart
└── backoffice/               # React 19 + TS 6 + Tailwind v4, entry: src/main.tsx → App.tsx
activ-education-backend/      # Spring Boot 4.0.5 (Java 21, Maven)
seed/                         # SQL + shell scripts to seed deployed API
```

## Commands

### Backend (workdir: activ-education-backend/)
```
docker compose up             # DB :5433 + MinIO :9000/9001 + app :8080
./mvnw spring-boot:run        # local dev (needs DB on :5432)
./mvnw clean compile -DskipTests
```
- DB defaults: `localhost:5432`, user `postgres`, pass `abalakata`, db `activ_education`
- `ddl-auto=update` (no Flyway/Liquibase — schema changes risk data loss)
- Swagger: `http://localhost:8080/swagger-ui.html`
- **Redis** configured in properties (rate limiting, token blacklist) but **no Redis container in docker-compose** — won't work in Docker

### Flutter (workdir: activ-education/activ_education/)
```
flutter pub get && flutter run && flutter test
```
- `Dio` HTTP, `flutter_secure_storage` for JWT, `flutter_dotenv` for `.env`
- `API_BASE_URL=http://4.233.145.112:8080` — **no `/api/v1` suffix** (backoffice has it)
- 401 interceptor at `base_service.dart:34-40`: `_refreshWithLock()` (Completer) + `storage.deleteAll()` si refresh échoue
- Splash screen (`splash_screen.dart:86`): décode le JWT et vérifie `exp` avant navigation — si expiré, `deleteAll()` + redirection onboarding

### Backoffice (workdir: activ-education/backoffice/)
```
npm install && npm run dev     # Vite :5174
npm run build                  # tsc -b && vite build
npm run lint
```
- **No test framework**; **TS 6 strict** (`erasableSyntaxOnly`: no enums, no namespaces, no parameterProperties)
- Stack: react-router-dom v7, @tanstack/react-query v5, Zustand, Tailwind v4, Recharts, Lucide
- `@/` alias → `src/`; `VITE_API_BASE_URL=http://4.233.145.112:8080/api/v1`

## Seed scripts

Deployed DB is empty. Run in order with JWT (admin@activeducation.tg / admin123!):
1. `seed_users.sql` — raw SQL (7 users: superadmin/moderateur/gestionnaire/conseiller/eleve/parent)
2. `seed_bibliotheque.sh` — POST via API (13 séries, 32 filières, 42 métiers, 22 établissements, 12 FAQ)
3. `seed_etablissement_images.sh` — POST via multipart (images placeholder pour tous les établissements)
4. `seed_quiz.sh` — POST via API (RIASEC 30Q + Personnalité 5Q)
5. `seed_universites.sh` — POST via API (117 établissements supérieurs : 5 publics + 112 privés — liste officielle MESR exhaustive ; auto-détection des filières correspondantes par mot-clé depuis l'offreFormation)

## Security

**JWT filter is always active** (SecurityConfig.java) — deployed and local.
- Key file: `src/main/java/.../shared/security/config/SecurityConfig.java` — URL rules + `@PreAuthorize` on controllers
- Custom SPEL: `@security.isOwner(#trackingId)`, `@security.isOwnChild(#eleveTrackingId)`, `@security.isOwnConseiller(#conseillerTrackingId)`

## Architecture quirks

### Backend
- **trackingId (UUID) exposed in URLs**, internal PK `Long` — all entities extend `BaseEntity`
- **Two-phase pgvector**: native SQL for vector search, then JPQL for entity hydration (JPA `InheritanceType.JOINED` loses discriminator in native queries)
- **MinIO**: 3 buckets (images/videos/documents), upload via `/files/upload/{fileType}`, max 500MB
- **Gemini** for embeddings; OpenCode Zen (not deployed) for text gen
- **Lombok `@SuperBuilder`** on abstract `Fiche` hierarchy; BCrypt strength 12
- **`matieresPreferees`** stored as CSV in `TEXT` column, parsed by `EleveMapper`
- **⚠️ `GEMINI_API_KEY` committed** in `activ-education-backend/.env` — rotate it
- **`@Async`** orphan search tracking writes to `recherches_orphelines`

### Flutter
- **4-second polling** for chat (no WebSocket)
- `resolveImageUrl()` rewrites `http://minio:9000/...` to API download path
- `AuthImage` widget reads JWT for image downloads via `/files/download/IMAGE/{fileName}`
- `EleveRequest.motDePasse` is `String?` — not sent on profile updates

### Backoffice
- 3 role levels in router: `CONSEILLER`, `ADMIN`, `SUPER_ADMIN` via `ProtectedRoute`
- Login: `POST /auth/login` → access/refresh tokens in localStorage; axios interceptor injects `Bearer`
- 401 interceptor (`client.ts`): refresh token automatique + file d'attente (isRefreshing) + redirection `/login` si échec
- Admin pages partially built (some use mock data / stubs)

## Critical gaps
1. **No CI/CD**, no pre-commit hooks, no test framework (backoffice)
2. **`ddl-auto=update`** — no schema migration tooling
3. **Backoffice admin pages**: quiz editor, FAQ moderation, stats, roles, agenda are stubs
4. **Deployed DB empty** — seed scripts required
5. **`GET /api/v1/eleves/{id}/resultats-diagnostic`** — Flutter calls without pagination, backend returns `Page<>`
6. **`GEMINI_API_KEY` committed** to repo
7. **No Redis in docker-compose** — rate limiting / token blacklist broken in Docker
8. **Serveur déployé down** (28 Mai ~12:45) — app :8080, MinIO :9000, DB :5433 injoignables
9. **Bug fixé localement :** `ParentRequest.java` et `ConseillerRequest.java` avaient `@NotBlank` sur `motDePasse` → rendu obligatoire même en update → validation `@Valid` → `/error` → 401. Fix : supprimé les annotations `@NotBlank`/`@Size(min=8)` sur le champ `motDePasse`.

## Last session checkpoint (27 May 2026 — suite)

### What was done
#### Session 1 — Migration frontend champs enrichis établissements
- Backend : ajout `contenu` à `FicheResponse.java` + 4 mappers (Etablissement, Filiere, Metier, Serie)
- Flutter model : `FicheEtablissementResponse` → ajout `offreFormation`, `filieresProposees` ; suppr `region` ; nouvelle classe `FicheLien`
- Flutter detail screen : tags `niveau`/`typeEtablissement`, section accordéon `Offre de formation` + `Filières proposées`
- Flutter card Explorer : `resume` affiché dans `_FicheCard`
- Backoffice detail modal : `filieresProposees` (pills), `documentUrls`, `nbConsultations`, `contenu` affichés
- Backoffice forms : fix `contenu: ''` → `item.contenu ?? ''` ; suppression `region` ; ajout textareas `contenu` + `offreFormation` dans create/edit

#### Session 2 — Auth fixes (token expiré, 401 silencieux)
1. **Backoffice — Intercepteur 401 (`client.ts`)** :
   - Refresh token automatique sur 401 avec file d'attente (isRefreshing)
   - Si refresh OK → retry la requête originale
   - Si refresh échoue → vidage localStorage + redirection `/login`
   - Exclusion des endpoints `/auth/login` et `/auth/refresh` (pas de boucle)
2. **Backoffice — `authStore.ts`** : sauvegarde du token dans localStorage **avant** les appels `getMe()` et `getAdmin()`
3. **Flutter — `splash_screen.dart`** : validation expiration JWT (décodage payload, vérification `exp`) — si expiré → `deleteAll()` + onboarding

#### Session 3 (28 May) — Intégration endpoints manquants + fix boucle 401 Flutter
1. **Backoffice — ParentsPage** : CRUD complet (create/edit/delete parent, link/unlink enfant)
2. **Backoffice — SeuilsPage** : create/delete seuil, filter by filière
3. **Backoffice — FAQModerationPage** : create/delete FAQ
4. **Backoffice — ElevesPage** : create/edit/delete élève + metierSouhaite dans detail modal
5. **Backoffice — NotificationsPage** : badge non lues + send notification modal
6. **Backoffice — ConseillerDashboard** : compteur conseillers disponibles
7. **Backoffice — MessagesPage** : badge non lus + delete message
8. **Flutter — 7 services** : ajout `logoutAll`, `supprimerResultat`, `getConseillersDisponibles`, `modifierRDV`, `getRDV` (4 variants), `getNote/getNotesElevePagine`, `getQuestion/getReponse`, `getNotification/getNotificationsPagine/envoyerNotification`
9. **Backend — MoteurDiagnostic supprimé** : 3 fichiers (Controller + Service + Impl), build OK
10. **Flutter — Fix boucle 401 infinie** (`base_service.dart:146-150`) : si le retry après refresh renvoie encore 4xx, `handler.next(error)` au lieu de `handler.resolve(retryResponse)` — évite la boucle refresh→retry→401→refresh...
11. **0 endpoint mort** : tous les 133 endpoints déployés sont utilisés par au moins un client

### What remains
1. **Envoyer prompt consolidé à Claude** pour enrichir les 47 items du Bloc D (`seed/prompt_enrichi_etablissements_togo.md`)
2. **Générer script d'intégration** (Python GET→PUT body complet) une fois les données reçues
3. **Déployer fixes backend** (EntityGraph + PreAuthorize + by-email) quand accès SSH disponible
4. **Lenteur app backoffice** — à investiguer (trop d'appels API au démarrage ?)
5. **Remplir seed data** pour les nouveaux champs quiz (domaine/difficulte/tags/typeQuestion/niveauCible) sur les questions existantes

### Key context for next session
- API : `http://4.233.145.112:8080`, JWT `admin@activeducation.tg / admin123!`
- **Bug 401 Flutter** : le refresh token réussit (200) mais le retry échoue encore 401 — le fix `base_service.dart:146-150` brise la boucle mais les GET/PUT échouent encore. Cause racine probable : body incomplet dans PUT → `@Valid` → `/error` → 401 pour POST/PUT ; `@PreAuthorize` qui échoue pour GET. Fix définitif nécessite déploiement du nouveau JAR backend.
- Scripts Python template : GET fluent + PUT avec body complet
- Prompt consolidé : `seed/prompt_enrichi_etablissements_togo.md`
- Logos écoles : `backoffice/public/images/universites/` (33 fichiers, ~1.5 MB)
- **Backoffice lenteur** : vérifier TanStack Query cache, réduire appels API au montage
- Token JWT : 24h d'expiration (déploiement)
- `dart analyze lib/` : 0 erreur, 2 infos préexistantes
- `npm run build` backoffice : OK
