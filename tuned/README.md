# tuned Security Addons

[tuned](https://github.com/redhat-performance/tuned) is a useful utility, that
reconfigures your kernel in a way that matches your desired usage profile. In
my case, I use it to apply `throughput-performance` profile to my servers, which
actually raises performance by a measurable amount. When executing BOINC those
percentages add up, and actually create more results per day.

tuned runs as root, because it needs quite a lot permissions to reconfigure your
system or observe the workloads on the system... This is not good, but what can
you do? Well, we can at least limit the process as much as possible, especially
because tuned is reachable via dbus.

> [!NOTE]
> To my future self: some information is difficult to find, but you can check
> [Fedoras SELinux policies](https://github.com/fedora-selinux/selinux-policy/blob/rawhide/policy/modules/contrib/tuned.te)
> and derive stuff from there (there is a tuned.fc and tuned.if as well).

## systemd

The systemd config adds a lot directives preventing tuned from reading or writing
things, that it doesn't need to work with. tuned works well, you can change profiles
and stuff, and everything should work out.
