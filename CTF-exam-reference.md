# EECE 503G exam reference — Labs 1–10

Start with the exam prompt and **Ctrl+F** for a lookup term in the table. For the project, work through **PROJECT INVENTORY** and use the same cards to interpret observations. Examples use local or synthetic data. The lecture map remains in `CTF-cheat-sheet-plan.md`.

Use the [command pipeline](CTF-command-pipeline.md) when you need to decide what to run next.

## Start here — exam commands

Replace the example address, range, and URL with the values in the exam prompt. Use the scope the prompt gives you. Run commands in Kali.

### FIND OPEN PORTS / SERVICE VERSION

```bash
TARGET=192.0.2.10
PORTS=1-1024
mkdir -p evidence
nmap -sT -p "$PORTS" -oN evidence/tcp.txt "$TARGET"
grep -nE '^[0-9]+/tcp[[:space:]]+open[[:space:]]' evidence/tcp.txt
```

If the prompt asks for a version, put the observed open ports into the next command.

```bash
OPEN_PORTS=22,80
nmap -sT -sV -p "$OPEN_PORTS" -oN evidence/versions.txt "$TARGET"
```

**Open** → report port and protocol. **Filtered** → report filtered and check connectivity if required. **Host seems down** → confirm the address and VM network. If you independently know the assigned host is up and the question asks about a specific port, use `-Pn` for that check. **Asked about UDP** → use `sudo nmap -sU -p PORTS HOST` and preserve any `open|filtered` result.

### HTTP HEADER / REDIRECT / RESPONSE BODY

```bash
URL="http://$TARGET:80/"
curl -sS -D evidence/http.headers -o evidence/http.body -- "$URL"
grep -niE '^(HTTP/|server:|location:|content-type:|last-modified:)' evidence/http.headers
head -n 20 evidence/http.body
```

**301/302** → record `Location` before following it. **200 with an error-looking page** → compare the title and body with the app's normal response. **Asked for the final status** → use `curl -sS -L -o /dev/null -w '%{http_code}\n' -- "$URL"`. **Asked for the original status** → leave off `-L`.

### DNS RECORD / REVERSE LOOKUP

```bash
NAME=example.com
dig "$NAME" A +noall +answer
dig "$NAME" MX +noall +answer
dig -x "$TARGET" +noall +answer
```

Replace `A` or `MX` with the requested record type. If the answer is blank, rerun without `+noall +answer` and read the status and the answer count. If the question names a resolver, add `@RESOLVER_IP`.

### PCAP / EAPOL / HTTP

```bash
tshark -r supplied.pcap -Y eapol -T fields -e frame.number -e wlan.sa -e wlan.da
tshark -r supplied.pcap -Y http.request -T fields -e frame.number -e http.request.method -e http.host -e http.request.uri
```

Change the filename to the provided capture. Use the frame number to open the same packet in Wireshark. If the HTTP output is empty, check whether traffic is encrypted or uses another protocol.

### FLAG / FIND TEXT IN EVIDENCE

```bash
grep -rnE -- 'FLAG\{[^}]+\}' evidence
```

Use the token format specified by the question. Record the filename and line number next to the extracted token. For a standalone worked example from port discovery through flag retrieval, open `CTF-practice-walkthrough.md`.

## Ctrl+F index

| Prompt or observation | Search |
| --- | --- |
| Hidden files, permissions, disk, RAM, running processes | LINUX / SYSTEM INFO |
| Filter, count, sort, extract a field, replace text | GREP / AWK / SED |
| Arguments, user input, quote filenames, preview rename | BASH / ARGUMENTS |
| Explain screenshots, Obsidian, CherryTree | EVIDENCE / NOTES |
| Access point, station, beacon, EAPOL, protection | WIFI / PCAP |
| DNS records, registrar, zone transfer, search results | DNS / OSINT |
| IP, reachability, hop, ARP, TCP or UDP | HOST DISCOVERY / OPEN PORT |
| SMB share, FTP banner, netcat | SERVICE EVIDENCE |
| Redirect, path, response baseline, ffuf or Dirb | HTTP / BASELINE |
| Scanner finding, CVE, severity, Nuclei or Nessus | VULNERABILITY REPORT |
| Endpoint, EternalBlue, Raven1, Metasploit | ENDPOINT CONCEPTS |
| Headers, proxy history, request, response, DevTools | BURP / DEVTOOLS |
| SQLi, reflected/stored XSS, CSRF, traversal, LFI/RFI | WEB VULNERABILITIES |
| Curl, file size, last modified, interrupted download | CURL / DOWNLOAD |
| Account metadata, salt, hash format | HASH / PASSWORD STORAGE |
| Unknown host or open-ended project | PROJECT INVENTORY |

