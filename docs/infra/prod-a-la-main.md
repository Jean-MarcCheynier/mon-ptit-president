# Production à la main (option A″)

Premier montage de la production **entièrement depuis les consoles web**, avant de l'écrire en
Terraform. Chaque ressource créée est notée dans l'[inventaire](#inventaire-pour-terraform) en fin
de document : c'est la liste à importer dans Terraform ensuite.

```
navigateur ──► Cloudflare (DNS + TLS)
                 ├─ monptitpresident.eu/api/*  ─► Worker « api-proxy » ─► Cloud Run « api » (europe-west1, max 1 instance) ─► Neon (aws-eu-central-1)
                 └─ monptitpresident.eu/*      ─► Pages « mon-ptit-president » (front statique, SPA)
```

Front et API restent sur **la même origine** (`https://monptitpresident.eu`), donc rien ne change dans le
code : cookies `SameSite=Lax` sans attribut `Domain`, appels relatifs `/api/...`, contrôle de
l'en-tête `Origin` contre `APP_URL`.

Domaine de production : `monptitpresident.eu` (registrar Namecheap, sans `www`). Projet Google Cloud :
`mon-ptit-president-prod`.

## Avancement

Mis à jour au fil du montage : c'est le point de reprise (autre machine, autre session).

Le domaine est passé de `monptitpresient.online` à `monptitpresident.eu` (2026-12-02) : les étapes
liées au domaine sont à refaire.

- [x] 1. DNS `monptitpresident.eu` délégué à Cloudflare (NS `lana` / `wesley`), Full (strict), Always HTTPS
- [x] 2. Neon `eu-central-1`, branche `production`, base `app`
- [x] 3. Resend : nouveau domaine vérifié, nouvelle clé API → nouvelle version de `smtp-pass`
- [x] 4. Projet GCP `mon-ptit-president-prod`, facturation, budget 5 €, APIs
- [x] 5. Artifact Registry, image `api:3e0ac45`, secrets, `api-runtime`, Cloud Run `api` (health OK)
- [x] 5.5 bis. Nouvelle révision Cloud Run : `APP_URL`, `MAIL_FROM` (et `smtp-pass` latest)
- [x] 7. Seed : 44 candidats, 8 favoris
- [x] 6. OAuth : app publiée, client `485495876485-09e2hcesdul5qqkjddmlkelk66nl8j2u`, secret, révision Cloud Run
- [x] 8. Cloudflare Pages `mon-ptit-president-prod` (Direct Upload, build `3e0ac45`), domaine `monptitpresident.eu` actif
- [x] 9. Worker `api-proxy`, route `monptitpresident.eu/api/*`, workers.dev et Preview URLs désactivés
- [ ] 10. Recette

## ⚠️ À faire avant d'ouvrir aux joueurs : #80 et #88

On peut monter l'infra et la tester sans attendre, mais pas inviter les amis :

- **#80, IP du joueur.** Derrière Cloudflare et Cloud Run, l'API ne voit pas l'IP du joueur.
  `trust proxy` ne fait confiance qu'aux proxys privés (`apps/api/src/setup-app.ts`), et `req.ip`
  vaut l'IP d'un frontal Google. Résultat : la limite de 5 inscriptions par heure et par IP est
  **partagée par tout le monde**. Le Worker ci-dessous transmet l'IP réelle dans `X-Client-IP` ;
  #80 doit la lire.
- **#88, pages `/confidentialite` et `/conditions`.** Google les exige pour publier l'écran de
  consentement OAuth (déclarées à l'étape 6 avant d'exister), et le RGPD impose la première.

## 0. Ce qu'il faut avoir sous la main

