# Hotel AirPlay Receiver

AirPlay receiver for hotel Android TVs, used together with the IPTV launcher.

This is an adaptation of the open source project [android-airplay-server](https://github.com/jqssun/android-airplay-server) by jqssun and contributors, licensed under GPL-3.0. The receiver itself is their work. My part is adapting it for the hotel launcher.

## Flow
```mermaid
flowchart LR
  P[Guest phone] -- AirPlay --> R[Receiver on Android TV]
  L[Hotel IPTV launcher] --> R
```

**Stack:** Kotlin, Android TV

---

*Portfolio showcase. No source code or customer data is included here. A demo and technical discussion are available on request.*
