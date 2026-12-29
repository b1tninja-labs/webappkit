# Notes: Python interpreters, free threading and processes as isolation for a Rust web server

> Reader's notes, 2026-12-28. Written by a research subagent and kept as it wrote them. The plan's session checked one claim
> against the source (what interpreters share, PEP 684 section 2.3 and PEP 734 section 2.5) and it held; the rest is unchecked.
> What the plan took from these notes is in `../python-hosting.md`.

Source: `primarysource` PEP collection only (python/peps `main`, commit `155e5bee7d98`, dated 2026-11-12, 761 documents). Refs are `pep:<n>§<section>` as that tool numbers them. Section numbers below are the tool's outline numbers, not numbers printed in the PEPs. Nothing here comes from the CPython documentation, the C-API reference, or any source code: those were not read.

## Status of each PEP (from each PEP's header, §0)

| PEP | Title | Status | Python-Version |
|---|---|---|---|
| 684 | A Per-Interpreter GIL | Final | 3.12 |
| 734 | Multiple Interpreters in the Stdlib | Final (Replaces 554) | 3.14 |
| 554 | Multiple Interpreters in the Stdlib | Superseded (by 734) | 3.13 in header; never shipped under that PEP |
| 703 | Making the Global Interpreter Lock Optional in CPython | Final | 3.13 |
| 779 | Criteria for supported status for free-threaded Python | Final | 3.14 |
| 803 | "abi3t": Stable ABI for Free-Threaded Builds | Final | 3.15 |
| 3333 | Python Web Server Gateway Interface v1.0.1 | Final, Informational | none |

PEP 734 §0 note: "This PEP was accepted with the provision that the name change to :mod:`concurrent.interpreters`." The examples in the PEP still write `import interpreters`.

## 1. PEP 684 (per-interpreter GIL)

### Isolated
- pep:684§2.3: "Each interpreter has its own copy of all modules, classes, functions, and variables."
- pep:684§5.1 moves to `PyInterpreterState`: "all global objects that are not safely shareable (fully immutable)", "the GIL", "most mutable data that's currently protected by the GIL". Also: "a portion of the full global state has already been moved to the interpreter, including GC, warnings, and atexit hooks."
- pep:684§5.1.1, the decision on allocators: "keep the allocators in the global runtime state", "require that they be thread-safe", "move the state of the default object allocator (AKA "small block" allocator) to ``PyInterpreterState``".

### Still shared process-wide
- pep:684§2.3: "some process-global resources (e.g. memory, file descriptors, environment variables) are shared.  There are no plans to change this."
- pep:684§2.3: "some isolation is faulty due to bugs or implementations that did not take multiple interpreters into account.  This includes CPython's runtime and the stdlib, as well as extension modules that rely on global variables."
- pep:684§5.1 lists state that stays global: immutable data, "mutable data that's protected by some global lock (other than the GIL)", "global state in atomic variables", and state modified only in the main thread.
- pep:684§5.2: the main interpreter "has a number of unique responsibilities (e.g. handling signals)".
- pep:684§9 (open issue, unanswered in the PEP): "Would the faulthandler module be limited to the main interpreter (like the signal module) or would we leak that global state between interpreters".

### Crash, out-of-memory, C extension fault
**The PEP says nothing about containing these.** A search of PEP 684 for "crash" returns one hit, and it is about the opposite direction:
- pep:684§6.1.1: "some extensions already break when used in multiple interpreters, due to keeping module state in global variables (or due to the `internal state of linked libraries`_).  They may crash or, worse, experience inconsistent behavior."
- pep:684§6.4, whole section: "There is no known impact to security with this proposal."
No text about fault isolation, per-interpreter memory limits, or recovering from a segfault. A search of the whole collection for per-interpreter resource/memory limits found nothing.

