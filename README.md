# Manufacturing West Demo Portal v2

A self-service portal for sales reps to browse, review, and launch demos running on a Snowflake account. Built with Next.js 16 and deployed on Snowpark Container Services (SPCS).

## What's New in v2

| Feature | v1 | v2 |
|---------|----|----|
| Demo browsing & filtering | Yes | Yes |
| Admin management wizard | Yes | Yes |
| SPCS proxy (iframe embedding) | No | **Yes** — Launch SPCS demos inline without separate login |
| Session locking | No | **Yes** — Single-user access with idle timeout |
| Streamlit auto-detection | No | **Yes** — Publish Streamlit apps by selecting from a list |
| SPCS service auto-detection | No | **Yes** — Publish SPCS services with auto-detected port/hostname |
| Analytics dashboard | No | **Yes** — Usage metrics, top demos, top users, duration, topic popularity |
| External demo support | External only | **Both** — External (new tab) and proxied (inline) |

## Architecture

```
SPCS Container (port 8080)
+----------------------------------------------------+
|  Nginx (port 8080) → reverse proxy                 |
|    ↓                                               |
|  Next.js App (port 3000)                           |
|    → API Routes (Snowflake SDK, key-pair JWT)      |
|    → SPCS Proxy (/apps/:slug/*) → internal DNS     |
|    → Image proxy (/api/image)                      |
|    → Analytics (/api/analytics)                    |
|    → Service detection (SHOW ENDPOINTS)            |
+----------------------------------------------------+
         |
         v
  PORTAL_PRIVATE_KEY_SECRET (mounted as env var)
         |
         v
  Snowflake SDK (SNOWFLAKE_JWT authenticator)
         |
         v
  DEMO_PORTAL database
    → DEMOS table (registry)
    → DEMO_SESSIONS table (active locks)
    → DEMO_USAGE_LOG table (analytics history)
    → SETTINGS table (dynamic topics/capabilities)
    → IMAGES_STAGE / SCRIPTS_STAGE
```

### Snowflake Objects Created

| Object | Type | Purpose |
|--------|------|---------|
| DEMO_PORTAL | Database | All portal data |
| DEMOS | Table | Demo registry (name, URL, topics, thumbnail, proxy config) |
| DEMO_SESSIONS | Table | Active session locks (single-user enforcement) |
| DEMO_USAGE_LOG | Table | Persistent usage history for analytics |
| SETTINGS | Table | Dynamic topics/capabilities config |
| IMAGES_STAGE | Stage | Demo screenshot storage |
| SCRIPTS_STAGE | Stage | Click-script file storage |
| PORTAL_PRIVATE_KEY_SECRET | Secret | RSA private key for service auth |
| PORTAL_REPO | Image Repository | Docker image storage |
| DEMO_PORTAL_SVC | Service | The running portal app |
| DEMO_PORTAL_POOL | Compute Pool | CPU_X64_XS node |
| DEMO_PORTAL_ROLE | Role | Service access (with ACCOUNTADMIN for service detection) |
| DEMO_PORTAL_SVC | User (SERVICE) | Dedicated service account |
| DEMO_PORTAL_EXTERNAL_ACCESS | EAI | Network egress for Snowflake API + S3 |

## Prerequisites

- Snowflake account on AWS (SPCS requires AWS)
- ACCOUNTADMIN role (or equivalent privileges)
- Docker Desktop (for building the container image)
- Snowflake CLI (`pip install snowflake-cli`)
- Python 3.11+ (for JSON parsing in setup script)
- openssl (for RSA key generation)

## CLI Connection Setup

The setup script uses the Snowflake CLI (`snow`) with key-pair JWT authentication.

### 1. Generate an RSA Key Pair (if you don't have one)

```bash
mkdir -p ~/.snowflake/keys
openssl genrsa 2048 | openssl pkcs8 -topk8 -inform PEM -outform PEM -nocrypt > ~/.snowflake/keys/<connection_name>.p8
chmod 600 ~/.snowflake/keys/<connection_name>.p8
```

Assign the public key to your Snowflake user:

```bash
openssl rsa -in ~/.snowflake/keys/<connection_name>.p8 -pubout -out /tmp/key.pub
PUBLIC_KEY=$(grep -v 'BEGIN\|END' /tmp/key.pub | tr -d '\n')
```

```sql
ALTER USER <username> SET RSA_PUBLIC_KEY='<PUBLIC_KEY>';
```

### 2. Configure `~/.snowflake/connections.toml`

```toml
[<connection_name>]
account = "<ORG>-<ACCOUNT>"
user = "<USERNAME>"
authenticator = "SNOWFLAKE_JWT"
private_key_file = "~/.snowflake/keys/<connection_name>.p8"
role = "ACCOUNTADMIN"
```

### 3. Configure `~/.snowflake/config.toml`

```toml
default_connection_name = "<connection_name>"
```

### 4. Verify

```bash
snow sql --connection <connection_name> -q "SELECT CURRENT_USER()"
```

## Quick Start

```bash
git clone https://github.com/azbarbarian2020/demo-portal_v2.git
cd demo-portal_v2
./setup.sh
```

Estimated time: 5-10 minutes (mostly Docker build + SPCS startup)

The setup script will:

1. Prompt for your Snowflake CLI connection name
2. Auto-detect account, host, and registry
3. Prompt for database, schema, warehouse, and compute pool names
4. Create all infrastructure (database, schema, warehouse, compute pool, image repo, stages)
5. Create service user (DEMO_PORTAL_SVC) with role and grants
6. Generate RSA key-pair and create Snowflake secret
7. Create network rules and external access integration
8. Build and push the Docker image (linux/amd64)
9. Deploy the SPCS service
10. Print the application URL

## Using the Portal

### Adding Demos (Admin)

1. Navigate to the portal URL and log in
2. Click **Admin** in the top-right corner
3. Click **Add Demo** to launch the wizard:
   - **Basic Info**: Name, description, demo type (SPCS or Streamlit)
   - **Service Detection**: Auto-detect SPCS services or Streamlit apps
   - **Categories**: Select topics and capabilities
   - **Files**: Upload screenshot and click-script (optional)
   - **Review**: Confirm and publish

### Proxied vs External Demos

| Type | Behavior | Session Tracking |
|------|----------|-----------------|
| SPCS (proxied) | Loads in iframe within the portal | Full lock + idle timeout |
| Streamlit (external) | Opens in new tab | Lock acquired, auto-expires |
| External URL | Opens in new tab | Lock acquired, auto-expires |

### Analytics Dashboard

Navigate to **Admin > Analytics** (or click the Analytics link in the header) to see:

- **Usage Over Time** — Daily launch counts
- **Top Demos** — Most-launched demos
- **Top Users** — Most active users
- **Session Duration** — Distribution of time spent
- **Topic Popularity** — Which topics attract the most launches
- **Capability Popularity** — Which capabilities are most demonstrated

Filter by date range or username.

### Managing Settings

- Go to **Admin > Settings** to add/remove topics and capabilities
- Changes apply immediately to the filter bar

## Local Development

```bash
cp .env.example .env.local
# Edit .env.local with your credentials
npm install
npm run dev
# Access at http://localhost:3000
```

### Environment Variables (.env.local)

```
SNOWFLAKE_ACCOUNT=<ORG>-<ACCOUNT>
SNOWFLAKE_USER=<USERNAME>
SNOWFLAKE_WAREHOUSE=<WAREHOUSE>
SNOWFLAKE_PRIVATE_KEY_PATH=~/.snowflake/keys/<connection>.p8
SNOWFLAKE_ROLE=ACCOUNTADMIN
```

## Project Structure

