# Local Deployment Quickstart

Run AutoWonder Community on one machine with Docker Compose. AutoWonder, MySQL,
Redis, and RustFS all run locally. RustFS provides the S3 API for attachments,
skill packages, task packages, and artifacts. The first build needs internet
access to fetch the source, images, and build dependencies.

This guide targets AutoWonder Community 1.4.1 at commit `20efe447` and the
official `rustfs/rustfs:1.0.7` image. The full container build, startup, and
attachment checks were verified on macOS arm64 with Docker Desktop 4.48 and
Compose 2.40. [RustFS Docker documentation](https://docs.rustfs.com/en/installation/container/docker)

## 1. Get the source

Use a macOS or Linux shell with Git, Docker, Docker Compose v2, OpenSSL, and
curl. Leave enough free space in the Docker virtual disk for images, build
dependencies, and tests. The container build supplies Java, Maven, and Node.js.

Clone into a new directory and run the remaining commands from the checkout
root. Keep this directory in a persistent location if you plan to keep the
instance.

```bash
git clone https://github.com/aliyun/alibabacloud-autowonder.git
cd alibabacloud-autowonder
git switch --detach 20efe447b1dea5573a5ccac7f9678a179a41c378
```

## 2. Apply the local deployment patch

The patch enables AutoWonder's built-in S3 backend, adds RustFS and an
idempotent bucket initializer, and selects native platform images. Copy and
run the complete block from the pinned checkout.

<details>
<summary>Local deployment patch</summary>

```bash
git apply <<'PATCH'
diff --git a/APP-META/docker-config/Dockerfile b/APP-META/docker-config/Dockerfile
index 1c3bd7a..d8f83b2 100644
--- a/APP-META/docker-config/Dockerfile
+++ b/APP-META/docker-config/Dockerfile
@@ -12,7 +12,7 @@ RUN --mount=type=cache,target=/root/.m2 \
     --mount=type=cache,target=/root/.cache/auto-wonder/npm \
     mvn -DskipGitCommitId=true package

-FROM eclipse-temurin:21-jre-jammy@sha256:468586c92d39f8cbad76574623db3fe001625ed4d895431c3ff7bd2ec9ce7ae3
+FROM eclipse-temurin:21-jre-jammy@sha256:a1f290685211bdddc1bae17d9de360807e6e2c21db84111d9420416786905e9c

 RUN groupadd --system autowonder && \
     useradd --system --gid autowonder --home /app autowonder && \
diff --git a/docs/community/application.env.example b/docs/community/application.env.example
index d667335..d493236 100644
--- a/docs/community/application.env.example
+++ b/docs/community/application.env.example
@@ -1,15 +1,18 @@
-# REQUIRED: fill in these five before the first start. Attachments, skill
-# packages and artifacts are stored in this bucket; there is no local fallback.
-OSS_BUCKET=your-autowonder-bucket
-OSS_ACCESS_KEY_ID=
-OSS_ACCESS_KEY_SECRET=
-# Public endpoint unless the server runs inside Alibaba Cloud in the same region
-# (then OSS_ENDPOINT can be the -internal endpoint).
-OSS_ENDPOINT=https://oss-cn-hangzhou.aliyuncs.com
-OSS_PUBLIC_ENDPOINT=https://oss-cn-hangzhou.aliyuncs.com
-
-# Everything below has a working default. init-env.sh generates the three
-# secrets; leave the rest as it is unless the comments say otherwise.
+# Bucket names are shared by both backends. The local initializer creates this bucket.
+OSS_BUCKET=autowonder-local
+OSS_ENABLED=false
+S3_ENABLED=true
+S3_ENDPOINT=http://rustfs:9000
+S3_REGION=us-east-1
+S3_ACCESS_KEY_ID=
+S3_ACCESS_KEY_SECRET=
+AUTOWONDER_S3_PORT=19000
+S3_PUBLIC_ENDPOINT=http://127.0.0.1:${AUTOWONDER_S3_PORT}
+# Host ports. Container-to-container addresses stay unchanged.
+AUTOWONDER_MYSQL_PORT=13306
+AUTOWONDER_REDIS_PORT=63790
+AUTOWONDER_APP_PORT=7001
+MYSQL_ROOT_PASSWORD=
 SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/autowonder?useUnicode=true&characterEncoding=utf-8&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Shanghai
 SPRING_DATASOURCE_USERNAME=autowonder
 SPRING_DATASOURCE_PASSWORD=
@@ -18,7 +21,7 @@ REDIS_PORT=6379
 REDIS_PASSWORD=
 AUTOWONDER_SECRET_MASTER_KEY=
 AUTOWONDER_JWT_SECRET=
-AUTOWONDER_PUBLIC_BASE_URL=http://localhost:7001
+AUTOWONDER_PUBLIC_BASE_URL=http://127.0.0.1:${AUTOWONDER_APP_PORT}
 AUTOWONDER_VERSION=1.4.1
 # Only used when AUTOWONDER_SLS_ENABLED=true.
 AUTOWONDER_SLS_ENABLED=false
diff --git a/docs/community/docker-compose.yml b/docs/community/docker-compose.yml
index c575538..406d96e 100644
--- a/docs/community/docker-compose.yml
+++ b/docs/community/docker-compose.yml
@@ -1,7 +1,6 @@
-# Single-file local deployment: MySQL + Redis + AutoWonder.
+# Single-file local deployment: MySQL + Redis + RustFS + AutoWonder.
 #
 #   docs/community/init-env.sh                      # creates .env with fresh secrets
-#   $EDITOR docs/community/.env                     # fill in the OSS_* values
 #   docs/community/build.sh                         # builds the image, upgrades the database, starts the stack
 #
 # .env (copied from application.env.example) is both the variable source for the
@@ -11,20 +10,24 @@
 # `docker compose down` keeps it, only deleting the directory drops it.
 # --wait is what makes `up` return once the server answers on 7001; without it
 # compose returns as soon as the containers are started.
-name: autowonder-community
+name: autowonder-local-s3
+
+x-rustfs-image: &rustfs-image rustfs/rustfs:1.0.7
+x-rustfs-credentials: &rustfs-credentials
+  RUSTFS_ACCESS_KEY: ${S3_ACCESS_KEY_ID:?Run docs/community/init-env.sh first}
+  RUSTFS_SECRET_KEY: ${S3_ACCESS_KEY_SECRET:?Run docs/community/init-env.sh first}

 services:
   mysql:
     image: mysql:8.0
-    platform: linux/amd64
     environment:
       MYSQL_DATABASE: autowonder
       MYSQL_USER: autowonder
       MYSQL_PASSWORD: ${SPRING_DATASOURCE_PASSWORD:?docs/community/.env not found or SPRING_DATASOURCE_PASSWORD unset. Run docs/community/init-env.sh first.}
-      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:-change-root-me}
+      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?Run docs/community/init-env.sh first}
       TZ: Asia/Shanghai
     ports:
-      - "127.0.0.1:33060:3306"
+      - "127.0.0.1:${AUTOWONDER_MYSQL_PORT:-13306}:3306"
     volumes:
       - ${AUTOWONDER_DATA_DIR:-./data}/mysql:/var/lib/mysql
       - ../autowonder-schema.sql:/docker-entrypoint-initdb.d/001-autowonder-schema.sql:ro
@@ -35,7 +38,7 @@ services:
     # Over TCP: the temporary server that runs the init scripts only listens on
     # the socket, and upgrade-db.sh connects over TCP.
     healthcheck:
-      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-uroot", "-p${MYSQL_ROOT_PASSWORD:-change-root-me}"]
+      test: ["CMD-SHELL", "MYSQL_PWD=\"$$MYSQL_PASSWORD\" mysql -h127.0.0.1 -u\"$$MYSQL_USER\" -D\"$$MYSQL_DATABASE\" -Nse 'SELECT 1'"]
       interval: 5s
       timeout: 5s
       retries: 30
@@ -44,7 +47,7 @@ services:
   redis:
     image: redis:7-alpine
     ports:
-      - "127.0.0.1:63790:6379"
+      - "127.0.0.1:${AUTOWONDER_REDIS_PORT:-63790}:6379"
     healthcheck:
       test: ["CMD", "redis-cli", "ping"]
       interval: 5s
@@ -52,6 +55,49 @@ services:
       retries: 30
     restart: unless-stopped

+  rustfs:
+    image: *rustfs-image
+    environment:
+      <<: *rustfs-credentials
+      RUSTFS_ADDRESS: ":9000"
+      RUSTFS_CONSOLE_ENABLE: "false"
+    ports:
+      - "127.0.0.1:${AUTOWONDER_S3_PORT:-19000}:9000"
+    volumes:
+      - rustfs-data:/data
+    healthcheck:
+      test: ["CMD", "curl", "--fail", "--silent", "http://127.0.0.1:9000/health"]
+      interval: 3s
+      timeout: 3s
+      retries: 30
+    restart: unless-stopped
+
+  rustfs-init:
+    image: *rustfs-image
+    environment:
+      <<: *rustfs-credentials
+      S3_BUCKET: ${OSS_BUCKET:?Set OSS_BUCKET to the local bucket name}
+      S3_REGION: ${S3_REGION:-us-east-1}
+    depends_on:
+      rustfs:
+        condition: service_healthy
+    entrypoint: ["/bin/sh", "-ec"]
+    command:
+      - |
+        signed_curl() {
+          printf 'user = "%s:%s"\n' "$$RUSTFS_ACCESS_KEY" "$$RUSTFS_SECRET_KEY" |
+            curl --config - --silent --show-error --max-time 15 \
+              --aws-sigv4 "aws:amz:$$S3_REGION:s3" "$$@"
+        }
+        bucket_url="http://rustfs:9000/$$S3_BUCKET"
+        status="$$(signed_curl --head --output /dev/null --write-out '%{http_code}' "$$bucket_url")"
+        case "$$status" in
+          200) ;;
+          404) signed_curl --fail-with-body --request PUT "$$bucket_url" ;;
+          *) printf 'Bucket check failed (HTTP %s)\n' "$$status" >&2; exit 1 ;;
+        esac
+        printf 'Bucket ready: %s\n' "$$S3_BUCKET"
+
   autowonder:
     # Built from this checkout on first `up`. Once a published image exists, point
     # AUTOWONDER_IMAGE at it (or change the default) and `up` will pull instead.
@@ -59,7 +105,6 @@ services:
     # different local image or docker.io. build.sh also tags each build with the
     # Git version; AUTOWONDER_IMAGE_TAG selects one of those to roll back to.
     image: ${AUTOWONDER_IMAGE:-localhost/autowonder-community:${AUTOWONDER_IMAGE_TAG:-local}}
-    platform: linux/amd64
     build:
       context: ../..
       dockerfile: APP-META/docker-config/Dockerfile
@@ -68,13 +113,18 @@ services:
     # SPRING_DATASOURCE_PASSWORD cannot give the two services different passwords.
     environment:
       SPRING_DATASOURCE_PASSWORD: ${SPRING_DATASOURCE_PASSWORD:?docs/community/.env not found or SPRING_DATASOURCE_PASSWORD unset. Run docs/community/init-env.sh first.}
+      S3_ACCESS_KEY_ID: ${S3_ACCESS_KEY_ID:?Run docs/community/init-env.sh first}
+      S3_ACCESS_KEY_SECRET: ${S3_ACCESS_KEY_SECRET:?Run docs/community/init-env.sh first}
+      OSS_BUCKET: ${OSS_BUCKET:?Set OSS_BUCKET to the local bucket name}
     ports:
-      - "7001:7001"
+      - "127.0.0.1:${AUTOWONDER_APP_PORT:-7001}:7001"
     depends_on:
       mysql:
         condition: service_healthy
       redis:
         condition: service_healthy
+      rustfs-init:
+        condition: service_completed_successfully
     # Without this, `up --wait` returns as soon as the container is running,
     # before Spring answers on 7001.
     healthcheck:
@@ -84,3 +134,12 @@ services:
       retries: 60
       start_period: 10s
     restart: unless-stopped
+
+volumes:
+  rustfs-data:
+
+networks:
+  default:
+    ipam:
+      config:
+        - subnet: ${AUTOWONDER_DOCKER_SUBNET:-10.231.174.0/24}
diff --git a/docs/community/init-env.sh b/docs/community/init-env.sh
index 7127713..f11a9ae 100755
--- a/docs/community/init-env.sh
+++ b/docs/community/init-env.sh
@@ -14,6 +14,9 @@ secret_for() {
     AUTOWONDER_SECRET_MASTER_KEY) openssl rand -base64 32 ;;
     AUTOWONDER_JWT_SECRET) openssl rand -base64 48 ;;
     SPRING_DATASOURCE_PASSWORD) openssl rand -hex 24 ;;
+    MYSQL_ROOT_PASSWORD) openssl rand -hex 24 ;;
+    S3_ACCESS_KEY_ID) openssl rand -hex 10 ;;
+    S3_ACCESS_KEY_SECRET) openssl rand -hex 24 ;;
     *) return 1 ;;
   esac
 }
@@ -48,18 +51,23 @@ if [ -e .env ]; then
 fi

 umask 077
-if have_openssl; then
-  awk -v master="$(openssl rand -base64 32)" -v jwt="$(openssl rand -base64 48)" -v db="$(openssl rand -hex 24)" '
-    /^AUTOWONDER_SECRET_MASTER_KEY=/ { print "AUTOWONDER_SECRET_MASTER_KEY=" master; next }
-    /^AUTOWONDER_JWT_SECRET=/ { print "AUTOWONDER_JWT_SECRET=" jwt; next }
-    /^SPRING_DATASOURCE_PASSWORD=/ { print "SPRING_DATASOURCE_PASSWORD=" db; next }
-    { print }
-  ' application.env.example > .env
-else
-  echo "openssl not found: generate AUTOWONDER_SECRET_MASTER_KEY, AUTOWONDER_JWT_SECRET and SPRING_DATASOURCE_PASSWORD yourself." >&2
-  cp application.env.example .env
+if ! have_openssl; then
+  echo "OpenSSL is required to generate local credentials." >&2
+  exit 1
 fi
+temp_env=$(mktemp .env.XXXXXX)
+trap 'rm -f "$temp_env"' EXIT
+while IFS= read -r line; do
+  key=${line%%=*}
+  case "$key" in
+    AUTOWONDER_SECRET_MASTER_KEY|AUTOWONDER_JWT_SECRET|SPRING_DATASOURCE_PASSWORD|MYSQL_ROOT_PASSWORD|S3_ACCESS_KEY_ID|S3_ACCESS_KEY_SECRET)
+      value=$(secret_for "$key")
+      printf '%s=%s\n' "$key" "$value"
+      ;;
+    *) printf '%s\n' "$line" ;;
+  esac
+done < application.env.example > "$temp_env"
+mv "$temp_env" .env

 echo "Created $(pwd)/.env"
-echo "Next: fill in OSS_ENDPOINT, OSS_PUBLIC_ENDPOINT, OSS_BUCKET, OSS_ACCESS_KEY_ID and OSS_ACCESS_KEY_SECRET,"
-echo "then: docker compose -f docs/community/docker-compose.yml up -d --build --wait"
+echo "Next: docs/community/build.sh"
PATCH
```

</details>

## 3. Generate credentials

Run these commands in the shell you will use for deployment. Compose gives
exported shell values precedence over the project's `.env`, so clear any
matching variables from a previous deployment first.

```bash
unset DOCKER_DEFAULT_PLATFORM OSS_ENABLED OSS_BUCKET OSS_ARTIFACT_BUCKET \
  OSS_SKILL_BUCKET OSS_TASK_PKG_BUCKET OSS_BACKUP_BUCKET S3_ENABLED S3_ENDPOINT \
  S3_PUBLIC_ENDPOINT S3_REGION S3_ACCESS_KEY_ID S3_ACCESS_KEY_SECRET \
  MYSQL_ROOT_PASSWORD SPRING_DATASOURCE_PASSWORD

docs/community/init-env.sh
docker compose -f docs/community/docker-compose.yml config -q
```

The script generates `docs/community/.env` with mode `0600` and preserves
existing values on later runs. Back up this file along with the database and
object data. Keep credential values out of Git and logs.

| Variable | Generated value and purpose |
| --- | --- |
| `S3_ACCESS_KEY_ID` / `S3_ACCESS_KEY_SECRET` | `openssl rand -hex 10` and `openssl rand -hex 24`. Compose passes these to both AutoWonder and RustFS as their shared access key and secret key. |
| `SPRING_DATASOURCE_PASSWORD` | `openssl rand -hex 24`. MySQL and AutoWonder share this password for the `autowonder` database user. |
| `MYSQL_ROOT_PASSWORD` | A separate `openssl rand -hex 24` value for the MySQL root user. |
| `AUTOWONDER_SECRET_MASTER_KEY` | `openssl rand -base64 32`. Keep this key to decrypt credentials already stored in the database. |
| `AUTOWONDER_JWT_SECRET` | `openssl rand -base64 48` for signing login tokens. |

MySQL sets its passwords at first initialization. To rotate a password on an
existing instance, change it in MySQL before updating `.env`.

### Endpoints and bucket

| Setting | Default |
| --- | --- |
| `OSS_ENABLED` / `S3_ENABLED` | `false` / `true`. This selects the S3 backend. |
| `OSS_BUCKET` | `autowonder-local`. AutoWonder shares this bucket name setting across backends. The `rustfs-init` service creates the private bucket on first startup and reuses it on later runs. |
| `S3_ENDPOINT` | `http://rustfs:9000` for requests from the AutoWonder container. |
| `S3_PUBLIC_ENDPOINT` | `http://127.0.0.1:19000` for download links and clients on the host. It follows `AUTOWONDER_S3_PORT`. |
| `S3_REGION` | `us-east-1` for signing S3 requests. |
| AutoWonder, MySQL, Redis | `127.0.0.1:7001`, `127.0.0.1:13306`, and `127.0.0.1:63790`. Set the corresponding `AUTOWONDER_*_PORT` value in `.env` to resolve a host port conflict. |

To discover the published RustFS address after startup, run
`docker compose -f docs/community/docker-compose.yml port rustfs 9000`. To
connect a host-side S3 client, use that endpoint and the access key and secret
key from `.env`. Set the region to `us-east-1` and enable path-style addressing
and SigV4 signing.

The default endpoints are for clients on the same host. For an executor in
another container or on another machine, configure reachable values for
`S3_PUBLIC_ENDPOINT` and `AUTOWONDER_PUBLIC_BASE_URL`, and adjust the published
port bindings. Use each presigned URL as issued because changing its host or
port invalidates the signature.

## 4. Build and start

```bash
docs/community/build.sh
docker compose -f docs/community/docker-compose.yml ps -a
docker compose -f docs/community/docker-compose.yml logs rustfs-init
```

The script builds the image, initializes or upgrades the database, and waits
for the stack to start. Expect `healthy` for AutoWonder, MySQL, Redis, and RustFS,
and `Exited (0)` with `Bucket ready: autowonder-local` for `rustfs-init`.

If you already have the matching image tagged
`localhost/autowonder-community:local` in your runtime Docker context, you can
start it with the following commands.

```bash
docs/community/upgrade-db.sh
docker compose -f docs/community/docker-compose.yml up -d --no-build --wait
```

## 5. Verify the deployment

```bash
curl --fail http://127.0.0.1:7001/checkpreload.htm
curl --fail http://127.0.0.1:7001/api/integrations/capabilities
curl --fail http://127.0.0.1:19000/health
```

The first probe returns `success`. The capabilities response reports
`success: true` and `data.aoneEnabled: false`. The RustFS response reports
`status: ok`.

Open [the registration page](http://127.0.0.1:7001/register). The first account
becomes the platform administrator. Sign in and create a workspace. To verify
object storage, create a work item and upload a small Markdown attachment.
Preview it, download it, and compare it with the original. The download URL
should use the host S3 endpoint, include the bucket in its path, and contain
`X-Amz-Signature`. An unsigned request for the same object should return
HTTP 403.

You can skip the executor prompt while verifying the platform and attachments.
Follow the [executor setup guide](docs/runtime-usage.md) to run work items
through an executor.

## 6. Keep the data and troubleshoot

MySQL stores data in `docs/community/data/mysql`. RustFS stores data in the
Compose named volume `rustfs-data`, which defaults to
`autowonder-local-s3_rustfs-data`. Both `stop` and plain `down` preserve these
locations. `down -v` deletes the RustFS volume for this project. Use the same
Compose project name whenever you want to reopen its objects.

```bash
docker compose -f docs/community/docker-compose.yml stop
docker compose -f docs/community/docker-compose.yml up -d --wait
docker compose -f docs/community/docker-compose.yml logs -f autowonder rustfs
```

| Symptom | What to check |
| --- | --- |
| A host port or Docker subnet is in use | Set the corresponding `AUTOWONDER_*_PORT` or `AUTOWONDER_DOCKER_SUBNET` in `.env`. To run multiple instances, use distinct project names, host ports, and subnets. Recreate the network with plain `down` and then `up -d --wait` after changing the subnet. |
| `exec format error` on Apple silicon | Confirm the patch was applied and clear an inherited `DOCKER_DEFAULT_PLATFORM`. If needed, pull the native MySQL image with `docker pull --platform linux/arm64 mysql:8.0`. |
| The build reports low temporary capacity or runs out of space | Check free space inside the Docker VM. If you build and run in separate Docker contexts, transfer the resulting image with `docker save` and `docker load`. The runtime context must be able to mount the checkout so MySQL can import the schema. |
| `rustfs-init` fails or upload reports an access-key or signature error | Check `docker compose -f docs/community/docker-compose.yml logs rustfs rustfs-init`. Confirm the application and RustFS receive the same generated key pair, the region is `us-east-1`, and no exported settings override `.env`. |
| Upload works but a download times out | Check the published port and `S3_PUBLIC_ENDPOINT`, then request a fresh signed URL from AutoWonder. |
| Pulls or package downloads time out | Check the Docker registry mirror and make sure the build container can reach the configured proxy. Retry `docs/community/build.sh`. |

Before upgrading, back up `.env`, MySQL, and the RustFS volume. Adapt the local
patch for the new checkout, preserve the Compose project name, and repeat the
attachment check after the upgrade. See the
[Community upgrade and rollback guide](docs/community/README.md#upgrade-and-rollback).
