# MediQLabs: fresh production deploy on AWS

This guide sets up MediQLabs production from nothing in a new AWS account. It copies nothing from the old server: every image is built fresh, every setting comes from its own provider, and every secret is newly generated.

One server runs everything, behind nginx with HTTPS:

| Site | Address | Repo | Container |
|---|---|---|---|
| Backend API | `https://api.mediqlabs.in` | `everest-client-backend` | `backend` |
| Admin website | `https://admin.mediqlabs.in` | `mediqlabs-Admin-Frontend` | `admin-frontend` |
| Client website | `https://mediqlabs.in`, `https://www.mediqlabs.in` | client frontend repo | `client-frontend` |

There is **one backend**. It serves the client site, the admin site and both mobile apps (the patient app and `mediqlabs-admin-app`). Both apps already call `https://api.mediqlabs.in`, so they need no new build.

Every command says where to run it:

- **[Mac]**: your laptop.
- **[Server]**: the new EC2 server, over SSH, in `~/mediqlabs-infra` unless stated.
- **[AWS]**: the AWS console of the new account, region **Asia Pacific (Mumbai) ap-south-1**.
- **[GoDaddy]**, **[Atlas]**, **[Google]**, **[Apple]**, **[GitHub]**: that provider's website.

Write down these values as you go. The guide uses these names for them:

| Name | What it is | From step |
|---|---|---|
| `ACCOUNT_ID` | 12-digit AWS account ID | 1.2 |
| `ECR_REGISTRY` | `ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com` | 2.1 |
| `BUCKET` | S3 bucket name, e.g. `mediqlabs-files` | 2.3 |
| `NEW_IP` | The server's Elastic IP | 3.3 |
| `DB_URI` | MongoDB connection string | 4 |

> **What "fresh" means for users.** New `JWT_SECRET` and `REPORT_TOKEN_ENC_KEY` values sign everybody out once. With a new empty database (step 4) nothing else is affected. If you point `DB_URI` at a database that already has data instead, report links sent from the old system stop working, and files stored in the old bucket won't load.

---

## 1. Before you start

### 1.1 What you need

- Admin access to the **new AWS account**.
- **GoDaddy** login for `mediqlabs.in` (DNS).
- A **MongoDB Atlas** account.
- A **Google Cloud** project, for Google sign-in.
- An **Apple Developer** account, for Apple sign-in. The backend won't start without the Apple settings (5.4).
- **GitHub** access to the infra repo and the three app repos.
- On your Mac: **Docker Desktop**, **git** and the **AWS CLI v2** (`brew install awscli`).

### 1.2 AWS CLI profile

**[AWS] IAM → Users → Create user** `mediqlabs-admin-cli` → attach **AdministratorAccess** → **Security credentials → Create access key → Command Line Interface**.

**[Mac]**

```bash
aws configure --profile mediqlabs      # paste the key; region ap-south-1; output json
aws sts get-caller-identity --profile mediqlabs
```

The `Account` value is `ACCOUNT_ID`.

---

## 2. AWS: image registry, file storage, access

All **[Mac]** unless stated.

### 2.1 ECR repositories (one per app)

```bash
for r in mediqlabs-backend mediqlabs-admin-frontend mediqlabs-client-frontend; do
  aws ecr create-repository --profile mediqlabs --region ap-south-1 --repository-name "$r"
done
```

`ECR_REGISTRY` is `ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com`.

### 2.2 Server role (lets the server pull images)

**[AWS] IAM → Roles → Create role**

1. Trusted entity: **AWS service → EC2**.
2. Permission: **AmazonEC2ContainerRegistryReadOnly**.
3. Name: `mediqlabs-ec2`.

### 2.3 S3 bucket for uploaded files

Bucket names are unique across all of AWS, so `mediqlabs` may already be taken. Use `mediqlabs-files` (or any free name); that is `BUCKET`. Replace `mediqlabs-files` below if you pick another name.

