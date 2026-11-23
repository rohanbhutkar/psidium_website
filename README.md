# Psidium Bio website

A minimal static homepage with a WebGL background. To run locally:

```sh
npm install
npm run dev
```

Hosting is private Amazon S3 behind the shared CloudFront distribution. GitHub remains the source repository; GitHub Pages hosting is retired after the root DNS cutover.

Push homepage changes to `main`. `.github/workflows/deploy-aws.yml` uses GitHub OIDC to publish only `index.html`, `styles.css`, `main.js`, `psidium-mark.svg`, and `psidium-logo.png`; it then invalidates those CDN paths and verifies the live byline. No long-lived AWS credentials are stored in GitHub. The deployment role can update only these objects and this distribution.

- Website: https://www.psidiumbio.com/ and https://psidiumbio.com/
- DORA: https://www.psidiumbio.com/dora
- Bucket: `psidium-dora-edge-homepage-flxfgwhtiko2` (`us-east-2`)
- CloudFront: `E2CMWUERKTSZQ8` / `d2rilh36r25m06.cloudfront.net`
- Infrastructure is maintained in `rohanbhutkar/codeveloper`, `deploy/aws/edge.json`.

Squarespace DNS points `www` (CNAME) and the root `@` (ALIAS) to CloudFront. Retain the ACM validation CNAMEs. The application routes are separate CloudFront behaviors, so website publishing does not restart DORA or modify its data.

The S3 bucket is encrypted, private and versioned. Roll back the source commit and rerun this workflow to restore an earlier release.
