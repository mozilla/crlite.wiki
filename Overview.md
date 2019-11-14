CRLite is a WebPKI-wide certificate revocation system, to be distributed via Remote Settings for all Firefox users, replacing OCSP. We're experimenting with it now using a pre-production CRLite instance and manual inspection and submission of CRLite filter files to Remote Settings.

# Components
As of this writing, CRLite consists of several components:

## Google Firestore
Bulk storage of all unexpired certificates in the Web PKI, as well as CT log metadata. They are organized in a heirarchy:
```
logs
    /<url>
ct
    /<expiration date string>
               /issuer
                       /<issuer SPKI string>
                                /certs
                                       /<certificate SPKI string>
```

## Google Memorystore (Redis)
Fast lists of all unexpired certificate serial numbers, their issuers, and metadata (such as CRL distribution URLs).

## A container, `crlite-fetch`
https://github.com/mozilla/crlite/tree/master/containers/crlite-fetch

This uses the [ct-fetch tool from ct-mapreduce](https://github.com/jcjones/ct-mapreduce/tree/master/cmd/ct-fetch) to download from all CT logs, placing the certificates into Firestore and the Memorystore/Redis cache. This container runs as an always-on Kubernetes deployment.

## A container, `crlite-generate`
https://github.com/mozilla/crlite/tree/master/containers/crlite-generate

This run-to-completion Kubernetes cronjob uses several tools to construct a CRLite filter, and publish it, ultimately to Remote Settings.

## A container, `crlite-rebuild`
https://github.com/mozilla/crlite/tree/master/containers/crlite-rebuild

This run-to-completion Kubernetes job is used when the Memorystore/Redis cache is invalid in some way. It reads all unexpired entries from the Google Firestore and rebuilds the Memorystore data.

## Google Stackdriver
Metrics are published to Stackdriver for overall system health, as are logs. Errors and warnings are generally of two categories: 
1. Problems with infrastructure performance, which are still being addressed via adjustments to how operations are performed
2. Problems with the WebPKI, which might well be used by the Mozilla CA Root Program for enforcement