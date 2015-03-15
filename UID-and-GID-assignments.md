These are recommended UID/GID mappings for DroboApps.

| User | UID | GID | Note |
|------|-----|-----|------|
| root | 0 | 0 | Default account on DroboFS and Drobo5N |
| bin | 1 | 1 |  |
| daemon | 2 | 2 |  |
| sys | - | 3 |  |
| adm | - | 4 |  |
| tty | - | 5 |  |
| disk | - | 6 |  |
| lp | - | 7 |  |
| mem | - | 8 |  |
| kmem | - | 9 |  |
| wheel | - | 10 |  |
| syslog | 15 | 15 |  |
| apache | 20 | 20 |  |
| apache2 | 21 | 21 |  |
| lighttpd | 22 | 22 |  |
| nginx | 23 | 23 |  |
| tomcat | 25 | 25 |  |
| tomcat7 | 26 | 26 |  |
| mail | - | 30 |  |
| postfix | 32 | 32 |  |
| postdrop | 33 | 33(99) |  |
| dovecot | 35 | 35 |  |
| dovenull | 36 | 36 |  |
| mysql | 40 | 40 | Used by MySQL |
| postgres | 41 | 41 |  |
| sshd | 50 | 50 | Used by OpenSSH (created if default not available) |
| ldap | 51 | 51 |  |
| rsyncd | 52 | 52 |  |
| proftpd | 60 | 60 |  |
| vsftpd | 61 | 61 |  |
| clamav | 70 | 70 |  |
| amavis | 71 | 71 |  |
| nobody | 99 | 99 | Default account on DroboFS and Drobo5N |
| avahi | 100 | 100 | Default account on DroboFS and Drobo5N |
| sshd | 103 | 99 | Default account on Drobo5N |
| public | - | 200 |  |
| media | - | 201 |  |
| nzbget | 300 | - |  |
| sabnzbd | 301 | - |  |
| sickbrd | 302 | - |  |
| couchpot | 303 | - |  |
| headphon | 304 | - |  |
| lazylibr | 305 | - |  |
| trmssion | 310 | - |  |
| rtorrent | 311 | - |  |
| vmail | 5000 | 5000 |  |

## References

 * http://www.linuxfromscratch.org/blfs/view/svn/postlfs/users.html
 * https://wiki.archlinux.org/index.php/DeveloperWiki:UID_/_GID_Database
 * http://toaster.godshell.com/index.php/Standards/UidGid
 * http://slackbuilds.org/uid_gid.txt