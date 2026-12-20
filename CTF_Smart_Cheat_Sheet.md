# CTF Smart Cheat Sheet - Zero to User Foothold

> Only use this against your assigned CTF VM. This guide ends at a confirmed user foothold. Privilege escalation is intentionally excluded. The commands below follow the tool patterns used in your lectures and Labs 1-10.

> **Course-command version:** Start with [CTF_Lab_Command_Playbook.md](CTF_Lab_Command_Playbook.md). It follows Labs 1-10 directly and avoids the expanded command variants in this older reference.

## Use it with Ctrl+F

Start at `[00] START`. Every card has **Run**, **Look for**, and **Then go to**. Search a label with Ctrl+F instead of reading every section.

| Need | Search |
|---|---|
| Start, folders, variables | `[00] START` |
| Network/VM issue | `[01] CONNECTIVITY` |
| Unknown target IP | `[02] HOST DISCOVERY` |
| Port scan | `[03] PORT SCAN` |
| Read Nmap result | `[04] NMAP RESULT` |
| Get versions | `[05] SERVICE VERSION` |
| Choose service branch | `[06] SERVICE ROUTER` |
| Website, redirects, vhosts | `[10] WEB START` |
| Fuzz paths and read robots.txt | `[11] WEB CONTENT` |
| Browser DevTools and Burp | `[12] BURP DEVTOOLS` |
| Parameter/upload/input decision | `[13] WEB VULN PATH` |
| DNS | `[20] DNS` |
| SMB | `[21] SMB` |
| FTP | `[22] FTP` |
| SSH | `[23] SSH` |
| Credential/hash clue | `[24] PASSWORD HASH` |
| Nuclei/Nikto/WPScan | `[30] VULN VALIDATION` |
| Product/CVE lead | `[31] RESEARCH` |
| Validated Metasploit route | `[32] METASPLOIT` |
| Successful initial access | `[40] USER FOOTHOLD` |
| Stuck | `[90] STUCK` |
| Notes/report proof | `[95] EVIDENCE` |

---

## [00] START - make one clean workspace

**Run in Kali.** Replace the target IP once you know it.

```bash
export TARGET='TARGET_IP'
export TARGET_HOST='TARGET_HOSTNAME_IF_ANY'
export WORK="$HOME/ctf-$(date +%F)"
mkdir -p "$WORK"/{scans,web,services,notes,loot}
cd "$WORK"
printf 'Target: %s\nStarted: %s\n' "$TARGET" "$(date -Is)" | tee notes/00-start.txt
```

**Look for:** a folder containing `scans`, `web`, `services`, `notes`, and `loot`.

**Then go to:** `[01] CONNECTIVITY`.

**Save:** target IP, hostname, Kali IP, VM network mode, and the filename of every result.

---

## [01] CONNECTIVITY - does Kali have a route?

```bash
ip -br address
ip route get "$TARGET"
ping -c 2 "$TARGET"
```

| If you see | Meaning | Then |
|---|---|---|
| `via ... dev eth0` or expected interface | Kali has a route | `[03] PORT SCAN` |
| `Network is unreachable` | Wrong VM adapter/subnet | Fix VM networking, then rerun this card |
| Ping replies | ICMP works | `[03] PORT SCAN` |
| Timeout / packet loss | ICMP may be blocked | `[03] PORT SCAN` anyway |

Do not spend time trying to fix ping. A CTF VM can be alive with ICMP blocked.

---

## [02] HOST DISCOVERY - only if you do not know the IP

If the project gives you an IP, skip this card.

```bash
ip -br address
sudo arp-scan -l | tee scans/host-arp.txt
fping -g 192.168.56.0/24 -a 2>/dev/null | tee scans/host-fping.txt
sudo netdiscover -r 192.168.56.0/24 | tee scans/host-netdiscover.txt
```

If ARP discovery does not fit the assigned VM network, scan only the assigned range:

```bash
nmap -sn 192.168.56.0/24 -oN scans/host-discovery.txt
```

Replace `192.168.56.0/24` with the subnet shown by your own Kali interface. These are the ARP, fping, netdiscover, and Nmap host-discovery patterns from Lab 6.

**Look for:** the VM IP, hostname, or MAC evidence that identifies the target.

**Then:** set `TARGET='FOUND_IP'`, record why it is the correct target, and go to `[03] PORT SCAN`.

---

## [03] PORT SCAN - create the service map

Run a complete TCP scan once. It decides what you try next.

