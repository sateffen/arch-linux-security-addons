# BOINC Security Addons

[BOINC](https://boinc.berkeley.edu/) is a useful system for donating compute power
to projects that matter, like the [World Community Grid](https://worldcommunitygrid.org/),
but at the same time it's kind of a risk, as it downloads and executes third party
code. I firmly believe in open research like the WCG and hope to support researchers
in finding cures for things like cancer, ebola or aids, but at the same time I don't
want to endanger my system. So, just to make sure my system stays safe, I add some
sandbox around the boinc-client to ensure that it does what it's supposed to do:
Research.

> [!NOTE]
> This config is especially for the `boinc-client`, which is part of the `boinc`
> package, as well as the `boinc-nox` package.

## systemd

The systemd config adds a lot of security directives, that limit visibility into
the system, as well as read and write access. The World Community Grid works well
with this configuration, I assume others do as well.

## AppArmor

At the moment I don't use an AppArmor profile for BOINC, as there are still some
problems to solve. systemd provides a very valuable protection, but at some point
I hope I can provide a working profile.
