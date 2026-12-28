# webappkit gateway: systemd socket units, exec sandboxing, unix(7)

> Reader's notes, 2026-12-27. Written by a research subagent for this plan and kept as it wrote them. The plan's
> session spot-checked the default of `SocketMode=` against the source and each held; the rest is unchecked. Where a
> note and the source disagree, the source wins. What the plan took from these notes is in `../sources.md`.

Read 2026-12-27 through the `primarysource` MCP tools only. Context: PLAN.md rows `gw.peer` ("the server end refuses a routable listen address; on Unix the socket's mode admits only the edge's user"), `gw.isolation`, `tmpl.confine`, and requirement 10 ("The gateway's peer is checked by the operating system").

## Sources and versions

- **systemd collection opened this time** (it failed on 2026-12-25). `systemddocs_status`: tree `man/` of systemd/systemd, **v262.2, commit 63511d7283d7 (2026-11-04)**, imported 2026-12-26T16:57:40Z, 25 documents, none skipped. Licence LGPL-2.1-or-later.
- Pages held and used: `systemd.socket.5`, `systemd.exec.5`, `systemd.service.5` (also held: `systemd.unit.5`, `systemd.kill.5`, `systemd.resource-control.5`).
- `man` collection: **Linux man-pages 6.20, sha256 46f325713f2f**: `unix(7)`, `socket(7)`.
- **Unavailable:** `sd_listen_fds(3)` and `sd_listen_fds_with_names(3)` are in neither collection (`man_docs` prefix `sd_` returns nothing; the systemd collection holds no section-3 pages). So the precise fd-passing protocol (the start number, what `LISTEN_PID` must equal, what `LISTEN_FDNAMES` looks like) could NOT be read. Only what the held pages say about it in passing is recorded below. Do not write `gw.*` code against that protocol until the page is imported.

Refs below are abbreviated: `sock§5` = `systemddocs:systemd.socket.5@63511d7283d7§5`, `exec§N` = `systemddocs:systemd.exec.5@63511d7283d7§N`, `unix§N` = `man:unix(7)@46f325713f2f§N`.

## 1. systemd.socket (v262.2)

| Item | Quotation | Ref |
|---|---|---|
| `ListenStream=` with a path | "If the address starts with a slash (/), it is read as file system socket in the AF_UNIX socket family." | sock§5 |
| `ListenStream=` with `@` | "If the address starts with an at symbol (@), it is read as abstract namespace socket in the AF_UNIX family. The @ is replaced with a NUL character before binding." | sock§5 |
| `SocketUser=`, `SocketGroup=` | "When specified, all AF_UNIX sockets, FIFO nodes, and message queues are owned by the specified user and group. If unset (the default), the nodes are owned by the root user/group (if run in system context) or the invoking user/group (if run in user context)." | sock§5 |
| `SocketMode=` | "this option specifies the file system access mode used when creating the file node. Takes an access mode in octal notation. Defaults to 0666." | sock§5 |
| `DirectoryMode=` | "the parent directories are automatically created if needed. This option specifies the file system access mode used when creating these directories. ... Defaults to 0755." | sock§5 |
| `Accept=` | "If yes, a service instance is spawned for each incoming connection and only the connection socket is passed to it. If no, all listening sockets themselves are passed to the started service unit, and only one service unit is spawned for all connections ... Defaults to no." | sock§5 |
| `Accept=`, service duties | "A service listening on an AF_UNIX socket may, but does not need to, call close(2) on the received socket before exiting. However, it must not unlink the socket from a file system." | sock§5 |
| `RemoveOnStop=` | "If enabled, any file nodes created by this socket unit are removed when it is stopped. ... Normally, it should not be necessary to use this option, and is not recommended as services might continue to run after the socket unit has been terminated ... Defaults to off." | sock§5 |
| `FileDescriptorName=` | "Assigns a name to all file descriptors this socket unit encapsulates. ... Services may use the sd_listen_fds_with_names(3) call to acquire the names ... Names may contain any ASCII character, but must exclude control characters and :, and must be at most 255 characters in length. If this setting is not used, the file descriptor name defaults to the name of the socket unit (including its .socket suffix) when Accept=no, connection otherwise." | sock§5 |
| How the service gets the socket | "the daemon software configured for socket activation with socket units needs to be able to accept sockets from systemd, either via systemd's native socket passing interface (see sd_listen_fds(3) for details about the precise protocol used and the order in which the file descriptors are passed) or via traditional inetd(8)-style socket passing" | systemd.socket.5 §3 |
| Order of fds | "Sockets configured in one unit are passed in the order of configuration, but no ordering between socket units is specified." | sock§5 |
| `LISTEN_FDS`, `LISTEN_PID` | "$LISTEN_FDS, $LISTEN_PID, $LISTEN_PIDFDID, $LISTEN_FDNAMES: Information about file descriptors passed to a service for socket activation. See sd_listen_fds(3)." | exec§18.1 |
| fd 3 | Only indirect evidence. systemd.service(5) §6, `NonBlocking=`, as returned by a search snippet (the full block was not read): "all file descriptors >= 3 (i.e. all except ..." . exec§18.1 on `$SYSTEMD_EXEC_PID` mentions "the scheme used in sd_listen_fds(3) with $LISTEN_PID and $LISTEN_FDS" (comparing a value with the current PID). **That the first passed descriptor is 3, and the exact `LISTEN_PID` check, are defined in sd_listen_fds(3), which is unavailable.** | systemd.service.5 §6; exec§18.1 |

