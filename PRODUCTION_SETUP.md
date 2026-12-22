# MediQLabs: fresh production deploy on AWS

This guide sets up MediQLabs production from nothing in a new AWS account: every image is built fresh, every setting comes from its own provider, and every secret is newly generated.

One server runs everything, behind nginx with HTTPS:

| Site | Address | Repo (branch) | Container |
|---|---|---|---|
| Backend API | `https://api.mediqlabs.in` | `Nipun-Bhardwaj/everest-client-backend` (`dev`) | `backend` |
| Admin website | `https://admin.mediqlabs.in` | `ManishKhulbe/mediqlabs-Admin-Frontend` (`dev`) | `admin-frontend` |
| Client website | `https://mediqlabs.in`, `https://www.mediqlabs.in` | `Nipun-Bhardwaj/everest-client-frontend` (`dev`) | `client-frontend` |

There is **one backend**. It serves the client site, the admin site and both mobile apps (the patient app and `mediqlabs-admin-app`). Both apps already call `https://api.mediqlabs.in`, so they need no new build.

## How to read this guide

Every step starts with a **Where** line. Run the commands there and nowhere else.

| Label | Where | How to tell you're there |
|---|---|---|
| **[Mac]** | Your laptop's Terminal | The prompt shows your Mac's name, e.g. `you@MacBook-Pro ~ %` |
| **[Server]** | The EC2 server, after `ssh mediqlabs-prod` | The prompt is `ubuntu@ip-172-31-…:~$` |
| **[AWS]** | AWS console, region **Asia Pacific (Mumbai) ap-south-1** (top right) | |
| **[GoDaddy]**, **[Atlas]**, **[Google]**, **[Apple]**, **[GitHub]** | That provider's website | |

Each step also says **Why** it is needed, what you **should see** (✅) when it works, and what to do when it doesn't (❌).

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
- **GitHub** access to the three app repos (the infra repo is public).
- On your Mac: **Docker Desktop**, **git** and the **AWS CLI v2** (`brew install awscli`).
- Optional, can come later: Google OAuth client, Apple Sign in key, Razorpay keys, SMTP login. The backend refuses to start without the Google, Apple and Razorpay settings, but placeholder values are enough to start it (5.4).

### 1.2 AWS CLI profile

**Where:** [AWS], then [Mac].
**Why:** every AWS command in steps 2 and 6 runs from your Mac under this profile.

**[AWS] IAM → Users → Create user** `mediqlabs-admin-cli` → attach **AdministratorAccess** → **Security credentials → Create access key → Command Line Interface**.

**[Mac]**

```bash
aws configure --profile mediqlabs      # paste the key; region ap-south-1; output json
aws sts get-caller-identity --profile mediqlabs
```

✅ JSON with `"Account": "123456789012"` and an `Arn` ending in `user/mediqlabs-admin-cli`. That `Account` is `ACCOUNT_ID`.
❌ `InvalidClientTokenId`: the key was pasted wrong. Run `aws configure --profile mediqlabs` again.

---

## 2. AWS: image registry, file storage, access

### 2.1 ECR repositories (one per app)

**Where:** [Mac].
**Why:** ECR is AWS's private image store. Your Mac builds each app into an image and uploads it here; the server downloads it from here.

```bash
for r in mediqlabs-backend mediqlabs-admin-frontend mediqlabs-client-frontend; do
  aws ecr create-repository --profile mediqlabs --region ap-south-1 --repository-name "$r"
done
```

✅ Three JSON blocks, each with a `repositoryUri` like `ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/mediqlabs-backend`.
❌ `RepositoryAlreadyExistsException`: it was made before. Fine, carry on.

`ECR_REGISTRY` is `ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com`.

### 2.2 Server role (lets the server pull images)

**Where:** [AWS] **IAM → Roles → Create role**.
**Why:** the server downloads images from ECR with this role, so no AWS keys are stored on it.

1. Trusted entity: **AWS service → EC2**.
2. Permission: **AmazonEC2ContainerRegistryReadOnly**.
3. Name: `mediqlabs-ec2`.

✅ `mediqlabs-ec2` is listed under Roles.

### 2.3 S3 bucket for uploaded files

**Where:** [Mac].
**Why:** lab logos, report PDFs and other uploads are stored here.

