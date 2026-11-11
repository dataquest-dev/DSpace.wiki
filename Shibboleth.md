# Shibboleth (SAML login) for DSpace on dev-20.pc

**One gateway (Docker, port 8443) = one Shibboleth SP for ALL repositories on dev-20.**
Test IdPs live on dev-5.pc:8444. Host nginx (8613–8643) is NOT touched.

Result: [https://dev-20.pc:8443/repository/home](https://dev-20.pc:8443/repository/home) → *Log in with Shibboleth* → IdP1/IdP2 → back in DSpace.
Test user: `bfu` / `password` (all LDAP users in [dockerized-idp-testbed](https://github.com/dataquest-dev/dockerized-idp-testbed) `ldap/users.ldif`, password always `password`).

---

## Words (for newbies)

| word | what it is | here |
|---|---|---|
| **IdP** | checks username + password, says "this is bfu" | dev-5.pc:8444 `/idp` (`https://idptestbed/idp/shibboleth`), `/idp2` (`https://someother/idp/shibboleth`, does NOT send `eppn`) |
| **SP** | checks IdP's signed answer, creates session, gives user attributes to app | container `dev20-shib-sp-1` on dev-20, entityID [https://dev-20.pc:8443/shibboleth-sp](https://dev-20.pc:8443/shibboleth-sp) |
| **metadata** | XML "ID card": entityID + URLs + public cert | SP knows IdP metadata, IdP knows SP metadata. **Both directions needed.** |
| **ACS** | SP URL where browser POSTs IdP answer | [https://dev-20.pc:8443/Shibboleth.sso/SAML2/POST](https://dev-20.pc:8443/Shibboleth.sso/SAML2/POST) |
| **DSpace** | reads attribute headers on `/server/api/authn/shibboleth`, logs user in | `dspace8643` + `dspace-angular8643` |

## How it works

```mermaid
sequenceDiagram
    autonumber
    actor B as Browser
    participant G as dev-20.pc:8443<br/>gateway container<br/>nginx + shibd
    participant D as DSpace 8643<br/>angular :4000 / tomcat :8080
    participant I as dev-5.pc:8444<br/>IdP1 / IdP2
    B->>G: /repository/home
    G->>D: proxy (public, no login)
    B->>G: click "Log in with Shibboleth"<br/>/Shibboleth.sso/Login
    G-->>B: redirect /choose-idp.html → pick IdP
    G-->>B: redirect to IdP + signed SAML request
    B->>I: login bfu / password
    I-->>B: signed+encrypted SAML answer (HTML form)
    B->>G: POST /Shibboleth.sso/SAML2/POST (ACS)
    Note over G: shibd checks signature (IdP cert from metadata),<br/>decrypts (SP key), creates session cookie
    B->>G: /repository/server/api/authn/shibboleth
    G->>D: proxy + attribute headers (eppn, mail, ...)
    D-->>B: logged in (or end-user agreement)
```

```mermaid
flowchart LR
    B[Browser] -->|https :8443| N
    subgraph dev-20.pc
      subgraph "container dev20-shib-sp-1"
        N[nginx 1.30.5<br/>+ shib module] <-->|unix socket FastCGI| S[shibd 3.6.0<br/>authorizer / responder]
      end
      N -->|/repository/ | A[dspace-angular8643:4000]
      N -->|/repository/server/| T[dspace8643:8080]
      N -.->|/repo2/... later| R2[other repo]
      H[host nginx 1.18<br/>:8613..8643] -.untouched.- A
    end
    B <-->|redirect + POST, browser carries SAML| I[dev-5.pc:8444<br/>IdP1 + IdP2]
```

**Why it works**
- IdP and SP never talk directly. Browser carries everything (redirect → IdP, HTML POST → SP). Only need: browser reaches both.
- IdP trusts SP because SP metadata (entityID + ACS + cert) is in IdP's `sp-metadata.xml`.
- SP trusts IdP because IdP metadata (entityID + signing cert + SSO URL) is in SP's `idp1/idp2-metadata.xml`.
- nginx asks shibd on every request to `/repository/server/api/authn/shibboleth` (`shib_request`). No session → login. Session → attributes copied into request headers → DSpace.
- nginx **deletes** client-sent identity headers (`more_clear_input_headers`), so nobody can fake `eppn`.
- DSpace must announce `https://dev-20.pc:8443/...` as its own URL. Else browser calls the old port → CORS 403 → Angular `/500`.

---

## dev-20.pc — what was done

Binaries: [docker-nginx-shib-auth release `ubuntu-22.04-amd64-nginx-1.30.5-r2`](https://github.com/dataquest-dev/docker-nginx-shib-auth/releases/tag/ubuntu-22.04-amd64-nginx-1.30.5-r2) (private, download on your PC, **no GitHub login on servers**). Files (`Dockerfile`, `start.sh`, `nginx.conf`, `fastcgi_sp`, `compose.yaml`, `conf/shibboleth2.xml`, `conf/attribute-map.xml`, `conf/idp1-metadata.xml`, `conf/idp2-metadata.xml`, `www/choose-idp.html`, `assets/*.tar.gz`) live in **`dev-20.pc:/opt/dev20-shib`** — reference copy, copy it for a new host.

### 1. Copy + start gateway
```bash
# from your PC
scp -r dev20 jm@dev-20.pc:/home/jm/
# on dev-20 (root)
mv /home/jm/dev20 /opt/dev20-shib && cd /opt/dev20-shib
docker compose up -d --build        # restart: unless-stopped; dies -> restarts
```
First start generates (once, kept in volumes):
- SAML keys `sp-signing-*`, `sp-encrypt-*` → volume `dev20-shib_sp-keys`
- self-signed HTTPS cert `dev-20.pc` → volume `dev20-shib_tls`

**Never delete `dev20-shib_sp-keys`** → new keys = re-register SP on every IdP.

### 2. Verify gateway
```bash
docker compose ps                                     # Up, not Restarting
docker compose logs --tail=40 sp                      # "nginx ... test is successful", "Shibboleth initialization complete"
curl -sk https://dev-20.pc:8443/Shibboleth.sso/Metadata | grep -o 'entityID="[^"]*"\|Location="[^"]*SAML2/POST"'
#   entityID="https://dev-20.pc:8443/shibboleth-sp"
#   Location="https://dev-20.pc:8443/Shibboleth.sso/SAML2/POST"
curl -sk -o /dev/null -w '%{http_code}\n' https://dev-20.pc:8443/repository/home          # 200
curl -sk -o /dev/null -w '%{http_code}\n' https://dev-20.pc:8443/repository/server/api    # 200
curl -sk -D - -o /dev/null https://dev-20.pc:8443/repository/server/api/authn/shibboleth | grep -i location
#   Location: https://dev-20.pc:8443/choose-idp.html?...
```

Gotcha: Tomcat context in this image is **`/repository/server`**, not `/server`. Check:
```bash
docker compose exec sp curl -s -o /dev/null -w '%{http_code}\n' http://dspace8643:8080/repository/server/api   # 200 -> proxy path unchanged
```

### 3. Point DSpace 8643 to 8443
`/opt/dspace-envs/8643/.env` (backup `.env.before-8443`):
```bash
cd /opt/dspace-envs/8643 && cp .env .env.before-8443
sed -i -e 's#^DSPACE_REST_PORT=8643#DSPACE_REST_PORT=8443#' \
       -e 's#^REST_URL=.*#REST_URL=https://${DSPACE_HOST}:8443/repository/server#' \
       -e 's#^UI_URL=.*#UI_URL=https://${DSPACE_HOST}:8443/repository/#' .env
# DO NOT change DSPACE_PORT (= container names dspace8643, used by gateway)
# -p is REQUIRED: project is dspace-8643, folder name 8643 would create a new empty env
docker compose -p dspace-8643 -f docker-compose.yml -f docker-compose-rest.yml -f extra.yml \
  up -d --no-deps --force-recreate dspace dspace-angular
```
`extra.yml` already has `NODE_TLS_REJECT_UNAUTHORIZED: 0` (Angular SSR → self-signed 8443).

Verify (after ~2 min):
```bash
curl -sk https://dev-20.pc:8443/repository/server/api | grep -o '"dspace\(UI\|Server\)" : "[^"]*"'
#   "dspaceUI" : "https://dev-20.pc:8443/repository/"
#   "dspaceServer" : "https://dev-20.pc:8443/repository/server"
```
Side effect: 8643 is no longer a working entry for this instance (CORS). Rollback: `cp .env.before-8443 .env` + same `up`.

---

## dev-5.pc — what was done (IdP testbed `/opt/dockerized-idp-testbed`)

IdPs load SP metadata from `/opt/shibboleth-idp/metadata/sp-metadata.xml` (provider `TestSP`). Added dev-20 SP **next to** the existing dev-5 SP.

```bash
cd /opt/dockerized-idp-testbed && mkdir -p metadata-dev20 && cd metadata-dev20
curl -sk https://dev-20.pc:8443/Shibboleth.sso/Metadata -o dev20-sp.xml
cd .. && for s in idp idp2; do docker compose cp $s:/opt/shibboleth-idp/metadata/sp-metadata.xml metadata-dev20/$s.orig.xml; done
cd metadata-dev20 && for s in idp idp2; do
  { echo '<md:EntitiesDescriptor xmlns:md="urn:oasis:names:tc:SAML:2.0:metadata">'
    sed '/^<?xml/d' $s.orig.xml; sed '/^<?xml/d' dev20-sp.xml
    echo '</md:EntitiesDescriptor>'; } > $s.xml; done
grep -o 'entityID="[^"]*"' idp.xml idp2.xml     # both: dev-5.pc/shibboleth-sp + dev-20.pc:8443/shibboleth-sp
grep -o ' ID="[^"]*"' idp.xml                  # two DIFFERENT IDs, else remove ID from dev20 part
cd .. && docker compose cp metadata-dev20/idp.xml  idp:/opt/shibboleth-idp/metadata/sp-metadata.xml
         docker compose cp metadata-dev20/idp2.xml idp2:/opt/shibboleth-idp/metadata/sp-metadata.xml
docker compose restart idp   # wait 60 s
curl -ks -o /dev/null -w '%{http_code}\n' https://127.0.0.1:8444/idp/shibboleth    # 200
docker compose restart idp2  # wait 60 s
curl -ks -o /dev/null -w '%{http_code}\n' https://127.0.0.1:8444/idp2/shibboleth   # 200
```
⚠ Change lives **inside the containers** (not in git). Survives `restart`/reboot. **Lost on recreate/rebuild** (`up --force-recreate`, `--build`, `down`) → redo the two `docker compose cp` + restart.
Rollback: `docker compose cp metadata-dev20/idp.orig.xml idp:/opt/shibboleth-idp/metadata/sp-metadata.xml && docker compose restart idp` (same for idp2).

Gotcha: live IdP metadata advertises SSO on `dev-5.pc:8443` (wrong, that's dev-5's SP nginx → 404). SP copies `conf/idp*-metadata.xml` on dev-20 have it rewritten to **`:8444`**:
```bash
sed 's#https://dev-5.pc:8443/#https://dev-5.pc:8444/#g' idp1.xml > conf/idp1-metadata.xml
```

---

## Test in browser
1. [https://dev-20.pc:8443/repository/home](https://dev-20.pc:8443/repository/home) → accept cert → *Log in* → *Log in with Shibboleth*
2. IdP1 → `bfu` / `password` (accept dev-5:8444 cert) → back in DSpace (agreement / logged in)
3. private window → IdP2 (no `eppn` → may end on `login/missing-headers` = attribute mapping, not SP)
4. dev-5 old login still works: [https://dev-5.pc:8443/repository/home](https://dev-5.pc:8443/repository/home)

| you see | cause |
|---|---|
| `/500` after first page | DSpace still announces old port → step 3 |
| error on dev-5:8444 "unable to locate metadata" | IdP does not have SP metadata → dev-5 section |
| Shibboleth error on dev-20:8443 `opensaml::...` | SP side: `docker logs --tail=50 dev20-shib-sp-1` |
| DSpace `login/missing-headers` | IdP did not release attribute DSpace wants (`eppn`/`mail`) |

---

## Add a new repository behind the same SP

Example: DSpace 8633 at `/repo8633`. **IdPs: nothing to do** (same SP, same ACS).

1. **nginx** (`/opt/dev20-shib/nginx.conf`): copy the `# ---- repository` block, change path + container names:
   ```nginx
   location = /repo8633/server/api/authn/shibboleth {
       shib_request /shibauthorizer; shib_request_use_headers on;
       set $be dspace8633; proxy_pass http://$be:8080/repo8633/server/api/authn/shibboleth$is_args$args;
   }
   location /repo8633/server/ { set $be dspace8633; proxy_pass http://$be:8080; }
   location /repo8633/ { set $fe dspace-angular8633; proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection "upgrade"; proxy_pass http://$fe:4000; }
   ```
   Check Tomcat context first: `docker compose exec sp curl -s -o /dev/null -w '%{http_code}\n' http://dspace8633:8080/<ns>/server/api` → 200.
2. **SP** (`conf/shibboleth2.xml`, `<Host name="dev-20.pc" ...>`): add
   ```xml
   <Path name="repo8633/server/api/authn/shibboleth" authType="shibboleth" requireSession="true"/>
   ```
3. **network** (`compose.yaml`): add `dspace-8633` to `networks:` of `sp` and as `external: true, name: dspace-8633_dspacenet`.
4. `cd /opt/dev20-shib && docker compose up -d --build` → verify like step 2.
5. **DSpace of that repo**: UI namespace `/repo8633/`, REST namespace `/repo8633/server`, URLs `https://dev-20.pc:8443/repo8633[/server]`, `DSPACE_REST_PORT=8443` → recreate with **its** `-p dspace-<port>`. DSpace must be built/configured for that namespace (Tomcat context = REST namespace).
6. Test login in a browser where another repo is already logged in (same origin `dev-20.pc:8443` = shared cookies). If repos clash → give that repo its own hostname, same container/SP.
