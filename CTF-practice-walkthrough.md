# CTF practice walkthrough

This local exercise takes you from an unknown web port to a flag using service discovery, HTTP inspection, and a provided evidence file. Run the commands in Kali. For an exam question, jump straight to the matching checkpoint.

## 0. Start the practice target

In terminal 1, create a small site in a new temporary directory and serve it on loopback. Leave this terminal open.

```bash
fixture=$(mktemp -d)
mkdir -p "$fixture/diagnostics"
printf '<h1>Practice site</h1>\n' > "$fixture/index.html"
printf 'User-agent: *\nDisallow: /diagnostics/\n' > "$fixture/robots.txt"
printf 'Diagnostics export: /diagnostics/events.log\n' > "$fixture/diagnostics/index.html"
printf 'status=ready\nflag=FLAG{follow_the_evidence}\n' > "$fixture/diagnostics/events.log"
python3 -m http.server 8000 --bind 127.0.0.1 --directory "$fixture"
```

## 1. OPEN PORT — Find the listener

In terminal 2:

```bash
mkdir -p ~/ctf-http-practice
cd ~/ctf-http-practice
target=127.0.0.1
nmap -sT -p 7999-8001 -oN ports.txt "$target"
```

**General form** `nmap -sT -p PORT_OR_RANGE -oN OUTPUT HOST`. Use `-sT` for TCP connect. Use `-p 80,443` for a list or `-p 7999-8001` for a range. Use `-oN` to keep the result.

**Look for** `8000/tcp open`. Write down **TCP 8000**. The service label can be a guess based on the port number. Confirm the protocol in step 2. If it says closed, check terminal 1 for a server startup error.

## 2. HTTP / BANNER — Confirm the protocol and page

```bash
base="http://$target:8000"
curl -sS -D root.headers -o root.html -- "$base/"
head -n 8 root.headers
cat root.html
```

**General form** `curl -sS -D HEADERS_FILE -o BODY_FILE -- URL`. Use `-i` to print both headers and body in the terminal. Use `-I` when the question specifically asks for a HEAD request.

**Look for** `200 OK`, a `Server:` header, and `Practice site` in the body. If asked for the version, quote the actual banner from your output. If you see **301/302**, read `Location:`. If you see **404**, check the path before changing the host or port. If curl cannot connect, return to step 1.

## 3. ROBOTS.TXT / PATH — Follow an explicit clue

```bash
curl -fsS -o robots.txt -- "$base/robots.txt"
cat robots.txt
```

**Look for** `Disallow: /diagnostics/`. This is a crawler directive. In the practice fixture it doubles as a clue. Follow the exact path you observed.

```bash
curl -fsS -o diagnostics.txt -- "$base/diagnostics/"
cat diagnostics.txt
```

**Look for** `Diagnostics export: /diagnostics/events.log`. If the first request failed, inspect its status with `curl -i` and follow the evidence you actually received. The `-f` option makes curl return failure on HTTP 400-and-above responses.

## 4. GREP / FLAG — Extract and cite the result

```bash
curl -fsS -o events.log -- "$base/diagnostics/events.log"
grep -nE '^flag=' events.log
cut -d '=' -f 2- < <(grep -m 1 '^flag=' events.log)
```

**General form** `grep -nE 'PATTERN' FILE`. `^flag=` matches only lines starting with that marker. `-m 1` stops at the first match. `cut -d '=' -f 2-` keeps everything after the first equals sign.

Expected evidence:

```text
2:flag=FLAG{follow_the_evidence}
```

Record the answer with its source, **`/diagnostics/events.log`, line 2**. If grep finds nothing, inspect the file with `head -n 20 events.log` and check whether you downloaded an error page or whether the marker differs.

## Exam shortcuts

| Prompt | Start here |
| --- | --- |
| Find the open TCP port in a given range | Step 1. Use the range from the question. |
| Identify the web server or status code | Step 2. Read the saved headers. |
| Find a path mentioned by the site | Step 3. Record the path and the response that revealed it. |
| Extract a token from a supplied file | Step 4. Use grep on that file directly. |
| Target is unreachable | Check `ip -br address` and `ip route`. Compare with the assigned VM network before retrying. |

Stop the practice server with **Ctrl+C** in terminal 1 when finished.
