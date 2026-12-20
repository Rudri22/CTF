# Lab and machine progress

## Metasploitable

| Service | What I verified | Defensive takeaway |
| --- | --- | --- |
| NFS, TCP 111 and 2049 | A read-only client mount exposed the server's root filesystem. The export configuration allowed broad access and disabled root squashing. | Export only the intended directory, restrict clients, and retain root squashing. A read-only client mount says nothing about the server's write policy. |
| SMB, TCP 139 and 445 | Anonymous login allowed listing some shares. The temporary-files share was readable, while other shares denied access. Server-reported Samba version and Nmap's broad version range differed in precision. Root access was documented in a separate test. | Review anonymous access per share and verify the installed package version independently of banners. |
| Telnet, TCP 23 | The console showed an ordinary user session. Administrative permissions were confirmed separately. | Disable cleartext remote access and limit administrative delegation. |
| Legacy R services, TCP 512–514 | A remote identity check returned the same ordinary account. A missing local client prevented a second test. | A client-side error cannot establish the server's security posture. Remove unused legacy services. |
| VNC, TCP 5900 | Authentication succeeded, and I reported root desktop access. | Restrict VNC to a management network and audit the account running the session. |
| MySQL, TCP 3306 | A legacy TLS mismatch interrupted the first connection. I later reached the database console and inspected the available schemas. | Upgrade incompatible servers and require modern TLS. A database role by itself does not establish the OS identity. |

## Web and host practice

| Machine | Progress recorded | Lesson |
| --- | --- | --- |
| VulnOSv2 | Discovered the application beneath a web subdirectory, identified database exposure, reached a user session, and later verified a second Linux identity. | Treat web, database, and OS identities as separate. A loopback listener can matter even when an external scan cannot see it. |
| Stapler | Verified anonymous FTP, found a web application on a nonstandard HTTPS port, and reached the WordPress dashboard. The plugin installer asked for separate filesystem credentials. | Preserve the scheme, hostname, port, and application base path. A dashboard session proves application access. |
| DC-1 | Verified the initial web process identity as `www-data`. | Record user identity as soon as a session opens. |
| DC-2 | Resolved the application hostname, confirmed WordPress, and later collected evidence of a second OS account and a broad delegated permission. | Record hostname resolution and OS privileges separately. |
| SSH-key practice machine | Identified a recovered artifact as key material, resolved a local format issue, and documented separate delegated permissions for two users. | Validate file format before troubleshooting network authentication. Revoke any key exposed through a web service. |

Missing evidence is left open in this log. Practice environments and exam environments are tracked separately.