```bash
aws s3api create-bucket --profile mediqlabs --bucket mediqlabs-files \
  --create-bucket-configuration LocationConstraint=ap-south-1
```

The bucket stays private: the backend uploads the files and hands out signed links. Allow the websites to load those links from the browser:

```bash
cat > /tmp/cors.json <<'EOF'
{
  "CORSRules": [{
    "AllowedOrigins": ["https://mediqlabs.in", "https://www.mediqlabs.in", "https://admin.mediqlabs.in"],
    "AllowedMethods": ["GET", "HEAD"],
    "AllowedHeaders": ["*"],
    "MaxAgeSeconds": 3000
  }]
}
EOF
aws s3api put-bucket-cors --profile mediqlabs --bucket mediqlabs-files --cors-configuration file:///tmp/cors.json
```

### 2.4 Access key for the backend

The backend reads `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` at startup, so it needs its own IAM user.

**[AWS] IAM → Users → Create user** `mediqlabs-backend-s3`, without console access. On the **Set permissions** page attach nothing: click **Next**, then **Create user**. (The create-user wizard can't make inline policies, and `mediqlabs-files-rw` doesn't exist yet, so searching for it finds nothing.)

Then open the new user → **Permissions** tab → **Add permissions** ▾ → **Create inline policy** → **JSON**, and paste:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:ListBucket"], "Resource": "arn:aws:s3:::mediqlabs-files" },
    { "Effect": "Allow", "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"], "Resource": "arn:aws:s3:::mediqlabs-files/*" }
  ]
}
```

Name it `mediqlabs-files-rw`. Then **Security credentials → Create access key → Application running on an AWS compute service**, and keep both values for 5.4.

---

## 3. AWS: the server

### 3.1 Security group

**[AWS] EC2 → Security Groups → Create**, name `mediqlabs-web`:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | **My IP** |
| HTTP | 80 | 0.0.0.0/0 and ::/0 |
| HTTPS | 443 | 0.0.0.0/0 and ::/0 |

Open nothing else. nginx is the only way in.

### 3.2 Launch the instance

**[AWS] EC2 → Launch instance**

| Setting | Value |
|---|---|
| Name | `mediqlabs-prod` |
| AMI | **Ubuntu Server 24.04 LTS (64-bit x86)** |
| Type | **t3.medium** (2 vCPU, 4 GB) |
| Key pair | Create `mediqlabs-prod` (.pem) and download it |
| Security group | `mediqlabs-web` |
| Storage | 30 GB gp3 |
| Advanced details → IAM instance profile | `mediqlabs-ec2` |

### 3.3 Elastic IP

**[AWS] EC2 → Elastic IPs → Allocate**, then **Actions → Associate** with `mediqlabs-prod`. That address is `NEW_IP`.

### 3.4 Point DNS at the server

**[GoDaddy] My Products → mediqlabs.in → DNS.** Set these records (edit them if they exist, add them if not), TTL 600:

| Type | Name | Value |
|---|---|---|
| A | `@` | `NEW_IP` |
| A | `api` | `NEW_IP` |
| A | `admin` | `NEW_IP` |
| CNAME | `www` | `@` (or an A record to `NEW_IP`) |

Do this now: DNS takes a few minutes to spread while you do steps 4–6. Until step 7 the sites show no HTTPS page.

**[Mac]** Check:

```bash
for h in mediqlabs.in www.mediqlabs.in api.mediqlabs.in admin.mediqlabs.in; do echo "$h → $(dig +short $h | tail -1)"; done
```

All four must show `NEW_IP` before step 7.

---

## 4. Database: MongoDB Atlas

**[Atlas]**

1. **New project** `MediQLabs Prod` → **Create cluster**: provider **AWS**, region **Mumbai (ap-south-1)**. Use M10 or bigger for production (M0 free tier is fine for a trial).
2. **Database Access → Add new database user**: username `mediqlabs`, autogenerate a password and save it. Role: **Read and write to any database**.
3. **Network Access → Add IP Address**: `NEW_IP/32`, comment `mediqlabs-prod`.
4. **Clusters → Connect → Drivers**: copy the `mongodb+srv://` string, put the password in, and add the database name `everest` before the `?`:
   ```
    mongodb+srv://mediqlabs:<password>@<cluster>.mongodb.net/everest?retryWrites=true&w=majority
   ```

    That is `DB_URI`. If the password contains `@ : / ? #`, URL-encode those characters.
