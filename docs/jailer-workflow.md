# Firecracker Jailer Workflow

This document illustrates the complete jailer workflow and highlights important performance considerations.

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         JAILER STARTUP PROCESS                          │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────────────┐
│  Start Jailer        │
│  (runs as root)      │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ Phase 1: Validation & Setup                                             │
├──────────────────────────────────────────────────────────────────────────┤
│ • Validate all paths and VM ID                                          │
│ • Close all open file descriptors (except stdin/stdout/stderr)          │
│ • Cleanup environment variables                                         │
└──────────┬───────────────────────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ Phase 2: Filesystem Preparation                                         │
├──────────────────────────────────────────────────────────────────────────┤
│ • Create chroot directory:                                              │
│   <chroot_base>/<exec_file_name>/<id>/root                              │
│ • Copy Firecracker binary to chroot_dir                                 │
│ • Set resource limits (default: no-file=2048)                           │
└──────────┬───────────────────────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ Phase 3: Cgroup Setup                                                   │
├──────────────────────────────────────────────────────────────────────────┤
│ • Parse /proc/mounts to find controller mount points                    │
│ • Create cgroup hierarchy: <cgroup_base>/<parent_cgroup>/<id>           │
│ • Write PID to tasks file                                               │
│ • Apply cgroup settings (cpuset.mems, cpuset.cpus, etc.)                │
└──────────┬───────────────────────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ Phase 4: Namespace Isolation ⚠️ PERFORMANCE CRITICAL                     │
├──────────────────────────────────────────────────────────────────────────┤
│ • unshare() into new mount namespace                                    │
│ • Change mount propagation to private (MS_PRIVATE | MS_REC)             │
│ • Bind mount chroot_dir onto itself                                     │
│ • pivot_root() to switch root                                           │
│ • Unmount old root (MNT_DETACH)                                          │
│ • chroot() into new root                                                │
│                                                                          │
│ ⚠️  PERFORMANCE NOTE:                                                    │
│ This phase is affected by system mount points!                          │
│ • 2x slower with 10 parallel jails + 0 mount points                     │
│ • 10x slower with 10 parallel jails + 500 mount points                  │
│                                                                          │
│ 💡 Recommendation: Minimize system mount points for better scaling      │
└──────────┬───────────────────────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ Phase 5: Device Creation                                                │
├──────────────────────────────────────────────────────────────────────────┤
│ • mknod /dev/net/tun (for TAP interfaces)                               │
│ • mknod /dev/kvm (for virtualization)                                   │
│ • chown devices to target uid:gid                                       │
│ • chown chroot_dir to target uid:gid                                    │
└──────────┬───────────────────────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ Phase 6: Network & Daemon Setup (if specified)                          │
├──────────────────────────────────────────────────────────────────────────┤
│ • If --netns: Join specified network namespace                          │
│ • If --daemonize: Call setsid(), redirect stdio to /dev/null            │
│ • If --new-pid-ns: Clone with CLONE_NEWPID flag                         │
└──────────┬───────────────────────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ Phase 7: Privilege Drop & Exec                                          │
├──────────────────────────────────────────────────────────────────────────┤
│ • Drop privileges to target uid:gid                                     │
│ • exec into Firecracker:                                                │
│   ./firecracker --id=<id> --start-time-us=X --start-time-cpu-us=Y       │
└──────────┬───────────────────────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────┐
│  Firecracker Running │
│  (in isolated jail)  │
└──────────────────────┘
```

## Performance Scaling Considerations

### Critical Performance Factor: System Mount Points

The jailer's performance is **significantly impacted** by two factors:

1. **Number of system mount points** (bigger impact)
2. **Number of parallel jailer instances**

#### Measured Performance Impact

| Scenario | Mount Points | Parallel Jails | Slowdown |
|----------|--------------|----------------|----------|
| Baseline | 0 | 1 | 1x |
| Light load | 0 | 10 | 2x |
| Heavy load | 500 | 10 | 10x |

#### Why Mount Points Matter

During Phase 4 (Namespace Isolation), the jailer:
- Parses `/proc/mounts` to detect cgroup controllers
- Changes mount propagation for all mount points
- Performs mount namespace operations that scale with mount count

**Best Practice:** Keep the number of mount points in your system to a minimum for optimal jailer startup performance.

## Security Isolation Layers

The jailer provides multiple layers of isolation:

```
┌────────────────────────────────────────────────────────┐
│                    Host System                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │          Cgroup Isolation                        │  │
│  │  ┌────────────────────────────────────────────┐  │  │
│  │  │     Mount Namespace                        │  │  │
│  │  │  ┌──────────────────────────────────────┐  │  │  │
│  │  │  │   Chroot Jail                        │  │  │  │
│  │  │  │  ┌────────────────────────────────┐  │  │  │  │
│  │  │  │  │  Network Namespace (optional)  │  │  │  │  │
│  │  │  │  │  ┌──────────────────────────┐  │  │  │  │  │
│  │  │  │  │  │  PID Namespace (opt.)    │  │  │  │  │  │
│  │  │  │  │  │  ┌────────────────────┐  │  │  │  │  │  │
│  │  │  │  │  │  │  Firecracker      │  │  │  │  │  │  │
│  │  │  │  │  │  │  (uid:gid)        │  │  │  │  │  │  │
│  │  │  │  │  │  └────────────────────┘  │  │  │  │  │  │
│  │  │  │  │  └──────────────────────────┘  │  │  │  │  │
│  │  │  │  └────────────────────────────────┘  │  │  │  │
│  │  │  └──────────────────────────────────────┘  │  │  │
│  │  └────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

## Resource Hierarchy Example

```
Host Filesystem:
/srv/jailer/
└── firecracker/
    └── <vm-id>/
        └── root/                    ← Chroot root (isolated view)
            ├── firecracker          ← Exec file copy
            ├── firecracker.pid      ← PID file
            ├── dev/
            │   ├── kvm              ← Device node
            │   └── net/
            │       └── tun          ← Device node
            └── <resources>          ← User-provided (kernel, disk, etc.)

Cgroup Hierarchy (v1 example):
/sys/fs/cgroup/
├── cpuset/
│   └── firecracker/
│       └── <vm-id>/
│           ├── tasks                ← Process PIDs
│           ├── cpuset.cpus          ← CPU affinity
│           └── cpuset.mems          ← NUMA node
└── <other controllers>/
    └── firecracker/
        └── <vm-id>/
            └── ...
```

## Key Takeaways

1. **Performance**: Minimize system mount points to optimize jailer startup time
2. **Isolation**: Multiple layers provide defense in depth
3. **Scalability**: Consider mount point count when deploying at scale
4. **Resources**: User must provision resources (kernel, disk images) in the jail before use
5. **Security**: Jailer runs as root but drops privileges before exec
