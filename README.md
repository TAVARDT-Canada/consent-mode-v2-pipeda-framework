<p align="center">
  <a href="https://ag.tavardt.com/ca/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Consent Mode v2 & PIPEDA & Québec Law 25 Framework (`@tavardt-ca/consent-mode-v2-framework`)

[![CI](https://github.com/TAVARDT-Canada/consent-mode-v2-pipeda-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-Canada/consent-mode-v2-pipeda-framework/actions/workflows/ci.yml)
[![TAVARDT Web Validator](https://img.shields.io/badge/TAVARDT-Web%20Validator-1e00ff.svg)](https://tools.tavardt.com/ca/consent-mode-v2-checker/)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](package.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Personal Information Protection and Electronic Documents Act (PIPEDA: OPC Guidelines for Obtaining Meaningful Consent) & Québec Law 25 (Loi 25, default-off tracking/profiling): zero-dependency JavaScript runtime + **`npx` CLI Auditor** + **GitHub Action**.

## Local Regulatory Requirements

" + "
".join(f"* {it}" for it in r['checklist_items']) + "

***

## 1. Audit your site in 5 seconds (CLI)

Zero cloning, zero dependencies:

```bash
npx @tavardt-ca/consent-mode-v2-framework https://ag.tavardt.com/ca/
```

### Sample terminal output

```text
==============================================================
  TAVARDT: Consent Mode v2 & PIPEDA & Québec Law 25 Auditor
==============================================================
  Target:  https://ag.tavardt.com/ca/
  Score:   [####################] 100/100 (Grade A+)
  Status:  COMPLIANT (>= 80)
--------------------------------------------------------------
  [OK]    consent default declaration present (+25 pts)
  [OK]    Execution order before GTM / gtag.js (+20 pts)
  [OK]    All 4 mandatory v2 signals set to "denied" (+25 pts)
  [OK]    ads_data_redaction & url_passthrough enabled (+10 pts)
  [OK]    No third-party pixels firing before consent (+15 pts)
  [OK]    PIPEDA & Québec Law 25 / Privacy notice reference detected (+5 pts)
--------------------------------------------------------------
  Web validator: https://tools.tavardt.com/ca/consent-mode-v2-checker/
==============================================================
```

### CLI Options (CI/CD & reporting ready)

* `--markdown`: outputs a clean table ready for Pull Requests, Notion, or client reports.
* `--json`: structured output for automation and monitoring.
* `--strict`: exits with code `1` if score < `80` (fails non-compliant deploys).

***

## 2. GitHub Actions Automation (PR Gate)

Add to `.github/workflows/consent-audit.yml`:

```yaml
name: Consent Mode v2 Audit
on: [push, pull_request]

jobs:
  consent-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-Canada/consent-mode-v2-pipeda-framework@v1
        with:
          target: https://ag.tavardt.com/ca/
          strict: 'true'
          format: 'markdown'
```

***

## 3. Runtime Setup in `<head>`

Load `consent-mode-v2.js` strictly **before** Google Tag Manager or `gtag.js`:

```html
<script src="consent-mode-v2.js"></script>
```

### Declarative blocking for third-party pixels (`Meta`, `TikTok`, `Hotjar`, etc.)

Third-party pixels without native Consent Mode support must use `type="text/plain"` and `data-tavardt-consent`:

```html
<script type="text/plain" data-tavardt-consent="marketing">
  fbq('init', 'YOUR_PIXEL_ID');
  fbq('track', 'PageView');
</script>
```

### Browser / npm API (auto-persistence & TypeScript)

```javascript
window.tavardtUpdateConsent({
  marketing: true,
  analytics: true,
  preferences: false
});

const current = window.tavardtGetConsent();
window.tavardtResetConsent();
```

Or via npm / bundler (includes `index.d.ts`):

```bash
npm install @tavardt-ca/consent-mode-v2-framework
```

```ts
import TAVARDTConsent from '@tavardt-ca/consent-mode-v2-framework';

TAVARDTConsent.updateConsent({ marketing: true, analytics: true, preferences: false });
```

***

## 4. Automated Tests

```bash
npm test
```

***

## 5. Frequently Asked Questions (Canadian Legal & Technical FAQ)

### 1. How does this framework satisfy Québec Law 25 (Loi 25) default-off requirements?

Québec Law 25 mandates that technologies identifying, locating, or profiling a user remain deactivated by default. Initializing `ad_storage`, `ad_user_data`, `ad_personalization`, and `analytics_storage` as `denied` enforces default-off compliance until affirmative opt-in.

### 2. What does PIPEDA Meaningful Consent require from a CMP integration?

Under OPC Meaningful Consent Guidelines, organizations must explain what data is collected and with whom it is shared in plain language (English and French in Québec) before calling `window.tavardtUpdateConsent(...)`.

### 3. Are non-Google trackers like Meta Pixel or Clarity blocked automatically?

Yes when marked with `type="text/plain" data-tavardt-consent="marketing"` (or `"analytics"`). The runtime only executes those scripts after explicit category authorization.

### 4. How can a Canadian visitor withdraw consent at any time?

Trigger `window.tavardtResetConsent()` from your cookie preferences link to erase saved consent in `localStorage` and immediately push `denied` updates to GTM.

### 5. How can engineering teams verify PIPEDA and Law 25 readiness in CI/CD?

Run `npx @tavardt-ca/consent-mode-v2-framework https://your-site.ca --strict` or enable the GitHub Action on Pull Requests to fail builds with unblocked pixels or misordered GTM tags.

***

## Useful Links

* **Free Web Validator (Browser):** https://tools.tavardt.com/ca/consent-mode-v2-checker/
* **Corporate Portal:** https://ag.tavardt.com/ca/
* **Technical Checklist:** [checklist.md](checklist.md)
* **Technical Contact:** https://ag.tavardt.com/ca/contact/

***

## License

Distributed under the MIT License. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