5. **Backup** (M10+): check that **Cloud Backup** is on.

The backend creates its collections and indexes itself on first start.

---

## 5. Prepare the server

**[Mac]**

```bash
chmod 400 ~/Downloads/mediqlabs-prod.pem && mv ~/Downloads/mediqlabs-prod.pem ~/.ssh/
cat >> ~/.ssh/config <<'EOF'
Host mediqlabs-prod
  HostName NEW_IP
  User ubuntu
  IdentityFile ~/.ssh/mediqlabs-prod.pem
EOF
ssh mediqlabs-prod
```

Everything in 5.1 to 5.6 is **[Server]**.

### 5.1 Updates, swap, time zone, tools

```bash
sudo apt-get update && sudo apt-get -y upgrade
sudo timedatectl set-timezone Asia/Kolkata

sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

sudo apt-get install -y unzip git certbot
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker ubuntu

curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o /tmp/awscliv2.zip
unzip -q /tmp/awscliv2.zip -d /tmp && sudo /tmp/aws/install && rm -rf /tmp/aws /tmp/awscliv2.zip

exit          # log out and back in so the docker group applies
```

**[Mac]** `ssh mediqlabs-prod`, then **[Server]**:

```bash
docker compose version                 # works without sudo
aws sts get-caller-identity            # shows ACCOUNT_ID and the mediqlabs-ec2 role
```

### 5.2 Get the infra repo

```bash
ssh-keygen -t ed25519 -N '' -f ~/.ssh/github_infra -C mediqlabs-prod
cat ~/.ssh/github_infra.pub
```

**[GitHub]** `ManishKhulbe/mediqlabs-infra` → **Settings → Deploy keys → Add deploy key**. Paste the key; leave write access off.

```bash
cat >> ~/.ssh/config <<'EOF'
Host github.com
  IdentityFile ~/.ssh/github_infra
  IdentitiesOnly yes
EOF
cd ~ && git clone git@github.com:ManishKhulbe/mediqlabs-infra.git
cd ~/mediqlabs-infra && chmod +x scripts/deploy.sh
```

### 5.3 `.env`: registry and image tags

```bash
cp .env.example .env && nano .env
```

| Variable | Value |
|---|---|
| `ECR_REGISTRY` | `ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com` |
| `BACKEND_TAG`, `ADMIN_TAG`, `CLIENT_TAG` | Leave `latest`; `deploy.sh` sets them |
| `NEXT_PUBLIC_API_BASE_URL` | `https://api.mediqlabs.in` |

### 5.4 `backend.env`: the backend's settings

```bash
cp backend.env.example backend.env && chmod 600 backend.env
openssl rand -hex 48       # → JWT_SECRET
openssl rand -hex 32       # → REPORT_TOKEN_ENC_KEY
nano backend.env
```

Every line in [backend.env.example](backend.env.example) has a note. These are **re**

**quired**; without them the backend won't start:

| Variable | Value / where it comes from |
|---|---|
| `CORS_ORIGIN` | `https://mediqlabs.in,https://www.mediqlabs.in,https://admin.mediqlabs.in` |
| `DB_URI` | From step 4 |
| `JWT_SECRET` | Generated above |
| `AWS_REGION` | `ap-south-1` |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | From 2.4 |
| `AWS_S3_BUCKET` | `BUCKET` |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | **[Google]** APIs & Services → Credentials → Create OAuth client ID → Web application. Authorised redirect URI: `https://api.mediqlabs.in/auth/oauth/google/callback` |
| `GOOGLE_CALLBACK_URL` | `https://api.mediqlabs.in/auth/oauth/google/callback` |
| `OAUTH_SUCCESS_REDIRECT` | `https://mediqlabs.in/` |
| `APPLE_CLIENT_ID`, `APPLE_TEAM_ID`, `APPLE_KEY_ID`, `APPLE_PRIVATE_KEY` | **[Apple]** Certificates, IDs & Profiles: the Services ID, your Team ID, and a Sign in with Apple key (.p8). The key goes on one line, `\n` between lines, in double quotes |
| `APPLE_CALLBACK_URL` | `https://api.mediqlabs.in/auth/oauth/apple/callback` |

