<!-- markdownlint-disable MD041 -->

A redirector is the front door of the attack side. It answers to the internet on a
domain you own, decides what reaches the teamserver, and shows everyone else a cover
site.

## One front door, several backends

A `fronts` edge puts a redirector in front of a teamserver. One redirector can front
several teamservers, each reached on its own URI path, so the operator picks a backend
without changing the name.

### Adding another URI path

Every path a redirector answers on is one `fronts` edge to one backend. Adding a
second path is adding a second edge, and it is done entirely in the Inspector.

**1. Click the redirector on the canvas.** The Inspector opens on the right. Scroll
to the bottom, to **CONNECTIONS**.

![The CONNECTIONS section of the Inspector for an Apache redirector. Three URIs rows list the teamservers it fronts, each with its path on the right: off-myth-ts01 on /api/v1, off-sliv-ts01 on /cdn/assets, off-adpx-ts01 on /updates. A logs_to row points at off-open-log01. Below them a connect to dropdown, an auto role dropdown, and an Add button.](images/canvas-connections.png)

Each **URIs** row is one path this redirector serves, with the path itself on the
right. The redStack blueprint above already fronts three teamservers on three paths.

**2. Pick the backend in `connect to...`, leave the role on `auto role`, and press
Add.** The role resolves to `URIs` on its own when you connect a redirector to a
teamserver, so you rarely have to set it. A new row appears with a default path.

**3. Click the new row to open the edge, and set `uri_prefix`.**

![The Inspector showing a URIs edge from apache-rd01 to sliv-ts01. The role is URIs, uri_prefix is /cdn/assets with a Randomise URI button under it, protocol is https, listen_port 443 and upstream_port 443, and a Delete edge button at the bottom.](images/canvas-uri-prefix.png)

**Randomise URI** draws a path from the redirector's cover profile, so a CDN cover
gets a CDN-shaped path rather than something that reads as C2. `protocol`,
`listen_port` and `upstream_port` are already filled; leave them unless the backend
listens somewhere unusual.

**4. Export.** The new path is live on the next deploy.

#### What will not work, and why

- **A second path to a teamserver you already front.** Every `fronts` edge into one
  teamserver has to agree on its prefix and gating header (**FRT001**). A rollover
  pool serves one C2 profile, so a beacon that worked through one path and got the
  cover site through another would be a miserable thing to debug. A second path means
  a second backend.
- **Two backends on the same path** (**FRT002**). The first rewrite rule matches and
  the second never fires, so the compiler refuses it. Give each its own prefix.

#### Hosting a payload on its own path

The redirector proxies; it does not serve files from disk. So a payload path means
fronting whatever host serves the payload. For most C2s that is the teamserver
already behind your existing prefix, which FRT001 will not let you add twice, so
either serve the payload under the prefix you have or put it on its own host and
front that.

After a deploy, `sudo rsp-check` on the redirector prints the full payload call for
every fronted upstream, so read the domain, prefix and header off the range rather
than assuming them.

> Trying to reach a machine of your own from inside the range, such as a build box
> or a laptop? That is not a redirector path. A redirector is the inbound front door
> for beacons. Put your own machine on the range network with the VPN access mode
> instead, covered in [[Deploying a Range]] under "Attaching your own machine to the
> range network". It works the same whether that machine runs Windows, Linux or
> macOS.

## Gating: beacon versus scanner

A request missing the validation header or the URI prefix is served the cover page
rather than passed to the teamserver.

- Leave the header value blank and the compiler rolls a fresh random one per build. A
  value shipped in a blueprint is a value everyone already has.
- The same value reaches the teamserver through the `fronts` edge, so the C2 profile and
  the redirector cannot drift apart.
- Known scanners, AV vendors, and TOR exits are turned away by default, from the
  blocklist that ships with the redirector role. Set `gating.redirect_rules` to false
  for lab work where that noise is the point.

## The payload recipe

A beacon reaches a teamserver by calling the redirector's domain under the teamserver's
URI prefix while sending the gating header. A request missing any of the three is served
the cover site and never forwarded, so a payload has to set all three:

- **Callback domain**: the redirector's hostname.
- **URI prefix**: the path that selects the teamserver behind the front, called as
  `https://<domain>/<prefix>/...`.
- **Gating header**: the header name and value the compiler set for the build.

The generated `OFFENSE-BRIEFING.md` lists all three per redirector, so the values match
the deployed range. See [[Deploying a Range]].

## Checking a redirector

On the redirector, `sudo rsp-check` runs an on-box check of the whole front: the web
server and ports 80 and 443, the cover site served to an ungated request, and for each
fronted teamserver that the gating header changes the response and the backend is
reachable. It ends by printing the payload call to use. From your own machine,
`python verify.py doors .` in the export checks the same front doors from outside.

## Certificates

TLS is from Let's Encrypt or self-signed.

## Cover stories

Pick from twelve cover verticals: CDN, finance, healthcare, e-commerce, education,
news, travel, sport, food, IT, a web server, and a maintenance page.

- Each vertical is a whole site, not a splash screen: hero, services, testimonials, an
  address, a contact form, plus inner pages and a 404.
- Each carries its own palette, brand, and copy, so two redirectors in one range share
  no fingerprint. Everything is invented, and the domain is always one you registered.
- Photographs are fetched by the redirector at deploy time and served from its own
  docroot. The page makes no external request, and two redirectors on one vertical
  share no asset hash. Any slot left unfilled falls back to artwork drawn at build time.

## Findings

- `RDR001` (error): the redirector has no domain, or the domain is still a
  placeholder. Supply one you control. See [[Deploying a Range]].
- `RDR002` (warning): `decoy_video` is on but no `decoy_asset_pack` is set. Only your
  own asset pack can supply the clip, so the hero falls back to a still. The page is
  fine; the warning stops the setting from looking applied when it is not.
