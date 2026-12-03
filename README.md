# Ad Automation Tool Privacy Notice

## Who operates the tool

Blaž Kelbl, BKPGA s.p., operates Ad Automation Tool for internal testing. The tool runs on the operator’s computer. It uses Meta’s Marketing API to set up paused test campaigns, ad sets, and ads and check their saved settings.

## What data the tool uses

The tool uses Meta user, ad account, and Page identifiers to check access. It sends test images, ad copy, and campaign settings to Meta to set up the test objects.

The operator supplies credentials through local environment variables. The access token authenticates requests to Meta. If configured, the app secret is used locally to generate a proof. The tool excludes both credentials from its logs.

## Storage and sharing

The tool keeps ad object IDs, image references, and verification results in a local run log for as long as needed to check the tests and reconcile interrupted runs. Meta stores the test objects in the test ad account and handles the data it receives under its own policies.

GitHub Pages hosts this notice. GitHub may log visitor IP addresses for security.

## Questions and deletion requests

To ask about your personal data or request access, correction, or deletion of local test records, email [privacy contact email]. You may also lodge a complaint with the Information Commissioner of Slovenia.
