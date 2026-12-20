# EECE 503G CTF cheat sheet plan

Use **Ctrl+F** with the exact phrases in the first table. This is the blueprint for the reference. The lecture decks establish the topics, and the lab handouts will establish the wording, environment, expected outputs, and examples. Privilege escalation is reserved for the final lab.

## Ctrl+F exam index

| If the question asks for… | Search for… | Record |
| --- | --- | --- |
| Kali IP, subnet, or unreachable machine | LAB NETWORK / NO ROUTE | Interface, local address, subnet, route, assigned target |
| Live host or target IP | HOST DISCOVERY / NO PING | Address and the response that supports it |
| Open port, TCP vs UDP, or scan type | OPEN PORT / TCP / UDP / FILTERED | Port, transport, state, and scan coverage |
| Service, product version, or banner | SERVICE VERSION / BANNER | Observed name and version, or unknown |
| A, AAAA, MX, TXT, PTR, or NS record | DNS RECORD / LOOKUP | Query name, record type, resolver, answer |
| SMB share or permissions | SMB / SHARE / ACCESS DENIED | Share name and observed access level |
| Web port, header, redirect, or site path | HTTP / HTTPS / 301 / 403 / 404 | Scheme, host, port, path, status, relevant header |
| Parameter, cookie, or request body | BURP / HTTP HISTORY / GET / POST | Method, route, parameter location, response |
| CVE, severity, or a scanner finding | CVE / CVSS / FALSE POSITIVE | Affected component, evidence, prerequisites, confidence |
| SQL result, table, or column | SQL / SELECT / SCHEMA | Requested rows or field names |
| Password storage or hash type | HASH / SALT / NTLM / SHADOW | Format and how the format was identified |
| A string inside saved output | GREP / FIND / EVIDENCE | File, line, and matching text |

## Exam workflow — start with the question

1. **Identify the deliverable.** A port number, protocol, software version, file path, or screenshot each needs different evidence. Circle the exact host, transport, and scope mentioned in the question.
2. **Check what you already have.** Search saved output first. If a question asks for one service or one header, reuse the existing observation or make a focused check.
3. **Record the raw observation and the short answer together.** For example, keep the full port row beside the answer `443/tcp`. Include a screenshot only if the question requires one or the relevant result exists only in the GUI.
4. **Mark uncertainty explicitly.** Separate `observed`, `inferred`, and `unknown`. Move on from a blocked question and leave a one-line note about the missing observation so you can return to it quickly.

## Project workflow — start with the evidence

1. **Confirm the VM setup.** Record the assigned target, VM network mode, Kali interface and address, and where the evidence files will live.
2. **Build an inventory.** Note host, port, transport, state, service, product/version, and confidence. Give separate rows to different ports even if they appear to run the same product.
3. **Organize observations by service.** Put URLs, DNS answers, SMB share observations, banners, and configuration findings under the service that produced them. Keep a timeline separately so you can reconstruct your work.
4. **Compare findings with the available evidence.** A banner, a redirect, and a scanner report establish different facts. Record missing prerequisites for each finding and put unresolved items in a short queue.
5. **Prepare the report.** For each required milestone, record the observation, the evidence filename, and the answer it supports. Keep an explicit placeholder for the privilege-escalation lab.

## Lecture map and how the topics connect

| Deck | Topic | Where it belongs in the reference |
| --- | --- | --- |
| [P1](C:/Users/rudya/Downloads/P1.pdf) | Kali, virtualization, and course lab setup | Preflight. VM selection, interface checks, terminal setup, and course scope. |
| [P2](C:/Users/rudya/Downloads/P2.pdf) | Linux command line | Commands used throughout. Identity, paths, hidden files, text search, permissions, pipes, redirection, archives, and help. |
| [P3](C:/Users/rudya/Downloads/P3.pdf) | Bash scripting | Quote paths and variables, use exit codes, read files line by line, and summarize saved evidence with loops and conditionals. |
| [P4](C:/Users/rudya/Downloads/P4.pdf) | Reconnaissance, footprinting, and OSINT | Connect names, addresses, records, headers, and technology clues into an inventory. Track source and timestamp. |
| [P5](C:/Users/rudya/Downloads/P5.pdf) | Scanning | Hosts, TCP/UDP, port ranges, scan states, service identification, and output files. Feeds P6's service-specific interpretation. |
| [P6](C:/Users/rudya/Downloads/P6.pdf) | Enumeration and vulnerability analysis | DNS, SMB, banners, vulnerability scanner reports, CVEs, and CVSS. Carry forward the exact service/version and evidence from P5. |
| [P7](C:/Users/rudya/Downloads/P7.pdf) | Server-side exploitation concepts | Define bind and reverse connection directions, exploit and payload terminology, framework module metadata, version and platform prerequisites, and distinctions between shell types. |
| [P8](C:/Users/rudya/Downloads/P8.pdf) | Web and database security | Browser DevTools, HTTP anatomy, Burp history, redirects, content discovery concepts, SQL basics, file upload, command injection, file inclusion, SQLi, and XSS. Describe indicators, root causes, and fixes. |
| [P9](C:/Users/rudya/Downloads/P9.pdf) | Password security | Distinguish online guessing and offline auditing, explain wordlists and masks conceptually, compare Linux account metadata and password storage with Windows SAM/NTLM, and explain salt, rate limiting, and MFA. |
| Final lab | Privilege escalation | Reserved until the lab arrives. |