```bash
nmap -p- -Pn -oA scans/01-all-tcp "$TARGET"
grep -E '^[0-9]+/tcp[[:space:]]+open' scans/01-all-tcp.nmap
PORTS=$(awk '/^[0-9]+\/tcp[[:space:]]+open/ {split($1,a,"/"); print a[1]}' scans/01-all-tcp.nmap | paste -sd, -)
printf 'OPEN_TCP_PORTS=%s\n' "$PORTS" | tee notes/01-open-ports.txt
```

| If you see | Meaning | Then |
|---|---|---|
| One or more `open` ports | A service accepted a connection | `[05] SERVICE VERSION` |
| `closed` | Host responded, no listener on that port | Record it and continue |
| `filtered` | A filter prevented a decisive answer | Record it and continue with confirmed ports |
| `Host seems down` | No useful response | Recheck target and `[01] CONNECTIVITY` |
| No open ports after `-p-` | Likely wrong target or filtered host | `[90] STUCK` |

`-Pn` stops Nmap from relying on ping before scanning.

---

## [04] NMAP RESULT - what each row means

```text
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.5
80/tcp   open  http    Apache httpd 2.4.41
445/tcp  open  microsoft-ds Samba smbd 4.13.17
```

Copy every row as **port / transport / state / protocol / observed product-version**.

- `open` means the service answered. It does not mean vulnerable.
- `ssh`, `http`, and `microsoft-ds` are protocol classifications.
- The version is a lead. Validate it before claiming a CVE.

**Then go to:** `[05] SERVICE VERSION`.

---

## [05] SERVICE VERSION - collect the clues that choose the branch

```bash
nmap -sV -O -Pn -p "$PORTS" -oA scans/02-services "$TARGET"
```

If `PORTS` is empty, enter the values manually, for example:

```bash
PORTS='22,80,445'
```

**Look for:** web titles/redirects, product versions, TLS certificate names, FTP banners, SMB workgroup/share clues, DNS names, and default-script output.

If port 80 is open and you need focused HTTP script evidence from Lab 6:

```bash
nmap "$TARGET" --script=http* -p80 -oN scans/http-scripts.txt
```

**Then go to:** `[06] SERVICE ROUTER`.

**Save:** the complete output and a table with `port | protocol | product/version | evidence file | next step`.

---

## [06] SERVICE ROUTER - use the open port to choose the next command

| You found | Then go to | Goal |
|---|---|---|
| HTTP/HTTPS or ports 80, 443, 8080, 8000, 3000 | `[10] WEB START` | Find app, paths, inputs, and clues |
| DNS / port 53 | `[20] DNS` | Learn names and relationships |
| SMB/Samba / ports 139, 445 | `[21] SMB` | Find share names and access |
| FTP / port 21 | `[22] FTP` | Read banner and accessible files |
| SSH / port 22 | `[23] SSH` | Record version and wait for a valid clue |
| Multiple services | Work confirmed evidence branches in parallel | Start with web and readable files |

---

## [10] WEB START - identify the actual application

Set the scheme and port from the Nmap result.

```bash
export WEB_PORT='80'
export SCHEME='http'
export BASE="$SCHEME://$TARGET:$WEB_PORT"
curl -sS -D web/01-home.headers -o web/01-home.body "$BASE/"
sed -n '1,25p' web/01-home.headers
head -n 40 web/01-home.body
```

| If you see | Copy this value | Then |
|---|---|---|
| `200 OK` | Title, app name, links, forms | `[11] WEB CONTENT` |
| `301/302` and `Location: /portal/` | Exact Location path | Request `"$BASE/portal/"`, then `[11] WEB CONTENT` |
| Redirect to hostname | Hostname plus path | Add the CTF hostname to `/etc/hosts`, retry with hostname |
| `401` | `WWW-Authenticate`, realm, endpoint | Record. Find a legitimate CTF credential clue elsewhere |
| `403` | URL, headers, baseline body | `[11] WEB CONTENT` |
| TLS error | Certificate subject/SAN | Use the expected CTF hostname; `curl -k` only to inspect self-signed lab services |

### Virtual host branch

If Nmap or a certificate reveals `app.ctf.local`:

```bash
echo "$TARGET app.ctf.local" | sudo tee -a /etc/hosts
export BASE="http://app.ctf.local:$WEB_PORT"
curl -sS -D web/02-vhost.headers -o web/02-vhost.body "$BASE/"
```

**Save:** URL, status, title, `Server`, `Location`, cookies, forms, comments, and links.

---

## [11] WEB CONTENT - map paths before testing inputs

