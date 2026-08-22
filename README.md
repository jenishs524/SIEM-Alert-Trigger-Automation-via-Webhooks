# SIEM-Alert-Trigger-Automation-via-Webhooks
An automated SIEM alert generator, payload signer, and webhook dispatcher written in Python. Converts raw security events into standardized JSON/CEF SIEM alert structures, signs payloads with **HMAC-SHA256 signatures**, and dispatches alerts asynchronously with exponential backoff retries.