```
demo-portal_v2/
  src/
    app/                        # Next.js App Router
      page.tsx                  # Landing page (demo grid + session management)
      admin/                    # Admin dashboard
        page.tsx                # Demo list with CRUD
        add/page.tsx            # Multi-step add wizard
        edit/[id]/page.tsx      # Edit form
        settings/page.tsx       # Topics/capabilities management
        analytics/page.tsx      # Usage analytics dashboard (Recharts)
      apps/[...path]/           # SPCS proxy route (reverse proxy to internal DNS)
      api/                      # API routes
        health/                 # Health check (readiness probe)
        demos/                  # CRUD for demos
          detect-service/       # Auto-detect SPCS service host + port
          detect-streamlit/     # Auto-detect Streamlit apps
          list-services/        # List available SPCS services
          list-streamlits/      # List available Streamlit apps
          check-proxy/          # Verify internal DNS reachability
          [id]/                 # Single demo operations (GET, PUT, DELETE)
        analytics/              # Aggregated usage metrics
        sessions/               # Session lock/unlock/heartbeat
        image/                  # Image proxy (presigned URL -> browser)
        upload/                 # File upload to stages
        settings/               # Dynamic settings
        tiles/                  # Map tile proxy (for geospatial demos)
    components/                 # React components
      Header.tsx                # Dark gradient header with logo + nav
      FilterBar.tsx             # Topic + capability filter chips
      DemoGrid.tsx              # Responsive card grid
      DemoTile.tsx              # Individual demo card (with session status)
      DemoDetail.tsx            # Slide-over detail drawer
      DemoViewer.tsx            # Iframe viewer for proxied demos
    lib/
      snowflake.ts              # Snowflake SDK connection (key-pair JWT)
      types.ts                  # TypeScript interfaces + defaults
  scripts/                      # SQL deployment scripts
  public/                       # Static assets (logos)
  setup.sh                      # Automated deployment
  teardown.sh                   # Safe cleanup
  Dockerfile                    # Multi-stage build
  nginx.conf                    # Reverse proxy config
  supervisord.conf              # Process manager
```

## Scripts

| Script | Purpose |
|--------|---------|
| `./setup.sh` | Full automated deployment (interactive prompts) |
| `./teardown.sh` | Safe cleanup (removes all portal objects) |

## Updating an Existing Deployment

```bash
# 1. Build new image
docker buildx build --platform linux/amd64 --no-cache -t demo-portal:v2 .

# 2. Login and push
snow spcs image-registry login --connection <conn>
REGISTRY=<org-account>.registry.snowflakecomputing.com
docker tag demo-portal:v2 $REGISTRY/<db>/<schema>/portal_repo/demo-portal:v2
docker push $REGISTRY/<db>/<schema>/portal_repo/demo-portal:v2

# 3. Update service (preserves endpoint URL)
snow sql --connection <conn> -q "ALTER SERVICE <db>.<schema>.DEMO_PORTAL_SVC FROM SPECIFICATION \$\$
spec:
  containers:
    - name: portal
      image: /<db>/<schema>/portal_repo/demo-portal:v2
      env:
        SNOWFLAKE_ACCOUNT: <ORG>-<ACCOUNT>
        SNOWFLAKE_USER: DEMO_PORTAL_SVC
        SNOWFLAKE_WAREHOUSE: <WAREHOUSE>
        SNOWFLAKE_ROLE: DEMO_PORTAL_ROLE
      secrets:
        - snowflakeSecret: <db>.<schema>.PORTAL_PRIVATE_KEY_SECRET
          secretKeyRef: secret_string
          envVarName: SNOWFLAKE_PRIVATE_KEY
  endpoints:
    - name: portal
      port: 8080
      public: true
  networkPolicyConfig:
    allowInternetEgress: true
\$\$"
```

## Key Differences from v1

1. **SPCS Proxy**: The `/apps/[...path]/route.ts` route reverse-proxies requests to internal SPCS DNS hostnames, enabling iframe embedding without separate OAuth login.

2. **Session Management**: The DEMO_SESSIONS table tracks who is using each demo. Proxied demos are exclusively locked; external demos show "in use" but don't block other users.

3. **Auto-Detection**: When publishing a demo, the admin wizard can auto-discover SPCS services (with hostname and port) or Streamlit apps in the account.

4. **Analytics**: Persistent usage tracking in DEMO_USAGE_LOG with a Recharts-powered dashboard showing engagement metrics.

5. **Idle Timeout**: Configurable per-demo timeout (default 15 min) auto-releases stale sessions.

## Troubleshooting

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for common issues and fixes.

## License

MIT License
