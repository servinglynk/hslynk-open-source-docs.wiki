# Minimum viable app support features required

Accommodate additional PIT data elements which are not within the HMIS data stabdard, using one of two approaches already implemented:
* Relational: population of all required data elements into existing or additional relational schemas (implemented in HSLynk as PostgreSQL schema)
  * Custom survey questions can be stored in the survey APIs, which store question and response and can optionally map to HUD HMIS data elements.
* Graph/Data Lake: single, full refresh upload support


# Potential app support features

