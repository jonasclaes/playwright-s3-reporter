---
playwright-s3-reporter: minor
---

- `credentials` is now optional. Without it, the AWS SDK's default credential provider chain is used, so IAM roles such as EKS IRSA work (requested in #2).
- New `skipUploadOnSuccess` option to skip the upload when the run passed (requested in #2).
- Directory listings no longer overwrite the `index.html` of the Playwright report and its trace viewer.
