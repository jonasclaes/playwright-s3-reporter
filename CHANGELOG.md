# playwright-s3-reporter

## 1.7.0

### Minor Changes

- - `credentials` is now optional. Without it, the AWS SDK's default credential provider chain is used, so IAM roles such as EKS IRSA work (requested in [#2](https://github.com/jonasclaes/playwright-testmo-reporter/issues/2)).
  - New `skipUploadOnSuccess` option to skip the upload when the run passed (requested in [#2](https://github.com/jonasclaes/playwright-testmo-reporter/issues/2)).
  - Directory listings no longer overwrite the `index.html` of the Playwright report and its trace viewer.

## 1.6.0

### Minor Changes

- dependency updates and security patches

## 1.5.0

### Minor Changes

- add directory listing

## 1.4.1

### Patch Changes

- upgrade dependencies
