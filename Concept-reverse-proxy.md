| | |
|---|---|
| **Kind** | concept |
| **Status** | draft |

## The idea

Each lecture-bot app listens on a **port**: a numbered "door" on the server
that a program waits on for connections. Statistics' student app listens on
port 8000 and its admin app on 8001; PML would use 8002 and 8003. These ports
are only reachable from the server itself, not from the internet.

A browser, however, asks for an address like
`http://bmed-edu.bgu.ac.il/stats/`. Something has to receive that request on
the standard web port (80) and hand it to the right app. That something is a
**reverse proxy**: a program that sits in front of the apps, looks at each
incoming request, and forwards it to the program that should answer it. Its
reply goes back to the browser the same way.

**nginx** (pronounced "engine-x") is the reverse proxy lecture-bot uses. Its
configuration is a list of rules of the form "requests whose path starts with
X go to port Y":

| Path in the browser | Forwarded to | App |
|---|---|---|
| `/stats/` | port 8000 | Statistics student app |
| `/stats-admin/` | port 8001 | Statistics admin app |
| `/pml/` | port 8002 | PML student app |
| `/pml-admin/` | port 8003 | PML admin app |

Adding a course adds two rules. nginx also sets limits, such as the largest
upload the admin app accepts (250 MB).

Each app is told its **root path** (`/pml`, say) so that the links it puts in
its pages include that prefix and keep going through nginx to the same app.

## Why we need it

It lets several apps share one web address, keeps the apps themselves off the
public network, and is the natural place to add HTTPS later
([issue #4](https://github.com/opherdonchin/lecture-bot/issues/4)).

## Where it appears

- The example configuration: `deploy/nginx/lecture-bot.conf.example`; the live
  one is `/etc/nginx/sites-available/lecture-bot` on the server.
- Each app's port and root path come from its instance's settings:
  [[Concept-course-instance]].
- The services behind the ports: [[Concept-server-services]].

## Sources

- [nginx beginner's guide](https://nginx.org/en/docs/beginners_guide.html), section on setting up a simple proxy server.
