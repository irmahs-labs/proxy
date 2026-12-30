# proxy

The Caddy server in front of every site on the irmahs.dev server. It holds ports 80 and 443, gets the HTTPS certificates, and routes each hostname to its app over the shared `proxy` Docker network. Every site also gets the same `/.well-known/security.txt`. It only answers visitors who come through Cloudflare.

```
visitor ──HTTPS──▶ Caddy (this repo) ──proxy network──▶ landing-page:3000      irmahs.dev
                                                    ├─▶ sleepy-spinner         pantry-spinner.irmahs.dev
                                                    ├─▶ tools:3000             tools.irmahs.dev
                                                    ├─▶ minigames:3000         minigames.irmahs.dev
                                                    ├─▶ realms:3000            realms.irmahs.dev
                                                    ├─▶ alma-housila:3000      alma-housila.irmahs.dev (admins only)
                                                    ├─▶ sandbox:3000           sandbox.irmahs.dev (admins only)
                                                    └─▶ irma-in-paris:3000     paris.irmahs.dev
```

## Layout

```
caddy/Caddyfile        one block per hostname
caddy/security.txt     served on every site; renew Expires before 2027-10-03
compose.yaml           Caddy only, on the external `proxy` network
scripts/cutover.sh     one time: takes 80/443 over from landing-page's Caddy
.github/workflows/     validate on every PR, deploy on main
```

## Adding an app on a subdomain

1. Cloudflare: `A` and `AAAA` records for the subdomain → the server, **Proxied**. Every irmahs.dev record is proxied, so the zone's SSL/TLS mode must stay **Full (strict)**: Caddy still gets its own certificates, because Cloudflare passes `/.well-known/acme-challenge/` through over HTTP. Flexible would make every site loop on redirects.
2. In the app's `compose.yaml`, join the network under an alias and publish no ports:
   ```yaml
   services:
     app:
       networks:
         proxy:
           aliases: [my-app]
   networks:
     proxy:
       external: true
   ```
3. Here, add a block to `caddy/Caddyfile` and merge:
   ```
   my-app.irmahs.dev {
   	import common
   	handle {
   		reverse_proxy my-app:3000
   	}
   }
   ```

The deploy reloads Caddy, which does not drop connections. No other site restarts.

## Only through Cloudflare

Caddy closes the connection on anyone who comes straight to the server's address, so nobody can skip Cloudflare or invent the visitor address (`CF-Connecting-IP`) that the apps use for their limits. `import common` does it for every site. A new subdomain therefore has to be **Proxied**: one set to DNS only answers nobody.

The ranges in `caddy/Caddyfile` are the ones Cloudflare publishes at https://www.cloudflare.com/ips/. The server's firewall, `irmahs-dev-web` in the Hetzner Console, lists the same ones. They rarely change, but when they do, both lists need the new ones. If some visitors suddenly get a Cloudflare error, compare them first: 522 points to the firewall, 520 to the Caddyfile.

Private addresses are allowed too, because deploys check a site from the server itself and Docker shows IPv6 visitors as coming from its own gateway. So Caddy alone can't refuse direct visits over IPv6; the firewall does. Its inbound rules:

| Rule | Protocol and port | Who gets in |
|---|---|---|
| ssh | TCP 22 | Anyone, for the deploys and the admin login |
| http | TCP 80 | Cloudflare's ranges only |
| https | TCP 443 | Cloudflare's ranges only |
| ping | ICMP | Anyone |

UDP 443 (HTTP/3) stays closed: Cloudflare doesn't use it to reach the server, and visitors still get HTTP/3 from Cloudflare.

## Making an app private

For an app only a few people may open, add `import admins-only <name>` to its block:

```
my-app.irmahs.dev {
	import common
	import admins-only my-app
	handle {
		reverse_proxy my-app:3000
	}
}
```

Then list who may open it under that name in the account service's `APP_ACCESS` secret ([irmahs-labs/auth](https://github.com/irmahs-labs/auth#private-apps)). Before every request, Caddy asks the account service: people signed out are sent to Google sign-in and back, people not listed see "This app is private", and the listed ones get through. The app receives who they are in `X-Auth-User-Id` and `X-Auth-User-Email`, which it can trust: Caddy strips any a visitor sends. Until the name is in `APP_ACCESS`, nobody gets in.

## Secrets

Same three as the other repos (Settings → Secrets and variables → Actions, or once at organization level): `DEPLOY_SSH_KEY`, `DEPLOY_KNOWN_HOSTS`, `DEPLOY_HOST`.

## First setup (one time)

1. As the admin user: `sudo mkdir /srv/proxy && sudo chown deploy:deploy /srv/proxy`.
2. Push to `main`. The deploy clones the repo, then stops on purpose because landing-page's Caddy still holds the ports.
3. As `deploy`: `sh /srv/proxy/scripts/cutover.sh`. It copies the existing certificates, stops the old Caddy and starts this one. irmahs.dev is down for a few seconds.
4. Merge landing-page's `chore/shared-proxy` branch straight after, so its next deploy no longer brings its own Caddy back.
