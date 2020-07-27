Table of Contents  
[Overall System Requirements](https://github.com/servinglynk/hslynk-open-source-docs/wiki/Requirements#overall-system-requirements)  
[HMIS Requirements](#hmis-requirements)  
[HMIS Reporting Requirements](#hmis-reporting-requirements)  
[Coordinated Housing Entry System (CES) Requirements](#coordinated-entry-system-ces-service-requirements)  
[General Human Services Requirements](#general-human-services-requirements)  
[HIPAA Compliance](#hipaa-compliance)


HSLynk stores and shares out client and project data using the APIs.  The Data Warehouse is a subproject of the overall HSLynk project, whereby the client and project data are published in a deidentified/obfuscated fashion, so client confidentiality is not compromised.

## [Overall System Requirements](https://docs.google.com/spreadsheets/d/1UEtWNQEhKeNQNpiK0jfLKH4FRFKsuT8pgKUO1ZenmPQ/edit?usp=sharing) 

* [general non-official recommendations from HUD Technical Assistance](https://github.com/servinglynk/OpenHMISDataWarehouse/blob/master/doc/WikiContent/Data%20Integrity%20Priority%20Workplan%20Recommendation_Final.pdf)
* [unduplication](https://github.com/servinglynk/hslynk-open-source-docs/wiki/general-discussion-of-unduplication-of-new-client-records)
* SOA matching code we can use: http://www.openempi.org/ "OpenEMPI provides multiple alternative implementations of some key services, such as offering both a deterministic and a probabilistic implementation of the matching services. This allows each site that chooses to implement an instance of OpenEMPI to choose the most appropriate implementation based on the preferences and data characteristics of the site."  [http://www.openempi.org/?page_id=44](http://www.openempi.org/?page_id=44)
  * [code site](https://kenai.com/projects/openempi/sources/source-repository/content/trunk/openempi/core/src/main/java/org/openhie/openempi/matching/fellegisunter/ProbabilisticMatchingService.java?rev=150) 
* [Use of Big Data](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/Big-Data-within-the-Open-HMIS-Data-Warehouse-Project)
* [HSLynk APIs](https://docs.hslynk.com)

### HMIS Requirements
* handy table of all formats/versions of HMIS: https://github.com/hmis-interop/logical-model/wiki/HMIS-Data-Standard-Versions
* a [detailed spreadsheet](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/DS+mapping+document.ods) of all the data element changes throughout all the years.  Check out the "master" tab.
* [On-the-fly Version Mapping Utility](https://github.com/servinglynk/hslynk-open-source-docs/wiki/Feature:-on-the-fly-HMIS-version-mapping)

#### 2020 (June 2019 v1.3) HMIS Data Standards
  * [HMIS Data Standards](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2020-HMIS-Data-Standards/2019%2006%2024%20FY%202020%20HMIS%20Data%20Standards_FINAL.pdf)
  * [HMIS Data Dictionary](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2020-HMIS-Data-Standards/2020_HMIS_Data_Dictionary.docx)
  * [Mapping 2017->2020](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2020-HMIS-Data-Standards/Mapping_2017_to_2020.xlsm)
  * [HMIS CSV 7.x? / 2020](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2020-HMIS-Data-Standards/HMIS_CSV_Specifications_FY2020.docx)
  * HMIS XML 7.x? / 2020 - _Coming soon!_
  * [HMIS 2020 Glossary](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2020-HMIS-Data-Standards/FY_2020_HMIS_Reporting_Glossary.docx)
#### 2017(2017-v1.3) HMIS Data Standards
  * [HMIS Data Dictionary / 2017 (HMIS Data Standard 2017-v1.3)](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/HMIS-Data-Dictionary-v1.3-2018-03.pdf)
  * [HMIS 2017 Mapping to Previous Versions](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/2017_mapping.xlsx)
  * [HMIS June 2017 (v1) Glossary](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/HMIS-Standard-Reporting-Terminology-Glossary_June_2017.pdf)
  * [Mapping 2016->2017](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/2017_mapping.xlsx)
  * [HMIS XML 6.1.2 / 2017](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/HUD_HMIS_XML_v6.1.2.xsd)
  * [HMIS CSV 6.11 / 2017](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/HMISCSVSpecifications6_11.docx)
  * [HMIS CSV 6.12 / 2017](https://github.com/servinglynk/hslynk-open-source-docs/blob/19f5362f214231d32e79295759e4837961343a2c/doc/WikiContent/2017-HMIS-Data-Standards/HMIS_CSV_Specifications.pdf)
#### 2016(v5) HMIS Data Standards
  * [HMIS Data Dictionary / 2016 (HMIS Data Standard v5.1, XML v5.1 (there is no 5.0 XML))](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2016-HMIS-Data-Standards/HMIS-Data-Dictionary-2016.pdf)
  * [HMIS Logical Model / 2016](https://github.com/hmis-interop/logical-model/blob/v5.1.1/doc/logical_model_diagram.png)
  * [HMIS CSV 5.1 / 2016](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2016-HMIS-Data-Standards/HMIS_CSV_Specifications_5_1.pdf)
  * [HMIS CSV 5.0 / 2016](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2016-HMIS-Data-Standards/HMISCSVSpecifications5_0.docx)
  * [Mapping 2015->2016](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2016-HMIS-Data-Standards/DS%20mapping%20document%20Version%205%2020160602.xlsx)
#### 2015(v3) HMIS Data Standards
  * [HMIS Logical Model / 2015](https://github.com/hmis-interop/logical-model/blob/v4.1.0/doc/logical_model_diagram.pdf)
  * [HMIS XSD 4.1 / 2015](https://github.com/hmis-interop/xml/blob/v4.1-latest/src/HUD_HMIS.xsd)
  * [HMIS CSV 4.1 / 2015](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2015-HMIS-Data-Standards/HMISCSVSpecifications4_1.pdf)
  * [HMIS Data Dictionary/ Sept. 1, 2015 HMIS Data Standard 2014 v3.1, XML 4.1](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/HMIS%2BData%2BDictionary%2B9%2B2015.pdf)
  * [Logical Model 2014->2015 changes](https://github.com/hmis-interop/logical-model/blob/master/doc/change_lists/logical_model_changes_2014-2015.txt)
  * [Mapping 2014->2015](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2015-HMIS-Data-Standards/Mapping%20to%20Version%203%202015%2007%2031.docx)
#### 2014(v2) HMIS Data Standards
  * [HMIS Logical Model / 2014](https://github.com/hmis-interop/logical-model/blob/v4.0.0/doc/logical_model_diagram.png)
  * [HMIS Data Dictionary / May 2014 (HMIS Data Standard 2014 v1, XML v 4.0](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/HMIS%2BData%2BDictionary%2BPOSTED%2B5%2B1%2B2014%2B_May%2B1%2B2014_.pdf)
  * [HMIS XSD 4.0 / 2014](https://github.com/hmis-interop/xml/blob/v4.0-latest/src/HUD_HMIS_Instance.xml)
  * [HMIS CSV 4.0 / 2014](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2014-HMIS-Data-Standards/HMISCSVSpecifications4_0FINAL.pdf)
* [Unduplication](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/unduplication-of-new-client-records)
* [Release of Information](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/Release-Of-Information-Requirements) (not a HUD Requirement, but that comes from the community, when service providers want to share records with each other to improve service delivery, or for analysis/research purposes)
  * Example [form](http://www.ctagroup.org/wp-content/uploads/Santa-Cruz-Release-of-Information.pdf)
* [Glossary of HMIS Terms - (permanent HUD link)](https://www.hudexchange.info/resources/documents/HMIS-Standard-Reporting-Terminology-Glossary.pdf)
  * [archived 2017 v1 glossary](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/HMIS-Standard-Reporting-Terminology-Glossary_June_2017.pdf)
  * [archived 5.1 glossary](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2016-HMIS-Data-Standards/HMIS-Standard-Reporting-Terminology-Glossary_v5.1.pdf)
  * [archived version v5.1 Dec., 2016](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/140f7648715cb1176cafcd196020067377988f0c/doc/WikiContent/HMIS-Standard-Reporting-Terminology-Glossary.pdf)

#### HMIS Reporting Requirements
    
##### Critical HUD Reports

###### APR Report
  * CoC APR and ESG CAPER Report 
    * [2020 report programming specs](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2020-HMIS-Data-Standards/HUD_HMIS_APR_CAPER_Report_Programming_Specifications.pdf)
    * [2018 v1.4 report programming specs](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2018-HMIS-Data-Standards/2018_v1.4_CoC_APR_and%20_ESG_CAPER_HMIS-Programming-Specifications.pdf), v1.4 updated August, 2018
      * to be submitted via the new Sage HMIS Reporting Repository in CSV beginning April 1, 2017)
      * sage demo site: https://demo.sagehmis.info/
    * [2018 v1.3 updated April, 2018)](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2018-HMIS-Data-Standards/HUD%20APR%20_%20CAPER%20%20Programming%20Specifications%202018%2004%2027v1.3.docx)
    * [2017 v1.0 updated June, 2017)](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/v1.0_2017-CoC_APR_and%20_ESG_CAPER_HMIS-Programming-Specifications_June_2017.pdf)
    * [2016 v1.5 [out of sequence, right?] updated Jan 2016](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2016-HMIS-Data-Standards/2016_v1.5-out-of-sequence-HUD%2BAPR%2Band%2BESG%2BProgramming%2BSpecifications.pdf)
  * [APR Test Data](https://github.com/servinglynk/hslynk-open-source-docs/tree/master/doc/WikiContent/2017-HMIS-Data-Standards/HMIS_Test_Kit_Data)
  * [Definition of Chronic Homelessness](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki/Chronic-Homelessness-Calculation)
  
###### AHAR LSA Report
  * 2020 LSA
    * [LSA v2 March 2020](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2020-HMIS-Data-Standards/2020_HMIS_LSA_Report.docx)
  * 2018 LSA
    * [AHAR LSA Report Requirements v1.0 April 2018](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/AHAR_Report/LSA%20Specifications%20v1_0_20180417.pdf)
    * [AHAR LSA CSV Dictionary for Sept. 2018 to HUD](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/AHAR_Report/LSA%20Dictionary_final_20180417_1_.xlsx) 
    * [AHAR LSA CSV Test Data, for LSA v1.0](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/HMIS_Sample_Client_Data-Test_Kit.zip)
    * [AHAR LSA CSV Sample Report, for LSA v1.0](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/AHAR_Report/Sample_AHAR_Report.zip)

###### AHAR HIC and AHAR PIT Reports (new 2018 release in draft version now; expected release March 2018, due September 2018)
  * [PIT and APR alignment/overlap doc, released in January 2016](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/PIT-Data-Collection.pdf)
  * [HIC and PIT Guidance, March 2015](https://www.hudexchange.info/resource/4453/2015-hic-and-pit-data-submission-guidance/)
  * [Housing Inventory Chart(HIC) and Point In Time (PIT) Survey Requirements](https://www.google.com/url?q=https%3A%2F%2Fwww.hudexchange.info%2Fresources%2Fdocuments%2FNotice-CPD-14-014-2015-HIC-PIT-Data-Collection-Notice.pdf&sa=D&sntz=1&usg=AFQjCNFuReOPS1_kQFTx-MRZiRMjGa5A8w)  Received 3/9/2015 from HUD: "PIT and HIC counts have guidance, but HUD does not anticipate releasing programming specifications on those as there is no requirement to generate them from the HMIS."
  
###### [SSVF Export VA Data Guide](https://www.va.gov/HOMELESS/ssvf/docs/VA_Data_Guide_FY2015_September_2014.pdf)


##### Other Reports
    
1. [Runaway and Homeless Youth - Performance Progress Report (RHYMIS PPR)](http://www.acf.hhs.gov/programs/fysb/resource/rhy-ppr)  Received 3/3/2015: "From a conversation this morning with Javier, communities are still waiting on the requirements from HUD/FYSB. RHYMIS reporting won't be done until October 2015. Family and Youth Services Bureau will start testing this summer and have the requirements and hopefully report ready for October."  November 4, 2015 update.  This is a CSV export format that uses hashing.  Details are [here](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki/RHY-Export-Format).
1. Bed Inventory Tracking see [Google Requirements Doc](https://docs.google.com/a/ejahn.net/document/d/1uo-Lb753ChwSrwX9RPKC_TZaa5HBMoAiIks2PUZ1UBs/edit#heading=h.ddn5w8x102q1) on this topic
1. [System Performance Measures Report](https://www.hudexchange.info/resource/4483/system-performance-measures-tools/)
   * [2020 Report Specs](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2020-HMIS-Data-Standards/System_Performance_Measures_Programming_Specifications.docx)
   * [2018 Report Specs](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/2018-HMIS-Data-Standards/Performance%20Measures%20Programming%20Specifications%202018%2012%2006.docx)
   * [Explanatory Videos of the 7 Measures](https://www.hudexchange.info/trainings/system-performance-measures/)
1. [Length of Time Homeless Report - Suggested Report for Community Management](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki/HUD's-Suggested-Length-Of-Time-Homeless-Report-(2017))
1. [HHS PATH Report](https://www.hudexchange.info/resource/5212/final-hmis-programming-specifications-path-annual-report/HHS_PATH_Report//HMIS-Programming-Specifications-PATH-Annual-Report.pdf)
   * [Report Specs](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/)
1. [HUD HMIS Data Quality Report]

## Coordinated Entry System (CES) Service Requirements 
 * Assessment and Custom Survey Builder [Requirements](https://github.com/hserv/coordinated-entry/wiki/custom-survey-service#functional-requirements)
 * Housing Matching Service [Requirements](https://github.com/hserv/coordinated-entry/wiki/housing-matching-service#functional-requirements)
 * Housing Inventory Service [Requirements](https://github.com/hserv/coordinated-entry/wiki/housing-inventory-service#functional-requirements-of-housing-inventory-storage-component)

# [General Human Services Requirements](General-Human-Services-Requirements)
 * [Entity Support to track anything as Linked Open Data (RDF/JSON-LD)](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki/Entity-Support-in-HSLynk)
   * case management (notes, plans, etc.)
   * human services needs and service transactions to taxonomy
   * HMIS point-in-time-count
 * [HMIS GUI Requirements - To add ServingLynk Supported HMIS functionality to HOME App](HMIS GUI Requirements)

# [HIPAA Compliance](http://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-66r1.pdf)
 * for customers that require it
