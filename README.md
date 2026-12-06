![VinShik Dashboard original project banner](docs/assets/banner.svg)

# VinShik Dashboard

A responsive dashboard frontend with animated sample statistics, chart bars and collapsible navigation.

![HTML](docs/assets/badges/html5.svg) ![CSS](docs/assets/badges/css3.svg) ![JavaScript](docs/assets/badges/javascript.svg)

### [Open dashboard demo →](https://vin-shik-hackathon-pied.vercel.app)

*Public page returned HTTP 200 on 4 December 2026; application actions were not tested.*

![Genuine unchanged VinShik dashboard frontend](docs/assets/dashboard.png)

*Local static capture. Figures and chart bars are illustrative; no live business analytics are connected.*

## Implemented interactions

The sidebar can collapse; navigation updates its active state; metric values and bars animate on page load. Notification, settings and profile actions currently log placeholder interactions rather than providing backend workflows. Responsive layout logic exists without establishing comprehensive device coverage.

## Original capture and setup

<img width="1919" height="880" alt="image" src="https://github.com/user-attachments/assets/702c0377-94e0-49ff-b376-e39f68290431" />

## Prototype status and local setup

This is a static dashboard UI prototype. Animated metrics/chart bars are
illustrative sample values, not live business analytics. No backend service,
provider credentials or npm build is required.

From the repository root, with Python 3 or an equivalent static server:

```sh
python -m http.server 5500 --bind 127.0.0.1
```

Open `http://127.0.0.1:5500/index.html`. Existing UI/source and the original
screenshot link are preserved.


## Attribution and verification

Application source, dependencies, existing assets and licensing are preserved. No new build, model training, dependency installation or provider/database test is claimed by this documentation refresh. [Technology icon notices](docs/assets/badges/THIRD_PARTY_NOTICES.md). No project software licence was added.
