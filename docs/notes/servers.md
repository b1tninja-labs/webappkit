# How existing servers run Python (or PHP) request handlers: process models, containment, Windows

> Reader's notes, 2026-12-28. Written by a research subagent and kept as it wrote them. These are web pages and project sources;
> the plan's session checked none of it, and the reader warns that quotations are short fragments relayed by a fetch tool.
> What the plan took from these notes is in `../python-hosting.md`.

Fetched 2026-12-28. Every quotation below came through a web-fetch tool that summarises pages with a small model and returns short excerpts; quotations are short fragments as that tool returned them. Treat them as accurate to the page but re-open the URL before pasting any of them into a normative document. Items marked "(source)" are code lines from the project's repository, not documentation. Items marked "(not on the page)" were looked for and not found. Section 9 is my synthesis, not quotation. Section 10 lists what could not be fetched.

Note: `docs.gunicorn.org/en/stable/*` now 301-redirects to `gunicorn.org/en/stable/*`, which returns 404. The live docs are at `gunicorn.org/design/`, `gunicorn.org/reference/settings/`, `gunicorn.org/signals/`, `gunicorn.org/faq/`.

---

## 1. Gunicorn

URLs: https://gunicorn.org/design/ , https://gunicorn.org/reference/settings/ , https://gunicorn.org/signals/ , https://gunicorn.org/faq/ , https://gunicorn.org/dirty/ , https://github.com/benoitc/gunicorn , source `gunicorn/arbiter.py`, `gunicorn/workers/sync.py`, `gunicorn/workers/workertmp.py` on raw.githubusercontent.com/benoitc/gunicorn/master.

**Socket owner / who accepts**
- README: "Gunicorn 'Green Unicorn' is a Python WSGI HTTP Server for UNIX." "It's a pre-fork worker model ported from Ruby's Unicorn project."
- design: "an arbiter process manages worker processes, while the workers handle requests and responses." "The arbiter never touches individual client sockets."
- (source, arbiter.py `start`) `self.LISTENERS = sock.create_sockets(self.cfg, self.log, fds)` - the arbiter creates the listening sockets, unless `reuse_port` is set: `if not (self.cfg.reuse_port and hasattr(socket, 'SO_REUSEPORT')):` in which case sockets are created per worker in `spawn_worker`.
- (source, arbiter.py `spawn_worker`) `pid = os.fork()`.
- (source, sync.py `accept`) `client, addr = listener.accept()` - each worker calls accept on the inherited socket. `wait` uses `select.select(self.wait_fds, [], [], timeout)`.
- settings `reuse_port`: default False; "Set the SO_REUSEPORT flag on the listening socket."

**How a request reaches Python**: the worker process is a Python process; it accepts the connection itself and calls the WSGI app in-process. No IPC between arbiter and worker for request data.

**Model options / default**
- `worker_class` default `'sync'`: "The default class (`sync`) should handle most \"normal\" types of workloads." Sync: "Handles one request at a time per worker." gthread: "Threaded worker with a thread pool per worker process." Also gevent, tornado, ASGI.
- `workers` default 1: "The number of worker processes for handling requests." Advice: "workers = (2 × CPU cores) + 1"; "Gunicorn typically needs only 4–12 workers to handle heavy traffic."
- `threads` default 1; only affects gthread.

**Crash / hang / memory**
- Crash: design: "`CHLD` triggers restart of crashed workers." (source `reap_workers`) `wpid, status = os.waitpid(-1, os.WNOHANG)`; a worker exiting with `WORKER_BOOT_ERROR` halts the server (`raise HaltServer(...)`) rather than respawn-looping.
- Hang: `timeout` default 30: "Workers silent for more than this many seconds are killed and restarted." Mechanism (source): worker heartbeat is a temp file - `os.utime(self._tmp.fileno(), (new_time, new_time))` in `notify()`; arbiter reads `os.fstat(self._tmp.fileno()).st_mtime`; `murder_workers` checks `if time.monotonic() - worker.tmp.last_update() <= self.timeout:` then `self.kill_worker(pid, signal.SIGABRT)` and on the next pass `self.kill_worker(pid, signal.SIGKILL)`.
- The timeout is per worker, not per request: with gthread, design says "Threads can extend request time beyond the worker timeout while still notifying the arbiter." So a hung request in a threaded worker is not detected by this mechanism.
- What the client sees: FAQ: "Reverse proxies may show `502` responses while Gunicorn logs only new worker startups"; "If a worker vanishes without logs, check for `SIGKILL`." (OOM killer named as common cause.) The killed worker's in-flight connection is simply dropped.
- Memory: `max_requests` default 0: "The maximum number of requests a worker will process before restarting." `max_requests_jitter`: "The maximum jitter to add to the _max_requests_ setting." (source sync.py) "Autorestarting worker after current request." No RSS limit setting was found on the settings page excerpt.