```bash
for path in robots.txt sitemap.xml security.txt .git/HEAD; do
  printf '\n### /%s\n' "$path"
  curl -sS -i "$BASE/$path" | tee "web/${path//\//_}.txt"
done
```

Get a missing-path baseline before trusting a fuzzer:

```bash
RANDOM_PATH="does-not-exist-$RANDOM-$RANDOM"
curl -sS -i "$BASE/$RANDOM_PATH" | tee web/baseline-missing.txt
```

Then enumerate content with the CTF-approved wordlist:

```bash
ffuf -u "$BASE/FUZZ" -w /usr/share/seclists/Discovery/Web-Content/common.txt \
  -mc all -fc 404 -of json -o web/ffuf-common.json
```

| If you see | Meaning | Then |
|---|---|---|
| Path in `robots.txt` | Direct clue | Request it and preserve response |
| Many same-size `200` results | Likely wildcard/missing page | Filter ffuf by size/words/lines and rerun |
| Login page | Useful request/response evidence | `[12] BURP DEVTOOLS` |
| Upload form | Server-side validation is relevant | `[13] WEB VULN PATH` |
| `admin`, backup, config, API docs, `.git` | High-value evidence path | Open manually, preserve request/response |
| WordPress/CMS clue | Version/plugin/theme evidence | `[30] VULN VALIDATION` |

---

## [12] BURP DEVTOOLS - capture one normal request first

### Browser DevTools

Open the page, press `F12`, select **Network**, reload, and choose a relevant request.

Record: `method | URL | status | query | body | cookies | response headers | response body`.

### Burp Suite workflow

1. Start Burp and configure the browser proxy only for the CTF.
2. Keep Intercept **off** initially.
3. Send one normal login, search, file, or upload request.
4. Open **HTTP history**, find it by host/method/path, and save the normal request/response.
5. Send one copy to **Repeater** for controlled comparisons.

| You find | Then |
|---|---|
| Parameter controlling ID, file, page, path, URL, search | `[13] WEB VULN PATH` |
| Login request | Record exact fields, cookies, and error behavior. Use only CTF-authorized credentials or clues |
| Upload request | `[13] WEB VULN PATH` |
| Reflected value | Record source and output context |
| State-changing POST | Record token, cookie, Origin/Referer, and response |

---

## [13] WEB VULN PATH - select the correct test family

Do not aim every tool at every page. Compare small input changes to the normal baseline.

| Evidence | Investigate | Proof to save |
|---|---|---|
| `id=`, `user=`, `search=`, login parameter | Input/database behavior | Controlled difference, error pattern, or validated result |
| `page=`, `file=`, `path=`, `template=` | File/path handling | Response proves how the app handled the requested resource |
| Upload form | Type validation, storage, execution behavior | Upload response and retrieved object behavior |
| Stored comment/profile/message | Output encoding/context | Submission plus later render evidence |
| Command-looking diagnostics field | Server-side command handling | Controlled CTF-safe input and resulting response evidence |
| Sensitive POST with no visible protection | CSRF controls | Method, cookie, token, Origin/Referer evidence |

For every test, compare **status, headers, body length, title, content, error text, and timing** to the baseline from `[11] WEB CONTENT`.

### SQLi branch from Lab 9

Use this only after Burp/DevTools gives you a real parameterized endpoint. Replace the example with the exact CTF URL and parameter you observed.

```bash
sqlmap -u "$BASE/cat.php?id=1" --dbs --batch | tee web/sqlmap-dbs.txt
```

**Look for:** a confirmed injectable parameter and database names, not merely a tool banner. If a database is identified, use the exact database name from your own output:

```bash
sqlmap -u "$BASE/cat.php?id=1" -D DATABASE_NAME --dump-all --batch | tee web/sqlmap-dump.txt
```

**Then:** preserve the initial URL, Burp request, and sqlmap output. If the discovered data gives a legitimate CTF credential or user clue, route it to `[24] PASSWORD HASH` or `[23] SSH`.

### DIRB branch from Lab 9

When ffuf results need a second course-tool check:

```bash
dirb "$BASE" | tee web/dirb.txt
```

Compare DIRB results to your missing-path baseline. Open interesting results manually before treating them as a finding.

**Then:** `[30] VULN VALIDATION` for scanner/tool corroboration or `[40] USER FOOTHOLD` after a confirmed CTF-approved access route.

---

## [20] DNS - turn names into better web/service checks