Also relevant, found while reading:

- No implicit binding of service to socket: "the service may be started without the socket, in which case it must be able to open sockets by itself. To prevent this, an explicit Requires= dependency may be added." (systemd.socket.5 §3)
- "`PassCredentials=`: ... controls the SO_PASSCRED socket option, which allows AF_UNIX sockets to receive the credentials of the sending process in an ancillary message. Defaults to false." (sock§5)
- "`AcceptFileDescriptors=`: ... controls the SO_PASSRIGHTS socket option, which when disabled prohibits the peer from sending SCM_RIGHTS ancillary messages (aka file descriptors) via AF_UNIX sockets. Defaults to true." (sock§5). A gateway that never passes descriptors can turn this off.
- `MaxConnectionsPerSource=` counts "source UID (in case of AF_UNIX)", but `MaxConnections=` "has no effect on sockets configured with Accept=no" and the per-source one is described as "very similar"; treat both as `Accept=yes` features (sock§5).
- Good practice stated by the page: "run services in their own network namespace (for example through PrivateNetwork=...), receiving only the sockets configured through socket-activation from the host's namespace." (systemd.socket.5 §3)

## 2. systemd.exec (v262.2)

| Option | Quotation | Ref |
|---|---|---|
| `User=` | "Set the UNIX user or group that the processes are executed as ... If DynamicUser= is not used the specified user and group must have been created statically in the user database no later than the moment the service is started" | exec§6 |
| `DynamicUser=` | "a UNIX user and group pair is allocated dynamically when the unit is started, and released as soon as it is stopped." ... "UID/GIDs are recycled after a unit is terminated." ... "NoNewPrivileges= and RestrictSUIDSGID= are implicitly enabled (and cannot be disabled)" ... "ProtectSystem=strict and ProtectHome=read-only are implied" | exec§6 |
| `NoNewPrivileges=` | "If true, ensures that the service process and all its children can never gain new privileges through execve() (e.g. via setuid or setgid bits, or filesystem capabilities). ... Defaults to false." | exec§8 |
| `ProtectSystem=` | "If set to strict the entire file system hierarchy is mounted read-only, except for the API file system subtrees /dev/, /proc/ and /sys/" ... "ReadWritePaths= may be used to exclude specific directories from being made read-only. Similar, StateDirectory=, LogsDirectory=, … also exclude the specific directories" ... "Defaults to off." | exec§12 |
| `ProtectHome=` | "If true, the directories /home/, /root, and /run/user are made inaccessible and empty for processes invoked by this unit." | exec§12 |
| `PrivateTmp=` | "a new file system namespace will be set up for the executed processes, and /tmp/ and /var/tmp/ directories inside it are not shared with processes outside of the namespace" | exec§12 |
| `PrivateNetwork=` | "sets up a new network namespace for the executed processes and configures only the loopback network device lo inside it." ... "for AF_UNIX this has the effect that AF_UNIX sockets in the abstract socket namespace of the host will become unavailable to the unit's processes (however, those located in the file system will continue to be accessible)." | exec§12 |
| `RestrictAddressFamilies=` | "When none is specified, then all address families will be denied." ... "Note that this restricts access to the socket(2) system call only. Sockets passed into the process by other means (for example, by using socket activation with socket units, see systemd.socket(5)) are unaffected." ... "currently has no effect on 32-bit x86, s390, ..." | exec§12 |
| `ReadWritePaths=` | "Use ReadWritePaths= in order to allow-list specific paths for write access if ProtectSystem=strict is used." ... "the effect of these settings may be undone by privileged processes ... recommended to combine these settings with either CapabilityBoundingSet=~CAP_SYS_ADMIN or SystemCallFilter=~@mount." | exec§12 |
| `StateDirectory=` | Created "below" `/var/lib/` for system units, env `$STATE_DIRECTORY`; "the innermost specified directories will be owned by the user and group specified in User= and Group="; "are not removed when the unit is stopped." With `DynamicUser=`: "created below /var/cache/private, /var/log/private and /var/lib/private, respectively, which are host directories made inaccessible to unprivileged users". Mode from `StateDirectoryMode=`: "Defaults to 0755." | exec§12 |
| `RuntimeDirectory=` | Below `/run/`, env `$RUNTIME_DIRECTORY`; "the innermost subdirectories are removed when the unit is stopped." `RuntimeDirectoryMode=` "Defaults to 0755." | exec§12 |
| `SystemCallFilter=` | "system calls executed by the unit processes except for the listed ones will result in the system call being denied (allow-listing)." ... "The default action when a system call is denied is to terminate the processes with a SIGSYS signal." ... "@system-service ... the recommended starting point for allow-listing" ... "recommended to combine this option with SystemCallArchitectures=native" | exec§13 |
| `CapabilityBoundingSet=` | "Capabilities listed will be included in the bounding set, all others are removed." ... "If the empty string is assigned to this option, the bounding set is reset to the empty capability set" ... "If this option is not used, the capability bounding set is not modified" | exec§7 |
| `MemoryDenyWriteExecute=` | "attempts to create memory mappings that are writable and executable at the same time, or to change existing memory mappings to become executable ... are prohibited." ... "incompatible with programs and libraries that generate program code dynamically at runtime, including JIT execution engines" | exec§12 |

