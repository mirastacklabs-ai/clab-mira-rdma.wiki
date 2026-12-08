# Install

The labs need a Linux kernel with soft-RDMA that works across network namespaces (rxe: kernel 7.1 or newer). Pick the
path for your machine:

| You have | Read |
|---|---|
| macOS on Apple Silicon | [macOS (Colima VMs)](Install-macOS-Colima-VMs) |
| Linux (amd64 or arm64) | [Linux (native)](Install-Linux-native) |
| Windows | Not supported. |

Whatever the platform, you install two things: the lab host (a VM or your own Linux) and the `mira` command. The
[quick path](Getting-started) shows the whole sequence on one page, including how to download and verify a
prebuilt `mira`. When something fails, see [Troubleshooting](Troubleshooting); version pins are in
[Compatibility](Compatibility).