## Handout map

The phase labels below refer to the Moodle PDFs. Lab 1 phases are PDFs inside separate ZIPs. The assignment submission rules are useful context for evidence collection. Use the exam prompt for the actual deliverable.

| Lab | Phase coverage and what to review |
| --- | --- |
| 01 | **1** Shell navigation, filters and system information report. **2** Text processing, combinations, wordlist statistics and pattern matching. **3** Field extraction and substitution with awk/sed. |
| 02 | **1** Small executable scripts and interaction. **2** Scan-script structure, arguments, and interpreting saved port output. **3** Output, input, substitution, if, AND, OR, case, positional/named arguments, cut, existence checks, preview and batch rename. |
| 03 | **0a** Obsidian vault and Markdown. **0b** CherryTree hierarchy and evidence. **1** WEP, monitor-mode concepts, management traffic and captured evidence. |
| 04 | **1** WPA and offline analysis of a provided capture. **2** Wifite's role and output terminology. **3** Evil Twin and Airgeddon concepts, SSID vs BSSID, association and trust. |
| 05 | **1** DNS/WHOIS. **2** Shodan observations and timestamps. **3** Search operators and scoped results. **4** Maltego entities, transforms and graph provenance. |
| 06 | **1** Ping/traceroute/fping, ARP tools, packet evidence, hping3 and Angry IP Scanner. **2** Nmap states, transports and outputs, RustScan comparison. **3** DNS, SMB, Netcat/HTTP/FTP response interpretation. **4** Web content discovery, status filtering, crawl and reporting. |
| 07 | **1** ffuf response baselines, status/size/words/lines, and calibration concepts. **2** Nuclei YAML, templates, matcher evidence, tags and finding categories. **3** Nessus scope, policies and plugin reports. **4** Nikto web-server findings and WPScan WordPress findings. |
| 08 | **1** Metasploitable2 services and endpoint vulnerability concepts. **2** MS17-010/EternalBlue and Windows/SMB evidence. **3** Raven1 case study and correlation of host, web app, services and endpoint evidence. |
| 09 | **1** Browser DevTools. **2** SQL injection, sqlmap and Dirb roles. **3** Burp Proxy, HTTP history and Repeater. **4** Reflected and stored XSS. **5** CSRF, tokens and authenticated state changes. |
| 10 | **1** curl, filenames, interrupted downloads, headers and proxy inspection. **2** Directory traversal versus LFI/RFI. **3** BeEF and browser exploitation concepts. **4** Remote command execution concepts. **5** File upload validation and the distinction between webshell and reverse connection. |

## LINUX / SYSTEM INFO — Labs 1–2

Run on your own Kali VM. `ls -la PATH` includes hidden entries and long listings. `stat FILE` gives metadata. `id` gives UID/GID and groups. `pwd` prints the working directory. `df -h` reports filesystem capacity, while `lsblk` lists block devices.

```bash
pwd
id
ls -la .
stat -- ./evidence.txt
find . -type f -name '*.txt'
```

To build a single system report, use `>` to create or replace its contents, `>>` to append, and `2>&1` to include errors.

```bash
{
  printf '%s\n' '=== Operating system and RAM ==='
  cat /etc/os-release
  free -h
  printf '%s\n' '=== Processes and sockets ==='
  ps aux
  ss -tuln
  printf '%s\n' '=== Devices, kernel and uptime ==='
  lsusb
  lsblk
  dmesg | grep -i usb
  uptime
} > system_info.txt 2>&1
```

The Lab 1 handout references `netstat`. Use the tool named in the exam if one is specified. `ss -tuln` lists local TCP/UDP listening sockets numerically. When `dmesg` reports permission denied, record the restriction and use only the permissions provided by the lab.

## GREP / AWK / SED — Labs 1–2

