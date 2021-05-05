## Location

Filename: `[provider name].yml`
Directory: `/_data/providers/dns/`

## Template

```yaml
title: 
homepage: 
source: 
anycast: 
locations:
  - 
  - 
privacy_policy: 
type: 
logs:
  policy: 
  text: 
  link: 
  tooltip: >- 
protocols:
  - name:
    link:
  - name: 
    link: 
dnssec: 
qname_minimization: 
filtering: 
providers: 
  - name: 
    link: 
  - name: 
    link: 
```

## Example

```yaml
title: AdGuard
homepage: 'https://adguard.com/en/adguard-dns/overview.html'
source: 'https://github.com/AdguardTeam/AdGuardDNS/'
anycast: true
locations:
  - CY
privacy_policy: 
  link: 'https://adguard.com/en/privacy/dns.html'
type: 
  name: Commercial
logs:
  policy: true
  text: Some
  link: 'https://adguard.com/en/privacy/dns.html'
  tooltip: >-
    We store aggregated performance metrics of our DNS server, namely the number of complete requests to a particular server, the number of blocked requests, the speed of processing requests.
    We keep and store the database of domains requested in the last 24 hours. We need this information to identify and block new trackers and threats.
    We also log how many times this or that tracker has been blocked. We need this information to remove outdated rules from our filters.
protocols:
  - name: DoH
  - name: DoT
  - name: DNSCrypt
dnssec: true
qname_minimization: true
filtering: Based on server choice
providers:
  - name: 'Choopa, LLC'
    link: 'https://www.choopa.com'
  - name: 'Serveroid, LLC'
    link: 'https://flops.ru/en/about.html'
```

## Detailed Usage

**`title`** (Key, String) - _Required_ - Name of DNS Provider.

**`homepage`** (Key, String) - _Optional_ - Homepage URL.

**`source`** (Key, String) - _Optional_ - Source code URL.

**`anycast`** (Key, Bool) - _Required_ - Whether a provider runs an Anycast network.

**`location`** (Array) - _Required_ - If `anycast: false`: List of physical server locations. If `anycast: true`: Location where company/operator is based.

- Array item (String) - _Required_ - Two letter country code.

**`privacy_policy`** (Dict) - _Required_ - Privacy policy information.

- **`link`** (Key, String) - _Required_ - Privacy policy URL.
- **`tooltip`** (Key, String) - _Optional_ - Additional information (shown on link hover).

**`type`** (Dict) - _Required_ - Type of provider.

- **`name`** (Key, String) - _Required_ - Type, something like "Commercial", "Hobby Project", "Non-Profit", etc.
- **`link`** (Key, String) - _Optional_ - Useful link, for example a link to a parent company or an "About" page.
- **`tooltip`** (Key, String) - _Required_ - Additional information (shown on hover).

**`logs`** (Dict) - _Required_ - Provider's logging policy.

- **`policy`** (Key, Bool) - _Required_ - Whether or not they log. Only set to `false` if they **never** log under **any** circumstances.
- **`text`** (Key, String) - _Optional_ - Clarification text (Replaces checkbox).
- **`link`** (Key, String) - _Optional_ - Link to logging policy if `logs.policy` = `true`.
- **`tooltip`** (Key, String) - _Optional_ - Additional information shown on link hover if `logs.policy` and `logs.link` = `true`

**`protocols`** (Array) - _Required_ - Supported encrypted protocols.

- Array item (Dict) - _Required, Min: 1_
  - **`name`** (Key, String) - _Required_ - Name of protocol (`"DoH"`, `"DoT"`, etc.)
  - **`tooltip`** (Key, String) - _Optional_ - Additional information shown on hover.

**`dnssec`** (Key, Bool) - _Required_ - Whether a provider validates DNSSEC.

**`qname_minimization`** (Key, Bool) - _Required_ - Whether a provider performs QNAME minimization.

**`filtering`** (Key, String) - _Optional, Default: `No`_ - Whether a provider filters DNS queries (adblocker, family protection, etc.).

**`providers`** (Array) - _Optional, Default: Provider Unknown_ - Physical server providers.

- Array item (Dict) - _Required, Min: 1_
  - **`name`** (Key, String) - _Required_ - Name of provider.
  - **`link`** (Key, String) - _Optional_ - Link to provider's homepage.

## Additional Notes

If their physical server provider is the same company as the DNS provider itself, set:

```yaml
providers:
  - name: Self
```

If their physical server provider cannot be determined, set:

```yaml
providers:
  - name: Unknown
```