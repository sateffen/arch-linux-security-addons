# nginx Security Addons

[nginx](https://nginx.org/) is an open-source HTTP-server as well as reverse-proxy
implemented in C. It is highly efficient, well maintained and used by a lot of people.
Because of its popularity, a lot of people search for security issues in nginx -
good and bad actors. As nginx is often exposed to the internet, we have to ensure
it is actually limited in what it can do, but the default Arch Linux nginx setup is
quite barebone, and a lot of people operate nginx as root by default (nginx drops
its own user if configured, but it still starts as root usually).

> [!NOTE]
> If you are looking for an alternative to nginx you should checkout [caddy](https://caddyserver.com/).
> It is a simple to configure, well working alternative with a lot of focus on
> security and reliablity.

## systemd

The systemd configuration is actually copied from [linux-audit.com](https://linux-audit.com/systemd/hardening-profiles/nginx/).
I started out writing my own config, but linux-audit did that research already,
explaining each option as well, so I'd just create a copy at the end anyway. If
you want to learn more about systemd security options or details about why nginx
needs certain options set, head to them - you won't find a better explanation!

> [!NOTE]
> I added `/var/lib/nginx` as ReadWritePath (stated in the customizations as well)
> because otherwise uploads don't work with services like forgejo as example. 

## AppArmor

As second layer we add more limits to nginx by applying a proper AppArmor profile.
This profile cuts down what nginx can do and see quite a lot, but it cuts down
more than you expect! To solve this you most likely have to add your own "local"
addition to the profile. Don't worry, the profile is prepared for that. To do so
you can create the file `/etc/apparmor.d/local/usr.bin.nginx` and add any extensions
there. In example, if you want to add the permission to read files from `/etc/ssl`
you have to add a line like `/etc/ssl/{,**} r`, this allows nginx to read all files
in that folder. You don't have to add anything else to the file, as AppArmor will
embed the contents into the other profile automatically.

> [!IMPORTANT]
> You have to add the local profile for all things nginx should see additionally,
> so not only TLS certificates, but static-files nginx should serve as well.
