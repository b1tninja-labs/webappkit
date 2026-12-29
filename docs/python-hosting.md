# Running Python behind the kit: what others do, and the designs open to us

Written 2026-12-28. The owner did not like the design recorded as K11 (the edge starts Python children and exchanges
frames over each child's standard input and output), pointed at running several Python instances and at forking,
and asked for more research. Three subagents read for it; their notes are `notes/interpreters.md` (PEPs, through
`primarysource`), `notes/servers.md` and `notes/fork.md` (both *(web)*). This page is the comparison. It decides
nothing: `../ROADMAP.md` marks K9's render peer, K11 and `wsgigate`'s P2 and P7 as under review until the owner
chooses.

## What has to hold

A failure in Python is contained to the request it happened in: an exception, a hang, a crash in compiled code, or
memory that grows without bound must not stop other requests or the server. It has to work on Linux and on
Windows.

## What was found

**Nothing contains a hang or a crash inside one process.** Every server surveyed that survives a crashed or hung
handler does it by killing a process. Python documents no way to stop a running thread or a running interpreter
from outside *(web)*.

**Several interpreters in one process do not contain failures.** PEP 684 (Final, Python 3.12) and PEP 734 (Final,
3.14) give each interpreter its own lock and its own Python state, but memory and file descriptors stay
process-wide (checked: PEP 684 section 2.3, PEP 734 section 2.5), neither PEP claims a fault in one is contained,
and the API has nothing to interrupt one. Separately, PyO3 0.30.1 refuses to load in a second interpreter
*(web)*, so a binding of ours could not be used there at all.

**Free-threaded Python does not contain failures either.** It removes the lock, which helps throughput, and an
`abi3` wheel does not load on it *(web)*.

**The servers fall into three shapes** *(web)*:

| Shape | Who does it | Who accepts connections | A crash | A hang | Windows |
|---|---|---|---|---|---|
| **Prefork.** A master opens the listening socket and starts worker processes that share it; each worker accepts and runs the application in its own process | Gunicorn, uWSGI, PHP-FPM's children | each worker | the master starts a replacement; the requests in that worker are lost | the master kills the worker after a timeout (Gunicorn: 30 seconds by default) | none of these supports it; they use `fork` |
| **In-process.** A native server calls Python on its own threads | Granian (Rust, PyO3), Waitress | the server | the server dies | not handled; Waitress says it makes no attempt to kill a hung thread | yes, and this is why they are the usual Windows answer |
| **Front and workers.** A front process that runs no application code owns the client connections and passes each request to a separate application process | mod_wsgi in daemon mode, NGINX Unit, Passenger, a web server with PHP-FPM | the front | the front answers 502 or 503 and the worker is replaced | the front answers 504 and kills the worker | the shape needs only starting a process and a channel to it; the surveyed ones still use `fork` |

Granian is the nearest thing to this kit: a Rust HTTP server exposed to Python as an extension. It starts worker
processes with `spawn`, not `fork`, each "holding a dedicated Python interpreter". On Windows it forces one
worker, and by default a crashed worker stops the whole server. Why it forces one worker on Windows was not read.

**Forking is Unix only and has conditions** *(web)*. `os.fork` does not exist on Windows. Forking a process that
already has threads has warned since Python 3.12. The safe form is `forkserver`, the default on POSIX since 3.14:
a small single-threaded process that has already imported the application forks a fresh copy on request. It does
not exist on Windows.

**Handing a listening socket to another process differs by system** *(web)*. Python can do it both ways
(`pass_fds` on Unix; `socket.share` or an inherited handle on Windows). Rust's standard library cannot pass an
extra socket to a child without `unsafe`, except as the child's standard input.

## The designs

### 1. Python hosts; the Rust pieces are bindings (prefork)

The owner's description: "make python bindings for the specific rust things we wanted to expose". An application
that wants Python is a Python program. A master process opens the listening socket and runs several worker
processes; each worker accepts connections and handles them with the kit's Rust code, imported as a library
(request parsing and response writing, cookies, guards, the bundle, escaping), and calls the WSGI application or
Jinja2 directly. There is no Rust edge in front of Python, no frames, no pipes, no render peer. `wsgigate` becomes
this server.

- Containment: by worker process. One request at a time per worker makes a crash or a kill cost exactly one
  request. The master restarts a dead worker and kills one that stops reporting.
- What the browser sees when a worker is killed: a dropped connection. With the reverse proxy the plan already has
  in front (`mxweb/ROADMAP.md` W4), the proxy turns that into a 502.
- Linux: workers by `fork`, or by `forkserver` with the application already imported, which is the cheap way to
  have many instances.
- Windows: no `fork`. Workers are started as new interpreters and given the listening socket. Granian shows the
  mechanism exists and also restricts itself to one worker there; whether several workers sharing a listener work
  well on Windows is not established by anything read.
- What it gives up: nothing outside the worker enforces the kit's rules. The Rust code that reads the cookie and
  the Python application share a process, so "a handler never sees a cookie" holds only because the binding does
  not hand it over. A hung request is noticed by a timeout on the worker, not by the code that owns the
  connection.
- What it does not answer: a Rust program (`idpkit`, `hostpanel`) that wants a Jinja2 page. Under this design the
  page-serving part of such a project is a Python application that calls the project's Rust core through its own
  binding.

### 2. Rust front, Python worker processes (what K11 records)

The Rust edge owns every client connection and passes each request to a Python worker process. K11 chose the
worker's standard input and output as the channel. The research says this is the third shape above, and the only
one seen that contains failures without `fork`, so it is the same on Windows and Linux.

- Containment: by worker process, and the edge itself answers the client when a worker dies or is killed.
- Variations seen in other servers that K11 did not consider: workers pulling from one shared queue instead of a
  pipe each; keeping a few spare warm workers; on Linux, a `forkserver` behind the same channel so that a fresh
  process per request is cheap.
- Cost: the frame protocol exists on the Python path, the edge manages a pool, and a Rust-to-Python hop sits in
  every request.

### 3. Python inside the server process (threads, several interpreters, or free-threaded)

Fastest and simplest, and what Granian and Waitress do. It does not meet the requirement: nothing read contains a
hang or a crash this way, and PyO3 rules out several interpreters. It could serve as a development mode.

## How they compare

| | 1. Python hosts, prefork | 2. Rust front, worker processes | 3. In-process |
|---|---|---|---|
| A crash or hang costs | the requests in one worker | one request | the server |
| Who answers the client after a kill | the reverse proxy | the edge | nobody |
| Frames between Rust and Python | none | yes | none |
| Rust code reachable from Python | whatever the binding exposes | the codec only, unless widened | whatever the binding exposes |
| Jinja2 | used directly | through a render peer | used directly |
| Linux | `fork` or `forkserver` | the same as Windows | yes |
| Windows | spawned workers sharing a listener; unproven beyond one worker | yes, same code | yes |
| Rules enforced outside the application's process | no | yes | no |

## Recommendation, for the owner to accept or not

Design 1 for anything written in Python, because it is what the owner described, it removes the frame protocol,
the pool and the render peer from the Python path, and it is how the servers that people run in production
contain Python failures. Its weak point is Windows, where the first version would run a fixed number of spawned
workers and the multi-worker case needs a test before it is promised.

Design 2 is then needed only where a Rust program must call Python, and the question for the owner is whether
that case exists: if the page-serving parts of `idpkit` and `hostpanel` are Python applications over Rust
bindings, it does not, and the render peer, the child-process transport and row `gw.child` can go. The gateway
would remain for what it was first written for: one Rust process passing a request to another that runs under a
different user.

## Not read

- Why Granian forces one worker on Windows, and whether several processes can accept on one shared listening
  socket there.
- Gunicorn's and uWSGI's own statements about Windows (none was obtained).
- CPython's documentation of what `concurrent.interpreters` shipped with; only the PEPs were read.
- Whether Jinja2 and MarkupSafe load in a second interpreter.
- Python's handling of binary standard input and output on Windows; the reader found no statement and says it
  needs a test.
