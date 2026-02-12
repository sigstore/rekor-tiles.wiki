# sigstore client statistics

These statistics are collected to get better visibility to rekor v2 support in Clients.

Client versions known to support rekor v2 and related components (SigningConfig from TUF, TSA timestamps) well:
* sigstore-python >= 4.0.0
* sigstore-java >= 2.0.0
* cosign >= 2.6.0 (only for some code paths?)
* sigstore-go >= 1.1

If you want another client included here, file an issue in in terraform-modules -- or make a PR to [Clients dashboard](https://github.com/sigstore/terraform-modules/blob/365b64fab6d05030a4d354fe62e90c473af85a44/gcp/modules/monitoring/infra/clients.json).

## Caveats

These graphs are based on parsing the user-agent header from requests to `timestamp.json` in the TUF repository. The assumption here is that individual clients (whether signing or verifying) make that request when starting up.

The graphs are useful but there are significant caveats:
* Majority of signing is done by clients that might not access the TUF repository (`chainguard-catalog-syncer`, `apko-builder`, `terraform-provider-cosign`): there are ~20M new entries in the Rekor logs every week
* Likewise any verifying-at-scale is likely invisible to us as it can be done 99% offline by caching the TUF repository responses: e.g. PyPI is not going to access any Sigstore infrastructure when verifying an individual PyPI attestation
* Client user agent bugs are common (in particular cosign identifies as "Go-http-client" or "sigstore-go" depending on version)

## Reports

### Week 7, 2026

<img width="50%" src="https://github.com/user-attachments/assets/2160eb45-a461-483c-a151-2dfd593ccaa8" /><img width="50%" src="https://github.com/user-attachments/assets/b7f9193c-8b7e-4218-a4ce-a1b3e5c4c61d" /><img width="50%" src="https://github.com/user-attachments/assets/bff6f99d-8fc9-4a76-b615-05b3dc0d3f71" /><img width="50%" src="https://github.com/user-attachments/assets/5073c2b2-2878-49d8-8213-bbb88a2737ff" />


### Week 4, 2026

<img width="50%" src="https://github.com/user-attachments/assets/11ff8990-16e5-4c1c-80a6-312c40277362" /><img width="50%" src="https://github.com/user-attachments/assets/383cf71a-d148-4584-b9d9-bd4c482eac6b" /><img width="50%" src="https://github.com/user-attachments/assets/c3802448-972b-4378-a4c6-8e7210510d63" /><img width="50%" src="https://github.com/user-attachments/assets/85118da9-c0be-4038-9bc9-072c3d5236ce" />

* long break since last snapshot
* 36% of traffic is now known to be rekor 2 compatible, an increase of 32 percentage points in the 4 months of book keeping 
* go ecosystem (and as a result sigstore as a whole) is still using a lot of older code: 11M requests out of 18M were from `go-http-client`. Most of those are likely older cosign. This fraction is smaller than it was a month ago but only marginally so.
* sigstore-go is still getting new users but slower now (~1M+ per month): I think we can't expect this accelerate without new incentives
* python seems to have stabilized at 80%+ v2 compatible


### Week 47, 2025

<img width="50%" src="https://github.com/user-attachments/assets/4ced9022-0f3a-49de-8eb7-471f138e0e8b" /><img width="50%" src="https://github.com/user-attachments/assets/3b20e490-a7e9-4993-8d04-8097226f057e" /><img width="50%" src="https://github.com/user-attachments/assets/78cc0f64-7a56-4100-8cba-b26621d54ae7" /><img width="50%" src="https://github.com/user-attachments/assets/83a18c0e-d9af-4d2e-89a5-04583be2b820" />

### Week 45, 2025

<img width="50%" src="https://github.com/user-attachments/assets/13fdc46f-7302-4f61-8600-bd30a26f6f10" /><img width="50%" src="https://github.com/user-attachments/assets/cf491b56-48f1-4025-9248-140bf82617f7" /><img width="50%" src="https://github.com/user-attachments/assets/1fd18287-05dc-47f5-808d-a2142585bc6a" /><img width="50%" src="https://github.com/user-attachments/assets/4a54ec5c-8019-4cc1-9393-94098a25cc42" />

* Nothing has meaningfully changed since since last week 
* sigstore-java 2.0 is still a release candidate so traffic is minimal

### Week 44, 2025

<img width="50%" src="https://github.com/user-attachments/assets/a6d845a4-9265-49ae-a77b-5dfde9293559" /><img width="50%" src="https://github.com/user-attachments/assets/49022c15-33e6-4da6-92a2-820ba097dab3" /><img width="50%" src="https://github.com/user-attachments/assets/13cb4a6a-5c8a-45c6-83de-4e6333c3860c" /><img width="50%" src="https://github.com/user-attachments/assets/b4363270-999b-4ad1-90f2-2d56042a9a8a" />

* Number of requests total in past week was 15.7M so the floor estimate for _"rekor v2 compatible share"_ is now 26% (real number is likely larger as sigstore-go 1.1.0-1.1.2 identify as Go-http-client)
* sigstore-go 1.1.3 still sees large growth (+1M this week) as cosign users upgrade. 24% of all golang traffic is now sigstore-go 1.1.3
* sigstore-python upgrade is now 98% complete

### Week 43, 2025

<img width="50%" src="https://github.com/user-attachments/assets/05519f99-b82f-4341-9930-dac024c4cb2a" /><img width="50%" src="https://github.com/user-attachments/assets/a4e56a4b-4d44-4bb2-aa8b-4bcaf51258a2" /><img width="50%" src="https://github.com/user-attachments/assets/d0bc595a-fba8-4cd9-b305-a872b36e2231" /><img width="50%" src="https://github.com/user-attachments/assets/25fdfd2f-d1ef-40bf-9c07-ae550a197b15" />

* ~19% of all traffic seems to be rekor v2 compatible (real number is likely higher, see sigstore-go note below)
* sigstore-go 1.1.3 uptake is now really taking off: it looks like ~18% of all golang based traffic is now sigstore-go 1.1.3 (note that versions 1.0.0-1.1.2 identify as "Go-http-client")
* sigstore-python userbase is now overwhelmingly on 4.x releases (the sudden change supports the idea that usage comes largely from single or few sources). sigstore-python overall usage has returned from last weeks unexplained dip

### Week 42, 2025

<img width="50%" src="https://github.com/user-attachments/assets/e0026d39-3678-499f-8417-a1887f2a3f43" /><img width="50%" src="https://github.com/user-attachments/assets/fd55822d-7b17-4579-9beb-485ce0a0f1a9" /><img width="50%" src="https://github.com/user-attachments/assets/334a714e-e97c-41e4-9da8-e872eea92c61" /><img width="50%" src="https://github.com/user-attachments/assets/f7e185f6-61c2-450d-b1f7-2b023213bd70" />

* sigstore-go 1.1.3 uptake looks pretty good (it has not made a dent in generic go-http-client yet but sigstore-go overall seems to be on an upwards trend)
* sigstore-python has an interesting trend where the overall traffic is much lower now than it was 2 weeks ago
* Just for comparison, rekor.sigstore.dev created 18M entries in the last week: this is a reminder that these numbers should not be used for the absolute numbers but to see trends.

### Week 41, 2025

<img width="50%"  src="https://github.com/user-attachments/assets/eb44254c-bcfd-4bf5-a8fd-3521d3e0d387" /><img width="50%"  src="https://github.com/user-attachments/assets/4b10be97-1090-4678-97e6-1c250f4bea44" /><img width="50%"  src="https://github.com/user-attachments/assets/5af8fb0c-1dc2-46a8-b9aa-c4d8fd7f6e67" /><img width="50%" src="https://github.com/user-attachments/assets/6fd54b31-d443-49f2-9f40-08a2d2112dac" />

* Fresh cosign release should now identify as sigstore-go 1.1.3: This is now visible in the sigstore-go version stats (1.1.3 is 20% of all sigstore-go traffic). The generic "Go-http-client" has not decreased measurably: it could still be from cosign, just a pinned version
* sigstore-python 3.6.5 traffic (that is still 85% of all sigstore-python traffic) is likely largely from PyPI and the gh-action-pypi-publish GitHub action

### Week 40, 2025

<img width="50%" src="https://github.com/user-attachments/assets/d0f63ba5-f381-4c7f-8061-515b10e6b3dd" /><img width="50%" src="https://github.com/user-attachments/assets/0b93b6d4-59af-4a50-8ec9-b06245b1fd89" /><img width="50%" src="https://github.com/user-attachments/assets/d30b3420-3b6b-4135-9422-f2482195ef0b" /><img width="50%" src="https://github.com/user-attachments/assets/de208105-3518-441c-8702-bd2d7402c175" />

Known issues:
* cosign does not have a unique user-agent: Current release use `go-http-client`, next release will use `sigstore-go`
* sigstore-js does not have a unique user-agent: currently it uses `make-fetch-happen`
* "GitHub" is actually "GitHub CLI": should change the regex to allow whitespace (I mistakenly thought sigstore-go sometimes uses a space instead of slash to separate name and version but this does not seem to be the case) 

Initial takeaways
* Go ecosystem is by far largest as expected. sigstore-go 1.1.3 is the only known good Go client and that is still below 1% of all Go clients (release was only a week ago, not yet used by released cosign)
* sigstore-python users typically upgrade quickly but 4.0.0 (released 2 weeks ago) is still below 10%: Possibly there are large library users that have not upgraded yet
* Pre-2.0 sigstore-java releases do not use a unique user-agent but the release candidate shows up as 2.0.0

