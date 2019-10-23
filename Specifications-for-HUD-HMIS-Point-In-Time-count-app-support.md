# Minimum viable app support features required

Accommodate additional PIT data elements which are not within the [HMIS Data Standard APIs](https://api.hslynk.com/?urls.primaryName=2020%20Apis), using one of two approaches already implemented:
* Relational: population of all required data elements into existing or additional relational schemas (implemented in HSLynk as PostgreSQL schema)
  * Custom survey questions can be stored in the [survey APIs](https://api.hslynk.com/?urls.primaryName=Survey%20Service%20Api), which store question and response and can optionally map to HUD HMIS data elements.
* Graph/Data Lake: single, full refresh upload support

Question: Do all PIT data collection implementations use anonymous clientele, or are obfuscated or identified ever ?

# Potential app support features