```bash
dig "$TARGET_HOST" A +noall +answer
dig "$TARGET_HOST" MX +noall +answer
dig "$TARGET_HOST" TXT +noall +answer
dig -x "$TARGET" +noall +answer
```

Course DNS tools from Lab 6:

```bash
dnsrecon -t crt -d "$TARGET_HOST" | tee services/dnsrecon-crt.txt
dnsenum --threads 10 --file /usr/share/dnsenum/dns.txt --subfile "$TARGET_HOST" | tee services/dnsenum.txt
```

If an authorized CTF DNS server and domain are known:

```bash
dig @NAMESERVER_IP DOMAIN_NAME axfr
```

| If you see | Then |
|---|---|
| A/AAAA record | Add hostname-IP relation to service map |
| PTR hostname | Add it to `/etc/hosts`, then `[10] WEB START` |
| Successful AXFR | Save output, extract only CTF-scope hostnames, test them as virtual hosts/services |
| Transfer failed | Record failure and continue with known services |

---

## [21] SMB - distinguish listed shares from readable shares

```bash
smbclient -L "//$TARGET" -N 2>&1 | tee services/smb-shares.txt
enum4linux -a "$TARGET" | tee services/enum4linux.txt
nmap --script smb-enum-*.nse -p445 "$TARGET" -oN services/smb-nmap.txt
```

If a readable share appears:

```bash
smbclient "//$TARGET/SHARE_NAME" -N
```

At the SMB prompt:

```text
ls
recurse ON
prompt OFF
mget *
```

| If you see | Then |
|---|---|
| Share list | Record share name and actual access level |
| `NT_STATUS_ACCESS_DENIED` | Record denied access. Do not call it readable |
| Backup/config/note/key file | Save to `loot/`, record original share/path, inspect locally |
| Version/workgroup clue | Add to inventory, then `[30] VULN VALIDATION` |

---

## [22] FTP - banner first, files second

```bash
nc -nv "$TARGET" 21 | tee services/ftp-banner.txt
ftp "$TARGET"
```

If the CTF permits anonymous access, inside FTP use:

```text
user anonymous
pass anonymous
ls -la
binary
get FILE_NAME
bye
```

| If you see | Then |
|---|---|
| Product/version banner | `[31] RESEARCH` after saving banner |
| Anonymous login works | List and download accessible files into `loot/` |
| Login denied | Record code/message and continue other branches |
| Credential/key/config/source clue | Preserve source and route clue to matching service |

---

## [23] SSH - use it after you have a credible credential/key clue

```bash
ssh -vvv USERNAME@"$TARGET" 2>&1 | tee services/ssh-attempt.txt
```

With an authorized key:

```bash
chmod 600 loot/id_rsa
ssh -i loot/id_rsa USERNAME@"$TARGET"
```

| If you see | Then |
|---|---|
| Shell prompt | `[40] USER FOOTHOLD` |
| `Permission denied` | Record username, service, source clue, error. Return to clue source |
| Version only | `[31] RESEARCH`, but do not call it an access route |
| Host key prompt | Confirm it belongs to assigned CTF target before accepting |

---

## [24] PASSWORD HASH - classify the clue before using it

| You found | Meaning |
|---|---|
| `username:password` in a config/note | Candidate credential for the matching service |
| `-----BEGIN ... PRIVATE KEY-----` | Key material. Preserve it and identify intended user/service |
| `/etc/passwd`-style row | Account metadata, often no usable verifier |
| `/etc/shadow`-style row or prefixed hash | Password verifier that may be suitable for offline CTF auditing |
| Username only | Identity clue, not a login route |

Preserve it before changing anything:

```bash
file loot/FOUND_FILE
head -n 5 loot/FOUND_FILE
sha256sum loot/FOUND_FILE | tee -a notes/loot-hashes.txt
```

Test a single CTF candidate manually against the matching service first. A success goes to `[40] USER FOOTHOLD`. A failure means record the exact response and return to `[06] SERVICE ROUTER`.

### Authorized credential-testing branch from Lab 8

Only use this when the CTF has given you a username list, wordlist, and matching SSH service. Preserve the supplied files in your evidence folder first.

```bash
hydra -L user.txt -P 10k-most-common.txt ssh://"$TARGET" | tee services/hydra-ssh.txt
```

**Look for:** a success line identifying the valid username and password. Confirm it once with SSH, then go to `[40] USER FOOTHOLD`. If there is no success, record the exact tool output and return to the service or clue that justified the test.

---

## [30] VULN VALIDATION - scanners give leads, not final answers