Two warnings from the Sandboxing preamble (exec§12) that bear directly on `gw.peer`:

- "the various options that turn directories read-only (such as ProtectSystem=, ReadOnlyPaths=, …) do not affect the ability for programs to connect to and communicate with AF_UNIX sockets in these directories. These options cannot be used to lock down access to IPC services hence."
- "many of these sandboxing features are gracefully turned off on systems where the underlying security mechanism is not available." Several options repeat: "the unit should be written in a way that does not solely rely on this setting for security."

The `StateDirectoryMode=` default of 0755 matters for `gw.isolation` (the edge's user must not open the file the service serves): the default leaves the data directory world-readable and searchable, so the mode has to be set explicitly unless `DynamicUser=` puts it under the private parent.

## 3. unix(7) (man-pages 6.20)

| Item | Quotation | Ref |
|---|---|---|
| `SO_PEERCRED` returns | "This read-only socket option returns the credentials of the peer process connected to this socket." The argument "is a pointer to a ucred structure" (pid, uid, gid per §3.8). | unix§3.5 |
| When captured | "The returned credentials are those that were in effect at the time of the call to connect(2), listen(2), or socketpair(2)." | unix§3.5 |
| Where usable | "possible only for connected AF_UNIX stream sockets and for AF_UNIX stream and datagram socket pairs created using socketpair(2)." | unix§3.5 |
| Directory permissions | "In the Linux implementation, pathname sockets honor the permissions of the directory they are in. Creation of a new socket fails if the process does not have write and search (execute) permission on the directory" | unix§3.3 |
| Socket file permissions | "On Linux, connecting to a stream socket object requires write permission on that socket" | unix§3.3 |
| Portability | "POSIX does not make any statement about the effect of the permissions on a socket file, and on some systems (e.g., older BSDs), the socket permissions are ignored. Portable programs should not rely on this feature for security." | unix§3.3 |
| Default mode without systemd | "The socket file has all permissions enabled, other than those that are turned off by the process umask(2)." | unix§3.3 |
| Abstract sockets | "Socket permissions have no meaning for abstract sockets: the process umask(2) has no effect when binding an abstract socket, and changing the ownership and permissions of the object (via fchown(2) and fchmod(2)) has no effect on the accessibility of the socket." ... "The name has no connection with filesystem pathnames." (§3.1) ... "a nonportable Linux extension." | unix§3.4 |
| `SCM_CREDENTIALS` (alternative) | "The credentials which the sender specifies are checked by the kernel. A privileged process is allowed to specify values that do not match its own." | unix§3.8 |

socket(7) §3.3 only says of `SO_PEERCRED` "Return the credentials of the peer process connected to this socket" and defers to unix(7).

## What this means for the design

**Making the edge the only process that can connect.** Use a filesystem path, never an abstract name: an abstract socket has no owner or mode to restrict (unix§3.4), so any local process in the same network namespace can connect. Let a socket unit create the node with `SocketUser=` set to the edge's user and `SocketMode=` narrowed from its 0666 default to owner-only; on Linux a connect needs write permission on the node (unix§3.3), so only the edge's user (and root) passes. The service, running as a different user, never needs permission on the path because it is handed the already-listening descriptor (`Accept=no`). The 0666 default and root ownership are the trap: an unconfigured socket unit admits everyone. Because unix(7) says socket-file modes are ignored on some systems, a second barrier that is portable is the parent directory: put the socket in a directory only the edge's user can search (note `DirectoryMode=` defaults to 0755 and the page does not say who owns auto-created parents). Read-only mount options do not help here at all (exec§12 preamble). The service unit should carry an explicit `Requires=` on its socket so it cannot be started without it and fall back to binding its own.

**Verifying the peer.** On each accepted connection the service reads `SO_PEERCRED` and compares the uid with the edge's; those are the edge's credentials as of its `connect(2)`, fixed by the kernel, not supplied by the peer. This is the check `gw.peer` should test in addition to the mode. Two inferences from the quoted text, not stated by the pages and to be confirmed by experiment:

1. In the other direction (the edge checking the service), the credentials are those "at the time of the call to ... listen(2)". Under socket activation the service manager calls listen, so the edge would most likely see the manager's credentials (root), not the service user's. The edge therefore cannot use `SO_PEERCRED` to tell which service user answered; it must trust the path (root-controlled socket unit) and the `gw.hello` secret.
2. A `DynamicUser=` edge would have a recycled uid ("UID/GIDs are recycled after a unit is terminated"), which makes both `SocketUser=` and a uid comparison weak. Give the edge a static user; `DynamicUser=` suits the services, which are identified by their socket path rather than their uid.

**Confining a service to one socket and one directory** (all options documented above): a non-root `User=` or `DynamicUser=`; `NoNewPrivileges=`; `ProtectSystem=strict` with the data directory supplied by `StateDirectory=` (mode set explicitly); `ProtectHome=`; `PrivateTmp=`; `PrivateNetwork=` (filesystem sockets and passed sockets keep working; host abstract sockets disappear); `RestrictAddressFamilies=none` is consistent with the text since passed sockets "are unaffected", though whether accept on a passed socket works under `none` is an inference to test; empty `CapabilityBoundingSet=`; `SystemCallFilter=@system-service` with `SystemCallArchitectures=native`; `MemoryDenyWriteExecute=` for Rust services, but the Python render peer must be tested against it since the page lists runtime code generation as incompatible. The pages say more than once that these degrade silently where the kernel feature is missing, so `gw.isolation` and `tmpl.confine` must be tested at the operating system, as the plan already says.

## Open items

- Import `sd_listen_fds(3)` (and `sd_listen_fds_with_names(3)`) before specifying how the `-std` gateway takes its listener; fd 3, `LISTEN_PID` and `LISTEN_FDNAMES` semantics are unverified here.
- The full `NonBlocking=` block of systemd.service(5) was seen only as a search snippet.
- Who owns the parent directories a socket unit auto-creates is not stated in systemd.socket(5).
- macOS/BSD behaviour of socket-file modes and the peer-credential call there are outside these sources; unix(7) only warns that modes may be ignored.