Bucket names are unique across all of AWS, so `mediqlabs` may already be taken. Use `mediqlabs-files` (or any free name); that is `BUCKET`. Replace `mediqlabs-files` below if you pick another name.

```bash
aws s3api create-bucket --profile mediqlabs --bucket mediqlabs-files \
  --create-bucket-configuration LocationConstraint=ap-south-1
```

✅ `{"Location": "http://mediqlabs-files.s3.amazonaws.com/"}`
❌ `BucketAlreadyExists`: someone else has the name; pick another. `BucketAlreadyOwnedByYou`: fine, carry on.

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
aws s3api get-bucket-cors --profile mediqlabs --bucket mediqlabs-files
```

✅ `put-bucket-cors` prints nothing; `get-bucket-cors` prints the rules back.

### 2.4 Access key for the backend

**Where:** [AWS].
**Why:** the backend reads `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` at startup to upload files. This user can touch only the one bucket.

**IAM → Users → Create user** `mediqlabs-backend-s3`, without console access. On the **Set permissions** page attach nothing: click **Next**, then **Create user**. (The wizard can't make inline policies.)

Open the new user → **Permissions** → **Add permissions** ▾ → **Create inline policy** → **JSON**, and paste:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:ListBucket"], "Resource": "arn:aws:s3:::mediqlabs-files" },
    { "Effect": "Allow", "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"], "Resource": "arn:aws:s3:::mediqlabs-files/*" }
  ]
}
```

Name it `mediqlabs-files-rw`. Then **Security credentials → Create access key → Application running on an AWS compute service**.

✅ An access key ID starting `AKIA…` and a secret. Keep both for 5.4; the secret is shown only once.

---

## 3. AWS: the server

> **Check the region first.** The console's region selector (top right) must say **Asia Pacific (Mumbai)**. ECR, S3 and your users are in India; a server elsewhere (e.g. Stockholm) works, but every request then makes extra trips between continents and the app feels slow.

### 3.1 Security group

**Where:** [AWS] **EC2 → Security Groups → Create**, name `mediqlabs-web`.
**Why:** the server's firewall. Only SSH (from you) and the web ports are open; nginx is the only way in.

| Type | Port | Source |
|---|---|---|
| SSH | 22 | **My IP** |
| HTTP | 80 | 0.0.0.0/0 and ::/0 |
| HTTPS | 443 | 0.0.0.0/0 and ::/0 |

### 3.2 Launch the instance

**Where:** [AWS] **EC2 → Launch instance**.

| Setting | Value |
|---|---|
| Name | `mediqlabs-prod` |
| AMI | **Ubuntu Server 24.04 LTS (64-bit x86)** |
| Type | **t3.medium** (2 vCPU, 4 GB) |
| Key pair | Create `mediqlabs-prod` (.pem) and download it |
| Security group | `mediqlabs-web` |
| Storage | 30 GB gp3 |
| Advanced details → IAM instance profile | `mediqlabs-ec2` |

✅ The instance shows **Running** with 2/2 status checks passed after a few minutes.

### 3.3 Elastic IP

**Where:** [AWS] **EC2 → Elastic IPs → Allocate**, then **Actions → Associate** with `mediqlabs-prod`.
**Why:** a fixed address. Without it the IP changes on every stop/start, and DNS and Atlas would break.

That address is `NEW_IP`.

### 3.4 Point DNS at the server

**Where:** [GoDaddy] **My Products → mediqlabs.in → DNS**. Set these records (edit if they exist, add if not), TTL 600:

| Type | Name | Value |
|---|---|---|
| A | `@` | `NEW_IP` |
| A | `api` | `NEW_IP` |
| A | `admin` | `NEW_IP` |
| CNAME | `www` | `@` (or an A record to `NEW_IP`) |

Do this now: DNS takes a few minutes to spread while you do steps 4–6. Whatever `mediqlabs.in` served before stops being reachable.

**[Mac]** Check:

```bash
for h in mediqlabs.in www.mediqlabs.in api.mediqlabs.in admin.mediqlabs.in; do echo "$h → $(dig +short $h | tail -1)"; done
```

✅ All four lines end in `NEW_IP`. They must, before step 7.

---

## 4. Database: MongoDB Atlas

**Where:** [Atlas] (cloud.mongodb.com).
**Why:** the backend stores everything here. Atlas refuses connections from any IP not on its access list.

