# Unbound Security Addons

[Unbound](https://nlnetlabs.nl/projects/unbound/about/) is my validating, recursive,
caching DNS resolver of choice, that I run as central piece of my infrastructure. It
allows me to use blocklists I generate with my [unbound-blocklist-generator](https://github.com/sateffen/unbound-blocklist-generator),
and prevent any malicious DNS resolutions, while ensuring DNSSEC for all domains.
It's quick and very reliable. If you are still unsure whether CoreDNS, Bind, PowerDNS
or Unbound are for you, check it out - it's available on all relevant distros.

## systemd

Arch Linux provides Unbound with upstream systemd config, which configures a lot of
security directives already, so I don't need to provide any extension. You can find
the upstream one [in the unbound github repository](https://github.com/NLnetLabs/unbound/blob/master/contrib/unbound.service.in). It's the same as Arch Linux provides.

## AppArmor

This is a minimalistic AppArmor profile that ensures Unbound works well, while mirroring
the systemd configuration - mostly. The upstream systemd configuration grants Unbound
the capability `net_admin` which is not necessary for Unbound as far as I know. Checking
upstream SELinux policies I couldn't find any, that grant this capability as well. To make
this difference obvious I've added an explicit `deny` statement for that capability. If I
detect any problems in future, it might change, but until then let's keep the principal of
least privilege.

> [!IMPORTANT]
> unbound is only allowed to listen on port 5353, and send DoT (DNS over TLS) requests to
> port 853. If you have a different setup, this will block you!
