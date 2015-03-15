# Template for SSH server

This advertises the URL `ssh://your.drobo.ip.here:22/`

```
<?xml version="1.0" standalone='no'?>
<!DOCTYPE service-group SYSTEM "avahi-service.dtd">
<service-group>
  <name replace-wildcards="yes">%h</name>
  <service>
    <type>_ssh._tcp</type>
    <port>22</port>
  </service>
</service-group>
```

# Template for SFTP server

This advertises the URL `sftp://your.drobo.ip.here:22/`

```
<?xml version="1.0" standalone='no'?>
<!DOCTYPE service-group SYSTEM "avahi-service.dtd">
<service-group>
  <name replace-wildcards="yes">%h</name>
  <service>
    <type>_sftp-ssh._tcp</type>
    <port>22</port>
  </service>
</service-group>
```

# Template for HTTP web interface

This advertises the URL `http://your.drobo.ip.here:80/%PATH%/`

```
<?xml version="1.0" standalone='no'?>
<!DOCTYPE service-group SYSTEM "avahi-service.dtd">
<service-group>
  <name>%NAME% web interface</name>
  <service>
    <type>_http._tcp</type>
    <port>80</port>
    <txt-record>path=/%PATH%/</txt-record>
  </service>
</service-group>
```

=Template for NFS shares=

This advertises the URL `nfs://your.drobo.ip.here:2049%PATH%`
(`%PATH%` must include the leading `/`)

```
<?xml version="1.0" standalone='no'?>
<!DOCTYPE service-group SYSTEM "avahi-service.dtd">
<service-group>
  <name replace-wildcards="yes">%SHARENAME% NFS Share on %h</name>
  <service>
    <type>_nfs._tcp</type>
    <port>2049</port>
    <txt-record>path=%PATH%</txt-record>
  </service>
</service-group>
```
