| | |
|---|---|
| **Kind** | concept |
| **Status** | understood |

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

## Why fixed ports, rather than ports chosen at start-up?

Each course's ports are written in its `instance.env` (Statistics 8000/8001, PML 8002/8003), and nginx's configuration repeats them. Choosing ports automatically when systemd starts a service sounds tidier, but then nginx would not know where to send `/pml/` requests. Something would have to tell it after every start. That something is called **service discovery**, a registry or a proxy that watches services come and go (Consul, or Traefik with Docker, or Kubernetes). It is standard where many copies of services start and stop on their own, and it is a whole extra system to run.

For a small, fixed set of services behind one nginx, the standard practice is the one used here: **assign each service its port in configuration, once**. The cost is keeping the numbers unique, which the instance-example tests check automatically.

A common refinement removes the numbers altogether: each app listens on a **Unix socket**, a file such as `/run/lecture-bot/pml-student.sock`, and nginx forwards to that file instead of to a port. The file name follows from the instance name, so there is nothing to allocate or collide, and file permissions control who can connect. Lecture-bot could switch to sockets later with small changes to the serve scripts, the unit files and the nginx example. It was not done in v0.4, so that the migration changes as little as possible.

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