**Preload / reload**
- `preload_app` default False: "Load application code before the worker processes are forked." (saves RAM, faster boot; code changes need restart).
- `HUP`: "reload configuration, spawn new workers, and gracefully stop old ones." "If the app is not preloaded it reloads the application module as well."
- `TERM`: "graceful shutdown; waits for workers to finish requests up to graceful_timeout." `graceful_timeout` default 30.
- `USR2`: "perform a binary upgrade." "Gunicorn starts a new master whose PID file ends with `.2` and spawns new workers." "You can still roll back while the old master keeps its listen sockets". (source `reexec`) fork + `os.execvpe`, passing the listener fds via `GUNICORN_FD` / `LISTEN_FDS` env.
- `TTIN`/`TTOU`: change worker count by one.

**Side note - "dirty arbiters" (beta, 25.0.0)**: gunicorn itself added a second tier that looks like a framed-IPC design: "a separate process pool for executing long-running, blocking operations"; "Communication via Unix sockets with binary TLV protocol." Heartbeat: "Worker touches file every (dirty_timeout / 2) seconds." "If mtime > dirty_timeout seconds old, worker is killed." `dirty_timeout` default 300 s. So even the canonical prefork server uses request framing over a Unix socket when it wants a pool that is isolated from the HTTP workers.

**Windows**: not stated as supported anywhere; the title is "Python WSGI HTTP Server for UNIX"; the FAQ does not mention Windows. The design depends on `os.fork()`, signals (HUP/TTIN/USR2/CHLD), `waitpid`.

---

## 2. uWSGI

URLs: https://uwsgi-docs.readthedocs.io/en/latest/ , .../ThingsToKnow.html , .../Glossary.html , .../Options.html , .../WSGIquickstart.html , .../Management.html , .../Emperor.html , .../articles/TheArtOfGracefulReloading.html , .../articles/SerializingAccept.html

**Maintenance status** (index page): "The project is in maintenance mode (only bugfixes and updates for new languages apis)."

**Socket owner / who accepts**
- The process binds, then forks; every worker blocks on accept on the inherited socket. SerializingAccept: "After having forked itself a bunch of times, each process will generally start blocking on `accept()`". Thundering herd: "Only one of those processes will be able to truly accept the connection, the others will get a boring `EAGAIN`."
- `thunder-lock`: "serialize accept() usage (if possible)" - an inter-process lock around accept. With threads: "a pthread mutex is allocated, serializing epoll()/kqueue()/poll()/select()… usage in each thread."
- `reuse-port`: "enable REUSE_PORT flag on socket (BSD only)".
- Zerg mode (fd passing instead of inheritance): "an external process (the zerg server/pool) binds to the various sockets required by your app." "Your uWSGI instance, instead of binding by itself, asks the zerg server/pool to pass it the file descriptor."

**How a request reaches Python**: worker accepts on the inherited socket (usually speaking the uwsgi protocol or HTTP from a front proxy) and calls the embedded interpreter in-process.

**Model / default**
- Glossary "master": "uWSGI's built-in prefork+threading multi-worker management mode, activated by flicking the master switch on." "For all practical serving deployments it is generally a good idea to use master mode." Option `master`: "enable master process" (i.e. not on by default).
- `processes`/`workers`: "spawn the specified number of workers/processes"; `threads`: "...worker in prethreaded mode with the specified number of threads".
- Quickstart: "a master process (will respawn your processes when they die)".
- Threads: "By default the Python plugin does not initialize the GIL. This means your app-generated threads will not run. If you need threads, remember to enable them with `enable-threads`."

**Crash / hang / memory**
- Crash: master respawns (quote above). SIGSEGV/SIGFPE: "generate C traceback".
- Hang: Glossary "harakiri": "A feature of uWSGI that aborts workers that are serving requests for an excessively long time." "Every request that will take longer than the seconds specified in the harakiri timeout will be dropped" "and the corresponding worker recycled." Quickstart: "It is a monitor (managed by the master process) that will destroy processes stuck for more than" (N seconds). Option `harakiri`: "set harakiri timeout". Off by default. (Search result, source comments: first attempt graceful if `harakiri-graceful-timeout` > 0, then SIGKILL - not verified on a docs page.)
- Memory: `max-requests`: "reload workers after the specified amount of managed requests"; `max-worker-lifetime`: "reload workers after the specified amount of seconds (default is disabled)"; `reload-on-rss`: "reload if rss memory is higher than specified megabytes"; `reload-on-as`; `evil-reload-on-rss`: "force the master to reload a worker if its rss memory is higher than specified megabytes"; `limit-as`: "limit processes address space/vsz"; `worker-reload-mercy`: "set the maximum time (in seconds) a worker can take to reload/shutdown (default is 60)".

