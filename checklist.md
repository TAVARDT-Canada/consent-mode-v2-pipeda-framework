# PIPEDA & Québec Law 25 Tag Governance Checklist

**Regulatory Framework:** Personal Information Protection and Electronic Documents Act (PIPEDA — OPC Guidelines for Obtaining Meaningful Consent) & Québec Law 25 (Loi 25, default-off tracking/profiling)  
**Maintained by:** [TAVARDT Canada](https://ag.tavardt.com/ca/)

---

## Mandatory Technical & Legal Controls

* **Québec Law 25 (Default-Off Profiling):** Functions identifying, locating, or profiling a user must remain deactivated (`denied`) by default until affirmative opt-in.
* **PIPEDA Principle 3 (Meaningful Consent):** Present plain-language consent choices in English/French before activating analytics or advertising pixels.
* **Cross-Border & Redaction Controls:** Enable `ads_data_redaction` and `url_passthrough` to prevent unconsented click-ID leakage.
* **Revocation Parity:** Allow users to withdraw consent at any time via `tavardtResetConsent()`.

---

## Online Diagnostic Tools

Validate your tag governance using TAVARDT diagnostics:

* [Consent Mode v2 & PIPEDA & Québec Law 25 Validator](https://tools.tavardt.com/ca/consent-mode-v2-checker/)
* [TAVARDT Canada Diagnostic Portal](https://tools.tavardt.com/ca/)

---

## Specialized Advisory

For PIPEDA and Québec Law 25 (CAI) tag governance in Canada, contact **[TAVARDT Canada](https://ag.tavardt.com/ca/contact/)**.
