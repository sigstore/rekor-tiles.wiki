# sigstore client statistics

These statistics are collected to get better visibility to rekor v2 support in Clients.

Client versions known to support rekor v2 and related components (SigningConfig from TUF, TSA timestamps) well:
* sigstore-python >= 4.0.0
* sigstore-java >= 2.0.0
* cosign >= 2.6.0 (only for some code paths?)
* sigstore-go >= 1.1

## Caveats

These graphs are based on parsing the user-agent header from requests to `timestamp.json` in the TUF repository. The assumption here is that clients (whether signing or verifying) make that request when starting up.

The graphs are useful but there are significant caveats:
* Majority of signing is done by clients that might not access the TUF repository (`chainguard-catalog-syncer`, `apko-builder`, `terraform-provider-cosign`)
* Client user agent bugs are common
* Caching trusted root (so avoiding some TUF requests) could affect the results significantly

## Reports

### Week 40

<img width="50%" src="https://github.com/user-attachments/assets/d0f63ba5-f381-4c7f-8061-515b10e6b3dd" /><img width="50%" src="https://github.com/user-attachments/assets/0b93b6d4-59af-4a50-8ec9-b06245b1fd89" /><img width="50%" src="https://github.com/user-attachments/assets/d30b3420-3b6b-4135-9422-f2482195ef0b" /><img width="50%" src="https://github.com/user-attachments/assets/de208105-3518-441c-8702-bd2d7402c175" />

Known issues:
* cosign does not have a unique user-agent: Current release use `go-http-client`, next release will use `sigstore-go`
* sigstore-js does not have a unique user-agent: currently it uses `make-fetch-happen`
* "GitHub" is actually "GitHub CLI": should change the regex to allow whitespace (I mistakenly thought sigstore-go sometimes uses a space instead of slash to separate name and version but this does not seem to be the case) 

Initial takeaways
* Go ecosystem is by far largest as expected. sigstore-go 1.1.3 is the only known good Go client and that is still below 1% of all Go clients (release was only a week ago, not yet used by released cosign)
* sigstore-python users typically upgrade quickly but 4.0.0 (released 2 weeks ago) is still below 10%: Possibly there are large library users that have not upgraded yet
* Pre-2.0 sigstore-java releases do not use a unique user-agent but the release candidate shows up as 2.0.0