Needed in production, though the backend starts without them:

| Variable | Value |
|---|---|
| `REPORT_TOKEN_ENC_KEY` | Generated above. **Never change it later**, or report links already sent stop working |
| `AWS_S3_PUBLIC_BASE_URL` | `https://BUCKET.s3.ap-south-1.amazonaws.com` |
| `PUBLIC_REPORT_BASE_URL` | `https://mediqlabs.in` |

**Optional features.** Fill in only what you use; the rest can stay empty:

| Feature | Variables | Where |
|---|---|---|
| Email | `SMTP_*`, `MAIL_FROM` | Your mail provider (Gmail needs an App Password) |
| SMS OTP | `USE_MSG91_OTP=true`, `MSG91_*` | MSG91 dashboard. With `false`, OTPs only go to the backend log |
| Payments | `RAZORPAY_*` | Razorpay → API Keys (live). Webhook URL: `https://api.mediqlabs.in/payments/webhook` |
| AI report features | `OPENAI_API_KEY` or `AZURE_OPENAI_*`, and/or `GEMINI_*` | That provider's console |
| Voice entry | `ELEVENLABS_*` | ElevenLabs |
| WhatsApp reports | `WHATSAPP_*` | Meta Business → WhatsApp → API setup. Webhook: `https://api.mediqlabs.in/webhooks/whatsapp` |

Leave `COOKIE_DOMAIN` empty. Don't set `PORT` or `NODE_ENV`: `docker-compose.yml` sets them.

```bash
docker compose config --quiet && echo OK
```

### 5.5 TLS settings shared by all sites

```bash
sudo mkdir -p /etc/letsencrypt /var/www/certbot
sudo tee /etc/letsencrypt/options-ssl-nginx.conf >/dev/null <<'EOF'
ssl_session_cache shared:le_nginx_SSL:10m;
ssl_session_timeout 1440m;
ssl_session_tickets off;
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers off;
ssl_ciphers "ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384";
EOF
sudo openssl dhparam -out /etc/letsencrypt/ssl-dhparams.pem 2048      # about a minute
```

### 5.6 Start nginx on port 80 only

nginx loads only the files in `nginx/conf.d/`. The templates are in `nginx/sites/`. The HTTPS sites are switched on in step 7, once their certificates exist.

```bash
mkdir -p nginx/conf.d && cp nginx/sites/00-http.conf nginx/conf.d/
docker compose up -d --no-deps nginx
curl -sI http://localhost | head -1          # HTTP/1.1 301 Moved Permanently
```

---

## 6. Build, push and run the three apps

Images are built on your Mac for `linux/amd64`, the t3 server's CPU. On an Apple-silicon Mac the backend build is slow (10–15 min), because native modules compile under emulation.

**[Mac]** Log Docker in to ECR (the login lasts 12 hours):

```bash
export ECR_REGISTRY=ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com
aws ecr get-login-password --profile mediqlabs --region ap-south-1 \
  | docker login --username AWS --password-stdin "$ECR_REGISTRY"
```

Run each build below in the same terminal, so `ECR_REGISTRY` is set.

### 6.1 Backend

**[Mac]**, in `everest-client-backend`:

```bash
TAG=$(git rev-parse --short HEAD)
docker buildx build --platform linux/amd64 -t "$ECR_REGISTRY/mediqlabs-backend:$TAG" --push .
echo "$TAG"
```

**[Server]**