```bash
nuclei -u "$BASE" -severity medium,critical | tee web/nuclei-medium-critical.txt
nuclei -u "$BASE" -t http/technologies | tee web/nuclei-technologies.txt
nikto -h "$BASE" -output web/nikto.txt
wpscan --url "$BASE" --wp-content-dir -ep -et -eu | tee web/wpscan.txt
```

Run WPScan only after you have evidence the target is WordPress.

For every scanner result:

1. Save tool, template/plugin ID, URL/port, time, and raw output.
2. Open the reported endpoint or inspect the version/header manually.
3. Check prerequisites, affected version range, and target configuration.
4. Mark it **confirmed**, **likely**, **not applicable**, **inconclusive**, or **false positive**.
5. Write remediation for the actual component/configuration.

**Then go to:** `[31] RESEARCH` for a version/CVE lead, `[13] WEB VULN PATH` for a concrete route, or `[40] USER FOOTHOLD` after a confirmed access route.

---

## [31] RESEARCH - validate a version before betting time on it

Write the exact observation first:

```text
Product:
Observed version:
Port/URL:
Evidence file and line:
Configuration clue:
```

```bash
searchsploit 'PRODUCT VERSION'
searchsploit -x PATH_FROM_RESULT
```

Before selecting a lead, answer:

- Is the observed version actually inside the affected range?
- Does the target meet every prerequisite?
- Is it remote or local? Local belongs after a foothold.
- Does the OS, architecture, and component match?
- Do you have a precise source citation and a remediation?

Give the access operator the exact prerequisite checklist and source. Do not hand over a vague product name or a random exploit title.

---

## [32] METASPLOIT - use only after the evidence supports a course-lab route

This branch matches the Metasploit workflow from the endpoint-attack labs. Begin only after you have the exact service, product/version, and a reason to believe the module applies to the assigned CTF VM.

```bash
msfconsole
```

Inside Metasploit:

```text
search PRODUCT_OR_CVE
info MODULE_PATH
use MODULE_PATH
show options
set RHOSTS TARGET_IP
set RPORT TARGET_PORT
run
```

**Look for:** module prerequisites that match your saved Nmap/banner evidence. `show options` must be checked before `run`.

| If you see | Then |
|---|---|
| Module does not match target/version/prerequisites | Stop, record why, return to `[31] RESEARCH` |
| Module reports a session | Interact only with the assigned CTF session and go to `[40] USER FOOTHOLD` |
| Failure/error | Save console output, module name, target settings, and error; return to the strongest service clue |

**Save:** module name, module information, options, output, and the source that justified using it. This is essential for the writeup and the demo.

---

## [40] USER FOOTHOLD - prove initial access before doing anything else

After the CTF gives you a shell/session, collect identity proof immediately:

```bash
id
whoami
hostname
pwd
date -Is
uname -a
cat /etc/os-release 2>/dev/null
```

Save a short transcript:

```bash
script -q -c 'id; whoami; hostname; pwd; date -Is; uname -a' loot/user-foothold.txt
```

You have completed this guide when you can show:

- account name and UID
- hostname and working directory
- exact route that led to access
- saved service/request/response evidence and screenshot
- first user-level flag if presented

Hand this triage packet to the privilege-escalation owner. Keep initial user access separate from later root proof.

---

## [90] STUCK - reset the reasoning, preserve the work

1. Recheck target identity with `ip route get "$TARGET"` and VM network settings.
2. Read the full service scan, not terminal scrollback:

   ```bash
   less scans/02-services.nmap
   grep -RniE 'open|http|ftp|smb|ssh|login|admin|password|key|backup|flag' .
   ```

3. Follow the strongest clue. A reachable URL, readable file, or exact product version is stronger than a random exploit search.
4. Compare every strange web response to the saved missing-path baseline.
5. Switch to another confirmed service branch.
6. Hand off with `target | port/path | exact command | expected result | actual result | evidence file`.

---

## [95] EVIDENCE - build the report while you work

Use this entry for every meaningful step:

```text
Time:
Owner:
Goal:
Command or GUI action:
Target:
Result:
Evidence file/screenshot:
Interpretation:
Next step:
Exact source citation used for command/idea:
```

Name screenshots in order:

```text
01-network.png
02-all-tcp.png
03-services.png
04-web-baseline.png
05-interesting-path.png
06-user-foothold.png
```

Report sentence pattern:

> We observed **[fact]** from **[command/request]** on **[target]**, saved in **[evidence path]**. This indicated **[interpretation]**, so we proceeded to **[next step]**. The result was **[success/failure]**.

