# Running Python request handlers from a Rust server: what the primary docs say

> Reader's notes, 2026-12-28. Written by a research subagent and kept as it wrote them. These are web pages; the plan's session
> checked none of it. Each statement inside is marked quoted or inference.
> What the plan took from these notes is in `../python-hosting.md`.

Fetched 2026-12-28 with a plain HTTP GET of each page (HTML stripped to text, then grepped). Nothing below is from memory unless tagged **[inference]**. Quotations are exact text of the fetched page; line breaks inside a quotation are collapsed to spaces.

Versions the pages document:

- docs.python.org/3/ -> **Python 3.15.3** documentation ("Last updated on Dec 29, 2026").
- pyo3.rs/ redirected to **PyO3 v0.30.1**; API docs taken from docs.rs/pyo3/0.30.1.
- doc.rust-lang.org/std -> **std 1.101.0**.
- maturin.rs/bindings.html (unversioned user guide; its example pins `pyo3 = "0.29.0"`).

Pages that could not be fetched: only `https://docs.rs/pyo3/0.30.1/pyo3/interpreter_lifecycle/index.html` (HTTP 404; the module is not public. `Python::initialize` and `with_embedded_python_interpreter` pages were fetched instead). Every other page listed here returned 200.

Things asked for that the fetched pages do NOT contain (reported as absent, not filled in from memory):

- `multiprocessing.reduction` is not described anywhere on the 3.15 `multiprocessing` page (no occurrence of "reduction", "send_handle", "DupFd").
- `std::os::windows::process::CommandExt::raw_attribute` does not exist in std 1.101.0. The trait has `spawn_with_attributes(&ProcThreadAttributeList)` (nightly, feature `windows_process_extensions_raw_attribute`) and a new stable `inherit_handles`.
- PyO3 0.30.1 guide has no page or sentence on `fork()` safety, and no standalone "sub-interpreters are unsupported" statement in the guide body; the statements that exist are in the migration guide and in the source (below).
- The Python docs never state in so many words that `sys.stdin.buffer` on Windows is free of CRLF translation; see A7.

---

## A. Python standard library (3.15.3)

### A1. `os.fork`, `os.register_at_fork`
URL: https://docs.python.org/3/library/os.html#os.fork

- Availability: "Availability: POSIX, not WASI, not Android, not iOS." (So: not Windows.)
- Threads: "Changed in version 3.12: If Python is able to detect that your process has multiple threads, os.fork() now raises a DeprecationWarning."
- Why: "Even in code that appears to work, it has never been safe to mix threading with os.fork() on POSIX platforms. The CPython runtime itself has always made API calls that are not safe for use in the child process when threads existed in the parent (such as malloc and free)."
- Sub-interpreters: "Changed in version 3.8: Calling fork() in a subinterpreter is no longer supported (RuntimeError is raised)."
- `os.register_at_fork(*, before=None, after_in_parent=None, after_in_child=None)`: "Register callables to be executed when a new child process is forked using os.fork() or similar process cloning APIs." "Availability: Unix, not WASI, not Android, not iOS." "Added in version 3.7."
- Relevant to a Rust host: "Note that fork() calls made by third-party C code may not call those functions, unless it explicitly calls PyOS_BeforeFork(), PyOS_AfterFork_Parent() and PyOS_AfterFork_Child()."
- **[inference]** A Rust server with a tokio/thread-pool runtime is a multi-threaded process; forking it (from Rust or via `os.fork`) after threads exist is exactly the case the docs call never safe. A fork made by Rust code (`libc::fork`) is "third-party C code" in the sense above and skips Python's at-fork hooks unless it calls the `PyOS_*Fork*` functions.

### A2. `multiprocessing` start methods
URL: https://docs.python.org/3/library/multiprocessing.html#contexts-and-start-methods