| Need | Pattern | What to verify |
| --- | --- | --- |
| Find exact text | `grep -nF -- 'TEXT' FILE` | Matching lines and their numbers |
| Match a regex | `grep -nE -- 'REGEX' FILE` | Whether anchors and character classes behave as intended |
| Count lines | `wc -l FILE` | Whether the last line ends in a newline |
| Count duplicate rows | `sort FILE \| uniq -c \| sort -nr` | Identical lines grouped before counting |
| Extract a field | `cut -d ':' -f 1 FILE` | Correct delimiter and one-based field number |
| Select fields conditionally | `awk -F ':' '$2 == "open" {print $1}' FILE` | The field contents and condition |
| Replace text on stdout | `sed 's/OLD/NEW/g' FILE` | Preview output before writing |
| Read part of a file | `head -n 5 FILE` or `tail -n 5 FILE` | Whether the question wants the beginning or end |

```bash
printf '%s\n' 'http:open' 'dns:filtered' 'ssh:open' > sample.txt
awk -F ':' '$2 == "open" {print $1}' sample.txt
sed 's/:/ -> /g' sample.txt
```

The awk output is `http` and `ssh`, one per line. In Bash, quote a fixed regex with single quotes and quote filename variables with double quotes.

## BASH / ARGUMENTS — Lab 2

| Construct | Read it as |
| --- | --- |
| `$#`, `$1`, `"$@"` | Argument count, first argument, all arguments as separate quoted values |
| `IFS= read -r line` | Preserve leading/trailing whitespace and literal backslashes |
| `result=$(command)` | Capture stdout, trimming trailing newlines |
| `[[ -f "$1" ]]` | Path points to a regular file |
| `A && B`, `A \|\| B` | Run B on success of A, or on failure of A respectively |
| `case "$1" in … esac` | Branch by argument or option |
| `shift` | Remove first positional argument so the next becomes `$1` |
| `bash -n SCRIPT` | Parse script syntax |
| `chmod u+x SCRIPT` | Add execute permission for the owner |

Example that reads a saved result and validates its argument.

```bash
#!/usr/bin/env bash
if [[ $# -ne 1 || ! -f "$1" ]]; then
  printf 'Usage: %s SAVED_RESULTS\n' "$0" >&2
  exit 2
fi

while IFS= read -r line || [[ -n "$line" ]]; do
  printf '%s\n' "$line"
done < "$1"
```

For a batch rename question, print each old and new name in preview mode, check collisions, quote both paths, and report any failure with a nonzero exit status.

## EVIDENCE / NOTES — Lab 3 and recurring submission instructions

In Obsidian, store Markdown files in a vault and use headings or note links to jump by topic. In CherryTree, give each question a node and put its screenshot and explanation together. With either tool, record **question → command or observation → relevant output → one-sentence answer**. Keep the target identifier and time with the screenshot when the task asks for those details.

## WIFI / PCAP — Labs 3–4

Open the instructor-provided capture in Wireshark. `eapol` is a display filter for EAPOL traffic. `wlan.fc.type == 0` shows management frame types. Record the frame number, timestamp, observed transmitter/receiver, SSID if visible, and BSSID. WPA handshake evidence comes from the message sequence and addressing. A lone EAPOL frame is incomplete evidence of a full exchange.

| Term | What to remember |
| --- | --- |
| SSID / BSSID | SSID is the advertised network name. BSSID identifies a particular basic service set. |
| Monitor mode | Captures frames observed on the tuned channel. Adapter and channel matter. |
| WEP IV | WEP's short initialization vector can repeat. Reuse is part of the protocol's weakness. |
| Deauthentication | A management frame associated with ending authentication. Inspect the reason and addresses in a supplied capture. |
| Evil Twin | An impersonating AP can advertise the same SSID. Compare the BSSID, expected security, and trusted infrastructure records. |
| WPA key exchange | Look at the EAPOL sequence and retransmissions before classifying what the capture contains. |

## DNS / OSINT — Labs 5–6

General DNS lookup format is `dig NAME TYPE`. Use `+short` for concise answers and the full response when the question asks about status, TTL or resolver.

```bash
dig example.com A
dig example.com MX
dig example.com TXT +short
dig -x 192.0.2.10
```

