# General criteria

Below are some things that must apply to all submissions to Privacy Guides. Each page does have some specific requirements however. Current discussion thread for this is [#24](https://github.com/privacyguides/privacyguides.org/discussions/24).

## Developer submissions

We have these requirements in regard to developers which wish to submit their project or software for consideration.

- Must disclose affiliation, i.e. your position within the project being submitted.

- Must have a security whitepaper if it is a project that involves handling of sensitive information like a messenger, password manager, encrypted cloud storage etc.

  - Third party audit status. We want to know if you have one, or have one planned. If possible please mention who will be conducting the audit.

- Must explain what the project brings to the table in regard to privacy.
  - Does it solve any new problem?
  - Why should anyone use it over the alternatives?

- Must state what the exact threat model is with their project.
  - It should be clear to potential users what the project can provide, and what it cannot.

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
- Delete cookies, local storage, and history on close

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

## Mobile apps

Mobile apps must meet minimum criteria to be listed in Google Play, iOS in regard to security and permissions.

Exceptions are allowed for apps which are refused not due to what permission the app requests, but something else e.g. NewPipe.