- Un compte Google (GCP + OAuth), un compte Cloudflare, un compte Neon, un compte Resend (ou Gmail).
- Une carte bancaire pour activer la facturation GCP (Cloud Run l'exige, même dans le niveau gratuit).
- En local : le dépôt, `pnpm install`, `openssl`.

## 1. Cloudflare : déléguer le DNS (#79)

1. Cloudflare → **Add a domain** → `monptitpresident.eu` → plan **Free**. Vérifier les enregistrements importés
   (il ne doit rien y avoir d'utile : rien ne tourne encore).
2. Chez Namecheap (Domain List → Manage → Nameservers → _Custom DNS_), remplacer les serveurs de noms par les deux que donne Cloudflare.
3. Attendre que la zone passe **Active** (quelques minutes à quelques heures).
   Contrôle : `dig +short NS monptitpresident.eu` renvoie les serveurs `*.ns.cloudflare.com`.
4. **SSL/TLS → Overview** : mode **Full (strict)**. **Edge Certificates** : _Always Use HTTPS_ activé.

## 2. Neon : la base

1. Neon → **New project** :
   - Name : `mon-ptit-president`
   - Postgres : **17** (comme en dev)
   - Region : **AWS Europe Central 1 (Frankfurt)**, la plus proche de `europe-west1` (Belgique)
2. Renommer la branche par défaut en **`production`** (Branches → ⋯ → Rename). Base : `app`.
   Le rôle propriétaire créé par Neon suffit pour l'instant.
3. **Connect** → décocher _Connection pooling_ → copier l'URL **directe** (hôte sans `-pooler`).
   On utilise l'URL directe partout : `prisma migrate deploy` (lancé au démarrage de l'API) a besoin
   d'une connexion directe, et avec une seule instance on n'a pas besoin du pooler.

   ```
   DATABASE_URL=postgresql://<role>:<mdp>@ep-xxx.eu-central-1.aws.neon.tech/app?sslmode=require
   ```

   Neon ajoute `&channel_binding=require` : le retirer. `pg` (l'adaptateur Prisma) ignore ce
   paramètre, il ne sert donc à rien. `sslmode=require` suffit : `pg` 8 le traite déjà comme
   `verify-full`, c'est-à-dire certificat vérifié.

4. Garder cette URL pour l'étape 5 (Secret Manager) et l'étape 7 (seed). Neon impose la région à
   la création : vérifier que l'hôte contient bien `eu-central-1` (le choix par défaut était
   `us-east-2`).

Plan gratuit : la base se met en veille après 5 min sans requête, et le réveil prend environ 1 s.
Les quotas (stockage, heures de calcul, nombre de branches, fenêtre de restauration) changent
souvent : les vérifier sur la page _Pricing_ de Neon le jour du montage.

## 3. E-mails : Resend

Le domaine est chez Cloudflare, donc Resend est simple à brancher (Gmail reste possible, cf.
`apps/api/.env.example`).

1. Resend → **Domains → Add domain** → `monptitpresident.eu`, région `eu-west-1`.
2. Ajouter dans Cloudflare (DNS) les enregistrements donnés : CNAME `send` → `send.forge.rmta.net`
   (SPF et MX de retour), TXT DKIM `resend._domainkey`, TXT `_dmarc`, MX racine (réception). Tous en
   **DNS only** (nuage gris). Cloudflare met les CNAME en _Proxied_ par défaut et avertit quand on
   les repasse en gris : c'est attendu, ils pointent vers Resend, pas vers un serveur à cacher.
   Le « DNS provider » affiché par Resend peut rester « Namecheap » (détecté à l'ajout, pendant la
   propagation) : sans effet sur la vérification. Attendre _Verified_.
3. **API Keys → Create** : permission _Sending access_, domaine `monptitpresident.eu`. C'est le `SMTP_PASS`.

Variables qui en découlent :

```
MAIL_FROM=Mon p’tit président <noreply@monptitpresident.eu>
SMTP_HOST=smtp.resend.com
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER=resend
SMTP_PASS=re_xxx            # secret
```

Cloud Run ne bloque en sortie que le port 25 : le 465 passe.

## 4. Google Cloud : projet, facturation, garde-fous

1. Console → **New project** : nom `mon-ptit-president`, noter l'**ID** (`mon-ptit-president-prod`).
2. **Billing** : lier un compte de facturation.
3. **Billing → Budgets & alerts → Create budget** : 5 €/mois, alertes à 50/90/100 %. C'est la seule
   protection contre une surprise : GCP ne coupe rien tout seul.
4. **APIs & Services → Enable APIs** : _Cloud Run Admin API_, _Artifact Registry API_,
   _Secret Manager API_.

## 5. Google Cloud : image, secrets, service

### 5.1 Artifact Registry

**Artifact Registry → Create repository** :

- Name `api`, format **Docker**, mode _Standard_, type **Region** `europe-west1`
- **Cleanup policies** : _Keep most recent versions_ = 5 (le niveau gratuit couvre 0,5 Go).

### 5.2 Construire et pousser l'image

Depuis **Cloud Shell** (icône `>_` en haut de la console : `gcloud` et `docker` y sont déjà
authentifiés, rien à installer en local) :

```bash
git clone https://github.com/Jean-MarcCheynier/mon-ptit-president.git && cd mon-ptit-president
git switch main   # ce qui part en production
IMAGE=europe-west1-docker.pkg.dev/mon-ptit-president-prod/api/api:$(git rev-parse --short HEAD)
gcloud auth configure-docker europe-west1-docker.pkg.dev
docker build -f apps/api/Dockerfile -t "$IMAGE" .
docker push "$IMAGE"
echo "$IMAGE"
```

(Variante en local : la même chose après `gcloud auth login`. L'image doit être en `linux/amd64` :
ajouter `--platform linux/amd64` sur un Mac ARM.)

### 5.3 Secrets

Générer le secret JWT en local : `openssl rand -base64 48`.

**Secret Manager → Create secret**, un par valeur (réplication automatique) :

| Secret                 | Valeur                                    |
| ---------------------- | ----------------------------------------- |
| `database-url`         | URL directe Neon (étape 2)                |
| `jwt-access-secret`    | sortie de `openssl rand -base64 48`       |
| `smtp-pass`            | clé API Resend (étape 3)                  |
| `google-client-secret` | à créer à l'étape 6 (revenir ici ensuite) |

### 5.4 Compte de service d'exécution

**IAM → Service accounts → Create** : `api-runtime`, sans rôle au niveau projet. Puis, sur chacun
des secrets ci-dessus → **Permissions → Grant access** → `api-runtime@mon-ptit-president-prod.iam.gserviceaccount.com`,
rôle **Secret Manager Secret Accessor**.

### 5.5 Service Cloud Run

**Cloud Run → Deploy container → Service** :

- **Image** : celle poussée en 5.2
- **Service name** : `api`, **Region** : `europe-west1`
- **Authentication** : _Allow public access_ (le Worker l'appelle sans identité Google)
- **Billing** : _Request-based_ (le CPU n'est alloué que pendant les requêtes ; les e-mails sont
  envoyés avant la réponse, donc rien n'est coupé)
- **Scaling** : min **0**, max **1** (rate limiting en mémoire : une seule instance)
- **Ingress** : _All_
- **Container** :
  - Port **3000** (Cloud Run injecte alors `PORT=3000`)
  - Mémoire **512 MiB**, CPU **1**
  - **Variables** :

    ```
    NODE_ENV=production
    APP_URL=https://monptitpresident.eu
    JWT_ACCESS_TTL_SECONDS=900
    REFRESH_TOKEN_TTL_DAYS=30
    RATE_LIMIT_ENABLED=true
    MAIL_FROM=Mon p’tit président <noreply@monptitpresident.eu>
    SMTP_HOST=smtp.resend.com
    SMTP_PORT=465
    SMTP_SECURE=true
    SMTP_USER=resend
    ```

  - **Secrets exposés en variables** (version `latest`) : `DATABASE_URL` ← `database-url`,
    `JWT_ACCESS_SECRET` ← `jwt-access-secret`, `SMTP_PASS` ← `smtp-pass`
    (et `GOOGLE_CLIENT_SECRET` ← `google-client-secret` après l'étape 6)
- **Security** : compte de service `api-runtime`

Ne pas poser `PORT` (Cloud Run l'injecte) ni `GOOGLE_CLIENT_ID` avant l'étape 6 : sans lui, le
bouton Google est masqué.

Au premier démarrage, le conteneur applique les migrations sur Neon puis démarre (sonde de
démarrage TCP par défaut : 240 s, large). URL du service :
`https://api-485495876485.europe-west1.run.app`.

Contrôle : `curl https://api-485495876485.europe-west1.run.app/api/health` → `{"status":"ok"}`.

## 6. Google OAuth (connexion Google)

Dans le même projet GCP :

1. **Google Auth Platform → Get started** : nom `Mon p'tit président`, e-mail de support, audience
   _External_.
   **Branding** : domaine autorisé `monptitpresident.eu`, **pas de logo** (un logo déclenche la
   vérification de la marque, plusieurs jours). Google exige trois liens pour publier :
   - home page : `https://monptitpresident.eu`
   - privacy policy : `https://monptitpresident.eu/confidentialite`
   - terms of service : `https://monptitpresident.eu/conditions`

   Les deux dernières pages sont à créer (#88) : Google ne vérifie pas leur contenu pour des
   scopes non sensibles sans logo, donc on peut publier avant qu'elles existent.
   **Audience → Publish app** (sinon seuls les « test users » peuvent se connecter). Les scopes
   `openid email profile` ne demandent pas de vérification Google.
2. **Clients → Create client** → _Web application_ `mon-ptit-president-prod` :
   - Authorized JavaScript origins : `https://monptitpresident.eu`
   - Authorized redirect URIs : `https://monptitpresident.eu/api/auth/google/callback`
3. Mettre le secret dans `google-client-secret` (5.3), donner l'accès à `api-runtime`, puis
   **Cloud Run → api → Edit & deploy new revision** : `GOOGLE_CLIENT_ID` + secret `GOOGLE_CLIENT_SECRET`.

## 7. Seed de la production

Le seed est idempotent et fait pour tourner en production. Depuis **Cloud Shell**, avec l'image
construite en 5.2 (déjà présente dans Cloud Shell, sinon `docker pull "$IMAGE"`) : l'URL de la base est
lue dans Secret Manager, elle n'est ni tapée ni affichée.

```bash
IMAGE=europe-west1-docker.pkg.dev/mon-ptit-president-prod/api/api:<tag>
docker run --rm \
  -e DATABASE_URL="$(gcloud secrets versions access latest --secret=database-url)" \
  "$IMAGE" node dist/seed/run.js
```

Les migrations ont déjà été appliquées par le démarrage de Cloud Run (étape 5.5).

## 8. Cloudflare Pages : le front

On choisit **Direct Upload** et pas _Connect to Git_ (décidé le 2026-12-02), et un projet ne peut
pas changer de mode après sa création :

- avec Git, Cloudflare publierait le front à chaque merge sur `main` alors que l'API (Cloud Run)
  reste déployée à part : front et API désynchronisés (schémas partagés de `packages/shared`) ;
- les previews `*.pages.dev` construites par Cloudflare n'auraient pas d'API derrière (le Worker
  n'est routé que sur le domaine) ; les previews complètes (#84) passent par GitHub Actions ;
- #83 déploiera API puis front dans un même workflow, sur le même commit, avec
  `wrangler pages deploy`.

1. En local : `pnpm turbo run build --filter=@presidency-bingo/web` → dossier `apps/web/dist`.
2. Cloudflare → **Workers & Pages → Create** → lien **« Looking to deploy Pages? Get started »**
   en bas de l'écran → **Upload assets** : projet `mon-ptit-president-prod`, déposer le **contenu** de
   `apps/web/dist`. Branche de production : `main`.

   ⚠️ Piège : l'écran _Create_ propose d'abord un **Worker** (« Upload static files »). Il crée un
   Worker avec fichiers statiques (`*.workers.dev`), sans fallback SPA : toute URL profonde
   (`/login`, `/verify-email?token=…`) répond 404 vide. Le bon projet a une URL `*.pages.dev`.
3. Sans `404.html` dans le build, Pages sert `index.html` pour tout chemin inconnu (mode SPA) :
   le routeur TanStack prend le relais, rien à configurer.
4. **Custom domains → Set up a custom domain** → `monptitpresident.eu` (Cloudflare crée l'enregistrement DNS).
   Optionnel : `www.monptitpresident.eu` + une _Redirect Rule_ `www` → apex.

Le custom domain reste quelques minutes en _Initializing_ : le domaine répond alors **522**, c'est
normal, attendre _Active_.

Contrôle : `https://monptitpresident.eu` et `https://monptitpresident.eu/login` affichent l'app ; `https://monptitpresident.eu/api/health` renvoie encore
du HTML (le Worker n'est pas branché).

## 9. Worker « api-proxy » : `/api/*` → Cloud Run

1. **Workers & Pages → Create → Worker** : `api-proxy`, **Deploy**, puis **Edit code** et coller :

   ```js
   // Proxies https://monptitpresident.eu/api/* to Cloud Run, keeping the browser on a single origin.
   export default {
     async fetch(request, env) {
       const url = new URL(request.url);
       const target = new URL(url.pathname + url.search, env.API_ORIGIN);

       const headers = new Headers(request.headers);
       headers.delete('host'); // Cloud Run routes on its own *.run.app host
       headers.set('X-Forwarded-Host', url.host);
       headers.set('X-Forwarded-Proto', 'https');
       const clientIp = request.headers.get('CF-Connecting-IP');
       if (clientIp) headers.set('X-Client-IP', clientIp); // read by the API once #80 lands

       return fetch(target, {
         method: request.method,
         headers, // Cookie and Origin pass through untouched
         body: request.body,
         redirect: 'manual', // OAuth redirects and their Set-Cookie must reach the browser
       });
     },
   };
   ```

2. **Settings → Variables and Secrets** : `API_ORIGIN` = `https://api-485495876485.europe-west1.run.app` (type _Text_).
3. **Settings → Domains & Routes** :
   - **Add → Route** : `monptitpresident.eu/api/*`, zone `monptitpresident.eu`, _Fail closed_.
   - Désactiver `workers.dev` et les _Preview URLs_ (le proxy ne doit répondre que sur le domaine).

   Sur un même nom d'hôte, la route d'un Worker passe avant le domaine personnalisé de Pages.

Contrôle : `curl https://monptitpresident.eu/api/health` → `{"status":"ok"}`.

## 10. Recette

- [ ] `https://monptitpresident.eu` charge, en HTTPS, rechargement d'une page profonde OK (SPA)
- [ ] Inscription → e-mail reçu (Resend → _Emails_ pour voir les envois) → lien → connecté
- [ ] Déconnexion / reconnexion ; après 15 min, l'access token se rafraîchit sans retour au login
- [ ] Connexion Google
- [ ] Mot de passe oublié
- [ ] Les cookies `access_token` / `refresh_token` sont posés sur `monptitpresident.eu`, `Secure`, `HttpOnly`
- [ ] Cloud Run → Metrics : une seule instance au maximum ; Logs sans erreur au démarrage
- [ ] Neon : les tables et le pool de candidats sont là

## 11. Livrer une nouvelle version à la main

1. **Sauvegarde** : Neon → Branches → **Create branch** depuis `production`, nom
   `backup-<date>-<sha>`. Supprimer les plus anciennes (le plan gratuit limite le nombre de branches).
2. API : refaire 5.2 avec le nouveau commit, puis Cloud Run → **Edit & deploy new revision** →
   nouvelle image. Les migrations passent au démarrage de la révision.
3. Front : rebuild, puis Pages → **Create new deployment** → déposer `apps/web/dist`.
4. Seed (étape 7) si les données de l'élection ont changé.

**Restauration** : Neon → branche `production` → **Restore** depuis la branche de sauvegarde (ou un
instant passé, dans la fenêtre de restauration du plan). Revenir à la révision Cloud Run précédente :
**Revisions → Manage traffic** → 100 % sur l'ancienne.

## Inventaire (pour Terraform)

À remplir au fur et à mesure (noms et identifiants, **jamais de valeurs secrètes**).

| Fournisseur | Ressource                         | Nom / ID                                                                                                                                  |
| ----------- | --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Cloudflare  | Zone (NS `lana`, `wesley`)        | `monptitpresident.eu`                                                                                                                     |
| Cloudflare  | SSL mode, Always HTTPS            | Full (strict), on                                                                                                                         |
| Cloudflare  | DNS Resend (SPF, DKIM, MX)        | CNAME `send` → `send.forge.rmta.net`, TXT `resend._domainkey`, TXT `_dmarc` (p=none), tous DNS only ; pas de MX racine (pas de réception) |
| Cloudflare  | Pages project (Direct Upload)     | `mon-ptit-president-prod` (`mon-ptit-president-prod.pages.dev`), custom domain apex                                                       |
| Cloudflare  | Worker + var `API_ORIGIN` + route | `api-proxy`, `monptitpresident.eu/api/*`                                                                                                  |
| Neon        | Projet / région / branche / base  | `mon-ptit-president`, `ep-curly-paper-bgajrot0` (eu-central-1), `production`, `app`, rôle `app_owner`                                     |
| Resend      | Domaine + clé API                 |                                                                                                                                           |
| GCP         | Projet + budget                   | `mon-ptit-president-prod`, 5 €/mois                                                                                                       |
| GCP         | APIs activées                     | run, artifactregistry, secretmanager                                                                                                      |
| GCP         | Artifact Registry                 | `europe-west1/api`, cleanup keep 5                                                                                                        |
| GCP         | Secrets                           | `database-url`, `jwt-access-secret`, `smtp-pass`, `google-client-secret`                                                                  |
| GCP         | Service account                   | `api-runtime` (secretAccessor par secret)                                                                                                 |
| GCP         | Cloud Run service                 | `api`, europe-west1, 0–1, 512 MiB, port 3000, `https://api-485495876485.europe-west1.run.app`                                             |
| GCP         | OAuth branding + client Web       | `mon-ptit-president-prod`, client ID `485495876485-09e2hcesdul5qqkjddmlkelk66nl8j2u.apps.googleusercontent.com`                           |
