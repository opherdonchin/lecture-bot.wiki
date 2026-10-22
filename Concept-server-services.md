| | |
|---|---|
| **Kind** | concept |
| **Status** | understood |

## The idea

A **service** is a program that runs in the background on a server, on its
own, without anyone logged in. Lecture-bot has two programs that must always
be running: the **student app**, which students chat with, and the **admin
app**, which you use to prepare lectures and review sessions. Each runs as a
service.

**systemd** is the part of Linux that starts, stops and watches services. You
describe a service to systemd in a short text file called a **unit file**. It
says:

- which program to run (here, `pixi run serve` for the student app);
- which folder to run it in, and which settings file to read;
- which Linux user runs it (here, a dedicated account called `lecturebot`,
  not a person);
- where its output goes (a log file in `/var/log/lecture-bot/`);
- what to do if it crashes (restart it after 5 seconds).

You then control it with commands such as:

```bash
sudo systemctl status lecture-bot     # is it running?
sudo systemctl restart lecture-bot    # stop and start it again
```

A **template unit** is a unit file with a blank to fill in. The file is named
with an `@`, like `lecture-bot@.service`, and inside it `%i` stands for
whatever comes after the `@` when you start it. So one file serves every
course:

| You start | `%i` becomes | It reads settings from |
|---|---|---|
| `lecture-bot@pml` | `pml` | `/srv/lecture-bot/instances/pml/instance.env` |
| `lecture-bot@statistics` | `statistics` | `/srv/lecture-bot/instances/statistics/instance.env` |

Adding a course then needs no new unit file, just a new settings folder.

**sudo and sudoers.** Starting and restarting services is an administrator
action, so it needs `sudo`, which asks for your password. A **sudoers rule** is
a line in a protected system file that lets one specific account run one
specific command without a password. Lecture-bot needs two such rules per
course: one so the admin app's "Restart Student App" button works, and one so
the deploy script can restart services. Each rule names the exact command,
so it grants nothing else.

## Why we need it

The tutor has to be available whenever students choose to do a session,
survive server reboots and crashes, and keep a log of what happened. Running
the two apps as services gives exactly that. Template units let two courses
run side by side with separate settings and logs, without duplicating
configuration.

## Where it appears

- The unit files: `deploy/systemd/` in the repository (examples; the real ones
  live in `/etc/systemd/system/` on the server).
- How a course's services get their settings: [[Concept-course-instance]].
- How requests from browsers reach the services: [[Concept-reverse-proxy]].
- The runbook, `docs/deployment_ubuntu.md`, sections 14 and 24.

## Sources

- [systemd.unit manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html), especially "template" and `%i`.
- [sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/).
