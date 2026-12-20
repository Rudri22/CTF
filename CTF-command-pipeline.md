# CTF command pipeline — follow the output

Start here for an assigned lab VM. Run the commands in the same Kali terminal so the variables carry forward. The worked path is **IP → open ports → service → URL → clue → flag**.

## 1. BOOT / NO ROUTE → set TARGET

Boot Kali and the assigned VM. Get the target address from the prompt or VM console.

```bash
TARGET=192.0.2.10   # Replace with the assigned IP
mkdir -p evidence
ip -br address
ip route get "$TARGET"
```

- **Route via the expected interface** → go to step 2.
- **Network unreachable or unexpected interface** → check the VM adapters and subnet first.

## 2. OPEN PORT → use the TCP result as the next port list

```bash
nmap -sT -oN evidence/tcp.txt "$TARGET"
PORTS=$(awk '$1 ~ /^[0-9]+\/tcp$/ && $2 == "open" {
  split($1, port, "/"); print port[1]
}' evidence/tcp.txt | paste -sd, -)
printf 'Open TCP ports: %s\n' "$PORTS"
```

- **Output is `22,80,443`** → run the version check below. It uses those exact ports.
- **List is empty** → read `evidence/tcp.txt`. Check whether the host seemed down, every tested port was closed, or the results were filtered. For a known-running VM that did not answer discovery, rerun with `-Pn`. If the prompt specifies a port range, add `-p RANGE` and rerun the parser.
- **Question specifically asks for UDP** → use `sudo nmap -sU -p PORTS HOST`, substituting the requested ports and host. Report `open|filtered` as written.

```bash
if [ -n "$PORTS" ]; then
  nmap -sT -sV -p "$PORTS" -oN evidence/services.txt "$TARGET"
fi
```

## 3. SERVICE VERSION → choose the branch

| In services.txt | Next action |
| --- | --- |
| `8080/tcp open http` | Set `SCHEME=http; WEB_PORT=8080` and continue to step 4. |
| `443/tcp open ssl/http` | Set `SCHEME=https; WEB_PORT=443` and continue to step 4. |
| `22/tcp open ssh` alongside HTTP | Record the SSH version. Try the HTTP branch first for visible clues. |
| SMB, FTP or another service | Record the exact port, transport and banner. Use any service-specific access already provided in the question and capture the observed response. |
| Unknown service | Record it as unknown. If the question gives a protocol or hostname, use that information to choose the next check. |

## 4. HTTP STATUS → inspect the right URL

Set the scheme and port from step 3, then run:

```bash
BASE="$SCHEME://$TARGET:$WEB_PORT"
curl -sS -D evidence/home.headers -o evidence/home.body -- "$BASE/"
grep -iE '^(HTTP/|location:|server:|content-type:)' evidence/home.headers
head -n 20 evidence/home.body
```

- **200 + actual page** → read the title, links, and any explicit clues. If the exercise points to crawler directives, fetch `"$BASE/robots.txt"`.
- **301/302 + `Location: /portal/`** → use that output as the new path.

  ```bash
  NEXT_PATH=/portal/   # Copy the observed path
  curl -sS -D evidence/portal.headers -o evidence/portal.body -- "$BASE$NEXT_PATH"
  head -n 20 evidence/portal.body
  ```

- **Redirect names a hostname** → preserve it and check it against the assigned scope. Use the hostname the lab specifies for the site.
- **401/403** → record the status and look for `WWW-Authenticate` in the headers. Use credentials supplied by the lab if instructed.
- **404 or an error page with status 200** → compare with the known working page and check the path, port, and hostname.
- **TLS verification error** → check the hostname and lab CA configuration.

## 5. FILE CLUE → find the exact evidence

If the page points to a provided plain-text artifact such as `/diagnostics/events.log`, carry the path into the download and search that file.

```bash
FILE_PATH=/diagnostics/events.log   # Copy the observed path
curl -fsS -o evidence/events.log -- "$BASE$FILE_PATH" &&
  grep -nE -- 'FLAG\{[^}]+\}' evidence/events.log
```

- **Match** → save the token, URL, and line number.
- **No match** → inspect the file with `head -n 20 evidence/events.log`. Check the flag format in the prompt.
- **No more clues** → go back to the service inventory and choose another confirmed service. Keep the current URL and output so you can avoid repeating checks.

## 6. SHELL PROVIDED / ROOT PROOF

If a later exercise gives you an authorized shell and asks which account it runs as:

```bash
id
hostname
pwd
```

**`uid=0`** → record it with the hostname as proof of root identity. **Any other UID** → record the current user. Keep initial access and the root milestone separate in your notes.

For a complete runnable example of steps 2–5, use [the local practice walkthrough](CTF-practice-walkthrough.md).
