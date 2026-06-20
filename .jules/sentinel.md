## 2024-11-20 - [Fix Insecure SSL Certificate Validation in cirq-pasqal]
**Vulnerability:** The `PasqalSampler` class was using `requests.get` and `requests.post` with `verify=False` when communicating with remote APIs.
**Learning:** Setting `verify=False` bypasses SSL certificate validation, making the application vulnerable to Man-in-the-Middle (MitM) attacks. This pattern is easily missed if static analysis tools are not run.
**Prevention:** Always use `verify=True` (the default in `requests`) when making HTTPS calls. If self-signed certificates must be supported, explicitly pass the CA bundle instead of disabling verification entirely. Run static analysis tools like bandit to catch these.
