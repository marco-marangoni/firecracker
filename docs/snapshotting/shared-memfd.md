# SharedMemfd: sharing guest memory with another process

> [!WARNING]
>
> The `SharedMemfd` memory backend is in developer preview. The API described
> here may change in incompatible ways before it is stabilised.

`SharedMemfd` lets a process of yours read and write the memory of a running
microVM directly.

## Why

Guest memory normally belongs to the Firecracker process alone. To get it out,
you take a snapshot with `PUT /snapshot/create`, which needs the microVM paused
and writes memory to a file. To put it in, you restore, from such a file or page
by page through a
[UFFD page fault handler](handling-page-faults-on-snapshot-resume.md).

That is enough for occasional snapshots. It is not enough for tooling that moves
guest memory itself, for example:

- **Live migration**, pre-copy or post-copy: memory has to be copied to the
  destination while the guest runs, not while it is paused.
- **Snapshots without the disk round trip**: the tool captures memory straight
  from the guest and sends it wherever it wants, instead of having Firecracker
  write a memory file first.

Such a tool needs three things from Firecracker, and this document describes
each of them:

- **Access to guest memory.** The `SharedMemfd` memory backend puts guest memory
  in a file that the tool can read and write. Most of this document is about it.
- **Knowing which pages to copy.** `PUT /snapshot/dirty-pages` and `Backend`
  snapshots report the pages that changed. See
  [Taking snapshots through the backend](#taking-snapshots-through-the-backend).
- **For a migration, a destination that starts fast.** `PUT /snapshot/prepare`
  does most of a restore before the snapshot exists. See
  [Preparing a restore ahead of time](#preparing-a-restore-ahead-of-time).

## How it works

1. You run a process, called *the backend* in this document, that listens on a
   Unix domain socket.
1. You tell Firecracker about it, at boot or on restore.
1. Firecracker puts all guest memory in one memfd (a file that lives in RAM) and
   sends its file descriptor to the backend, once, before the guest runs.
1. The backend reads and writes the memfd. Firecracker maps the same memfd, so
   the backend and the guest see the same bytes.

|                      | At boot               | On restore                                         |
| :------------------- | :-------------------- | :------------------------------------------------- |
| Configured in        | `machine-config`      | `snapshot/load` or `snapshot/prepare`              |
| The backend receives | the memfd             | a userfaultfd and the memfd                        |
| Memory is filled by  | the guest, as it runs | the backend, serving page faults from the snapshot |

On restore, `SharedMemfd` is the `Uffd` backend plus the memfd: the backend is a
page fault handler that can also see the memory it populates.

The backend can read and write all of guest memory, at boot as well as on
restore, so whoever controls the backend controls the guest. Protect it as you
would a [UFFD page fault handler](handling-page-faults-on-snapshot-resume.md),
and make sure that only Firecracker can connect to its socket.

## Using it

### At boot

Set `mem_backend` in `PUT /machine-config`, `PATCH /machine-config` or the JSON
configuration file:

```json
{
  "vcpu_count": 2,
  "mem_size_mib": 1024,
  "mem_backend": {
    "backend_type": "SharedMemfd",
    "backend_path": "/run/backend.sock"
  }
}
```

Only `SharedMemfd` is accepted here; `File` and `Uffd` describe how memory is
populated on a restore. A `PUT` without the field, or a `PATCH` with
`"mem_backend": null`, removes the backend.

### On restore

Give `SharedMemfd` as the backend of `PUT /snapshot/load`:

```json
{
  "snapshot_path": "/path/vmstate",
  "mem_backend": {
    "backend_type": "SharedMemfd",
    "backend_path": "/run/backend.sock"
  }
}
```

Everything the
[page fault handler document](handling-page-faults-on-snapshot-resume.md) says
about serving page faults, including balloon `remove` events, applies.

The backend is chosen per microVM and is not recorded in the snapshot: a
snapshot taken from a microVM with a memory backend restores with `File` or
`Uffd`, and the other way around.

### Preparing a restore ahead of time

A restore has a part that does not depend on the snapshot: mapping guest memory,
registering it with KVM, creating the vCPUs and connecting to the backend.
`PUT /snapshot/prepare` does that part early, for example on the destination of
a migration while the source is still running. `PUT /snapshot/load` then only
has to apply the snapshot.

Describe the microVM, prepare it, and load the snapshot once it exists:

```
PUT /machine-config   {"vcpu_count": 2, "mem_size_mib": 1024}
PUT /snapshot/prepare {"mem_backend": {"backend_type": "SharedMemfd",
                                       "backend_path": "/run/backend.sock"}}
PUT /snapshot/load    {"snapshot_path": "/path/vmstate", "resume_vm": true}
```

- **Before preparing**, set the machine configuration to that of the microVM the
  snapshot will come from, with `PUT /memory-hotplug` and `PUT /cpu-config` if
  it uses them. None of it can change after the prepare, and a prepared microVM
  cannot be booted.
- **The prepare** takes the memory backend, of any type, and connects to it. A
  `File` backend needs the memory file to exist at its full size already; its
  content can still change until the load.
- **The load** takes the snapshot and nothing else that a prepare decides: leave
  out `mem_backend`, `track_dirty_pages` and `huge_pages`. A snapshot that does
  not fit the prepared microVM (vCPU count, memory size and layout, page size,
  KVM capabilities of the CPU template) is rejected with `400`. The prepared
  microVM is still there, and another snapshot can be loaded.

### Reading the configuration back

`GET /machine-config` and `GET /vm/config` report the backend in `mem_backend`:
the one set in the machine configuration after a boot, and the one given to
`PUT /snapshot/load` or `PUT /snapshot/prepare` after a restore.

## Taking snapshots through the backend

When Firecracker takes a snapshot, it writes guest memory to a file. A backend
has guest memory already, in the memfd. It only needs to know which pages
changed, to copy them from the memfd to wherever it keeps its own copy of guest
memory: a file, another host.

Two requests tell it:

| Request                                              | The guest     | Firecracker                                                 |
| :--------------------------------------------------- | :------------ | :---------------------------------------------------------- |
| `PUT /snapshot/dirty-pages`                          | keeps running | reports the changed pages                                   |
| `PUT /snapshot/create` with `snapshot_type: Backend` | is paused     | reports the changed pages and writes the microVM state file |

Each response lists the pages that changed since the previous response,
whichever of the two requests it answered. The first one lists everything that
changed since the microVM booted or was restored. A backend that applies every
response, in order, keeps its copy of guest memory up to date.

Both requests need a `SharedMemfd` backend and fail with `400` without one.
`Full` and `Diff` snapshots work as before, with or without a backend:
Firecracker writes the memory file.

### While the guest runs: `PUT /snapshot/dirty-pages`

The body is `{}`. The microVM keeps running, so the guest can write a page again
right after it was reported. The next response then reports it again.

On its own, this request never gives a consistent copy. Its purpose is to copy
most of guest memory ahead of time, so that little is left to copy while the
guest is paused.

### With the guest paused: a `Backend` snapshot

```json
{
  "snapshot_type": "Backend",
  "snapshot_path": "/path/vmstate",
  "pause": true
}
```

The microVM must be paused. `pause: true` pauses it as part of the request,
which saves a request; it stays paused afterwards. There is no `mem_file_path`:
Firecracker writes the microVM state to `snapshot_path`, and no memory.

Once the backend has applied this response, its copy of guest memory and the
microVM state file are a snapshot like any other, and restore with any memory
backend. Do not resume the microVM before the backend is done: the guest would
change pages that are still to be copied.

### The response

```json
{
  "memory": {
    "total_size": 1048576,
    "page_size": 4096,
    "bitmap_encoding": "roaring",
    "pages_to_copy": "OzAAAAEAAB8ACAAAAAEACQADACgAAAA6AAkAZAAAAIIAAQCdAAAAqgAKAA==",
    "pages_to_discard": "OzAAAAEAAD8AAQDAAD8A"
  }
}
```

| Field              | Meaning                                                                                         |
| :----------------- | :---------------------------------------------------------------------------------------------- |
| `total_size`       | Size of guest memory in bytes: the size of the memfd, and of a memory file.                     |
| `page_size`        | Size in bytes of the pages the two sets count in: the host page size, also with hugetlbfs.      |
| `bitmap_encoding`  | How the two sets are encoded. Always `roaring`. Refuse anything else.                           |
| `pages_to_copy`    | Pages the guest or Firecracker wrote. Their content is in the memfd.                            |
| `pages_to_discard` | Pages the guest gave back (balloon, free page reporting, virtio-mem unplug). They read as zero. |

A page is in one set, or in neither if it did not change. Page `i` is at offset
`i * page_size`, in the memfd and in a memory file alike.

Each set is a [Roaring bitmap](https://roaringbitmap.org) in the
[portable format](https://github.com/RoaringBitmap/RoaringFormatSpec), encoded
in base64. Libraries that read it exist for every mainstream language. In the
example, `pages_to_copy` holds pages 0-1, 9-12, 40, 58-67, 100, 130-131, 157 and
170-180, and `pages_to_discard` holds pages 192-255.

A response is small: a few KiB for an idle guest, and never more than 86 KiB per
GiB of guest memory.

### Rules for the backend

Firecracker cannot check what the backend does with a response. A backend that
follows these rules ends up with the memory file Firecracker would have written.

- **Apply every response, in the order received.** Copy the `pages_to_copy` from
  the memfd into your copy, and zero the `pages_to_discard`. There is no hurry:
  if a page changes again before you copy it, you copy the newer content, and a
  later response names the page again.
- **A response cannot be asked for twice.** If one is lost, your copy can no
  longer be brought up to date. Take a `Full` snapshot and start again from its
  memory file.
- **Do not let Firecracker take `Full` or `Diff` snapshots in between.** They
  consume the same record of changed pages, so the next response leaves out what
  they wrote. After a `Full` snapshot, start again from its memory file.
- **Zero the discarded pages** unless only a guest will ever read your copy. A
  Linux guest zeroes a page it gave back before it uses it again, so it does not
  see what your copy holds there. Anything else that reads the copy does.
- **With hugetlbfs, do not treat a 2 MiB page as a unit.** The guest can give a
  huge page back and then write part of it. The same response then has some of
  its 4 KiB pages in `pages_to_discard` and others in `pages_to_copy`.

## Workflows

### A snapshot

1. `PUT /snapshot/create` with `snapshot_type: Backend` and `pause: true`.
1. Apply the response.
1. Resume the microVM.

The guest is paused for as long as the copy takes.

### A snapshot with a short pause

Copy most of memory while the guest runs (pre-copy):

1. `PUT /snapshot/dirty-pages`, and apply the response.
1. Repeat until a response is small enough, or for as long as you can afford.
1. Finish with a `Backend` snapshot, as above. Only the pages that changed since
   the last round are left to copy.

Enable `track_dirty_pages` for this. Without it, every response lists all the
pages the guest has in memory, and the rounds do not get smaller.

### A migration

The same as a snapshot with a short pause, with the copy of guest memory kept on
the destination, where a [prepared](#preparing-a-restore-ahead-of-time) microVM
waits for it. After the `Backend` snapshot and the last copy, load the microVM
state there.

The pause still depends on how much the guest writes during the last round. To
remove that, resume on the destination before the last pages are copied
(post-copy):

1. Prepare the destination, and pre-copy into a memory file there. Do not
   pre-copy into the destination's memfd: its backend has to get a page fault
   for every page, to know which ones it still has to fetch.
1. Take the `Backend` snapshot on the source. Send its response to the
   destination's backend instead of applying it.
1. Load the microVM state on the destination, and resume.
1. The destination's backend serves page faults from its memory file, except for
   the pages of that last response: it fetches the `pages_to_copy` from the
   source's backend, and serves the `pages_to_discard` as zeros. In the
   background, it fetches the pages the guest has not asked for yet.
1. When nothing is left to fetch, shut the source down. Until then, keep it
   paused and its memfd untouched.

## The handshake

This section and the next are reference material for writing a backend.

Firecracker describes guest memory to the backend in a single message. It is the
message a page fault handler gets with `backend_type: Uffd`; only the attached
file descriptors differ.

The message is sent once guest memory is set up and before any vCPU runs:

- on a boot, as the last step of `InstanceStart`, or of starting with
  `--config-file`;
- on a restore, during `PUT /snapshot/load`, or during `PUT /snapshot/prepare`
  when there is one.

If Firecracker cannot connect to the backend, that request fails. A failed
`InstanceStart` can be retried. If anything fails after the message was sent,
Firecracker exits and the backend sees its connection close. The one exception
is a snapshot that does not fit a [prepared](#preparing-a-restore-ahead-of-time)
microVM: the load is rejected, and the backend stays connected.

### The socket

The backend listens on a `SOCK_STREAM` Unix domain socket, and Firecracker
connects to `backend_path` (relative to its chroot when jailed).

After the message, Firecracker neither reads nor writes the socket, but keeps it
open until it exits. The backend can use the connection to learn Firecracker's
PID (`SO_PEERCRED`) and to notice that Firecracker exited (the connection
closes).

### The message

The message is one `sendmsg`: a JSON array, with the file descriptors attached
as `SCM_RIGHTS` data. Read it with one `recvmsg`. The payload is a few hundred
bytes and there are at most two descriptors. Do not wait for end of file, which
only comes when Firecracker exits.

The array has one entry per guest memory region, in guest address order:

```json
[
  {
    "base_host_virt_addr": 140160296779776,
    "size": 3221225472,
    "offset": 0,
    "page_size": 4096,
    "page_size_kib": 4096
  },
  {
    "base_host_virt_addr": 140163518005248,
    "size": 1073741824,
    "offset": 3221225472,
    "page_size": 4096,
    "page_size_kib": 4096
  }
]
```

| Field                 | Meaning                                                                                                     |
| :-------------------- | :---------------------------------------------------------------------------------------------------------- |
| `base_host_virt_addr` | Where the region is in Firecracker's address space. Page fault events use this address; the memfd does not. |
| `size`                | Size of the region in bytes.                                                                                |
| `offset`              | Where the region starts in the memfd. It is the same offset as in a memory snapshot file.                   |
| `page_size`           | Page size in bytes: 4096, or 2097152 (2 MiB) with hugetlbfs.                                                |
| `page_size_kib`       | Deprecated copy of `page_size`. The value is in bytes despite the name. Will be removed in 2.0.             |

The regions are the guest's physical memory regions (more than one when memory
extends past an MMIO gap), plus the virtio-mem hotplug region if there is one,
whether plugged or not. They sit one after the other in the memfd, and their
sizes add up to the size of the memfd.

### The file descriptors

| How the microVM was started                      | fds received    |
| :----------------------------------------------- | :-------------- |
| `snapshot/load` with `backend_type: File`        | N/A, no socket  |
| `snapshot/load` with `backend_type: Uffd`        | `[uffd]`        |
| `snapshot/load` with `backend_type: SharedMemfd` | `[uffd, memfd]` |
| At boot with `machine-config.mem_backend`        | `[memfd]`       |
| At boot without `machine-config.mem_backend`     | N/A, no socket  |

`PUT /snapshot/prepare` attaches what the load would have. The userfaultfd
always comes first and the memfd always comes last. This order is part of the
API. The backend knows how the microVM was started, so it should check that it
received exactly the descriptors it expects.

The userfaultfd is registered on every region in missing-page mode, with
`remove` events enabled.
[The page fault handler document](handling-page-faults-on-snapshot-resume.md)
explains how to serve it.

## Working with the memfd

The memfd holds all of guest memory, laid out like a full memory snapshot file.
Firecracker maps it `MAP_SHARED`, so the backend and the guest see the same
bytes.

- It is shmem, or hugetlbfs when the microVM uses 2 MiB pages.
- It cannot be resized (it is sealed), but it can be written, and holes can be
  punched in it. Firecracker punches holes itself when the guest gives memory
  back (balloon, free page reporting, virtio-mem unplug).
- Firecracker keeps its own descriptor, so guest memory stays valid if the
  backend exits.

### After a boot

The memfd already holds the boot payload (kernel, initrd, command line, boot
structures) when the backend receives it. From then on the guest fills it. The
backend can read and write it freely: a write changes what the guest sees.

### After a restore

The backend does what a UFFD page fault handler does, and can use the memfd on
top of that.

**Serve page faults.** Guest memory starts empty, and the backend fills it from
the snapshot's memory file:

1. Wait for an event on the userfaultfd.
1. On a page fault, find the region that contains the faulting address, and copy
   the page from the memory file, at `offset + (address - base_host_virt_addr)`,
   with `UFFDIO_COPY`.
1. On a `remove` event, handle it as
   [the page fault handler document](handling-page-faults-on-snapshot-resume.md)
   describes.

The backend can also populate pages before the guest asks for them, with
`UFFDIO_COPY` as well.

**Use the memfd.** Once a page is populated, it is in the memfd, at the same
offset as in the memory file. The backend can read and write it there, as after
a boot.

**Leave unpopulated pages to the userfaultfd.** A page that is not populated yet
is a hole in the memfd. Populate it with `UFFDIO_COPY`, never by writing the
memfd or by touching it through a mapping of your own: that fills the hole
without the userfaultfd knowing. The guest then reads the wrong content, or a
thread waiting on a fault for that page is never woken up. For the same reason,
do not copy the whole memory file into the memfd.

## Huge pages

Guest memory is a `MAP_SHARED` mapping, and page faults on it are somewhat
slower than on anonymous memory. Hugetlbfs (`huge_pages: 2M`) removes almost all
of that cost. Transparent huge pages remove only part of it, and only if the
host's `shmem_enabled` setting allows them.

On a restore, transparent huge pages are unsafe on hosts before Linux 6.4.
`khugepaged` can collapse a 2 MiB range of the memfd that is only partly
populated and fill the missing pages with zeros, so the guest reads zeros
without a page fault. This was
[fixed](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ac492b9c70cac4d887e9dce4410b1d521851e142)
in Linux 6.4 and not backported to 5.10 or 6.1. On such hosts, for a restore
with `SharedMemfd`:

- do not restore with `huge_pages` set to `Transparent`;
- keep `shmem_enabled` at `never` or `advise`;
- do not `madvise(MADV_HUGEPAGE)` a mapping of the memfd in the backend.

## Example backend

The example handlers in
[`src/firecracker/examples/uffd/`](../../src/firecracker/examples/uffd/) accept
every combination of [file descriptors](#the-file-descriptors). They recognise
the memfd as a regular file, which a userfaultfd is not. A handler started as
`<handler> <socket path>`, without a memory file, is the backend of a boot.

By default the handlers only hold on to the memfd. Started with
`--control-sock <path>`, they also take requests on that socket: to apply a
response of the snapshot requests to a memory file, and to play either side of a
post-copy migration. Calling the Firecracker API and passing the responses on is
up to you.

## Limitations

- **No restore from a file with sharing.** On a restore with `SharedMemfd`,
  memory is always populated through the userfaultfd.
- **Firecracker does not watch the backend.** If the backend of a boot dies, the
  microVM keeps running. If the backend of a restore dies, nobody serves page
  faults: the next fault blocks the thread that takes it, a vCPU or one of
  Firecracker's own. A full snapshot then hangs on the first page that is not
  populated (a diff snapshot only reads pages that are already there, and still
  works), and discards (balloon, free page reporting, virtio-mem unplug) block
  until someone reads the `remove` event.
- **Diff snapshots miss what the backend writes.** With `track_dirty_pages`,
  dirty page tracking only sees writes made by the guest and by Firecracker. If
  the backend writes guest memory, take full snapshots, or leave
  `track_dirty_pages` disabled: diff snapshots then include every page present
  in the memfd. The same goes for `PUT /snapshot/dirty-pages` and `Backend`
  snapshots.
- **A full snapshot after a boot allocates all of guest memory.** Firecracker
  reads every page through its mapping of the memfd, and reading a page the
  memfd does not hold (one the guest never touched or gave back) allocates it.
  Host memory usage grows to the full size of guest memory, charged to
  Firecracker's memory cgroup, and the memfd has no holes left. After a restore,
  a full snapshot faults every page in through the backend instead, as it does
  with `Uffd`.
- **No vhost-user hotplug after a restore.** A vhost-user server would map the
  memfd without the userfaultfd and read pages that are not populated yet as
  zeros.
- **Memory accounting is split.** Pages populated with `UFFDIO_COPY` are charged
  to Firecracker's memory cgroup. Pages the backend allocates by writing the
  memfd, or through a mapping of its own, are charged to the backend's.
- **The backend's descriptor keeps guest memory allocated** after Firecracker
  exits, until the backend closes it. A handler written for `Uffd` that expects
  a single descriptor may still get the memfd installed in its file descriptor
  table (it depends on the control message space its `recvmsg` provides).
  Receive both descriptors, and close the memfd if you do not use it.
- **Without `track_dirty_pages`, the host must not swap.**
  `PUT /snapshot/dirty-pages` and `Backend` snapshots then tell a page with
  content from a hole by asking the kernel whether it is in memory, and a
  swapped-out page looks like a hole. Diff snapshots have the same requirement.
- **No `dirty-pages` or `Backend` snapshot after hot-plugging a passthrough or
  vhost-user device**, until a `Full` snapshot is taken: such devices write
  guest memory without Firecracker seeing it. Diff snapshots have the same
  restriction.
- **Not for Nitro Sandboxes.** A [Nitro Sandbox](../nitro-sandboxes/README.md)
  rejects `mem_backend` at `InstanceStart`: its guest memory is donated by the
  Nitro Enclaves driver.
- **Jailer:** the jailer isolates Firecracker, not the backend. Isolating the
  backend is up to you. The `fsize` resource limit must cover the whole memfd,
  at boot and on a restore. See [the jailer document](../jailer.md).
