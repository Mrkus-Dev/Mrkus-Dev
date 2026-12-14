# MRKX — Engineering roadmap

The goal is to build a cohesive, privacy-aware portfolio rather than many empty repositories. Each project needs a reproducible test, documentation and a clear maturity label.

| Priority | Proposed repository | Deliverable | Dependency |
| --- | --- | --- | --- |
| 1 | mrk-modem-api | Read-only typed modem client and documented supported firmware | Authorized hardware tests |
| 2 | mrk-modem-api-lab | Synthetic XML fixtures, offline regression tests and compatibility matrix | Modem API contract |
| 3 | mrk-network-monitor | Local health dashboard for Armbian/OpenWrt | Read-only adapters |
| 4 | mrk-luci-modem | LuCI signal and traffic view | Verified OpenWrt adapter |
| 5 | mrk-modem-extension | Local browser dashboard, minimal host permissions | Tested modem client |
| 6 | mrk-notify | Opt-in service health and job updates; no SMS forwarding or secrets in logs | Reliable event sources |
| 7 | mrkx-portfolio | Static developer portfolio with links to actual releases | Project metadata |
| 8 | mrkx-dev-blog | Technical articles with reproducible examples and attribution | Documented experiments |

These names are reserved in this plan only; repositories are not created until confirmed on GitHub.

## Existing flagship projects
- [MRK Modem Manager](https://github.com/Mrkus-Dev/mrk-modem-manager): Android prototype. Validate physical modem, manual-login SMS portal, and release signing before claiming stable support.
- [MrKarir AI](https://github.com/Mrkus-Dev/mrkarir-ai): career information MVP. Prioritize official source links, expiry handling, verification status and reliable data ingestion.

## Definition of done
- Document supported hardware, versions, limitations and how to reproduce tests.
- Use synthetic test data and redact personal identifiers, messages, tokens and credentials.
- Use authorized devices and documented interfaces; do not bypass access restrictions.
- Add CI checks, meaningful changelog, a license and upstream acknowledgements when applicable.
- Publish only tested features as implemented. Use alpha/beta labels until verified.
- Prefer local-first operation and explicit permission for external notifications.

## Delivery order
1. Validate existing Android alpha and create offline regression fixtures.
2. Extract a tested modem API library before building multiple adapters.
3. Add health monitoring, then optional notifications.
4. Publish a portfolio and technical articles as working milestones become available.

## References
- https://github.com/alrescha79-cmd/huawei-manager-mobile
- https://github.com/alrescha79-cmd/bruno-huawei-lte-api
- https://openwrt.org/

References are learning resources, not claims of affiliation or ownership.