P1 gives you a working environment. P2 and P3 let you navigate it and reuse your output. P4 gives you names and technology leads. P5 tells you what responds. P6 adds protocol details and evaluates the evidence for vulnerability findings. P7, P8, and P9 provide vocabulary for interpreting server, web, and authentication questions.

## What to do when you see a result

| Observation | Next check | Time-saving rule |
| --- | --- | --- |
| VM has no address or reports no route | Compare the VM adapter settings with the lab handout and check Kali's interface and route | Solve connectivity before interpreting empty output |
| Ping returns nothing | Check whether the assigned host responds to the protocol the question names | Record that ICMP gave no response |
| TCP port is closed | Check host, transport, and expected lab service | A closed port is scoped to that host, port, and observation |
| Port is filtered or UDP is open/filtered | Note the scan state and seek corroborating evidence if the answer depends on it | Preserve the original state in your notes |
| Port is open with an unknown service | Check the supported protocol, banner, or expected lab response | Treat port-to-service mappings as hints |
| HTTP returns 301 or 302 | Record the Location header and check the destination's host, path, and scheme | Many redirect rows may describe the same destination |
| HTTP returns 403 or 404 | Check the exact URL and compare normal application responses | Capture the status and context before drawing conclusions |
| HTTP returns 200 for an unfamiliar path | Compare the body, content type, and page title with the known baseline | A generic error page can also return 200 |
| Scanner reports a CVE | Compare the advisory prerequisites and affected versions with the observed system | Keep scanner classification and corroborating evidence together |
| Password question gives a sample hash | Check the provided format and context, including prefixes and field delimiters | Several formats share a length |

## Command card format

Each command card will have a searchable heading, a one-line use case, the location to run it, a general form, useful options, one concrete example, expected output, and a next check for common errors. Commands go in fenced code blocks. Sample output goes in a separate `text` block so you can copy the commands cleanly.

### GREP / FIND / EVIDENCE — look up a string in saved results

**Run on** Kali, from the directory containing your evidence folder.

General format

```bash
grep -nF -- 'SEARCH_TEXT' FILE
```

- `-n` adds line numbers.
- `-F` treats the query as literal text.
- `-i` adds case-insensitive matching.
- `-r` searches files in a directory tree.
- `--` ends option parsing so a search term beginning with a hyphen works.

Example

```bash
grep -nF -- '443/tcp' evidence/ports.txt
```

Example output

```text
12:443/tcp open https
```

Read this as TCP port 443 reported open, with `https` in the service column. If the question asks for the software version, find the corresponding version evidence before answering. If no line appears, check the filename and the formatting of the saved result.

### LAB NETWORK / NO ROUTE — check Kali's local connectivity

```bash
ip -br address
ip route
```

Read the interface name, state, and assigned address from the first output. Read the connected subnets and gateways from the second. Compare those with the lab's expected network before repeating a target check.

## Lab integration checklist

- Index every handout question under the words it uses. Record the lab number and page beside each matching card.
- Capture the expected tool, whether it runs in Kali or another VM, and whether the evidence comes from terminal output or a GUI.
- Replace instructor-specific IPs with clearly named placeholders and use sanitized values in examples.
- Document the options that change the answer, especially transport, port scope, version identification, and output destination.
- Use saved output and benign local examples to validate command formatting and practice reading the result.
- Rehearse finding a card from each lab question, reading the example, and identifying the answer in the output.