1. **New project** `MediQLabs Prod` → **Create cluster**: provider **AWS**, region **Mumbai (ap-south-1)**. M10 or bigger for production (M0 free tier is fine for a trial).
2. **Database Access → Add new database user**: username `mediqlabs`, autogenerate a password and save it. Role: **Read and write to any database**.
3. **Network Access → Add IP Address**. In **Access List Entry** type only the address, no `http://` (if you paste it from chat it may arrive as a link):
   ```
   NEW_IP/32
   ```
   Comment `mediqlabs-prod`. Leave **temporary** switched **off**, or access is removed after 6 hours.
   ✅ The entry changes from *Pending* to **Active** within a minute.
4. **Clusters → Connect → Drivers**: copy the `mongodb+srv://` string, put the password in, and add the database name `everest` before the `?`:
   ```
   mongodb+srv://mediqlabs:<password>@<cluster>.mongodb.net/everest?retryWrites=true&w=majority
   ```
   That is `DB_URI`. If the password contains `@ : / ? #`, URL-encode those characters.
5. **Backup** (M10+): check that **Cloud Backup** is on.

The backend creates its collections and indexes itself on first start.

---

## 5. Prepare the server

### 5.0 Connect to the server

**Where:** [Mac].
**Why:** saves the login details so that `ssh mediqlabs-prod` is all you type from now on.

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

✅ The prompt changes to `ubuntu@ip-172-31-…:~$`. You are on the server. Type `exit` to come back to the Mac.

### 5.1 Updates, swap, time zone, tools

**Where:** [Server].
**Why:** installs Docker (runs the apps), certbot (HTTPS certificates), git and the AWS CLI; adds 2 GB swap so builds and spikes don't run out of memory; sets Indian time for logs.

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

exit          # log out so the docker group applies
```

If `apt-get upgrade` shows a purple screen about restarting services, press Enter.

**[Mac]** `ssh mediqlabs-prod` again, then **[Server]**:

```bash
docker compose version
aws sts get-caller-identity
swapon --show
```

✅ `Docker Compose version v…` (without `sudo`); JSON whose `Arn` contains `assumed-role/mediqlabs-ec2/`; a `/swapfile` line of `2G`.
❌ `permission denied … docker.sock`: you didn't log out and back in. ❌ `Unable to locate credentials`: the instance has no `mediqlabs-ec2` role (EC2 → instance → Actions → Security → Modify IAM role).

### 5.2 Get the infra repo

**Where:** [Server].
**Why:** this repo holds `docker-compose.yml` (which containers run), the nginx site files and `scripts/deploy.sh`. It is public, so no GitHub key is needed.

```bash
cd ~ && git clone https://github.com/ManishKhulbe/mediqlabs-infra.git
cd ~/mediqlabs-infra && chmod +x scripts/deploy.sh && ls
```

✅ `ls` lists `docker-compose.yml`, `backend.env.example`, `nginx`, `scripts`, `PRODUCTION_SETUP.md`.

From here on every **[Server]** command runs in `~/mediqlabs-infra`. If unsure, run `cd ~/mediqlabs-infra` first.

### 5.3 `.env`: registry and image tags

**Where:** [Server], in `~/mediqlabs-infra`.
**Why:** tells Docker Compose where the images are (`ECR_REGISTRY`) and which version of each app to run (the tags, which `deploy.sh` rewrites on every deploy).

```bash
cp .env.example .env
sed -i 's/^ECR_REGISTRY=.*/ECR_REGISTRY=ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/' .env    # put your ACCOUNT_ID in
cat .env | grep -v '^#'
```

✅ `ECR_REGISTRY=<your 12 digits>.dkr.ecr.ap-south-1.amazonaws.com`, three `…_TAG=latest` lines and `NEXT_PUBLIC_API_BASE_URL=https://api.mediqlabs.in`.

### 5.4 `backend.env`: the backend's settings

**Where:** [Mac] to fill it in, then copy it to the [Server].
**Why:** every setting the backend reads (database, secrets, S3, sign-in providers, optional features) lives in this one file. It holds secrets, so it is git-ignored and never committed.

**[Mac]**, in your local `mediqlabs-infra` folder:

```bash
cp backend.env.example backend.env && chmod 600 backend.env
openssl rand -hex 48       # → JWT_SECRET
openssl rand -hex 32       # → REPORT_TOKEN_ENC_KEY
open -e backend.env        # or any editor
```

