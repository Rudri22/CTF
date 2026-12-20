# SickOS 1.2 guided worksheet

Use this worksheet against the isolated SickOS 1.2 VM. It follows the exam style through the initial foothold. Leave the privilege-escalation path for the second half of the exercise.

For every question, attach a screenshot of the command and its output. Tick the check box only when the evidence answers the question. Replace every angle-bracket placeholder with a value learned from an earlier result.

## Before starting

Record the machine and network details.

- Target label: `SickOS 1.2`
- Target IP: `<Target_IP>`
- Kali interface: `<Interface>`
- Kali IP: `<Kali_IP>`
- Evidence folder: `<Evidence_Folder>`

Screenshot: _paste here_

- [ ] Target and Kali network details recorded
- [ ] Evidence folder created

Cheat-sheet route: Network identity and host discovery → Placeholder rules and execution location.

## Question 1 — Which host is the assigned SickOS VM?

Discover the assigned VM on the lab subnet. Record the IP and MAC or vendor clue that identifies it.

Screenshot: _paste discovery output here_

- [ ] The target IP is identified
- [ ] The target is confirmed against the VM or assignment

Cheat-sheet route: Network identity and host discovery.

## Question 2 — What TCP ports are open?

Run a full TCP scan with service detection and save the result. Do not choose an exploit from the port number alone.

Screenshot: _paste the full scan here_

- [ ] Full TCP range was checked
- [ ] Open ports, service names, and versions are recorded
- [ ] The scan output is saved in the evidence folder

Cheat-sheet route: Reconnaissance and service identification → Full TCP scan and service-version scan.

## Question 3 — Which service branch should be investigated first?

Use the scan output to choose the web or alternate-HTTP branch. State why the selected port is a web service or proxy and record any unusual banner.

Answer: _write the port, service, version, and reason here_

Screenshot: _paste the relevant scan lines here_

- [ ] The branch is supported by the scan output
- [ ] Any alternate HTTP or proxy port is recorded

Cheat-sheet route: Port-to-service quick decision map → HTTP/HTTPS general workflow.

## Question 4 — What does a normal HTTP response reveal?

Request the selected web endpoint with headers and save the body. Record the status code, server header, title or body clue, redirects, and any hostname or path.

Screenshot: _paste the response here_

- [ ] Status and server technology recorded
- [ ] Redirects and interesting body text recorded
- [ ] Any hostname or alternate path copied exactly

Cheat-sheet route: HTTP general workflow → Read response headers → Inspect a normal GET response.

## Question 5 — Which paths or files are exposed?

Run directory and file discovery against the correct scheme, host, port, and any proxy setting indicated by the scan. Record every result with a status other than the normal not-found response.

Screenshot: _paste the discovery result here_

- [ ] Wordlist path was verified
- [ ] Status code and response size were read
- [ ] Interesting paths were requested manually afterward

Cheat-sheet route: Gobuster directory and file discovery → HTTP evidence interpretation.

## Question 6 — Does the interesting directory behave like WebDAV?

Request the discovered directory. Then check its allowed methods and WebDAV properties. Record `Allow`, `DAV`, `MS-Author-Via`, and any `207 Multi-Status` response.

Screenshot: _paste the GET, OPTIONS, and PROPFIND outputs here_

- [ ] The directory exists
- [ ] The allowed methods are recorded
- [ ] WebDAV evidence is recorded
- [ ] You know whether `PUT` is advertised or accepted

Cheat-sheet route: Check HTTP methods on an interesting directory → HTTP variations and WebDAV.

## Question 7 — Can a harmless file be written and read back?

Create a harmless text marker, upload it with the authorized WebDAV `PUT` test, and fetch it with a normal `GET`. Record the upload status and the retrieved body. Do not use executable content for this validation.

Screenshot: _paste the marker upload and GET here_

- [ ] The upload response is recorded
- [ ] The marker can be retrieved
- [ ] The result is documented as file-write behavior, not yet a shell

Cheat-sheet route: Test authorized WebDAV PUT with a harmless marker.

## Question 8 — Is the supplied callback template usable in this exam environment?

Locate the approved shell or payload template in the supplied exam resources. Make one working copy. Set the callback IP to the Kali address learned from the route and choose a listener port that is reachable and unused. Verify the values before uploading.

Screenshot: _paste the template location and IP/port verification here_

- [ ] The template came from the supplied exam resources
- [ ] Callback IP matches the Kali route to the target
- [ ] Listener port is the same in the template and listener
- [ ] The port is not already occupied

Cheat-sheet route: Create a lab callback from an exam-folder-provided template → Callback troubleshooting.

## Question 9 — Does the listener receive a connection?

Start the listener first. Upload the approved callback through the WebDAV directory, then request its URL. If it times out, check the listener, route, callback IP, callback port, and packet evidence before changing anything.

Screenshot: _paste the listener and trigger evidence here_

- [ ] Listener was active before the trigger
- [ ] Upload status is recorded
- [ ] The callback URL was requested
- [ ] A connection or a diagnostic result is recorded

Cheat-sheet route: Upload and trigger an approved callback through WebDAV → Troubleshoot a callback port that does not connect.

## Question 10 — What identity and shell context did the callback provide?

Run the minimum identity checks and record the result. Include the account, group, hostname, current directory, kernel or OS, and the shell type.

Screenshot: _paste the identity output here_

- [ ] `id` recorded
- [ ] `whoami` recorded
- [ ] Hostname and working directory recorded
- [ ] OS or kernel details recorded
- [ ] The foothold is confirmed

Cheat-sheet route: Read a received reverse-shell callback → Fallback TTY stabilization.

## Foothold handoff

Stop here and save the evidence. You now have the information needed to begin the independent privilege-escalation phase.

Record the foothold account: `<Foothold_User>`

Record the exact web path and callback filename: `<Web_Path>/<Remote_Shell_Name>`

Record the callback source and listener: `<Kali_IP>:<Listener_Port>`

Screenshot: _paste the final foothold proof here_

- [ ] Initial access is reproducible from the recorded evidence
- [ ] The foothold identity is known
- [ ] The privilege-escalation phase can begin from the local-enumeration section

## Privilege-escalation handoff question

Without using a preselected solution, what local evidence will you collect first, and which result would make each privilege path relevant?

Answer: _write your plan here_

Cheat-sheet route: Within each machine — foothold → root: local evidence and privilege paths.

## Evidence checklist

- [ ] Discovery output
- [ ] Full TCP and service scan
- [ ] HTTP baseline
- [ ] Directory discovery
- [ ] OPTIONS and PROPFIND results
- [ ] Harmless PUT and GET results
- [ ] Callback template verification
- [ ] Listener and trigger evidence
- [ ] `id`, `whoami`, hostname, directory, and OS output