**Preload / COW / reload**
- ThingsToKnow: "By default it will fork after having loaded your applications to share as much of their memory as possible." "uWSGI tries to (ab)use the Copy On Write semantics of the fork() call whenever possible." "If this behavior is undesirable for some reason, use the `lazy-apps` option. This will instruct uWSGI to load the applications after each worker's `fork()`."
- So preload-before-fork is the default in uWSGI (opposite of gunicorn's default).
- Reload: "When running with the `master` process mode, the uWSGI server can be gracefully restarted without closing the main sockets." SIGHUP: "gracefully reload all the workers and the master process"; "it binary patches (using `execve()`) the uWSGI process image with a new one"; "Close all of the file descriptors except the ones mapped to sockets." "file descriptors are inherited by default". SIGTERM: "brutally reload all the workers and the master process" (unless `die-on-term`).
- Chain reload (lazy-apps): "the following worker is not reloaded until the previous one is ready to accept new requests." Preforking drawback: "the preforking approach forces you to reload the whole stack whenever you make code changes".
- Client during reload: "with the user/customer only seeing a little slowdown in the first response".

**Emperor** (a supervisor of whole instances, one level above master): "It is a special uWSGI instance that will monitor specific events"; "If a vassal dies for any reason, the emperor will respawn it." "Whenever a config file is removed, the corresponding app will be stopped." Heartbeat: if heartbeats stop "that instance will be considered hung and thus reloaded."

**Windows**: (not on the pages fetched) - index, Install, ThingsToKnow, quickstart do not mention Windows or Cygwin. The index has a "Supported Platforms/Systems" link whose content was not fetched. The whole reload/prefork design is stated in terms of `fork()`, `execve()`, inherited fds and signals.

---

## 3. mod_wsgi

URLs: https://modwsgi.readthedocs.io/en/master/user-guides/processes-and-threading.html , .../configuration-directives/WSGIDaemonProcess.html , .../configuration-directives/WSGIApplicationGroup.html , .../user-guides/configuration-guidelines.html , .../user-guides/quick-configuration-guide.html , .../user-guides/reloading-source-code.html

**Two modes**
- Embedded: "By default any WSGI application will run in what is called embedded mode." Python runs inside the Apache child processes; process/thread counts are whatever the Apache MPM dictates. Drawback: "you would generally have to restart the whole Apache web server in order for changes to be picked up."
- Daemon: "Daemon mode is the recommended deployment pattern for production WSGI applications." Reasons given: runs as a different user, isolated from other Apache modules, "can be restarted without restarting Apache itself". "the processes are only used to execute the Python based WSGI application." "The processes are not in any way used to serve static files."

**Socket owner / who accepts**
- Apache prefork MPM: "The parent itself does not receive requests." "the child processes share the listening socket and compete to accept incoming connections directly." (children "forks multiple child processes which inherit it.")
- Daemon mode adds a second hop: "The Apache child processes act as proxies, forwarding requests to the daemon processes and relaying responses back." Over a local socket: `socket-timeout`: "Defines the timeout on individual reads/writes on the socket connection between the Apache child processes" (and daemon processes); `listen-backlog`: "Defines the depth of the daemon process socket listener queue."; `connect-timeout`, `queue-timeout`.
- So daemon mode is: front server accepts HTTP; a fixed pool of Python daemon processes all listen on one internal (Unix) socket; front proxies each request to it. This is "front router + app processes over IPC", with the app pool itself being a shared-listener pool.

**Model / default**
- Embedded default; daemon via `WSGIDaemonProcess example.com processes=2 threads=15` + `WSGIProcessGroup`.
- Daemon pool is fixed size: "when the server experiences additional load, no more daemon processes are created than what is defined."
- Sub-interpreters: "The default behaviour of mod_wsgi is to create a distinct Python sub interpreter for each WSGI application." "A sub interpreter, once created, persists for the life of the process." Application group: "All WSGI applications within the same application group will execute within the context of the same Python sub interpreter". `%{GLOBAL}` = main interpreter, needed "when a third party C extension module for Python has used the simplified threading API." Such a module "will not run correctly within any additional sub interpreters created by Python." Sub-interpreters here are namespace separation, not fault isolation: they share the process.
- GIL: "the GIL is only local to a process and does not extend across processes."

**Crash / hang / memory (daemon mode only)**
- Crash / forced shutdown: "The Apache process supervisor will then automatically restart your process ready for subsequent requests."
- Hang: `request-timeout` (default 0 = off): "Defines the per-thread upper bound on how long a request can run before recovery is triggered." Single thread: fires at `request-timeout`; multithreaded: fire point is `request-timeout * (1 + ln(threads))`. "Each thread is judged independently against this threshold." Default action is restart of the whole daemon process via graceful-timeout then shutdown-timeout. With `interrupt-timeout` set, an exception (`mod_wsgi.RequestTimeout`) is injected into the offending thread; if it unwinds "the adapter returns 504 Gateway Timeout and the worker thread returns to the pool." "The process is not restarted; other threads were never disturbed." Stack trace of the stuck thread is logged.
- `deadlock-timeout` (default 300 s): restart after a suspected GIL deadlock, e.g. from "a rogue Python C extension module".
- Queueing: `queue-timeout`: "Defines the timeout on how long to wait for a mod_wsgi daemon process to accept a request for processing." Client: "the user will recieve a 504 Gateway Timeout response."
- Memory/recycling: `maximum-requests`: "Defines a limit on the number of requests a daemon process should process before it is shutdown and restarted." `restart-interval`, `inactivity-timeout`, `memory-limit`: "Sets the maximum amount of memory a daemon process can use." (may be ineffective on some platforms), `virtual-memory-limit`, `cpu-time-limit`. `graceful-timeout` / `eviction-timeout` let the process keep serving until idle before restart; `shutdown-timeout` is the hard bound.

**Reload**: daemon mode: touch the WSGI script; "on the next request the process will be restarted". "The way that the restart is performed does not affect the handling of the request,". Embedded: "you will have no choice but to manually restart Apache".

**Windows**
- "On the Windows platform the only available MPM is winnt." "The 'winnt' MPM is different to the 'worker' mode however in that there is only one child process."
- "Because the 'winnt' MPM relies solely on multithreading within a single child process and cannot fan out" "to multiple processes, all WSGI request handling for a given Apache instance shares a single Python GIL."
- "mod_wsgi daemon mode, which on UNIX is the standard way to escape this by running multiple Python processes," "is not available on Windows." "Note that the WSGIDaemonProcess directive and corresponding features are not available on Windows."
- "Windows is therefore not recommended as the deployment platform for high-load production WSGI applications;" "Linux should be used instead."
- Consequence: on Windows mod_wsgi has none of the timeout/recycle/crash-containment features; a C-extension crash takes the single Apache child (all requests).

---

## 4. Granian (Rust, Hyper + Tokio, PyO3)

URLs: https://github.com/emmett-framework/granian (README), source on raw.githubusercontent.com/emmett-framework/granian/master: `granian/server/mp.py`, `granian/server/common.py`, `src/serve.rs`, `src/workers.rs`, `src/blocking.rs`, `src/net.rs`, `src/wsgi/serve.rs`, `src/wsgi/http.rs`.

- README: "Granian is a Rust HTTP server for Python applications built on top of" Hyper and Tokio. "Granian is being actively maintained and is compatible with Python 3.11 and above versions."

**Important structural fact**: Granian is a Python extension module. The process is a Python interpreter that imports the Rust code (`_granian`); the supervisor is Python (`multiprocessing`), and each worker is a Python process hosting Rust runtimes. It is not a Rust binary embedding or supervising Python.

**Socket owner / who accepts**
- README: on Linux with TCP "every Granian worker opens its own listening socket and the kernel distributes incoming connections across them." Elsewhere / Unix sockets: "workers share a single listening socket".
- (source net.rs) `socket.set_reuse_port(true)?;` under `#[cfg(not(windows))]`; FreeBSD `set_reuse_port_lb`; Windows only `set_reuse_address(true)`. Windows rebuilds the listener with `TcpListener::from_raw_socket(fd)`.
- (source common.py) `if sys.platform == 'linux': self._ssp.build(); return` vs other platforms keeping `self._sfd = self._shd.get_fd()` and (mp.py) `sock.set_inheritable(True)`.
- Accept loop is in Rust inside each worker (source workers.rs): `event = $listener.accept() => ...`, each connection `$tasks.spawn(handle.call(svc, $stream, $connsig));`.

**How a request reaches Python**: in-process. Rust I/O threads parse HTTP; for WSGI the call is pushed to a pool of "blocking threads" that hold the interpreter. (source blocking.rs) unbounded `crossbeam_channel` queue; threads `Python::attach(|py| {` once and `py.detach(|| queue.recv())` while idle. README: for WSGI the blocking-threads number "will be the maximum amount of threads interacting" with the interpreter; threads "will be spawned on-demand depending on the amount of concurrency". (source wsgi/serve.rs) defaults `blocking_threads=512`, `py_threads=1`.

**Model / default**
- `--workers` default 1: "the total number of processes holding a dedicated Python interpreter that will run the application". `--runtime-threads` default 1: "the number of Rust threads per worker that will perform network I/O". `--runtime-mode` auto/st/mt: "in st mode Granian will spawn N single-threaded Rust runtimes"; "mt mode seems to scale more efficiently where you have a large number of CPUs."
- Workers are started with spawn, not fork: (source mp.py) `_spawn_method = 'spawn'`, `multiprocessing.get_context(self._spawn_method).Process(`. So no preload-before-fork and no copy-on-write sharing on any platform.
- Backpressure: "Backpressure in Granian operates on the single worker's queue of requests waiting to be processed by the Python interpreter"; "It is a per-worker limiter"; default `backlog/workers`; `--backpressure-timeout` default 1000 ms.
- GIL / free-threading: "Since version 2.0 Granian supports free-threaded Python." On free-threaded builds "Workers are threads instead of separated processes, so there will always be a single Python interpreter running". "if for any reason the GIL gets enabled on the free-threaded build, Granian will refuse to start." gevent "on the WSGI protocol (GIL Python only)".

**Crash / hang / memory**
- Crash: by default a worker crash stops the whole server. `--respawn-failed-workers` (default disabled): "Enable workers respawn on unexpected exit". (source common.py) `logger.error(f'Unexpected exit from worker-{self.idx + 1}')`; `if not self.respawn_failed_workers: break` (then shutdown); "Worker crash loop detected, exiting" if a respawned worker fails again within ~5.5 s.
- Hang: there is no per-request timeout around the application call. (source workers.rs) `Ok::<_, hyper::Error>(fut.await)` with no timeout wrapper; the only timeouts are the backpressure deadline and the HTTP/1 header read timeout. A hung WSGI call pins one blocking thread forever; nothing kills it.
- Python exception: (source wsgi/http.rs) `log::error!("WSGI protocol failure");` then `response_500()`.
- Memory / recycling: `--workers-lifetime` (>= 60 s): "The maximum amount of time in seconds (or a human-readable duration) a worker will be" kept alive; `--workers-max-rss`: "The maximum amount of memory (in MiB) a worker can consume before respawn"; `--workers-kill-timeout` (default disabled): "to wait for killing workers that refused to gracefully stop". "using multiple workers and respawn options (lifetime, max memory) on Linux requires kernel versions >= 5.14". No max-requests option seen.

**Reload**: `--reload`: "Enable auto reload on application's files changes (requires granian[reload] extra)" (development feature).

**Windows**: runs on Windows (wheels, `winloop` extra, README example "you want to use the selector event loop on Windows"), but reduced: (source common.py) `if sys.platform == 'win32' and self.workers > 1:` sets `self.workers = 1`; "Unix Domain sockets are not available on Windows"; (source mp.py) IPC and metrics disabled on win32. So on Windows Granian is one process: a native crash or runaway memory takes everything.

---

## 5. Waitress (contrast case)

URLs: https://docs.pylonsproject.org/projects/waitress/en/latest/ , .../design.html , .../arguments.html

- "Waitress is meant to be a production-quality pure-Python WSGI server with very acceptable performance." "It has no dependencies except ones which live in the Python standard library." "It runs on CPython on Unix and Windows under Python 3.9+."
- One process. Main thread owns the socket, accepts, and does all I/O: "I/O is always done asynchronously (by wasyncore) in the main thread." "Worker threads never do any I/O." "Uses the `select.select` function to wait for connections from clients".
- Pool: "The thread dispatcher maintains a fixed pool of worker threads available to do client work (by default, 4 threads)." "When all worker threads are in use, scheduled tasks will wait in a queue for a worker thread to become available." `threads` default 4, `connection_limit` 100, `channel_timeout` 120, `backlog` 1024.
- Hang: "No attempt is made to kill a \"hung thread\"." Only idle connections are reaped: "If a channel hasn't sent or received any data in a while, the channel's connection is closed, and the channel is destroyed."
- Crash / memory: no supervisor, no recycling, no preload/fork. A segfault or OOM kills the server.
- Windows: fully supported (that is why it exists as the Windows answer); `unix_socket`: "Not available on Windows."

---

## 6. NGINX Unit

URLs: https://unit.nginx.org/howto/security/ , https://unit.nginx.org/configuration/ , https://unit.nginx.org/news/2020/unit-1.19.0-released/ , https://blog.nginx.org/?p=53648 ("Introducing NGINX Unit"), https://github.com/nginx/unit

**Status**: site banner: "As of October 2025, NGINX Unit is archived and unmaintained." GitHub: "This repository was archived by the owner on Oct 8, 2025." "There will likely be no further development at this repo, and security vulnerabilities may be unaddressed."

**Processes**
- Main: "Runs as a daemon, spawning Unit's non-privileged and app processes".
- Controller: "Serves the control API, accepting reconfiguration requests, sanitizing them".
- Router: "Serves client requests, accepting them, processing them on the spot, passing them to app processes". The router owns the listening sockets and calls accept (worker threads with epoll/kqueue, per the blog).
- App processes: "Serve client requests that are routed to apps; require access to paths and namespaces you configure for the app."
- README: "complex, asynchronous, multithreading architecture comprising multiple processes to ensure security and robustness."

**How a request reaches Python**
- Blog (tool paraphrase, wording close to the source): the router and application processes communicate via Unix socket pairs and several shared memory segments; each application process has its own private pair and segments. On app crash: "the router process will handle this failure gracefully."
- 1.19 release note: the router "uses an elaborate mechanism of inter-process communication (IPC) based on shared memory segments."; later changed from push to pull: "we make application processes pull requests out of a shared queue anytime they're ready."
- App processes are created by fork from main: "So the main process forks a new process" and loads the language module into it. Python is embedded in the app process (libpython module), `protocol` "Can be asgi or wsgi."

**Model**
- `processes`: "integer sets a static number of app processes"; or object: `max` "Maximum number of application processes that Unit maintains (busy and idle)."; `spare` "Minimum number of idle processes that Unit tries to maintain for an app."; `idle_timeout`. Default: "If processes is omitted entirely, Unit creates 1 static process."
- Python `threads`: "Integer; number of worker threads per app process." "The default is 1."

**Crash / hang / memory**
- Hang: `limits.timeout`: "If an app process exceeds it while handling a request, Unit cancels the request" "and returns a 503 \"Service Unavailable\" response to the client." But: "Now, Unit doesn't detect freezes, so the hanging process stays on the app's process pool." i.e. the client is released, the stuck process is not killed.
- Memory: `limits.requests`: "maximum number of requests an app process can serve." "When the limit is reached, the process restarts;" "this mitigates possible memory leaks or other cumulative issues."
- Isolation: per-app `user`/`group`; `isolation.namespaces`, `cgroup` ("configures absolute or relative path of the app in the cgroups v2 hierarchy"), `rootfs` ("pathname of the directory to be used as the new file system root for the app").

**Reload**: configuration generations in the router; app processes restarted through the control API (not examined in detail).

**Windows**: not listed; installation covers macOS, Docker, and Linux distributions. Design uses fork, Unix socket pairs, POSIX shared memory, namespaces/cgroups.

---

## 7. PHP-FPM (non-Python reference)

URLs: https://www.php.net/manual/en/install.fpm.php , https://www.php.net/manual/en/install.fpm.configuration.php

- "FPM (FastCGI Process Manager) is a primary PHP FastCGI implementation containing some features (mostly) useful for heavy-loaded sites." Features: "advanced process management with graceful stop/start"; "pools that give ability to start workers with different uid/gid/chroot/environment, listening on different ports and using different php.ini"; "emergency restart in case of accidental opcode cache destruction"; "dynamic/ondemand/static child spawning".
- Shape: a front web server speaks FastCGI to the pool's socket: `listen`: "The address on which to accept FastCGI requests. Valid syntaxes are: 'ip.add.re.ss:port', 'port', '/path/to/unix/socket'." The master binds it, children are forked and accept on it; one request at a time per child: `pm.max_children`: "This option sets the limit on the number of simultaneous requests that will be served. Equivalent to the ApacheMaxClients directive with mpm_prefork".
- `pm`: "`static` - the number of child processes is fixed (`pm.max_children`)."; "`ondemand` - the processes spawn on demand ... idle processes are killed after `pm.process_idle_timeout`."; "`dynamic` - the number of child processes is set dynamically based on" start/min_spare/max_spare servers. `pm.process_idle_timeout` default 10s.
- Hang: `request_terminate_timeout`: "The timeout for serving a single request after which the worker process will be killed. This option should be used when the 'max_execution_time' ini option does not stop script execution for some reason." Default 0 (off). `request_slowlog_timeout`: backtrace dumped to slowlog.
- Memory: `pm.max_requests`: "The number of requests each child process should execute before respawning. This can be useful to work around memory leaks in 3rd party libraries." Default 0.
- Crash storm: `emergency_restart_threshold`: "If this number of child processes exit with SIGSEGV or SIGBUS within the time interval set by `emergency_restart_interval`, then FPM will restart."
- Windows: the manual page does not state platforms. A user-contributed note (not official text) on the page says FPM "is not built with the windows binaries" because it "is built around fork()".

---

## 8. Optional: Phusion Passenger, Pyruvate

**Passenger** - URL: https://www.phusionpassenger.com/documentation/Design%20and%20Architecture.html (the `.../library/indepth/design_architecture.html` URL returned 404)
- Three parts: web-server module, core, watchdog. "The module is loaded into Nginx/Apache." "The web server serializes the request into a slightly modified version of" SCGI; "The RequestHandler listens on a Unix domain socket file." "The web server creates a new connection to the core on every request."
- "The core also takes care of application spawning"; "And if an application process crashes, the core restarts it."
- Watchdog supervises the supervisor: "If either of them crash, they are restarted by the Watchdog." "Individual components can crash and can be restarted independently from each other."
- Preload + fork: "the smart spawn method spawns processes through an intermediate preloader process, and can utilize copy-on-write." "When a spawn command is received, the preloader forks off a child process". (A 3.x-era doc found by search said smart spawning was not supported for WSGI; not verified for current versions.)
- Windows: not mentioned on the page.

**Pyruvate** - URL: https://gitlab.com/tschorr/pyruvate . Only: "Pyruvate is a fast, multithreaded WSGI server implemented in Rust." GPL-2.0-or-later. No architecture, platform or status detail was on the fetched page; not pursued.

---

## 9. SYNTHESIS (mine, not quotation)

### 9.1 Distinct architectures seen

**A. Prefork with a shared inherited listening socket** (Gunicorn, uWSGI, Apache prefork/embedded mod_wsgi; PHP-FPM children on the FastCGI socket)
- A master binds, forks N workers, each worker calls `accept()` on the inherited fd. The master never sees request bytes.
- Crash containment: good. A dead worker loses only the request(s) it was holding; master reaps via SIGCHLD/waitpid and forks a replacement. Client of the lost request sees a reset (502 through a proxy).
- Hang containment: by a liveness heartbeat (gunicorn: temp-file mtime) or a per-request timer kept by the master in shared memory (uWSGI harakiri, FPM `request_terminate_timeout`), ending in SIGKILL of the worker. Precise only when a worker serves one request at a time; with threads/greenlets in the worker, a kill takes all in-flight requests in that worker, and a heartbeat cannot see one stuck thread (gunicorn says so for gthread).
- Memory: max-requests recycling, RSS/AS limits enforced by master or rlimit.
- Needs from OS: `fork` (for cheap spawn and for COW preload), fd inheritance across fork, signals, `waitpid`. Variant: `SO_REUSEPORT` per-worker sockets removes the need to inherit but not the need to spawn.
- Windows: no direct equivalent. Windows has no `fork`; a listening SOCKET can be shared with a child (inheritable handle or `WSADuplicateSocket`), and Granian shows that works via spawn, so the "shared listener" half is portable, but the "fork a preloaded image" half is not. Gunicorn, uWSGI, FPM do not support Windows natively.

**B. Native (Rust/C) HTTP server with Python called in-process on worker threads, optionally multiplied by processes** (Granian; Waitress is the single-process pure-Python form; Apache winnt + mod_wsgi embedded is the same shape; Pyruvate)
- Native threads own accept and HTTP parsing; the app runs on a thread pool under the GIL in the same process.
- Crash containment: none within a process. A segfault in a C extension or an OOM kills every request in that process, and in the single-process case the server. Granian multiplies processes with `multiprocessing` spawn to regain some containment, but its default on worker crash is to shut the whole server down, and on Windows it forces `workers = 1`.
- Hang containment: none. A thread stuck in Python cannot be killed safely; Waitress documents that it does not try; Granian has no application-call timeout; mod_wsgi's `interrupt-timeout` exception injection only works for pure-Python hangs and falls back to process restart.
- Memory: only by recycling whole worker processes (Granian lifetime / max-rss); nothing in single-process form.
- Needs from OS: threads only (plus process spawn for the multi-worker variant).
- Windows: works, which is why Waitress and Granian are the usual Windows answers, but exactly the property required here (a Python failure never takes the server down) is what this architecture does not provide unless the listener lives in a different process from the interpreter.

**C. Front router process + application processes over IPC** (NGINX Unit; mod_wsgi daemon mode; Passenger; web server + PHP-FPM seen as a whole; gunicorn's new "dirty arbiter" pool)
- A front process that never runs application code owns the client sockets, accepts, parses HTTP, and forwards each request to a separate app process over a local channel: Unix socket with a framing protocol (mod_wsgi daemon socket, SCGI in Passenger, FastCGI for FPM, TLV for gunicorn dirty workers) or socketpair + shared memory queues (Unit).
- Crash containment: best of the three. The front survives any app-process death, can answer the affected client with a clean 502/503/504 itself, can keep or retry queued requests, and restarts the app process. Passenger adds a watchdog over the supervisor.
- Hang containment: the front holds the timer and owns the client connection, so it can both answer the client (Unit 503, mod_wsgi 504) and kill the process. Precision again depends on concurrency per process: kill is exact with one request per process (FPM), collateral with threads (mod_wsgi restarts the whole daemon; Unit answers the client but leaves the stuck process).
- Memory: max-requests, RSS limits, rlimits, cgroups per app process.
- Needs from OS: process creation and a local byte channel. `fork` is used by all the Unix implementations for convenience and COW, but nothing in the shape requires it: `CreateProcess` plus anonymous pipes, named pipes, or loopback/AF_UNIX sockets gives the same structure on Windows. Unit's shared-memory transport and fd-passing are optimisations, not requirements.
- Windows: none of the surveyed implementations ship it on Windows (mod_wsgi daemon mode is explicitly unavailable there; Unit, Passenger, FPM are Unix-only), but the reason in each case is their reliance on fork/Unix sockets/signals, not the architecture. This is the only architecture seen that gives crash and hang containment without `fork`.

**D. Embedded interpreters / sub-interpreters inside the server process** (mod_wsgi embedded mode and application groups)
- One process hosts several interpreters for namespace separation.
- Crash / hang / memory containment: none; all interpreters share the address space. mod_wsgi documents that some C extensions do not work in sub-interpreters at all and need the main interpreter.
- Needs from OS: nothing special. Windows: works (it is all mod_wsgi offers there), and mod_wsgi's own docs tell people not to use it for production load.

**E. Supervisor-of-supervisors** (uWSGI Emperor, Passenger watchdog, systemd-style) - an orthogonal layer that restarts whole instances; it bounds blast radius between apps and recovers from master death, but does not change per-request containment.

### 9.2 Which require `fork`

- Require `fork` as designed, no direct Windows equivalent: A in full (Gunicorn, uWSGI, PHP-FPM, Apache prefork), and specifically these features wherever they appear: preload-then-fork with copy-on-write sharing (gunicorn `--preload`, uWSGI default, Passenger smart spawn), near-instant worker respawn, uWSGI/gunicorn re-exec reload that keeps the listen fd across `execve`.
- Use `fork` but do not need it in principle: C (Unit, mod_wsgi daemon, Passenger). On Windows the equivalent is spawn a fresh interpreter (hundreds of ms plus app import, no COW) and pass it a pipe or socket handle.
- Do not need `fork`: B and D. Granian deliberately uses `spawn` everywhere.

### 9.3 Observations relevant to the decision

1. Every server that actually contains a C-extension crash, a hang and memory growth does it with a process boundary plus a supervisor that can SIGKILL. No surveyed server contains those inside one process; the two in-process servers (Waitress, Granian) either say so or have no mechanism.
2. The design the owner dislikes (edge spawns Python children, framed requests over a per-child channel, one request at a time per child) is architecture C with FPM-style concurrency. It is the same family as mod_wsgi daemon mode, Passenger, Unit, FastCGI/FPM and gunicorn's dirty workers. What differs from those is the transport (per-child stdin/stdout pipes rather than one shared socket or queue) and possibly pool management.
3. The real alternatives to it, as seen in the wild:
   - (a) Hand the listening socket to Python workers and let them accept (A, or Granian-style). Removes the framing hop, but then the Rust edge is no longer in the request path: it cannot time out a request and answer the client itself, cannot apply its own HTTP/TLS handling, and on Windows there is no fork/COW, so workers are spawned interpreters anyway.
   - (b) Embed Python in the edge with PyO3 (B). Fastest, works on Windows, and fails the stated requirement: a segfault, a hang holding the GIL, or memory growth is in the edge's own process.
   - (c) Keep C but change the channel/pool: one shared channel that idle workers pull from (Unit's 1.19 pull queue; mod_wsgi's shared daemon socket; FPM's shared FastCGI socket) instead of the edge choosing a child and owning one pipe pair per child; a standard wire protocol (FastCGI, SCGI, uwsgi, or plain HTTP over loopback/AF_UNIX/named pipe) instead of a bespoke frame on stdio, which also frees stdout/stderr for logging and lets an existing Python server be the worker; optional threads per worker with the documented loss of kill precision.
4. Hang handling precision is tied to concurrency per process in every project: exact kill needs one request per process (FPM, gunicorn sync, uWSGI without threads). Projects that allow threads per worker either restart the whole process (mod_wsgi), leave the stuck worker in place (Unit), or cannot detect it (gunicorn gthread).
5. Preload + COW is the main thing Unix prefork servers get that a cross-platform design cannot have on Windows. The portable substitutes seen are: keep a warm pool of spare processes (Unit `spare`, FPM `pm.min_spare_servers`) and recycle gracefully with overlap (uWSGI chain reload, mod_wsgi graceful-timeout) so spawn cost is never on the request path.
6. Recycling knobs are near-universal and cheap to copy: max requests with jitter (gunicorn), max lifetime (uWSGI, Granian, mod_wsgi restart-interval), RSS limit (uWSGI, Granian, mod_wsgi memory-limit), crash-loop guard (gunicorn boot-error halt, Granian crash-loop exit, FPM emergency restart), queue timeout answered by the front (mod_wsgi 504, Granian backpressure).

---

## 10. Pages that could not be fetched or did not contain what was sought

- `https://docs.gunicorn.org/en/stable/{design,settings,signals,faq}.html` - 301 to `gunicorn.org/en/stable/...`, which is 404. Replaced by `gunicorn.org/design/` etc. (fetched).
- `https://raw.githubusercontent.com/benoitc/gunicorn/master/README.rst` - 404 (README quoted from the GitHub repo page instead).
- `https://www.phusionpassenger.com/library/indepth/design_architecture.html` - 404 (used `/documentation/Design%20and%20Architecture.html`).
- `https://docs.nginx.com/nginx-unit/keyfeatures/` - 404.
- `https://unit.nginx.org/configuration/` - only the first 100,000 of 121,736 characters were read.
- `https://uwsgi-docs.readthedocs.io/en/latest/Options.html` - read to character 200,000 of 257,183; the `harakiri-graceful-timeout`, `max-requests-delta`, `enable-threads` help texts were not captured, and the `threads` text only partially.
- uWSGI "Supported Platforms/Systems" page - linked from the index, not fetched; no statement on Windows/Cygwin was obtained from uWSGI's own docs.
- uWSGI harakiri escalation (graceful then SIGKILL) - seen only in a search-result summary of source comments, not on a fetched page.
- Unit router/app IPC description from the "Introducing NGINX Unit" blog came back mostly as paraphrase rather than verbatim text.
- Granian: the accept loop, blocking pool and socket code were read from source; `granian/server/mp.py`'s RSS-watcher implementation and the Rust `callbacks`/`call_http` path were not read. First attempts at raw.githubusercontent.com and unit.nginx.org failed with a domain-verification error and succeeded on retry.
- Pyruvate: only the one-line project description was available on the GitLab landing page.
- PHP-FPM Windows availability: only a user-contributed note, not official manual text.