```bash
./scripts/deploy.sh backend <TAG>
docker compose ps backend                    # "(healthy)" within about a minute
docker compose logs --tail=50 backend        # "Nest application successfully started"
```

If it keeps restarting, the log names the missing setting, e.g. `Configuration key "APPLE_TEAM_ID" does not exist`. Fix `backend.env`, then `docker compose up -d --no-deps backend`. A restart doesn't reread the file; recreating does.

### 6.2 Admin website

The API address is built into the site, so it is passed at build time.

**[Mac]**, in `mediqlabs-Admin-Frontend`:

```bash
TAG=$(git rev-parse --short HEAD)
docker buildx build --platform linux/amd64 \
  --build-arg VITE_API_BASE_URL=https://api.mediqlabs.in \
  -t "$ECR_REGISTRY/mediqlabs-admin-frontend:$TAG" --push .
echo "$TAG"
```

**[Server]**

```bash
./scripts/deploy.sh admin-frontend <TAG>
docker compose ps admin-frontend
```

### 6.3 Client website

**[Mac]**, in the client frontend repo:

```bash
TAG=$(git rev-parse --short HEAD)
docker buildx build --platform linux/amd64 \
  --build-arg NEXT_PUBLIC_API_BASE_URL=https://api.mediqlabs.in \
  -t "$ECR_REGISTRY/mediqlabs-client-frontend:$TAG" --push .
echo "$TAG"
```

Next.js builds `NEXT_PUBLIC_*` values into the browser code. If that repo's `Dockerfile` has no `ARG NEXT_PUBLIC_API_BASE_URL` line, add `ARG NEXT_PUBLIC_API_BASE_URL` and `ENV NEXT_PUBLIC_API_BASE_URL=$NEXT_PUBLIC_API_BASE_URL` before its `npm run build` line. Otherwise the site calls the wrong API.

**[Server]**

```bash
./scripts/deploy.sh client-frontend <TAG>
docker compose ps client-frontend            # "(healthy)"
```

---

## 7. HTTPS certificates: go live

Only once all four names resolve to `NEW_IP` (3.4). **[Server]**:

```bash
sudo certbot certonly --webroot -w /var/www/certbot -d api.mediqlabs.in \
  --agree-tos -m <your-email> --no-eff-email
sudo certbot certonly --webroot -w /var/www/certbot -d admin.mediqlabs.in
sudo certbot certonly --webroot -w /var/www/certbot \
  -d mediqlabs.in -d www.mediqlabs.in --cert-name mediqlabs.in
```

Switch on the three sites:

```bash
cp nginx/sites/api.mediqlabs.in.conf nginx/sites/admin.mediqlabs.in.conf nginx/sites/mediqlabs.in.conf nginx/conf.d/
docker compose exec nginx nginx -t && docker compose exec nginx nginx -s reload
```

Automatic renewal. certbot's timer is already installed; this hook reloads nginx after each renewal:

```bash
sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh >/dev/null <<'EOF'
#!/bin/sh
docker compose -f /home/ubuntu/mediqlabs-infra/docker-compose.yml exec -T nginx nginx -s reload
EOF
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
sudo certbot renew --dry-run                 # all three must succeed
```

---

## 8. First Super Admin

A new database has no users. Create the platform Super Admin, **[Server]**:

```bash
docker compose exec backend node dist/src/scripts/platform-admin.js create <mobile> <first> <last> <password> [email]
docker compose exec backend node dist/src/scripts/platform-admin.js list
```

Log in with it at `https://admin.mediqlabs.in`, then set up organisations, labs and tests from the admin site.

---

## 9. Check everything

**[Mac]**

```bash
curl -sS https://api.mediqlabs.in/health                     # {"status":"ok"}
curl -sSI https://admin.mediqlabs.in | head -1               # 200
curl -sSI https://mediqlabs.in | head -1                     # 200
curl -sSI -H 'Origin: https://admin.mediqlabs.in' https://api.mediqlabs.in/health | grep -i access-control-allow-origin
```

In a browser:

- **Admin site**: log in; refresh a deep link such as `/users` (it loads, not a 404); upload a lab logo and see it appear.
- **Client site**: the home page loads; DevTools → Network shows calls to `https://api.mediqlabs.in`; sign in with Google and land back on `https://mediqlabs.in/`.
- **Reports**: create a test report, open its PDF and its public report link.
- **Mobile apps**: log in on the patient app and on `mediqlabs-admin-app`.
- **Payments, WhatsApp, SMS, email**: if switched on, run one real test of each.

---

## 10. Deploy automation (GitHub Actions, optional)

To deploy from each app repo's CI instead of by hand:

1. **[AWS]** IAM user `mediqlabs-ci` with **AmazonEC2ContainerRegistryPowerUser** (push to ECR), and an access key.
2. **[GitHub]** In each app repo → Settings → Secrets and variables → Actions: that access key, `ECR_REGISTRY`, the server host `NEW_IP`, user `ubuntu`, and an SSH private key whose public key you add to the server's `~/.ssh/authorized_keys`.
3. The workflow builds and pushes the image as in step 6, then runs `ssh ubuntu@NEW_IP '~/mediqlabs-infra/scripts/deploy.sh <service> <tag>'`.

---

## 11. Day-to-day operations

All **[Server]**, in `~/mediqlabs-infra`.

| Task | Command |
|---|---|
| Ship a new version | Build and push with a new tag (step 6), then `./scripts/deploy.sh <backend\|admin-frontend\|client-frontend> <TAG>` |
| Roll back | `./scripts/deploy.sh <service> <previous TAG>`; old tags stay in ECR |
| What is running | `docker compose ps` and `grep TAG .env` |
| Logs | `docker compose logs -f --tail=100 backend` |
| Change a backend setting | Edit `backend.env`, then `docker compose up -d --no-deps backend` |
| Change nginx config | Edit the file in `nginx/sites/` (and commit it), copy it to `nginx/conf.d/`, then `docker compose exec nginx nginx -t && docker compose exec nginx nginx -s reload` |
| Free disk space | `docker image prune -a` |
| Super Admins | `docker compose exec backend node dist/src/scripts/platform-admin.js list` / `grant <mobile\|email>` |

Always name the service in `docker compose` commands; a bare `docker compose up -d` recreates every container.

---

## 12. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `backend` keeps restarting | `docker compose logs backend`: usually `Configuration key "X" does not exist`. Add `X` to `backend.env`, then `docker compose up -d --no-deps backend` |
| `MongooseServerSelectionError` | Atlas Network Access is missing `NEW_IP/32`, or `DB_URI` is wrong |
| `deploy.sh`: `no basic auth credentials` / `denied` | The instance has no `mediqlabs-ec2` role, or `ECR_REGISTRY` in `.env` is wrong |
| `exec format error` | Image built for the wrong CPU: rebuild with `--platform linux/amd64` |
| certbot: `Connection refused` / `unauthorized` | DNS doesn't point to `NEW_IP` yet, or port 80 is closed in the security group |
| nginx exits: `cannot load certificate` | A site in `nginx/conf.d/` has no certificate yet. Remove that file, then `docker compose up -d --no-deps nginx` |
| 502 Bad Gateway | The container behind that site isn't running: `docker compose ps`, then its logs |
| CORS / network errors in a site | `CORS_ORIGIN` is missing that site's exact address, or the frontend image was built without its API build argument |
| Uploads fail | The `mediqlabs-backend-s3` policy names a different bucket than `AWS_S3_BUCKET` |
| Files upload but don't display | `AWS_S3_PUBLIC_BASE_URL` doesn't match the bucket, or the bucket has no CORS rules (2.3) |
| Logged out on every refresh | The site isn't on HTTPS, or `COOKIE_DOMAIN` is set. Leave it empty |
| Google sign-in: `redirect_uri_mismatch` | Add `https://api.mediqlabs.in/auth/oauth/google/callback` to the OAuth client in Google Cloud |