`A` is IPv4, `AAAA` is IPv6, `CNAME` is an alias, `MX` is mail routing, `NS` lists authoritative servers, `TXT` carries text, and `PTR` supports reverse lookup. `NXDOMAIN` indicates a missing queried name. `NOERROR` can also appear with an empty answer for a specific record type. AXFR is a zone-transfer request. Compare a supplied transfer result with the server's configured transfer policy.

For WHOIS, keep registrar and registration data distinct from DNS. For Shodan, record timestamp, host, port and observed banner from the supplied result. For search operators, interpret `site:` as a domain restriction and `filetype:` as a file-type restriction. In Maltego, trace each edge back to its transform and source.

## HOST DISCOVERY / OPEN PORT — Lab 6

```bash
ip -br address
ip route
ip neigh
ping -c 3 127.0.0.1
nmap -sT -p 80,443 -oN local-ports.txt 127.0.0.1
```

For a basic authorized inventory, the general Nmap form is `nmap -sT -p PORTS -oN FILE HOST`. `-sT` uses TCP connect, `-p` selects ports, and `-oN` saves readable output. `-sU` selects UDP, `-sV` asks for service identification, and `-oA BASENAME` writes the normal, XML, and grepable outputs. `ip neigh` displays the current neighbor cache. An empty cache is insufficient evidence about which hosts are present.

| If output says… | Answer or next check |
| --- | --- |
| No route or no address | Compare interface, VM network mode and subnet before repeating any check. |
| Ping timeout | Record that ICMP gave no reply. Validate the assigned host and relevant service independently. |
| Traceroute hop is `*` | The probe received no usable reply for that hop. Compare later hops and probe types. |
| Open | Record host, port, transport and test scope. Confirm software version separately if asked. |
| Closed | A response indicated that the tested port had no listener. |
| Filtered | The scan could not determine openness because of probe filtering or missing responses. |
| Open/filtered | Preserve the ambiguity, especially with UDP. |
| Different findings from different tools | Compare host, transport, port range, probe behavior and timestamp. |

For Lab 6 packet questions, compare source/destination, protocol, TTL, flags and timing. For an ARP reply, record the IP/MAC mapping. For latency comparisons, use the same probe count and compare packet loss and round-trip statistics.

## SERVICE EVIDENCE — Lab 6

For SMB, record the share name, share type and actual access result. A listed share and a successful read are separate observations. For FTP, compare the greeting, the authentication prompt, and the server's response status. For Netcat transcript questions, identify the protocol line and direction. Different protocols can use the same port number, and the product/version may be absent or misleading in a banner.

## HTTP / BASELINE — Labs 6–7, 9

For Dirb, ffuf or crawler **output**, note the requested URL, response status, size, words, lines, redirect and page title where available. Compare with a consistent known application response and the response for a known-missing path.

| Result | Check |
| --- | --- |
| Lots of identical 200 rows | Compare body or title with the fallback page. |
| 301/302 | Preserve the Location value and distinguish original from destination. |
| 401 | Inspect `WWW-Authenticate` when present. |
| 403 | Record refusal and route. |
| 404 | Check spelling, scheme, site name, port and base path. |
| Two rows have the same size | Compare bodies or titles before treating them as duplicates. |

## VULNERABILITY REPORT — Lab 7

| Tool or label | Reading checklist |
| --- | --- |
| Nuclei | Template ID, name, severity, matched location and evidence. Understand YAML keys, lists, booleans and response matchers. |
| Nessus | Plugin ID, host/port, scan coverage, plugin output, severity, CVE references and remediation. |
| Nikto | Server/web configuration finding and supporting request or header. |
| WPScan | Core, theme and plugin observations, confidence and available vulnerability metadata. |
| Technology / exposure / misconfiguration / vulnerability | Product identification, accessible data or service, insecure configuration and security weakness respectively. |
| CVE / CVSS | Vulnerability identifier and severity scoring. Capture the reported score/version and evaluate local relevance separately. |

If the result depends on a version, compare the observed build, required feature or configuration, and documented affected range. Backported fixes and broad product matches can affect interpretation.

## ENDPOINT CONCEPTS — Lab 8

Read endpoint cases in this order. Identify the VM, transport and service. Name the vulnerability or misconfiguration. State which component and conditions are involved. Cite the observation that supports the conclusion. For EternalBlue, distinguish an exposed SMB port, evidence of SMBv1, and evidence relevant to MS17-010. For Raven1, label the specific web application separately from the underlying host and other services. For Metasploit terminology, a module has a purpose and prerequisites. A payload defines what executes if an exploit succeeds. Bind and reverse refer to which side listens and which side initiates the connection.

