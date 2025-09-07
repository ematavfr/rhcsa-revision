# RHCSA RHEL 9 - Fiche de Révision Express

## Scripts & CLI

- Utiliser #!/usr/bin/bash en shebang.
- Boucles for, if/else, test [[ ]], variables.
- Redirections >, >>, 2> et grep avec regex (^, $, []).

## Planification

- at now +10min, atq, atrm.
- crontab -e : */5 * * * * cmd.
- systemd timers : *.timer + *.service, vérifier avec systemctl list-timers.

## Journaux

- journalctl -u sshd, -p err, --since -10min.
- Activer persistance : mkdir /var/log/journal + Storage=persistent dans journald.conf.
- rsyslog : /etc/rsyslog.d/custom.conf → *.debug /var/log/debug.log.

## SELinux

- getenforce, setenforce 0/1, restorecon -Rv /dir.
- chcon pour temporaire, semanage fcontext pour permanent.
- setsebool -P httpd_can_network_connect on.

## Stockage

- fdisk pour petits disques (MBR), parted pour GPT et >2To.
- pvcreate, vgcreate -s 16M datavg /dev/vdc1, lvcreate -n datalv -l 250 datavg.
- mkfs.xfs /dev/datavg/datalv, mount + /etc/fstab.
- Swap : mkswap /dev/vg/swaplv && swapon.

## VDO

- dnf install vdo kmod-kvdo.
- vdo create --name=vdo1 --device=/dev/vdb --vdoLogicalSize=50G.
- mkfs.xfs /dev/mapper/vdo1, vdostats --human-readable.

## Stratis

- dnf install stratisd stratis-cli, systemctl enable --now stratisd.
- stratis pool create pool1 /dev/vdb.
- stratis filesystem create pool1 fs1, mount /stratis/pool1/fs1 /mnt.

## Sécurité réseau

- firewall-cmd --add-service=http --permanent && firewall-cmd --reload.
- semanage port -a -t http_port_t -p tcp 8080.
- Toujours vérifier avec ss -tlnp.

## Boot & Récupération

- Changer cible : systemctl set-default multi-user.target.
- Réinitialiser mot de passe root : rd.break, mount -o remount,rw /sysroot, chroot /sysroot, passwd root.

## Containers Podman (root)

- podman run -d --name web -p 8080:80 httpd.
- podman exec -it web /bin/bash, podman generate systemd --name web > /etc/systemd/system/web.service.
- systemctl enable --now web.service.

## Containers Podman (user alice)

- Arborescence : /home/alice/.config/containers/ et /home/alice/.config/systemd/user/.
- Créer un site : /home/alice/webcontent/html/index.html avec permissions correctes.
- podman run --name web -v /home/alice/webcontent/html:/var/www/html:Z -p 8080:80 httpd.
- podman generate systemd --user --name web > ~/.config/systemd/user/web.service.
- systemctl --user enable --now web.service.

## ACL (cas alice)

- setfacl -m u:bob:rwX /home/alice/webcontent/html.
- getfacl /home/alice/webcontent/html pour vérifier.
- Bonnes pratiques : toujours combiner ACL + chmod de base, ne jamais s’appuyer uniquement sur ACL.