### Requirements on extension modules
- pep:684§5.3: "If an extension implements multi-phase init (see :pep:`489`) it is considered compatible with multiple interpreters.  All other extensions are considered incompatible."
- pep:684§5.3: with strict checking on, importing an incompatible extension makes the import system "raise ``ImportError``"; "Such imports will never fail in the main interpreter (or in interpreters created through ``Py_NewInterpreter()``)".
- pep:684§5.3.2: "The one caveat is where a module links against a library with internal global state that isn't thread-safe. ... With a shared GIL, that state is protected.  Without one, such modules must wrap any use of that state (e.g. through calls) with a lock." The PEP plans "a ``PyModuleDef`` slot that indicates an extension can be imported under a per-interpreter GIL (i.e. opt in)" and admits "not a single extension module will be able to take advantage of the per-interpreter GIL without extra effort by the module maintainer".
- pep:684§5.3.1: escape hatch `importlib.util.allow_all_extensions()` (the PEP's name for it; I did not check what shipped).
- pep:684§5.2.1: `own_gil` false means "the new interpreter will use the main interpreter's lock.  This is the legacy (pre-3.12) behavior". Also "we will not allow ``own_gil`` to be true if a custom allocator was set during runtime init."
- pep:684§6.1: "No other API or runtime behavior is meant to change, including compatibility with the stable ABI."

### Version
Header: `Python-Version: 3.12`. C API named: `Py_NewInterpreterFromConfig(PyInterpreterConfig *)` (pep:684§5.2). No Python-level API in 3.12 or 3.13 comes from this PEP.

## 2. PEP 734 (and 554)

### API (pep:734§4.1, §4.2)
`get_current()`, `list_all()`, `create()`; `Interpreter.id`, `is_running()`, `prepare_main(**kwargs)`, `exec(code, /)`, `call(callable, /)`, `call_in_thread(callable, /)`, `close()`. Plus `create_queue(maxsize=0)` and `concurrent.futures.InterpreterPoolExecutor` (pep:734§4.8).
- pep:734§4.1: "The interpreter doesn't do anything on its own and is not inherently tied to any OS thread."
- pep:734§4.2 `exec`: "The code running in the current OS thread (a different interpreter) is effectively paused until ``Interpreter.exec()`` finishes." and "``Interpreter.exec()`` does not reset the interpreter's state nor the ``__main__`` module".
- pep:734§4.2 `exec`: "If there is an uncaught exception, it will be propagated into the calling interpreter as an ``ExecutionFailed``."
- pep:734§4.2 `call`: "For now only plain functions are supported and only ones that take no arguments and have no cell vars." (§5.4 contradicts §4.2 on whether `call()` raises `ExecutionFailed` or the original exception; the PEP is not consistent with itself here.)

### Passing data (pep:734§4.3 to §4.5)
- pep:734§4.3: "Any object that can be pickled may be sent through an ``interpreters.Queue``." and "the actual objects aren't sent, but rather their underlying data is sent."
- pep:734§4.5: "For most objects the object is pickled and the receiving interpreter unpickles it." Exception: "objects which implement the "buffer" protocol, like ``memoryview``.  Their underlying ``Py_buffer`` is actually shared between interpreters."
- pep:734§4.5: the buffer protocol "does not have any native accommodations against data races.  Instead, the user is responsible for managing thread-safety".
- pep:734§4.6: "interpreters cannot share objects which means they cannot share ``threading.Lock`` objects."
- pep:734§4.4 `put`: if the interpreter that put an object "is destroyed, then the object is immediately removed from the queue."
- pep:734§5.3: switching the OS thread to another interpreter "involves some non-negligible overhead".

### Destroy or interrupt from outside
- pep:734§4.2, the whole of `close()`: "Destroy the underlying interpreter." It does not say what happens if the interpreter is running.
- pep:554§7 (search snippet only, the full section was not read): "close(): Finalize and destroy the interpreter. This may not be called on an already running interpreter. Doing so results in a RuntimeError."
- pep:734§4.2: an interpreter made by `create()` "will be destroyed as soon as all ``Interpreter`` objects with its ID (across all interpreters) have been deleted."
- **No interrupt, cancel, kill or timeout method exists in the API list of pep:734§4.2.** `is_running()` only reports. Searches of 554 and 734 for kill/terminate/interrupt found nothing relevant.
- pep:734§2.4: runtime finalization "waits indefinitely for all non-daemon Python threads to finish" and "there is no mechanism by which any Python thread is directly alerted that finalization has begun".

### Stated limits and shared state
- pep:734§2.5, mutable state interpreters "will always share": "file descriptors", "low-level env vars", "process memory (though allocators *are* isolated)", "the list of interpreters".
- pep:554§8 (superseded PEP), restrictions on `interpreters.create()` interpreters: "importing an extension module fails if it does not implement multi-phase init", "daemon threads may not be created", "``os.fork()`` is not allowed (so no ``multiprocessing``)", "``os.exec*()`` is not allowed (but "fork+exec", a la ``subprocess`` is okay)". PEP 734 does not restate this list; whether it holds in 3.14 was not verified.
- pep:734§4.9: "Python implementations are not required to support subinterpreters".
- pep:734§5.1: "the core dev team has no real experience with how users will make use of multiple interpreters in Python code".
- pep:734§4.10 Example 1 is exactly a request-worker pool: one interpreter per worker thread, a task queue and a result queue.
- pep:684§3.2 names mod_wsgi as the long-standing user of the C-API for multiple interpreters.

## 3. PEP 703, PEP 779, PEP 803 (free threading)

- pep:703§1: "adding a build configuration (``--disable-gil``) to CPython to let it run Python code without the global interpreter lock". pep:703§3.1: "The global interpreter lock will remain the default for CPython builds and python.org downloads." "The ABI tag will include the letter "t"".
- pep:703§0 acceptance note: the Steering Council may be "potentially rolling back all of PEP 703 entirely if necessary".
- pep:779§1: phase I "started early in the development of Python 3.13 ... explicitly *experimental*. Phase II would make the free-threaded build officially supported but still optional, and phase III would make the free-threaded build the default." pep:779§4: "we believe Python 3.14 is the right time frame for phase II". Phase III "left for a future PEP".
- What it changes for request handlers on threads: threads run Python in parallel in one interpreter with shared objects. Cost (pep:779§3): single-thread penalty "currently around 10% (except on macOS, where it's more like 3%)" and "about 15-20% higher memory use". Targets in pep:779§4: 15% and 20%. It adds no isolation: nothing in 703 or 779 concerns fault containment.
- Stable ABI: pep:703§5: "CPython builds without the GIL will not be ABI compatible with the standard CPython build or with the stable ABI ... C-API extensions will need to be rebuilt specifically for this version." pep:779§5 leaves open "Should the Stable ABI be a strong requirement for "supported" status". PEP 803 (Final, 3.15) adds `abi3t`: pep:803§5.1 "Extensions built for ``abi3t`` :samp:`3.{x}` will be compatible with free-threading builds of CPython :samp:`3.{x}` and above." and "Any extension compiled for ``abi3t`` will, in practice, be compatible with ``abi3`` as well." A pep:803§5.5.1 search snippet says the PEP "does not provide a way to target Stable ABI for Free-threaded Python 3.14 ... and below". So an embedder linking free-threaded 3.13 or 3.14 has no stable ABI.
- Extension compatibility: pep:703§3.8: without a `Py_mod_gil` slot set to `Py_mod_gil_not_used`, "the interpreter pauses all threads and enables the GIL before continuing" and warns. pep:703§3.9: `PYTHONGIL=0` forces it off, `PYTHONGIL=1` on. pep:703§5: extensions relying on the GIL "will need additional explicit locking"; replacing the allocator wholesale "(e.g., with jemalloc or tcmalloc) will not work correctly".
- pep:703§12.1 on PEP 684: "would allow parallelism between interpreters in the same process, but places substantial restrictions on sharing Python data between interpreters ... It is feasible to implement both PEPs in CPython at the same time."

## 4. PEP 3333

- pep:3333§5.1, `wsgi.multithread`: "should evaluate true if the application object may be simultaneously invoked by another thread in the same process".
- `wsgi.multiprocess`: "should evaluate true if an equivalent application object may be simultaneously invoked by another process".
- `wsgi.run_once`: "should evaluate true if the server or gateway expects (but does not guarantee!) that the application will only be invoked this one time during the life of its containing process.  Normally, this will only be true for a gateway based on CGI (or something similar)."
- pep:3333§5.8: "Servers that can run multiple requests in parallel, **should** also provide the option of running an application in a single-threaded fashion, so that applications or frameworks that are not thread-safe may still be used with that server."
- pep:3333§7 Q7: `run_once` is "merely a suggestion to the application that it should "rig for infrequent running"".
- pep:3333§4.3: the CGI gateway example sets `multithread` False, `multiprocess` True, `run_once` True.
- **Nothing about subinterpreters.** The flags are defined in terms of "thread in the same process" and "another process" only. A design with one interpreter per worker thread has no flag that describes it.

## 5. fork safety, multiprocessing start methods, forkserver

**Not found in the PEP collection.** Searches: "forkserver" (no sections matched), "os.fork multi-threaded DeprecationWarning", "default start method spawn fork multiprocessing", "fork child process threads deadlock locks". No PEP covers the fork-with-threads deprecation or a change of default start method; those appear to have been made outside the PEP process, so they must be read from the CPython docs and changelog, which were not consulted. What exists:
- pep:703§11.1: "Starting a subprocess is also more expensive than starting a thread, especially with the "spawn" implementation.  Starting a thread takes ~100 µs, while spawning a subprocess takes ~50 ms (50,000 µs) due to Python re-initialization."
- pep:703§2.2: PyTorch "uses ``fork()`` on Linux because it is generally faster and uses less memory than ``spawn()``"; a quoted developer cites "fork-safety problems of third-party native runtime libraries such as GNU OpenMP".
- pep:554§8: `os.fork()` not allowed in `interpreters.create()` interpreters (superseded PEP).
- Search hits not read: pep:446§2.9, pep:433§2.4 (fd inheritance across fork), pep:788 (finalization and locks in native threads).

## Answers

### (a) Do multiple interpreters contain a crash, a hang, or memory exhaustion?
The PEP says: memory, file descriptors and environment variables are process-global (pep:684§2.3, pep:734§2.5); incompatible extensions "may crash" (pep:684§6.1.1); uncaught Python exceptions are contained and surface as `ExecutionFailed` (pep:734§4.2). No PEP claims fault containment.
My inference: no for all three. A segfault, abort or `Py_FatalError` in any interpreter kills the process, the Rust server included, because it is one address space. Memory is one heap, so one interpreter's exhaustion is everyone's. A hang occupies only its own OS thread (with `own_gil`), but cannot be removed, see (b). Only Python-level exceptions are contained, which a `try/except` in a single interpreter already gives.

### (b) Can a running interpreter or thread be killed from outside?
The PEP says: 734 offers `close()` with no statement about running interpreters; 554 said calling it on a running interpreter raises `RuntimeError` (snippet). No interrupt method is specified.
My inference: no supported way in these PEPs. C-API mechanisms for raising an exception in another thread are outside what was read, and they cannot stop code stuck in a C call. Only a process can be killed reliably.

### (c) What do they buy over multiple processes?
The PEP says: thread start "~100 µs" against spawn "~50 ms" (pep:703§11.1, about threads, not interpreters); data crosses interpreters by pickle, as with processes, except buffers which are shared without copying (pep:734§4.5). pep:684§6.6 search snippet: per-interpreter GIL performance benefits "have not been explored".
My inference: cheaper start than a spawned process (still a full module re-import per interpreter, no figure in the PEPs), zero-copy buffers, one process to supervise, and it works the same on Windows where there is no fork. They cost: no fault isolation, extension restrictions (multi-phase init, and Jinja2/MarkupSafe speedups or any C extension a WSGI app pulls in must comply), no kill. Memory saving against processes is unquantified in the PEPs.

### (d) Earliest usable version
- Per-interpreter GIL through the C API (`Py_NewInterpreterFromConfig`): 3.12 (PEP 684).
- Python-level module (`concurrent.interpreters`, `InterpreterPoolExecutor`): 3.14 (PEP 734).
- Free-threaded build: 3.13 experimental, 3.14 officially supported but optional (PEP 703, 779); stable ABI for it (`abi3t`): 3.15 (PEP 803).
- Separate processes: any version; the PEPs give no version for start-method defaults.

## Not read or not verified
- PEP 554 was read only at §0, §4.1, §5.3, §8; §7 (`close()` wording) is from a search snippet.
- PEP 803: only §0 and §5.1 read; §5.5.1 from a snippet.
- PEP 684 §4 (Rationale), §6.6, §10, §11, §12 not read; §6.6 from a snippet. PEP 703 §3.2 to §3.7, §6 to §10, §14 not read. PEP 734 §2.1, §2.2, §2.6, §6 not read. PEP 3333 read only at §0, §5.1 (variables table onward), §5.8, §7.
- PEP 630, 489 (extension isolation), 683, 788, 768 not read.
- Not consulted at all: CPython docs (C-API sub-interpreter caveats, `multiprocessing` start methods, `os.fork` warnings), what actually shipped in 3.12 to 3.15 versus what the PEPs proposed, PyO3 or any Rust embedding crate's support for subinterpreters or free threading, and whether Jinja2, MarkupSafe or common WSGI frameworks load in subinterpreters.