Every line in [backend.env.example](backend.env.example) has a note. These are **required**; without them the backend crashes on startup:

| Variable | Value / where it comes from |
|---|---|
| `CORS_ORIGIN` | `https://mediqlabs.in,https://www.mediqlabs.in,https://admin.mediqlabs.in` |
| `DB_URI` | From step 4 |
| `JWT_SECRET` | Generated above |
| `AWS_REGION` | `ap-south-1` |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | From 2.4 |
| `AWS_S3_BUCKET` | `BUCKET` |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | **[Google]** APIs & Services → Credentials → OAuth client ID (Web). Redirect URI: `https://api.mediqlabs.in/auth/oauth/google/callback` |
| `GOOGLE_CALLBACK_URL` | `https://api.mediqlabs.in/auth/oauth/google/callback` |
| `OAUTH_SUCCESS_REDIRECT` | `https://mediqlabs.in/` |
| `APPLE_CLIENT_ID`, `APPLE_TEAM_ID`, `APPLE_KEY_ID`, `APPLE_PRIVATE_KEY` | **[Apple]** Certificates, IDs & Profiles: the Services ID, your Team ID, and a Sign in with Apple key (.p8). The key goes on one line, `\n` between lines, in double quotes |
| `APPLE_CALLBACK_URL` | `https://api.mediqlabs.in/auth/oauth/apple/callback` |
| `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` | Razorpay → API Keys (live, `rzp_live_…`). Webhook URL: `https://api.mediqlabs.in/payments/webhook` |

> **Don't have the Google, Apple or Razorpay keys yet?** Put placeholders in so the backend starts: any text for the Google, Apple ID and Razorpay values, and for `APPLE_PRIVATE_KEY` a real but throwaway key made with
> `openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 | openssl pkcs8 -topk8 -nocrypt | awk '{printf "%s\\n",$0}'` (wrap the output in double quotes).
> Everything else works; Google sign-in, Apple sign-in and online payments fail until the real keys are in.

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
| SMS OTP | `USE_MSG91_OTP=true`, `MSG91_*` incl. the template IDs | MSG91 dashboard. With `false`, OTPs only go to the backend log |
| AI report features | `OPENAI_API_KEY` or `AZURE_OPENAI_*`, and/or `GEMINI_*` | That provider's console |
| Voice entry | `ELEVENLABS_*` | ElevenLabs |
| WhatsApp reports | `WHATSAPP_*` | Meta Business → WhatsApp → API setup. Webhook: `https://api.mediqlabs.in/webhooks/whatsapp` |

Leave `COOKIE_DOMAIN` empty. Don't set `PORT` or `NODE_ENV`: `docker-compose.yml` sets them.

**[Mac]** Copy it to the server (quote the path if a folder name has a space):

```bash
scp backend.env mediqlabs-prod:mediqlabs-infra/
```

✅ A line like `backend.env  100%  7KB`.

**[Server]**, in `~/mediqlabs-infra`:

```bash
chmod 600 backend.env
docker compose config --quiet && echo OK
```

✅ `OK`.
❌ `env file … backend.env not found`: the copy went to the wrong folder. ❌ Anything about `ECR_REGISTRY`: fix `.env` (5.3).

### 5.5 TLS settings shared by all sites

**Where:** [Server], any folder. Run once; nothing here is secret or specific to your domain.

**Why.** Each HTTPS site in `nginx/sites/` refers to two shared files:

```nginx
include      /etc/letsencrypt/options-ssl-nginx.conf;   # security settings
ssl_dhparam  /etc/letsencrypt/ssl-dhparams.pem;          # key-exchange numbers
```

Neither exists on a new server, and nginx refuses to start if a site refers to a missing file. This step creates both now, so they are ready when the HTTPS sites are switched on in step 7.

**1. Create the folders.**

```bash
sudo mkdir -p /etc/letsencrypt /var/www/certbot
```

| Folder | What it's for |
|---|---|
| `/etc/letsencrypt` | certbot saves the certificates here in step 7, and the two shared files go here too. The nginx container reads it (mounted in `docker-compose.yml`). |
| `/var/www/certbot` | Scratch space for proving you own the domain. In step 7 certbot puts a small file here, and Let's Encrypt downloads it from `http://<domain>/.well-known/acme-challenge/...`, which `00-http.conf` serves from this folder. |

