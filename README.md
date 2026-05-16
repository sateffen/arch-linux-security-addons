# Arch Linux Security Addons

This repository contains additional configuration files for different services,
providing additional layers of security. These configuration files do not replace
any existing ones, but add on top.

> [!IMPORTANT]
> These configuration files are based on my use cases, which might be different
> from yours. If anything breaks, it's up to you to fix it.

## Installation

Each folder in this repository is one package, providing their own PKGBUILD files.
You can simply switch to the corresponding folder using `cd` and use `makepkg` to
actually build your package. Afterwards you can use `pacman -U` to install them.

AppArmor is an optional dependency, because it needs more steps to setup then just
installing it. For more details see [the Arch Linux Wiki](https://wiki.archlinux.org/title/AppArmor).

> [!NOTE]
> You can use `makepkg -cCd` to build these packages. `-cC` tells makepkg to clean
> up when its finished, and `-d` ignores dependencies (in case you don't have these
> tools installed on your current machine - here it's fine).

If you are not using Arch Linux you can copy the corresponding source-files into
your filesystem.

## Defense in depth

Linux already provides Discretionary Access Control (DAC) out of the box, so file
permissions, user/group ownership, and capabilities. This is a solid foundation,
but not enough on its own, because a lot of services get started as root, defeating
DAC entirely. Additionally, even if your service is running as user there might be
some privilege escalation bug to gain root-access, so DAC alone might not be enough
to keep your system secure.

To ensure security, we add other layers on top: Systemd sandboxing restricts what
a service can see and do at the kernel level, while AppArmor enforces a strict
allowlist of what it may access. Together these systems limit the blast radius in
case something happens, because even if a process is root, systemd and AppArmor
will restrict what it can do (so your process is root in name, but not in skill).
Additionally they can prevent some exploits entirely with mechanisms like systemd's
`MemoryDenyWriteExecute=yes` as example.

Each layer adds some checks from a different perspective, making sure to protect
you even if one layer (application, DAC, systemd, AppArmor) has a bug. Neither
replaces the other, but the combination is what makes the difference.

## systemd

systemd is not only a nice service manager, but can act as a security layer as well.
To achieve this, you can add a number of directives to your unit file that configure
the environment and privileges your service operates under.

Common hardening options include restricting filesystem access with `ProtectSystem`
and `PrivateTmp`, limiting kernel capabilities with `CapabilityBoundingSet`, or
isolating the service's network access entirely. systemd applies these restrictions
at the kernel level via namespaces and cgroups, making them reliable and hard to
bypass from within the service. For example, `MemoryDenyWriteExecute=yes` prevents
a process from allocating executable memory, which is often used in remote-code-
execution (RCE) exploits, even if it runs as root.

To get an overview of how well a service is sandboxed you can either use
`systemctl cat <service>` and examine the unit-file, or
`systemd-analyze security <service>` to see which options are already in place
and which are missing.

> [!NOTE]
> When using `systemd-analyze security <service>` it will show you a score indicating
> the exposure-level of your service. Even though it's tempting to get it as low
> as possible, you have to keep in mind that your service will need some privileges
> to actually work.

## AppArmor

AppArmor is a Linux Security Module (LSM) that enforces mandatory access control
(MAC) policies on a per-process basis. Instead of relying on what a process
*should* do, AppArmor defines exactly what it *is allowed* to do: which files it
can read or write, which capabilities it may use, and which network operations
it can perform.

This is especially useful for services exposed to the internet. Even if an
attacker exploits a vulnerability in e.g. nginx or unbound, the AppArmor profile
prevents the process from reaching anything outside its defined scope — limiting
the blast radius significantly.

Profiles can operate in two modes: `enforce` (blocks disallowed actions) and
`complain` (logs them without blocking), the latter being useful for developing
or testing new profiles.

> [!NOTE]
> The alternative to AppArmor is SELinux, which offers more fine-grained control
> but is significantly more complex to set up and maintain. AppArmor is simple to
> setup on Arch Linux, and provides strong protection while being simple to
> configure as well.

# Disclaimer

I use these configurations in my private homelab. They should work for you as well,
but they might not. In case they don't, you might need to troubleshoot them yourself.
