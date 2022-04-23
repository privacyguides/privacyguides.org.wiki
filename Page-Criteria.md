# General criteria

Below are some things that must apply to all submissions to Privacy Guides. Each page does have some specific requirements however. Current discussion thread for this is [#24](https://github.com/privacyguides/privacyguides.org/discussions/24)

Eventually the plan will be to put this data on each page once the migration from legacy is complete

## Browsers

This discussion [#231](https://github.com/privacyguides/privacyguides.org/discussions/231) outlines criteria [browser recommendations](https://privacyguides.org/browsers/) page.

### Security Features

- Active maintenance with timely updates
- Option to show IDNs as punycode (don't think mobile browsers support this)

### Security/Privacy Features

- HTTPS-only mode
- Isolation/Partition (like FPI)
- TLS 1.0/1.1 are disabled by default

### Privacy Features

- Freely configurable search engine
- Full telemetry opt-out
- Urlbar suggestions can be disabled
- Delete cookies,localStorage,histroy,... on close

## Search Engines

- Must not do targeted advertising
- Must not log IP addresses

## DNS

- Must support DNSSEC
- Must have anycast
- QNAME Minimization

## VPNs

- Must support multihop

## Mobile Operating Systems

- Must support verified boot on at least some of the targeted devices
- Must ship production builds
- Must have encryption at rest