**2. Write the shared TLS settings.** certbot only writes this file when it edits nginx itself; here nginx runs in Docker and certbot only fetches certificates. `sudo tee` writes the text between `<<'EOF'` and `EOF` with admin rights; `>/dev/null` stops it being echoed back. Paste the whole block at once.

```bash
sudo tee /etc/letsencrypt/options-ssl-nginx.conf >/dev/null <<'EOF'
ssl_session_cache shared:le_nginx_SSL:10m;
ssl_session_timeout 1440m;
ssl_session_tickets off;
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers off;
ssl_ciphers "ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384";
EOF
```

| Line | What it does |
|---|---|
| `ssl_session_cache ... 10m` | Remembers recent secure connections, so a returning browser skips the slow setup |
| `ssl_session_timeout 1440m` | Remembers them for 24 hours |
| `ssl_session_tickets off` | Turns off an older way of resuming connections that weakens security |
| `ssl_protocols TLSv1.2 TLSv1.3` | Allows only modern encryption; old, broken versions are refused |
| `ssl_prefer_server_ciphers off` | Lets the browser choose from the allowed ciphers: all are strong |
| `ssl_ciphers "..."` | The allowed encryption methods: Mozilla's recommended list |

**3. Generate the key-exchange file.** The `DHE-...` ciphers above need a set of large prime numbers (Diffie-Hellman parameters). This makes them once; they never change or need renewing.

```bash
sudo openssl dhparam -out /etc/letsencrypt/ssl-dhparams.pem 2048
```

Paste it as **one line**. It prints dots and `+` signs for 1–2 minutes; **wait for the prompt to come back, don't press Ctrl+C**.

**Check:**

```bash
sudo ls -l /etc/letsencrypt/options-ssl-nginx.conf /etc/letsencrypt/ssl-dhparams.pem
sudo head -1 /etc/letsencrypt/ssl-dhparams.pem
ls -ld /var/www/certbot
```

✅ Both files listed (about 398 and 424 bytes), `-----BEGIN DH PARAMETERS-----`, and the folder.
❌ `Permission denied` when you type a file's path on its own: that tries to run it as a program. Put `sudo ls -l` in front.

### 5.6 Start nginx on port 80 only

**Where:** [Server], in `~/mediqlabs-infra`.
**Why:** nginx is the front door for all three sites. It must answer on port 80 before step 7, because that's how Let's Encrypt checks you own the domain. The HTTPS sites stay off until their certificates exist. nginx loads only the files in `nginx/conf.d/`; `nginx/sites/` holds the templates.

```bash
mkdir -p nginx/conf.d && cp nginx/sites/00-http.conf nginx/conf.d/
docker compose up -d --no-deps nginx
docker compose ps nginx
curl -sI http://localhost | head -1
```

✅ `Container mediqlabs-infra-nginx-1 Started`; `ps` shows `Up …`; `HTTP/1.1 301 Moved Permanently` (nginx answers and sends visitors to HTTPS, correct for now).
❌ Anything else: `docker compose logs nginx --tail 30`.

---

## 6. Build, push and run the three apps

**Where:** build on the [Mac], start on the [Server].
**Why:** each app is built into an image for the server's CPU (`linux/amd64`), uploaded to ECR, then `deploy.sh` on the server downloads it and restarts only that container.

On an Apple-silicon Mac the builds run under emulation: the backend takes 10–20 minutes, the websites 3–10.

**[Mac]** First start **Docker Desktop** and wait until it's running, then log Docker in to ECR (the login lasts 12 hours):

```bash
docker info --format '{{.ServerVersion}}'
export ECR_REGISTRY=ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com
aws ecr get-login-password --profile mediqlabs --region ap-south-1 \
  | docker login --username AWS --password-stdin "$ECR_REGISTRY"
```

✅ A version number, then `Login Succeeded`.
❌ `Cannot connect to the Docker daemon`: Docker Desktop is still starting.

Run each build below in the same terminal, so `ECR_REGISTRY` is set. Each one is tagged with its short git commit ID (`TAG`), so you always know which code is running and can roll back.

### 6.1 Backend

**[Mac]**, in `everest-client-backend`, on the `dev` branch:

```bash
git checkout dev && git pull && git status -sb | head -1
TAG=$(git rev-parse --short HEAD)
docker buildx build --platform linux/amd64 -t "$ECR_REGISTRY/mediqlabs-backend:$TAG" --push .
echo "TAG = $TAG"
```

✅ `## dev...origin/dev`; the build ends with `pushing manifest for …mediqlabs-backend:<TAG> … done`. Write the TAG down.
❌ `no basic auth credentials` / `denied`: redo the ECR login above.

**[Server]**, in `~/mediqlabs-infra`:

```bash
./scripts/deploy.sh backend <TAG>
sleep 60
docker compose ps backend
docker compose logs --tail=30 backend
docker compose exec backend wget -qO- http://localhost:5002/health; echo
```

✅ `Deployed backend:<TAG> successfully.`; status `Up … (healthy)`; the log has `Nest application successfully started`; health prints `{"status":"ok"}`.

| ❌ You see in the log | Fix |
|---|---|
| `MongooseServerSelectionError … IP that isn't whitelisted` | Atlas Network Access is missing `NEW_IP/32`, or it is still *Pending* (step 4.3). The backend keeps retrying; it connects once the entry is Active |
| `Configuration key "X" does not exist` | `X` is missing from `backend.env` |
| `Razorpay is not configured` | `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` are empty; real keys or placeholders (5.4) |
| `exec format error` | Built for the wrong CPU: rebuild with `--platform linux/amd64` |

After editing `backend.env` on the server, run `docker compose up -d --no-deps backend`. A plain restart doesn't reread the file; recreating does.

### 6.2 Admin website

The API address is built into the site, so it is passed at build time.

**[Mac]**, in `mediqlabs-Admin-Frontend`, on `dev`:

```bash
git checkout dev && git pull
TAG=$(git rev-parse --short HEAD)
docker buildx build --platform linux/amd64 \
  --build-arg VITE_API_BASE_URL=https://api.mediqlabs.in \
  -t "$ECR_REGISTRY/mediqlabs-admin-frontend:$TAG" --push .
echo "TAG = $TAG"
```

✅ Ends with `pushing manifest … done`.

**[Server]**

```bash
./scripts/deploy.sh admin-frontend <TAG>
docker compose ps admin-frontend
```

✅ `Deployed admin-frontend:<TAG> successfully.` and `Up …`. The site isn't reachable from a browser until step 7.

### 6.3 Client website

