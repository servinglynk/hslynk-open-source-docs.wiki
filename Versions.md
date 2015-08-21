# API versioning
API urls will be versioned and attached to the anypoint url documentation site.
* whole numbers will be used for API urls
* for the actual API markup, major.minor.patch versioning will be used according to http://semver.org/


# Database Schema Versioning
* The postgres relational/operational database schema will be versioned, preferably also using http://semver.org/ conventions.  Major versions will occur, probably, for HUD updates, liek 2010->2014
* The Big Data (HBase) data warehouse will be versioned, preferably also using http://semver.org/ conventions.  It will change less frequently, and not with each new HUD Logical Model. A field in the 

# Code versions

# Mappings
A mapping document will relate the relational Database Schema versions (major.minor.patch) to the API markup (major.minor.patch) to the version of code (major.minor.patch) that implements the API on the schema.