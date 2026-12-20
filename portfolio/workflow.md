# Assessment workflow

1. **Identify the VM.** Check the isolated lab network and record how the target IP was confirmed.
2. **Inventory services.** Record protocol, port, service, and version. Keep scanner guesses separate from independently confirmed values.
3. **Verify the service context.** For web services, record the scheme, port, expected hostname, and application base path. For file services, distinguish access to the service from access to an individual share or export.
4. **Document the finding.** Record the observed behavior, which account or access level was involved, and what the evidence proves. Record negative results where they rule out a hypothesis.
5. **Close the loop.** Record the resulting access level, remaining uncertainty, impact, and corrective action. Redact sensitive data before sharing.

## Evidence template

| Field | Example |
| --- | --- |
| Input | Web service found on a nonstandard port |
| Expected result | The application responds under the configured hostname |
| Observation | The IP served a default page. The named host served the application. |
| Status | Verified |
| Next step | Record the correct application URL and compare it with the service inventory |
| Evidence | Redacted screenshot with the URL and response visible |
