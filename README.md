# Postman API tests (legacy)

> **Start with the current [QA Automation Portfolio](https://github.com/JulSid58/qa-automation-portfolio).** Its [Postman collections](https://github.com/JulSid58/qa-automation-portfolio/tree/main/postman) are the maintained portfolio entry point.

This repository preserves an earlier API-testing collection for reference. It includes 39 requests illustrating authentication, authorization, valid and invalid input, and response checks. The legacy filename is retained for compatibility.

## Review or import

1. Import the JSON collection into Postman.
2. Configure `baseUrl`, `apiVersion`, `test_host` (where required), and dedicated test-account values in a local environment. Never commit credentials.
3. Review the individual requests and expected results before executing anything.

Company-specific header values, network fixtures, and device/analytics identifiers have been replaced with neutral synthetic examples. The collection contains no stored response examples, and credential variables are empty. The default `test_host` is a non-resolving example hostname; use only a system you are explicitly authorized to test. Registration and other state-changing requests should not be run in bulk or against production.

**Verification scope:** structural review of the sanitized collection; live execution against the original service is neither performed nor claimed. For reproducible, independent QA projects, see the main portfolio.