**[Mac]**, in `everest-client-frontend` (`git clone git@github.com:Nipun-Bhardwaj/everest-client-frontend.git` if you don't have it), on `dev`. `main` has no Dockerfile.

```bash
git checkout dev && git pull
TAG=$(git rev-parse --short HEAD)
docker buildx build --platform linux/amd64 \
  --build-arg NEXT_PUBLIC_API_BASE_URL=https://api.mediqlabs.in \
  --build-arg NEXT_PUBLIC_SITE_URL=https://mediqlabs.in \
  -t "$ECR_REGISTRY/mediqlabs-client-frontend:$TAG" --push .
echo "TAG = $TAG"
```

Next.js builds `NEXT_PUBLIC_*` values into the browser code, so they must be passed here. Optional: `--build-arg NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=…` for the map widgets; without it they show a fallback.

**[Server]**

```bash
./scripts/deploy.sh client-frontend <TAG>
sleep 30 && docker compose ps client-frontend
```

✅ `Deployed client-frontend:<TAG> successfully.` and `Up … (healthy)`.

---

## 7. HTTPS certificates: go live

**Where:** [Server], in `~/mediqlabs-infra`.
**Why:** Let's Encrypt issues free certificates once it can load a file from `http://<domain>/.well-known/acme-challenge/` on this server (served by nginx from `/var/www/certbot`). Only once all four names resolve to `NEW_IP` (3.4).

```bash
sudo certbot certonly --webroot -w /var/www/certbot -d api.mediqlabs.in \
  --agree-tos -m <your-email> --no-eff-email
sudo certbot certonly --webroot -w /var/www/certbot -d admin.mediqlabs.in
sudo certbot certonly --webroot -w /var/www/certbot \
  -d mediqlabs.in -d www.mediqlabs.in --cert-name mediqlabs.in
sudo ls /etc/letsencrypt/live
```

The email only gets expiry warnings; `--register-unsafely-without-email` instead of `-m … --no-eff-email` skips it.

✅ Each run ends with `Successfully received certificate`; `live` lists `admin.mediqlabs.in`, `api.mediqlabs.in`, `mediqlabs.in`.
❌ `Connection refused` / `unauthorized`: DNS doesn't point to `NEW_IP` yet, nginx isn't running (5.6), or port 80 is closed.

Switch on the three sites:

```bash
cp nginx/sites/api.mediqlabs.in.conf nginx/sites/admin.mediqlabs.in.conf nginx/sites/mediqlabs.in.conf nginx/conf.d/
docker compose exec nginx nginx -t && docker compose exec nginx nginx -s reload
```

✅ `syntax is ok`, `test is successful`, then `signal process started`.

Automatic renewal. certbot's timer is already installed (certificates last 90 days and renew at 60); this hook reloads nginx after each renewal:

```bash
sudo mkdir -p /etc/letsencrypt/renewal-hooks/deploy
sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh >/dev/null <<'EOF'
#!/bin/sh
docker compose -f /home/ubuntu/mediqlabs-infra/docker-compose.yml exec -T nginx nginx -s reload
EOF
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
sudo certbot renew --dry-run
systemctl is-active certbot.timer
```

✅ Three lines ending `(success)`, and `active`. The dry run may sit silent for up to ~8 minutes first: when certbot runs without a person at the keyboard it waits a random delay before contacting Let's Encrypt. That's normal.

---

## 8. First Super Admin

**Where:** [Server], in `~/mediqlabs-infra`.
**Why:** a new database has no users, so nobody can log in. This makes the account that manages every lab, user, role, booking and report. The flag can't be set through the API on purpose.

```bash
docker compose exec backend node dist/src/scripts/platform-admin.js create <mobile> <first> <last> '<password>' <email>
docker compose exec backend node dist/src/scripts/platform-admin.js list
```

For example `create 98XXXXXXXX Manish Khulbe 'a-strong-password' admin@mediqlabs.in`.

| Argument | What it is |
|---|---|
| `<mobile>` | 10-digit number, without `+91`. You log in with it |
| `<first> <last>` | The account's name |
| `<password>` | At least 8 characters. Keep it in single quotes so characters like `@` or `!` reach the script unchanged. Use a strong one: this account can change everything |
| `<email>` | Optional, e.g. `admin@mediqlabs.in`. You can then log in with the email too, and password-reset mails go there once SMTP is set up (5.4). It doesn't need to be a real mailbox to log in |

✅ `Created Platform Super Admin: <First> <Last> (+91…). Log in with <mobile>.`, and `list` shows it.

Running `create` again with the same mobile sets a new password (and signs that account out everywhere), but **it does not change the email**.

**Add or change the email of an existing account.** Replace the mobile and email in the first line:

```bash
MOBILE=98XXXXXXXX EMAIL=admin@mediqlabs.in
docker compose exec -T -e MOBILE="$MOBILE" -e EMAIL="$EMAIL" backend node -e '
const m = require("mongoose");
(async () => {
  await m.connect(process.env.DB_URI);
  const users = m.connection.collection("users");
  const { MOBILE, EMAIL } = process.env;
  const email = EMAIL.trim().toLowerCase();
  const other = await users.findOne({ email, phoneNumber: { $ne: MOBILE } });
  if (other) throw new Error("That email already belongs to another account.");
  const r = await users.updateOne({ phoneNumber: MOBILE, countryCode: "+91" }, { $set: { email } });
  console.log(r.matchedCount ? "Email set to " + email : "No account with mobile " + MOBILE);
  await m.disconnect();
})().catch((e) => { console.error(e.message); process.exit(1); });'
```

✅ `Email set to admin@mediqlabs.in`. The password doesn't change, and nobody is signed out.
❌ `No account with mobile …`: run `list` and check the number. ❌ `already belongs to another account`: use another email.

**Check both logins work** ([Mac] or [Server]):

```bash
for id in <mobile> <email>; do
  curl -s -o /dev/null -w "$id -> %{http_code}\n" -X POST https://api.mediqlabs.in/auth/login \
    -H 'Content-Type: application/json' -d "{\"identity\":\"$id\",\"password\":\"<password>\"}"
done
```

✅ `200` for both.

Log in at `https://admin.mediqlabs.in`, then set up organisations, labs and tests from the admin site.

---

## 9. Check everything

**Where:** [Mac].

```bash
curl -sS https://api.mediqlabs.in/health                     # {"status":"ok"}
curl -sSI https://admin.mediqlabs.in | head -1               # HTTP/2 200
curl -sSI https://admin.mediqlabs.in/users | head -1         # HTTP/2 200 (deep links work)
curl -sSI https://mediqlabs.in | head -1                     # HTTP/2 200
curl -sSI http://admin.mediqlabs.in | head -1                # 301 (HTTP goes to HTTPS)
curl -sSI -H 'Origin: https://admin.mediqlabs.in' https://api.mediqlabs.in/health | grep -i access-control-allow
```

✅ The last command prints `Access-Control-Allow-Origin: https://admin.mediqlabs.in` and `Access-Control-Allow-Credentials: true`.

In a browser:

- **Admin site**: log in; refresh a deep link such as `/users` (it loads, not a 404); upload a lab logo and see it appear.
- **Client site**: the home page loads; DevTools → Network shows calls to `https://api.mediqlabs.in`.
- **Reports**: create a test report, open its PDF and its public report link.
- **Mobile apps**: log in on the patient app and on `mediqlabs-admin-app`.
- **Google/Apple sign-in, payments, WhatsApp, SMS, email**: once their real keys are in, run one real test of each.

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
| Change a backend setting | Edit `backend.env` (`nano backend.env`), then `docker compose up -d --no-deps backend` |
| Change nginx config | Edit the file in `nginx/sites/` (and commit it), copy it to `nginx/conf.d/`, then `docker compose exec nginx nginx -t && docker compose exec nginx nginx -s reload` |
| Update the infra repo | `git pull` |
| Free disk space | `docker image prune -a` |
| Super Admins | `docker compose exec backend node dist/src/scripts/platform-admin.js list` / `grant <mobile\|email>` / `create …` (also resets a password) |

Always name the service in `docker compose` commands; a bare `docker compose up -d` recreates every container.

---

## 12. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `cd: ~/mediqlabs-infra: No such file or directory` | You're on the Mac, not the server (check the prompt), or 5.2 wasn't done on the server |
| `backend` keeps restarting | `docker compose logs backend`: usually a missing setting (see the table in 6.1) |
| `MongooseServerSelectionError` | Atlas Network Access is missing `NEW_IP/32` (typed without `http://`), it's still *Pending*, or `DB_URI` is wrong |
| Atlas: "neither a valid IP address nor CIDR notation" | Remove `http://` from the entry; type `NEW_IP/32` |
| `deploy.sh`: `no basic auth credentials` / `denied` | The instance has no `mediqlabs-ec2` role, or `ECR_REGISTRY` in `.env` is wrong |
| `exec format error` | Image built for the wrong CPU: rebuild with `--platform linux/amd64` |
| `dhparam` looks frozen | It's working; wait 1–2 minutes. If you pressed Ctrl+C, run it again |
| certbot: `Connection refused` / `unauthorized` | DNS doesn't point to `NEW_IP` yet, nginx isn't up, or port 80 is closed in the security group |
| `certbot renew --dry-run` silent for minutes | Normal random delay when run non-interactively; wait up to ~8 minutes |
| nginx exits: `cannot load certificate` | A site in `nginx/conf.d/` has no certificate yet. Remove that file, then `docker compose up -d --no-deps nginx` |
| 502 Bad Gateway | The container behind that site isn't running: `docker compose ps`, then its logs |
| CORS / network errors in a site | `CORS_ORIGIN` is missing that site's exact address, or the frontend image was built without its API build argument |
| Uploads fail | The `mediqlabs-backend-s3` policy names a different bucket than `AWS_S3_BUCKET` |
| Files upload but don't display | `AWS_S3_PUBLIC_BASE_URL` doesn't match the bucket, or the bucket has no CORS rules (2.3) |
| Logged out on every refresh | The site isn't on HTTPS, or `COOKIE_DOMAIN` is set. Leave it empty |
| Google sign-in: `redirect_uri_mismatch` | Add `https://api.mediqlabs.in/auth/oauth/google/callback` to the OAuth client in Google Cloud |
| App feels slow from India | The server isn't in ap-south-1 (Mumbai). See the note at the top of step 3 |