## BURP / DEVTOOLS — Labs 9–10

- Use **DevTools → Network** to select a request and read URL, method, status, headers and body. Check whether loading the page made additional requests. **Elements** shows the live DOM. **View Source** shows the delivered page source.
- Use **Burp → Proxy → HTTP history** to find a known request by host, method and path. Review the request and response panes together. Proxy history records traffic. Repeater is for manually inspecting a request and comparing responses.
- If traffic seems missing, confirm which browser produced it, check the proxy configuration and filters, and determine whether an intercepted request is paused.
- When an exam asks for a parameter, name its exact location. Look in the query string, request body, cookies and headers as appropriate. Avoid including active tokens or private credentials in evidence.

## WEB VULNERABILITIES — Labs 9–10

| Term | Root cause and evidence to recognize |
| --- | --- |
| SQL / SQLi | Normal SQL uses queries to read or modify records. SQL injection occurs when untrusted input changes query structure. Review parameterized queries and the meaning of schema, table, column and row. |
| Reflected XSS | Untrusted content appears in an unsafe execution context in the immediate response. Identify its source and output context. |
| Stored XSS | Untrusted content is persisted and later rendered in an unsafe execution context. Identify the write path and the separate rendering path. |
| CSRF | A state-changing request relies on the browser's existing credentials without adequate origin or token checks. Recognize CSRF tokens, SameSite cookies and origin validation. |
| Directory traversal | User-influenced path resolution escapes an intended directory. Look for canonicalization and containment checks in code. |
| LFI / RFI | User input controls a local or remote resource passed to an inclusion mechanism. Identify the difference between reading a file and including it. |
| RCE / command injection | RCE is impact. Command injection is one cause, where untrusted input changes an OS command. Check APIs, argument handling and shell invocation in code. |
| Unsafe upload | Consider content validation, naming, storage location, execution permissions and access control. Browser-side checks alone are insufficient. |
| BeEF | Browser exploitation framework discussed in Lab 10. Distinguish execution in the browser context from impact on the host. |

## CURL / DOWNLOAD — Lab 10 phase 1

Run these against a benign fixture you control. General form is `curl [OPTIONS] URL`.

```bash
curl -I -- http://127.0.0.1:8000/example.txt
curl -sS -D headers.txt -o example.txt -- http://127.0.0.1:8000/example.txt
stat -c '%s bytes' -- example.txt
```

- `-I` sends HEAD. Some servers handle HEAD differently from GET.
- `-D FILE` saves response headers, `-o FILE` chooses the local filename, and `-O` derives a filename from the URL.
- `-sS` suppresses the progress meter and preserves error messages. `-v` shows transfer diagnostics. `-L` follows redirects if the question calls for that.
- `-C -` requests a resumed transfer based on the existing file size. A server that supports the requested range can return `206 Partial Content`. Confirm the response and resulting file size.
- `Last-Modified` is a response header when provided. `User-Agent` appears in the request. If you need the final status after redirects, identify which response belongs to the final URL.

## HASH / PASSWORD STORAGE — P9 and Lab 8 concepts

Linux account metadata includes account name, UID, GID, home and shell. The shadow entry is access-controlled and carries password verification fields and aging information. NTLM is a Windows hash format covered in P9. Salt changes the input to the verifier so identical passwords can have different stored results. Use context, prefix, delimiters and known system conventions to identify a supplied hash format. Online guessing interacts with a service and can encounter throttling or lockout. Offline auditing evaluates a supplied verifier locally.

## PROJECT INVENTORY

1. Record the assigned host, network scope, timestamp, interface and VM state.
2. Record each inventory row as **host | port | transport | state | service | version | evidence file**.
3. Add protocol-specific observations to the same row or a linked note. Mark each statement as observed, inferred or unknown.
4. Prioritize unresolved questions that affect multiple later steps. Route issues come before missing banners. A confirmed app URL comes before interpreting scanner results.
5. For each project milestone, keep the evidence and a short explanation together. Search the inventory before repeating a check.

## PRIVILEGE ESCALATION

Reserved for the separate lab. Record current identity and permissions in the evidence notes when asked to establish the starting point.


