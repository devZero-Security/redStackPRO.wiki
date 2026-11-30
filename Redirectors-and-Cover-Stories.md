# Redirectors and Cover Stories

A redirector is the front door of the attack side. It answers to the internet on a
domain you own, decides what reaches the teamserver, and shows everyone else a cover
site.

## One front door, several backends

A `fronts` edge puts a redirector in front of a teamserver. One redirector can front
several teamservers, each reached on its own URI path, so the operator picks a backend
without changing the name.

### Adding another URI path

Each `fronts` edge is one backend on one path. To add a second path, draw a second
`fronts` edge from the redirector to a *different* backend and give it its own
`uri_prefix`. The redirector proxies requests under each prefix to the host that edge
points at.

Two rules decide whether it compiles:

- **FRT002**: two upstreams behind one redirector cannot share a prefix. The first
  rewrite rule matches and the second never fires.
- **FRT001**: every `fronts` edge into the same teamserver has to agree on its prefix
  and gating header, so one teamserver cannot be given a second prefix on the same
  redirector. A rollover pool serves one C2 profile, and a beacon that worked through
  one path and got the cover site through another would be a miserable thing to debug.

So a second URI prefix means a second backend, not a second path to the one you
already have.

The redirector proxies; it does not serve files from disk. Putting a payload behind
its own path means fronting whatever host serves that payload, which for most C2s is
the teamserver already sitting behind the existing prefix.

`sudo rsp-check` on the redirector prints the payload call for every fronted upstream,
so read the domain, prefix and header off the deployed range rather than assuming them.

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