- spawn: "The parent process starts a fresh Python interpreter process. The child process will only inherit those resources necessary to run the process object’s run() method. In particular, unnecessary file descriptors and handles from the parent process will not be inherited." "Available on POSIX and Windows platforms. The default on Windows and macOS."
- fork: "The child process, when it begins, is effectively identical to the parent process. All resources of the parent are inherited by the child process. Note that safely forking a multithreaded process is problematic." "Available on POSIX systems." "Changed in version 3.14: This is no longer the default start method on any platform."
- forkserver: "a server process is spawned. From then on, whenever a new process is needed, the parent process connects to the server and requests that it fork a new process. The fork server process is single threaded unless system libraries or preloaded imports spawn threads as a side-effect so it is generally safe for it to use os.fork(). No unnecessary resources are inherited." "Available on POSIX platforms which support passing file descriptors over Unix pipes such as Linux." "Changed in version 3.14: This became the default start method on POSIX platforms."
- Version of the default change: "Changed in version 3.14: On POSIX platforms the default start method was changed from fork to forkserver to retain the performance but avoid common multithreaded process incompatibilities. See gh-84559."
- New in the 3.15 line: "Changed in version 3.15.1: spawn is now the default start method when there is no writable temporary directory, for example on a read-only file system."
- `set_forkserver_preload(module_names, *, on_error='ignore')`: "Set a list of module names for the forkserver main process to attempt to import so that their already imported state is inherited by forked processes. This can be used as a performance enhancement to avoid repeated work in every process." "Changed in version 3.15: Added the on_error parameter."
- `Pool(..., maxtasksperchild)`: "maxtasksperchild is the number of tasks a worker process can complete before it will exit and be replaced with a fresh worker process, to enable unused resources to be freed." The page names the precedent: "A frequent pattern found in other systems (such as Apache, mod_wsgi, etc) to free resources held by workers".
- `Process.terminate()`: "On POSIX this is done using the SIGTERM signal; on Windows TerminateProcess() is used. Note that exit handlers and finally clauses, etc., will not be executed." Warning: "if the process has acquired a lock or semaphore etc. then terminating it is liable to cause other processes to deadlock." `Process.kill()`: "Same as terminate() but using the SIGKILL signal on POSIX." (Added 3.7.)
- Frozen binaries: "The 'spawn' and 'forkserver' start methods generally cannot be used with “frozen” executables ... on POSIX systems. The 'fork' start method may work if code does not use threads."
- Guideline: "Better to inherit than pickle/unpickle".
- `concurrent.futures.ProcessPoolExecutor` (https://docs.python.org/3/library/concurrent.futures.html): `max_tasks_per_child` "This feature is incompatible with the “fork” start method."; "Changed in version 3.3: When one of the worker processes terminates abruptly, a BrokenProcessPool error is now raised."; `terminate_workers()` / `kill_workers()` "Added in version 3.14."
- **[inference]** forkserver is the only stdlib mechanism that gives a cheap fresh process per task with warm imports, and it does not exist on Windows; on Windows every stdlib process start is a full `spawn`.

### A3. Passing sockets between processes
URLs: https://docs.python.org/3/library/socket.html , https://docs.python.org/3/library/os.html#inheritance-of-file-descriptors , https://docs.python.org/3/library/subprocess.html

- `socket.share(process_id)`: "Duplicate a socket and prepare it for sharing with a target process. The target process must be provided with process_id. The resulting bytes object can then be passed to the target process using some form of interprocess communication and the socket can be recreated there using fromshare()." "Availability: Windows." "Added in version 3.3."
- `socket.fromshare(data)`: "Instantiate a socket from data obtained from the socket.share() method." "Availability: Windows."
- `socket.send_fds(sock, buffers, fds[, flags[, address]])`: "Send the list of file descriptors fds over an AF_UNIX socket sock." "Availability: Unix, not WASI. Unix platforms supporting sendmsg() and SCM_RIGHTS mechanism." "Added in version 3.9." `recv_fds` likewise.
- `socket.set_inheritable(inheritable)`: "Set the inheritable flag of the socket’s file descriptor or socket’s handle." New sockets: "The newly created socket is non-inheritable."
- Inheritance rules (os.html): "Since Python 3.4, file descriptors created by Python are non-inheritable by default. On UNIX, non-inheritable file descriptors are closed in child processes at the execution of a new program, other file descriptors are inherited. Note that non-inheritable file descriptors are still inherited by child processes on os.fork()." Windows: "On Windows, non-inheritable handles and file descriptors are closed in child processes, except for standard streams (file descriptors 0, 1 and 2: stdin, stdout and stderr), which are always inherited." And: "Using the subprocess module, all file descriptors except standard streams are closed, and inheritable handles are only inherited if the close_fds parameter is False."
- `os.set_handle_inheritable(handle, inheritable, /)`: "Availability: Windows."
- `subprocess` `close_fds`: POSIX "If close_fds is true, all file descriptors except 0, 1 and 2 will be closed before the child process is executed." Windows "if close_fds is true then no handles will be inherited by the child process unless explicitly passed in the handle_list element of STARTUPINFO.lpAttributeList, or by standard handle redirection."
- `pass_fds`: "pass_fds is an optional sequence of file descriptors to keep open between the parent and child. Providing any pass_fds forces close_fds to be True. (POSIX only)"
- Windows `handle_list`: "The handles must be temporarily made inheritable by os.set_handle_inheritable() when passed to the Popen constructor, else OSError will be raised with Windows error ERROR_INVALID_PARAMETER (87)." Warning: "In a multithreaded process, use caution to avoid leaking handles that are marked inheritable when combining this feature with concurrent calls to other process creation functions that inherit all handles such as os.system()."
- `preexec_fn`: "The preexec_fn parameter is NOT SAFE to use in the presence of threads in your application."
- `multiprocessing.reduction`: not documented on the 3.15 page (see top).
- **[inference]** There is no one portable call: Unix has two documented routes (inherit across exec via `pass_fds`/inheritable flag, or `SCM_RIGHTS` via `send_fds`); Windows has two different ones (`share()`/`fromshare()` addressed to a pid, or an inheritable handle in `handle_list`). A design that never hands a socket to Python at all (Rust owns the socket, bytes go over pipes) avoids all four.

### A4. `concurrent.interpreters`, `InterpreterPoolExecutor`
URLs: https://docs.python.org/3/library/concurrent.interpreters.html , https://docs.python.org/3/library/concurrent.futures.html#interpreterpoolexecutor

- Both "Added in version 3.14."
- What is isolated: "Each interpreter is effectively isolated from the others (with a limited number of carefully managed process-global exceptions to the rule)." and "each module imported in an interpreter is a completely separate object from the same module in a different interpreter, including sys, builtins, and even __main__."
- Limit of the isolation: "Interpreters in the same process can technically never be strictly isolated from one another since there are few restrictions on memory access within the same process. The Python runtime makes a best effort at isolation but extension modules may easily violate that. Therefore, do not use multiple interpreters in security-sensitive situations".
- Parallelism: "interpreters are sufficiently isolated that they do not share the GIL, which means combining threads with multiple interpreters enables full multi-core parallelism. (This has been the case since Python 3.12.)"
- Data crossing: "By default, most objects are copied with pickle when they are passed to another interpreter." Shared mutable types: `memoryview` and `Queue` only. `create_queue()` gives a cross-interpreter queue.
- Ecosystem: key detail list includes "not all PyPI packages support use in multiple interpreters yet".
- Stopping from outside: the documented `Interpreter` API is `id`, `whence`, `is_running()`, `close()` ("Finalize and destroy the interpreter."), `prepare_main`, `exec`, `call`, `call_in_thread`. There is no kill/interrupt/terminate method on the page. **[inference]** so a running interpreter cannot be stopped from outside by any documented API; it runs in an ordinary thread and threads cannot be stopped (A6).
- `InterpreterPoolExecutor`: "It is a ThreadPoolExecutor subclass, which means each worker is running in its own thread." No `max_tasks_per_child`, `terminate_workers` or `kill_workers` appear for it (those are ProcessPoolExecutor-only on the page).
- C level (https://docs.python.org/3/c-api/subinterpreters.html): `check_multi_interp_extensions` "Otherwise only multi-phase init extension modules (see PEP 489) may be imported."

### A5. Free-threaded builds
URLs: https://docs.python.org/3/howto/free-threading-python.html , https://docs.python.org/3/howto/free-threading-extensions.html , https://docs.python.org/3/c-api/stable.html , https://docs.python.org/3/whatsnew/3.14.html

- Existence: "Starting with the 3.13 release, CPython has support for a build of Python called free threading where the global interpreter lock (GIL) is disabled."
- Status (whatsnew 3.14, PEP 779): "The free-threaded build of Python is now supported and no longer experimental. This is the start of phase II where free-threaded Python is officially supported but still optional."
- Extensions: "Some third-party packages, in particular ones with an extension module, may not be ready for use in a free-threaded build, and will re-enable the GIL." and "The GIL may also automatically be enabled when importing a C-API extension module that is not explicitly marked as supporting free threading. A warning will be printed in this case."
- Detect: "To check if the current interpreter supports free-threading, python -VV and sys.version contain “free-threading build”." "The new sys._is_gil_enabled() function can be used to check whether the GIL is actually disabled in the running process." "The sysconfig.get_config_var("Py_GIL_DISABLED") configuration variable ... This is the recommended mechanism for decisions related to the build configuration."
- Marking an extension: multi-phase modules "should add a Py_mod_gil slot in the module definition" (`{Py_mod_gil, Py_MOD_GIL_NOT_USED}`).
- Limited API: c-api/stable.html says "There are two Stable ABIs: abi3, introduced in Python 3.2, is compatible with non-free-threaded builds of CPython. abi3t, introduced in Python 3.15, is compatible with free-threaded builds of CPython. It has stricter API limitations than abi3." and "Added in version 3.15: abi3t was added in PEP 803". Loading rule: "Free-threaded interpreters only recognize the abi3t tag, while non-free-threaded ones will prefer abi3 but fall back to abi3t."
- Doc inconsistency worth knowing: the 3.15.3 extensions howto still carries the older sentence "The free-threaded build does not currently support the Limited C API or the stable ABI." on the same site that documents abi3t. **[inference]** the howto paragraph is stale; stable.html plus the linked "Migrating to Stable ABI for free threading (abi3t)" howto (https://docs.python.org/3/howto/abi3t-migration.html, fetched) are the current statement.
- Cost: "average overhead ranges from about 1% on macOS aarch64 to 8% on x86-64 Linux" (single-threaded).
- Embedding and the stable ABI: "Stable ABI works the same way for all uses of the API – for example, embedding Python. When embedding Python on Linux, see Linking for one or several Python versions on Linux for how to link the application and for limitations."

### A6. Timeouts and limits
- Killing a thread (https://docs.python.org/3/library/threading.html): "currently, there are no priorities, no thread groups, and threads cannot be destroyed, stopped, suspended, resumed, or interrupted."
- `signal.alarm` (https://docs.python.org/3/library/signal.html): "Availability: Unix." `signal.setitimer`: "Availability: Unix." Windows: "On Windows, signal() can only be called with SIGABRT, SIGFPE, SIGILL, SIGINT, SIGSEGV, SIGTERM, or SIGBREAK."
- Signals reach only one thread: "Python signal handlers are always executed in the main Python thread of the main interpreter, even if the signal was received in another thread." and "only the main thread of the main interpreter is allowed to set a new signal handler."
- Signals do not interrupt C code: "A long-running calculation implemented purely in C (such as regular expression matching on a large body of text) may run uninterrupted for an arbitrary amount of time, regardless of any signals received."
- `resource` (https://docs.python.org/3/library/resource.html): module "Availability: Unix, not WASI." `resource.setrlimit(resource, limits)` "Sets new limits of consumption of resource." (So no rlimits on Windows from the stdlib.)
- `faulthandler` (https://docs.python.org/3/library/faulthandler.html): "functions to dump Python tracebacks explicitly, on a fault, after a timeout, or on a user signal." "The fault handler is compatible with system fault handlers like Apport or the Windows fault handler." "The module is implemented in C, so tracebacks can be dumped on a crash or when Python is deadlocked." `dump_traceback_later(timeout, ..., exit=False)`: "If exit is True, call _exit() with status=1 after dumping the tracebacks." `faulthandler.register`: "Not available on Windows."
- **[inference]** The only timeout that works on both OSes, against both pure-Python loops and stuck C code, is killing the process from outside. `faulthandler.dump_traceback_later(exit=True)` is a documented in-process watchdog that works on Windows too, but it exits the whole process, so it is only useful when one process serves one request (or is expendable). Memory caps have no stdlib route on Windows (**[inference]**: a Job Object would be the OS mechanism; not in any fetched page).

### A7. Binary stdin/stdout on Windows
- `sys.stdin/stdout/stderr` (https://docs.python.org/3/library/sys.html#sys.stdin): "To write or read binary data from/to the standard streams, use the underlying binary buffer object. For example, to write bytes to stdout, use sys.stdout.buffer.write(b'abc')."
- Buffering: "When interactive, the stdout stream is line-buffered. Otherwise, it is block-buffered like regular text files." So a piped `stdout.buffer` needs an explicit `flush()` per message, or `-u`.
- `-u` (https://docs.python.org/3/using/cmdline.html#cmdoption-u): "Force the stdout and stderr streams to be unbuffered. This option has no effect on the stdin stream." `PYTHONUNBUFFERED`: "If this is set to a non-empty string it is equivalent to specifying the -u option."
- Binary layer (https://docs.python.org/3/library/io.html#binary-i-o): "Binary I/O (also called buffered I/O) expects bytes-like objects and produces bytes objects. No encoding, decoding, or newline translation is performed."
- `msvcrt.setmode(fd, flags)` (https://docs.python.org/3/library/msvcrt.html): "Set the line-end translation mode for the file descriptor fd. To set it to text mode, flags should be os.O_TEXT; for binary, it should be os.O_BINARY."
- Windows encoding of piped text streams: "Non-character devices such as disk files and pipes use the system locale encoding (i.e. the ANSI codepage)." (Another reason to stay on `.buffer`.)
- **[inference]** The io sentence covers `sys.stdin.buffer`/`sys.stdout.buffer` (they are binary I/O objects), so newline translation should not occur there; but the docs do not say what CRT mode fd 0/1 are in on Windows. If a design wants belt and braces, `msvcrt.setmode(fd, os.O_BINARY)` is the documented knob, or open fresh `os.fdopen(fd, 'rb', buffering=0)`. Worth a ten-line test on Windows rather than trust.

---

## B. PyO3 (guide v0.30.1, API docs 0.30.1)

### B1. Sub-interpreters: not supported
- Source, v0.30.1 (https://raw.githubusercontent.com/PyO3/pyo3/v0.30.1/src/impl_/pymodule.rs): the module init returns `PyImportError` with the message "PyO3 modules do not yet support subinterpreters, see https://github.com/PyO3/pyo3/issues/576", guarded by the comment "we currently have no way to guarantee that static data is not reused across interpreters."
- Migration guide (https://pyo3.rs/v0.30.1/migration.html), 0.16 -> 0.17: "To make PyO3 modules sound in the presence of Python sub-interpreters, for now it has been necessary to explicitly disable the ability to initialize a #[pymodule] more than once in the same process. Attempting to do this will now raise an ImportError."
- Same page, 0.27 -> 0.28: "Starting in PyO3 0.28, the #[pymodule] macro machinery has been reworked to use multi-phase initialization. The possibility of creating and consuming per-module state (and supporting subinterpreters) is left for a future PyO3 version."
- Tracking issue https://github.com/PyO3/pyo3/issues/576 "Support sub-interpreters" is still Open (opened 2019-08-14); a maintainer comment there: "The complexity with sub-interpreters is that no Python objects should ever be shared between them. The pyO3 API isn't set up to prevent this at the moment".
- **Consequence [inference]**: since the Rust side reaches Python through a PyO3 extension module, that module can be imported in exactly one interpreter per process. `concurrent.interpreters` / `InterpreterPoolExecutor` workers cannot import it. Sub-interpreters are ruled out by the project's own premise, independently of their isolation limits.

### B2. `fork`
- The only mention in the fetched guide (https://pyo3.rs/v0.30.1/free-threading.html): the free-threaded build triggers a global synchronization event "During a call to os.fork(), to ensure a process-wide consistent state." with the advice to `Python::detach` around long-running or re-attaching work, otherwise "you would see a deadlock while a thread tries to attach after the runtime triggers a global synchronization event".
- No other guidance on forking a process that has initialised Python or holds PyO3 state was found in: building-and-distribution, features, faq, parallelism, python-from-rust, calling-existing-code, advanced, performance, thread-safety, module, getting-started, migration. **[inference]** PyO3 is silent, so the CPython rules in A1 govern: do not fork once other threads exist; a Rust-initiated fork bypasses Python's at-fork hooks.

### B3. Free-threaded builds
- https://pyo3.rs/v0.30.1/free-threading.html: "Since PyO3 0.28, PyO3 defaults to assuming Python modules created with it are thread-safe." Opt out with `#[pymodule(gil_used = true)]`; then "the Python interpreter will re-enable the GIL at runtime while importing your module and print a RuntimeWarning". History: "for PyO3 versions 0.23 through 0.27, the default was gil_used = true".
- https://pyo3.rs/v0.30.1/python-from-rust.html: free-threaded Python "first available in 3.13, fully supported in 3.14".
- abi3t (https://pyo3.rs/v0.30.1/features.html): "There are two “flavors” of stable ABI: abi3, supported on Python 3.2 and newer but not the free-threaded builds and abi3t, supported on Python 3.15 and newer for both the GIL-enabled and free-threaded builds of Python."
- https://pyo3.rs/v0.30.1/building-and-distribution.html: "The free-threaded build of CPython cannot load abi3 wheels but both builds can load abi3t wheels." "Enabling both the "abi3" and "abi3t" features will produce an abi3 extension if targeting Python 3.14 or older and an abi3t extension if targeting 3.15 or newer." "maturin >= 0.9.0 and setuptools-rust >= 0.11.4 support abi3 wheels and maturin >= 1.14 supports abi3t wheels." Features: `abi3-py39` .. `abi3-py315`, `abi3t-py315`.
- Doc inconsistency: the same version's free-threading page still says "there is not yet an equivalent to the limited API for the free-threaded ABI ... PyO3 will print a warning and ignore that setting when building extension modules using the free-threaded interpreter." **[inference]** that paragraph predates abi3t and applies to free-threaded 3.13/3.14 only, where a version-specific `cp314t` wheel is needed (the build page says so: "a cp314t version-specific wheel using a free-threaded Python 3.14 interpreter").
- maturin (https://www.maturin.rs/bindings.html): "Do not rely on a single build with both abi3 and abi3t Cargo features to" produce both wheels; it says to "run separate wheel builds".
- **[inference]** An abi3-only wheel (the stated setup) is not loadable by a free-threaded interpreter at all. Free-threading in one process would need an extra abi3t (3.15+) or cp314t build, plus every handler dependency being free-thread-ready.

### B4. Calling Python from Rust threads
- https://docs.rs/pyo3/0.30.1/pyo3/marker/struct.Python.html `Python::attach`: "Acquires the global interpreter lock, allowing access to the Python interpreter." "If the current thread does not yet have a Python “thread state” associated with it, a new one will be automatically created before F is executed and destroyed after F completes." Panics "If the auto-initialize feature is not enabled and the Python interpreter is not initialized."
- `Python::try_attach`: "will return without attaching to the Python interpreter if the interpreter is in a state where it cannot be attached to".
- `Python::detach`: "Temporarily releases the GIL, thus allowing other Python threads to run. The GIL will be reacquired when F’s scope ends."
- `Python::initialize`: initializes "with signal handling disabled (Python will not raise the KeyboardInterrupt exception). Python signal handling depends on the notion of a ‘main thread’, which must be the thread that initializes the Python interpreter."
- Guide (https://pyo3.rs/v0.30.1/parallelism.html): "It is also possible to spawn threads in Rust that acquire the GIL and operate on Python objects. However, care must be taken to avoid writing code that deadlocks with the GIL in these cases."
- **[inference]** Many Rust threads calling one in-process interpreter is supported but serialises on the GIL (GIL build) and gives no containment: a segfault, `os._exit`, runaway memory or a stuck C call in any handler takes the whole server.

### B5. Embedding Python in a Rust binary
- `auto-initialize` (https://pyo3.rs/v0.30.1/features.html): "This feature changes Python::attach to automatically initialize a Python interpreter (by calling Python::initialize) if needed."
- Linking (https://pyo3.rs/v0.30.1/building-and-distribution.html): "By default PyO3 links to libpython." "Python extension modules on Unix must not link to libpython for manylinux compliance." "PyO3 uses an environment variable PYO3_BUILD_EXTENSION_MODULE to disable linking to libpython." The old `extension-module` feature is "Deprecated, users should remove this feature and upgrade to maturin >= 1.9.4".
- Dynamic embedding: "This is done by linking your program against a Python shared library (such as libpython.3.9.so on UNIX, or python39.dll on Windows)." Static: "PyO3 does not yet have first-class support for this embedding mode." and "The auto-initialize feature is deliberately disabled when embedding the interpreter statically".
- Own modules when embedding: "any #[pymodule] created modules won’t be accessible to import unless added to a table called PyImport_Inittab before the embedded interpreter is initialized." (`append_to_inittab!`)
- abi3 and embedding: the PyO3 guide presents abi3/abi3t only for extension modules/wheels and says nothing about embedding; CPython's page says the stable ABI "works the same way for all uses of the API – for example, embedding Python" with Linux linking limitations (A5). **[inference]** an embedding binary still links one concrete libpython at build time, so abi3 does not buy "one binary, any Python" the way it buys "one wheel, any Python"; the extension-module route (Python process imports the abi3 module) keeps that property, embedding does not.

---

## C. Rust standard library (std 1.101.0)

### C1. `std::process::Command`, pipes
- https://doc.rust-lang.org/std/process/struct.Command.html: defaults "Inherit stdin/stdout/stderr for spawn or status, but create pipes for output". `Stdio::piped()` since 1.0.0 on both OSes (https://doc.rust-lang.org/std/process/struct.Stdio.html). `Child` exposes `pub stdin: Option<ChildStdin>`, `pub stdout: Option<ChildStdout>`.
- `Stdio` conversions (all safe): `From<File>`, `From<OwnedFd>` ("Available on Unix only. Takes ownership of a file descriptor and returns a Stdio that can attach a stream to it."), `From<OwnedHandle>` ("Available on Windows only."), `From<PipeReader>`/`From<PipeWriter>` (1.87.0), `From<ChildStdout>` etc.

### C2. Unix `CommandExt`
https://doc.rust-lang.org/std/os/unix/process/trait.CommandExt.html
- `fn uid(&mut self, id: u32)`: "Sets the child process’s user ID. This translates to a setuid call in the child process. Failure in the setuid call will cause the spawn to fail." Also "This will also trigger a call to setgroups(0, NULL) in the child process if no groups have been specified." `gid` "has the same semantics". Both safe, stable since 1.0.0. `groups` is nightly-only. Also safe: `process_group` (1.64.0), `arg0`, `exec`; `chroot`, `setsid` are listed in the trait.
- `unsafe fn pre_exec` (1.34.0): "This closure will be run in the context of the child process after a fork." "This is often a very constrained environment where normal operations like malloc, accessing environment variables through std::env or acquiring a mutex are not guaranteed to work (due to other threads perhaps still running when the fork was run)."
- CLOEXEC: `exec` docs note "all file descriptors with the CLOEXEC option (set by default on all file descriptors opened by the standard library) are closed."

### C3. Windows `CommandExt`
https://doc.rust-lang.org/std/os/windows/process/trait.CommandExt.html
- `creation_flags(&mut self, flags: u32)` (1.16.0): "Sets the process creation flags to be passed to CreateProcess. These will always be ORed with CREATE_UNICODE_ENVIRONMENT."
- `inherit_handles(&mut self, inherit_handles: bool)` (stable **1.101.0**): "If this flag is set to true, each inheritable handle in the calling process is inherited by the new process. If the flag is false, the handles are not inherited. The default value for this flag is true."
- `spawn_with_attributes(&ProcThreadAttributeList)`: "This is a nightly-only experimental API. (windows_process_extensions_raw_attribute #114854)"; "Attributes offer extended configurability for process creation, but their usage can be intricate and potentially unsafe." There is no `raw_attribute` method in this version.
- `raw_arg` (1.62.0), `show_window` (1.100.0) stable; `async_pipes`, `desktop`, `force_quotes`, `startupinfo_*` nightly.

### C4. Can std pass an extra fd / socket to a child without `unsafe`?
- No API on any fetched page adds an fd beyond 0/1/2 to a child, and none marks an existing fd/handle inheritable. On Unix the documented way to do arbitrary child setup is `pre_exec`, which is `unsafe`.
- Safe route that does exist on Unix **[inference from the listed impls]**: `impl From<TcpListener> for OwnedFd` (1.63.0, https://doc.rust-lang.org/std/net/struct.TcpListener.html) plus `impl From<OwnedFd> for Stdio` means a listening socket can be given to a child as its fd 0 (inetd/systemd-style) with no unsafe. One socket per stdio slot only.
- Windows: `From<OwnedHandle> for Stdio` exists, but https://doc.rust-lang.org/std/os/windows/io/struct.OwnedSocket.html lists no conversion from `OwnedSocket` to `OwnedHandle` or `Stdio` (its `From` impls are only to/from `TcpStream`, `TcpListener`, `UdpSocket`). **[inference]** so handing a socket to a child on Windows from std needs `unsafe` (raw handle cast and `SetHandleInformation`) or a third-party crate, and the child then needs the handle value by some side channel. `inherit_handles(true)` (the default) only inherits handles already marked inheritable; std's docs do not say whether sockets it creates are inheritable.
- **[inference]** stdin/stdout pipes are the one child channel that is safe, stable and identical on both OSes in std.

### C5. `Child::kill`
https://doc.rust-lang.org/std/process/struct.Child.html
- "Forces the child process to exit. If the child has already exited, Ok(()) is returned." "This is equivalent to sending a SIGKILL on Unix platforms." (The page does not name the Windows call. **[inference]** TerminateProcess.)
- "There is no implementation of Drop for child processes, so if you do not ensure the Child has exited then it will continue to run". "The standard library does not automatically wait on child processes (not even if the Child is dropped)".
- **[inference]** kill reaches only the direct child, not grandchildren (Python's own docs say the same of `terminate()`: "descendant processes of the process will not be terminated"). Process groups (`process_group(0)`, Unix) or a Job Object (Windows, not in std) are needed if handlers may spawn.

---

## Summary table

Legend: **Q** = follows directly from a quotation above; **I** = inference.

| Mechanism | Linux | Windows | Needs `unsafe` or a third-party crate from Rust? | Contains crash / hang / memory |
|---|---|---|---|---|
| Prefork: parent forks N Python workers that inherit the listening socket | Works; fds survive fork (Q: "non-inheritable file descriptors are still inherited by child processes on os.fork()"). Must fork before any thread exists (Q: A1 "never been safe"). | Not available (Q: `os.fork` "Availability: POSIX"; `fork` start method "Available on POSIX systems"). | If Rust forks: yes, `libc::fork` is unsafe and third-party (I; std has no fork). If Python forks: no Rust unsafe, but then Python owns the accept loop, not Rust (I). | Crash: yes, one worker (I). Hang: yes via kill (Q: `Process.kill`/SIGKILL). Memory: per-process `setrlimit` (Q: Unix only) plus recycle. A worker serving several requests loses all of them (I). |
| Spawn children that inherit the listening socket | Works: `pass_fds` (Q, POSIX only) from Python; from Rust std only as the child's stdin via `OwnedFd -> Stdio` (I), otherwise `pre_exec` (Q: unsafe). | Possible but different: `socket.share(pid)`/`fromshare` (Q: Windows only) or inheritable handle + `handle_list` (Q). Multithreaded handle-leak warning (Q). | Linux: no, if stdin slot suffices (I); yes for any other fd (Q: `pre_exec` unsafe). Windows: yes (I: no `OwnedSocket -> Stdio/OwnedHandle` in std; `spawn_with_attributes` nightly, Q). | Same as prefork: process boundary contains crash; kill for hang (Q: `Child::kill`); memory cap Linux only via rlimit (Q), Windows none in stdlib (Q: `resource` Unix only). Python does the HTTP accept, so Rust loses per-request control (I). |
| Spawn children, talk over stdin/stdout pipes (Rust keeps the socket) | Works (Q: `Stdio::piped()`, 1.0.0). | Works, same code (Q). Use `.buffer`, flush or `-u` (Q); CRLF-freedom of fd 0/1 is I, verify. | No (Q: all std, stable, safe). `uid`/`gid`/`process_group` safe on Unix (Q). Windows Job Object for memory/grandchildren would need a crate (I). | Crash: yes, child dies, Rust sees EOF/exit status (I). Hang: yes, `Child::kill` on both OSes (Q). Memory: Linux needs rlimit set by the child itself via `resource.setrlimit` (Q exists; I that this avoids `pre_exec`); Windows no stdlib limit (Q), recycle after N requests (I). One request per child at a time gives exact per-request containment (I). |
| Forkserver forking a fresh Python per request | Works; stdlib default on POSIX since 3.14 (Q). Warm imports via `set_forkserver_preload` (Q). Server "generally safe" to fork because single-threaded (Q). | Not available (Q: "Available on POSIX platforms which support passing file descriptors over Unix pipes"). Windows falls back to full spawn per request (Q: spawn "rather slow"). | Driven from Python: no Rust unsafe (I). Rust would talk to one Python supervisor over pipes (I). A Rust-native zygote would need `libc::fork` (I: unsafe + crate). | Strongest on Linux: fresh address space per request, so crash, hang (kill) and leaks are all bounded to one request (I from Q). Not portable, so a second mechanism is still required for Windows (Q). |
| Sub-interpreters in one process | Python side works since 3.14, own GIL each (Q). **Blocked: a PyO3 module cannot be imported in a second interpreter (Q: ImportError "PyO3 modules do not yet support subinterpreters").** | Same (Q). | No unsafe needed, but not usable with a PyO3 module at all (Q). | Crash: no, same process (Q: "can technically never be strictly isolated"). Hang: no, no stop API and threads cannot be stopped (Q A6; I for "no stop API" from the documented method list). Memory: no per-interpreter limit documented (I). |
| Free-threaded threads in one process | Supported since 3.14 (Q). abi3 wheel not loadable; needs abi3t (3.15+, maturin >= 1.14) or cp314t build (Q). | Same; plus `python3t.dll` PATH note in PyO3 FAQ (Q). | No unsafe (Q: `Python::attach`/`detach` are safe). | None of the three: threads share one process (I); "threads cannot be destroyed, stopped, suspended, resumed, or interrupted" (Q); GIL silently re-enabled by any unready extension (Q). Gives parallelism, not containment. |

## Reading of the table (inference, for the design discussion)

1. Only a process boundary contains a crash, a hang and a memory blow-up at once, on both OSes. Both in-process options fail all three, and sub-interpreters are additionally excluded by PyO3 itself.
2. The only process mechanism that is identical on Linux and Windows and needs no `unsafe` and no extra crate in Rust is "spawn `python` children, pipes on stdin/stdout, Rust keeps the listening socket". Every socket-handing variant forks into two OS-specific implementations, and the Windows one needs unsafe or a crate.
3. fork/forkserver is a Linux-only optimisation for start-up cost. If per-request fresh processes are wanted, it can sit behind the same pipe protocol on Linux (Rust spawns one Python supervisor that uses forkserver with preload), while Windows uses a pool of pre-spawned, recycled children. The docs' own precedent for recycling is `maxtasksperchild` / `max_tasks_per_child`.
4. Never fork from the Rust server process once its runtime threads exist; CPython calls that unsafe and a Rust-side fork skips Python's at-fork hooks.
5. Open items that need a test, not a doc: CRLF behaviour of `sys.stdin.buffer` on a Windows pipe; whether the PyO3 extension is even needed inside the child once the protocol is pipes (if the child is plain `python`, the abi3 module is just an import there); Windows memory cap (Job Object) if recycling is not enough.

Raw text of every fetched page is in `D:\temp\claude\s\976786166811\scratchpad\pages\` (one `.txt` per page, first line is the final URL).
