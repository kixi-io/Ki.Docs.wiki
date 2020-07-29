Ki Time Zones (KTZs) are unique identifiers for common time zone names such as PST for US Pacific Standard Time and JST for Japan Standard Time. Ki Time Zones are disambiguated with a two letter country code prefix. This is necessary for time zone names such as CST, which can mean Chinese Standard Time, US Central Standard Time or Australian Central Standard Time. Their Ki Time Zones are, respectively, CN/CST, US/CST and AU/CST

**Q: Why not use Time Zone IDs from the [IANA time zone database](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)?**

A: Because they are _long_ and heavily redundant (multiple IDs for the same offsets in the same country). For example, everyone in Los Angeles , California (US) will tell you they are in the `PST` time zone, but the IANA timezone ID (written for ISO-8601 date/time) is `[America/Los_Angeles]`. Los Angeles' Ki Time Zone is short, immediately recognizable and unambiguous: `US/PST`. It applies to the entire US Pacific Standard time zone. During daylight savings time, it is US/PDT. Similarly, the IANA timezone ID for Buenos Aires is [America/Argentina/Buenos_Aires]. Argentina has one time zone but 13 IANA time zone IDs, all with the same `UTC-3` offset. The Ki time zone AR/ART applies to the entire country, is short, unambiguous, and easily recognizable as "Argentina Time".

Ki Time Zones are new, and are not yet comprehensive. Currently supported countries are Argentina, China, Japan, Nigeria, the United Kingdom, and the United States.

| KTZ | Country | UTC Offset |
| --- | ------- | ---------- |
| AR/ART  | Argentina | -3 |
| CN/CST  | China | +8 |
| JP/JST  | Japan | +9 |
| NG/WAT | Nigeria | +1 |
| US/AKDT | United States | -8 |
| US/AKST | United States | -9 |
| US/CDT  | United States | -5 |
| US/CST  | United States | −6 |
| US/EDT  | United States | -4 |
| US/EST  | United States | -5 |
| US/HST  | United States | -10 |
| US/MDT  | United States | -6 |
| US/MST  | United States | -7 |
| US/PDT  | United States | -7 |
| US/PST  | United States | -8 |
| UTC     | United Kingdom | 0 |
| GB/DST  | United Kingdom | +1 |


