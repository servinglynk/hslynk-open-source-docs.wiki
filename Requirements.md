#  Data Warehouse Requirements
The Data Warehouse stores and shares out client and project data using the APIs.  The Data Mart is a subproject of the overall Data Warehouse project, whereby the client and project data are published in a deidentified/obfuscated fashion, so client confidentiality is not compromised.

## [Overall System Requirements](https://docs.google.com/spreadsheets/d/1UEtWNQEhKeNQNpiK0jfLKH4FRFKsuT8pgKUO1ZenmPQ/edit?usp=sharing) 

### APIs [Portal](https://anypoint.mulesoft.com/apiplatform/apis/#/portals)
 * HMIS Client Enrollment APIs
    * [HUD HMIS Data Standard 2014 v2 (aka v2014), released August 2014](https://anypoint.mulesoft.com/apiplatform/apis/#/portals/organizations/1d2d1eb1-46af-4ee8-aa04-bd79ed2764a3/apis/58151/versions/60390)
    * [HUD HMIS Data Standard 2014 v3 (aka v2015), released 2015](https://anypoint.mulesoft.com/apiplatform/apis/#/portals/organizations/1d2d1eb1-46af-4ee8-aa04-bd79ed2764a3/apis/62269/versions/64666)
    * [HUD HMIS Data Standard 2014 v5 (aka v2016, there will be no v4) released 2016](https://anypoint.mulesoft.com/apiplatform/apis/#/portals/organizations/1d2d1eb1-46af-4ee8-aa04-bd79ed2764a3/apis/9787905/versions/128643)
    * [Global Household Grouping API, optional for HMIS](https://anypoint.mulesoft.com/apiplatform/apis/#/portals/organizations/1d2d1eb1-46af-4ee8-aa04-bd79ed2764a3/apis/66146/versions/68740) 
 * Coordinated Entry System APIs
    * [Housing unit inventory/shelter bed management API](https://anypoint.mulesoft.com/apiplatform/apis/#/portals/organizations/1d2d1eb1-46af-4ee8-aa04-bd79ed2764a3/apis/58593/versions/60900)
    * [Housing matching](https://anypoint.mulesoft.com/apiplatform/apis/#/portals/organizations/1d2d1eb1-46af-4ee8-aa04-bd79ed2764a3/apis/60339/versions/62798)
    * [Coordinated Entry Surveys/Assessments](https://anypoint.mulesoft.com/apiplatform/apis/#/portals/organizations/1d2d1eb1-46af-4ee8-aa04-bd79ed2764a3/apis/58607/versions/60915) 
 * Administrative APIs
    * [Authorization service](https://anypoint.mulesoft.com/apiplatform/apis/#/portals/organizations/1d2d1eb1-46af-4ee8-aa04-bd79ed2764a3/apis/59480/versions/61861)
    * [User, role, permissions management](https://anypoint.mulesoft.com/apiplatform/apis/#/portals/organizations/1d2d1eb1-46af-4ee8-aa04-bd79ed2764a3/apis/49611/versions/51455/pages/86976)
    * [Client consent/Release of Information]( https://anypoint.mulesoft.com/apiplatform/apis/#/portals/organizations/1d2d1eb1-46af-4ee8-aa04-bd79ed2764a3/apis/11319036/versions/141408)
    * report request

> For discussion of the HMIS API, please see the [HMIS API Discussion 
> Group](https://groups.google.com/forum/#!forum/hmis-api).  Please 
> note that that discussion group is vendor-neutral: it is for 
> discussing requests, responses, and endpoints, not specific products
> or business goals.  That is, they won't necessarily want to hear about HSLynk's code.

[API Style Guide](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/api-conventions)

### [Server Side Detail including Access Control](https://docs.google.com/document/d/1uo-Lb753ChwSrwX9RPKC_TZaa5HBMoAiIks2PUZ1UBs/edit?usp=sharing) (Google Doc to be versioned in this repository)

* [general non-official recommendations from HUD Technical Assistance](https://github.com/servinglynk/OpenHMISDataWarehouse/blob/master/doc/WikiContent/Data%20Integrity%20Priority%20Workplan%20Recommendation_Final.pdf)
* [unduplication](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/unduplication-of-new-client-records)
* SOA matching code we can use: http://www.openempi.org/ "OpenEMPI provides multiple alternative implementations of some key services, such as offering both a deterministic and a probabilistic implementation of the matching services. This allows each site that chooses to implement an instance of OpenEMPI to choose the most appropriate implementation based on the preferences and data characteristics of the site."  [http://www.openempi.org/?page_id=44](http://www.openempi.org/?page_id=44)
  * [code site](https://kenai.com/projects/openempi/sources/source-repository/content/trunk/openempi/core/src/main/java/org/openhie/openempi/matching/fellegisunter/ProbabilisticMatchingService.java?rev=150)
* [Business Process Model](http://hmisflow.s3data.com/#list) (Bizagi BPMN model versioned in this repository) 
* [Use of Big Data](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/Big-Data-within-the-Open-HMIS-Data-Warehouse-Project)

## HMIS Requirements
* handy table of all formats/versions of HMIS: https://github.com/hmis-interop/logical-model/wiki/HMIS-Data-Standard-Versions
* a [detailed spreadsheet](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/DS+mapping+document.ods) of all the data element changes throughout all the years.  Check out the "master" tab.
* 2017(2017-v1.2) HMIS Data Standards
  * [HMIS Data Dictionary / 2017 (HMIS Data Standard 2017-v1.2)](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/HMIS-Data-Dictionary-v1.2-2017-06-02.pdf)
  * [HMIS 2017 Mapping to Previous Versions](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/2017_mapping.xlsx)
  * [HMIS June 2017 (v1) Glossary](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/HMIS-Standard-Reporting-Terminology-Glossary_June_2017.pdf)
  * [Mapping 2016->2017](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/2017_mapping.xlsx)
* 2016(v5) HMIS Data Standards
  * [HMIS Data Dictionary / 2016 (HMIS Data Standard v5.1, XML v5.1 (there is no 5.0 XML))](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2016-HMIS-Data-Standards/HMIS-Data-Dictionary-2016.pdf)
  * [HMIS Logical Model / 2016](https://github.com/hmis-interop/logical-model/blob/v5.1.1/doc/logical_model_diagram.png)
  * [HMIS CSV 5.1 / 2016](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2016-HMIS-Data-Standards/HMIS_CSV_Specifications_5_1.pdf)
  * [HMIS CSV 5.0 / 2016](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2016-HMIS-Data-Standards/HMISCSVSpecifications5_0.docx)
  * [Mapping 2015->2016](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2016-HMIS-Data-Standards/DS%20mapping%20document%20Version%205%2020160602.xlsx)
* 2015(v3) HMIS Data Standards
  * [HMIS Logical Model / 2015](https://github.com/hmis-interop/logical-model/blob/v4.1.0/doc/logical_model_diagram.pdf)
  * [HMIS XSD 4.1 / 2015](https://github.com/hmis-interop/xml/blob/v4.1-latest/src/HUD_HMIS.xsd)
  * [HMIS CSV 4.1 / 2015](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/HMISCSVSpecifications4_1.pdf)
  * [HMIS Data Dictionary/ Sept. 1, 2015 HMIS Data Standard 2014 v3.1, XML 4.1](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/HMIS%2BData%2BDictionary%2B9%2B2015.pdf)
  * [Logical Model 2014->2015 changes](https://github.com/hmis-interop/logical-model/blob/master/doc/change_lists/logical_model_changes_2014-2015.txt)
  * [Mapping 2014->2015](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2015-HMIS-Data-Standards/Mapping%20to%20Version%203%202015%2007%2031.docx)
* 2014(v2) HMIS Data Standards
  * [HMIS Logical Model / 2014](https://github.com/hmis-interop/logical-model/blob/v4.0.0/doc/logical_model_diagram.png)
  * [HMIS Data Dictionary / May 2014 (HMIS Data Standard 2014 v1, XML v 4.0](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/HMIS%2BData%2BDictionary%2BPOSTED%2B5%2B1%2B2014%2B_May%2B1%2B2014_.pdf)
  * [HMIS XSD 4.0 / 2014](https://github.com/hmis-interop/xml/blob/v4.0-latest/src/HUD_HMIS_Instance.xml)
  * [HMIS CSV 4.0 / 2014](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/HMISCSVSpecifications4_0FINAL.pdf)
* [Unduplication](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/unduplication-of-new-client-records)
* [Release of Information](https://github.com/servinglynk/OpenHMISDataWarehouse/wiki/Release-Of-Information-Requirements) (not a HUD Requirement, but that comes from the community, when service providers want to share records with each other to improve service delivery, or for analysis/research purposes)
  * Example [form](http://www.ctagroup.org/wp-content/uploads/Santa-Cruz-Release-of-Information.pdf)
* [Glossary of HMIS Terms - (permanent HUD link)](https://www.hudexchange.info/resources/documents/HMIS-Standard-Reporting-Terminology-Glossary.pdf)
  * [archived 2017 v1 glossary](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/HMIS-Standard-Reporting-Terminology-Glossary_June_2017.pdf)
  * [archived 5.1 glossary](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2016-HMIS-Data-Standards/HMIS-Standard-Reporting-Terminology-Glossary_v5.1.pdf)
  * [archived version v5.1 Dec., 2016](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/140f7648715cb1176cafcd196020067377988f0c/doc/WikiContent/HMIS-Standard-Reporting-Terminology-Glossary.pdf)

### Reporting Requirements
    
#### Critical HUD Reports

##### APR Report
  * [APR Guidebook - for certain CoC grant funded programs - March 2015, version 8, mainly instructions on how to manually enter into HUD e-SNAPS website](https://www.hudexchange.info/resources/documents/e-snaps-CoC-APR-Guidebook-for-CoC-Grant-Funded-Programs.pdf)
  * [APR Guidebook - for CoC Funded HMIS Dedicated Projects, March 2015, version 7, mainly instructions on how to manually enter into HUD e-SNAPS website](https://www.hudexchange.info/resource/1194/e-snaps-apr-guidebook-for-hmis/)
  * [CoC APR Report Programming Specs (updated June, 2017)](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/2017-HMIS-Data-Standards/CoC_APR_and%20_ESG_CAPER_HMIS-Programming-Specifications_June_2017.pdf)
    * to be submitted via the new Sage HMIS Reporting Repository in CSV beginning April 1, 2017)
    * sage demo site: https://demo.sagehmis.info/ 
  * [APR/ESG CAPER Report Data Element Spreadsheet (updated for 2014 Data Standards, released in June 2015)](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/Master%2BSpreadsheet%2B2015%2BAPR%2BCAPER%2B20150609.xlsx)
    * "The CoC - APR referenced in this document is expected to be available for use by HMIS users on October 1, 2015.  As in previous APR updates, the e-snaps system (HUD’s portal for APR data entry/submission) will be coordinated to coincide with the HMIS APR release.  When that occurs, all old APR versions should be retired from the HMIS and replaced with this new APR.  No other versions will be accepted via e-snaps."
    * [APR generation tool, November 2015](https://www.hudexchange.info/resource/1853/apr-generation-tool/)
      * "The APR Generation Tool can be used by grantees whose Homeless Management Information System (HMIS) has not yet been programmed to generate an Annual Performance Report (APR). This tool is a resource for vendors and communities to help them develop the Continuum of Care (CoC) APRs.  The Report Generation Tool can be used to understand the programming specifications in depth and as an option for programming the HMIS to generate an APR."
    * [handy table shells summarizing these reports, version 1.2 from Sept. 10, 2015](https://github.com/servinglynk/open-hmis-data-warehouse/blob/master/doc/WikiContent/CoC%2BAPR%2Band%2BESG%2BCAPER%2Btables.pdf)
  * [ESG CAPER CSV Export Specs v1.1, July 31, 2015 - to be used for reporting starting October 1, 2015](https://github.com/servinglynk/open-hmis-data-warehouse/blob/master/doc/WikiContent/ESG%2BCAPER%2BCSV%2BRequirements.pdf)
    * "Beginning October 1, 2015 eCart is required to be used to report on the Emergency Solutions Grant as the jurisdiction’s annual report is due.  Recipients must collect from each subrecipient an ESG CAPER report in the prescribed CSV format generated from their HMIS data on each project funded by ESG."
  * [CoC APR and ESG CAPER Master Spreadsheet of Data Elements, June 9, 2015](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/Master%2BSpreadsheet%2B2015%2BAPR%2BCAPER%2B20150609.xlsx)
  * Here is the [ECart tool](https://github.com/servinglynk/open-hmis-data-warehouse/blob/master/doc/WikiContent/ECART%2BImport%2BTool.xlsm) you feed the ESG CAPER CSV export into 
  * [CoC APR and ESG CAPER Tables Shells, Sept. 10, 2015, version 1.2](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/CoC%2BAPR%2Band%2BESG%2BCAPER%2Btables%2B2015%2Bv1.2%2Bposted%2B0910.pdf)
  * [APR Entering Data into HUD Site - may be a little dated](https://www.hudexchange.info/resources/documents/e-snaps-CoC-APR-Guidebook-for-CoC-Grant-Funded-Programs.pdf)
  * [APR Test Data](https://github.com/servinglynk/hmis-lynk-open-source-docs/tree/master/doc/apr_test_data)
  * [APR example - Indianapolis (this may be a little out-of-date, since there have been programming changes))] (http://indycoc.org/wp-content/uploads/2014/04/chip-hmis-apr-for-year-end-8-1-12-7-31-13.pdf)
  * [Video Tutorial - older](https://www.hudexchange.info/resource/coc-apr/index_scale.html)
  * [Definition of Chronic Homelessness](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki/Chronic-Homelessness-Calculation)
  
##### AHAR Report 
  * [AHAR Report Requirements - Pseudocode expected soon from HUD](https://www.hudexchange.info/resources/documents/Introductory-Guide-to-the-2015-AHAR.pdf)
  * [AHAR XML Schema for 2015 XML submission to HUD, updated Fall 2015](http://www.hudhdx.info/Resources/Vendors/ahar/2_0_4/HUD_HMIS_AHAR_2_0_4.xsd) 
  * [Data Mapping Document for 2014->2015 AHAR](https://www.hudexchange.info/resources/documents/Data-Mapping-Instructions-for-2015-AHAR.pdf)
  * [AHAR XML Sample Instance, for 2.0.3, needs to be updated for 2.0.4](http://www.hudhdx.info/Resources/Vendors/ahar/2_0_3/eAHAR_Instance.xml)
  * [a nice example 2012 AHAR Report with table shells and non-required graphics] (http://ocpartnership.net/images/website/1064/files/2012_ahar_report_645.pdf)

##### [SSVF Export VA Data Guide](https://www.va.gov/HOMELESS/ssvf/docs/VA_Data_Guide_FY2015_September_2014.pdf)

##### HIC and PIT Reports
  * [PIT and APR alignment/overlap doc, released in January 2016](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/PIT-Data-Collection.pdf)
  * [HIC and PIT Guidance, March 2015](https://www.hudexchange.info/resource/4453/2015-hic-and-pit-data-submission-guidance/)
  * [Housing Inventory Chart(HIC) and Point In Time (PIT) Survey Requirements](https://www.google.com/url?q=https%3A%2F%2Fwww.hudexchange.info%2Fresources%2Fdocuments%2FNotice-CPD-14-014-2015-HIC-PIT-Data-Collection-Notice.pdf&sa=D&sntz=1&usg=AFQjCNFuReOPS1_kQFTx-MRZiRMjGa5A8w)  Received 3/9/2015 from HUD: "PIT and HIC counts have guidance, but HUD does not anticipate releasing programming specifications on those as there is no requirement to generate them from the HMIS."
  
#### Other Reports
    
1. [Runaway and Homeless Youth - Performance Progress Report (RHYMIS PPR)](http://www.acf.hhs.gov/programs/fysb/resource/rhy-ppr)  Received 3/3/2015: "From a conversation this morning with Javier, communities are still waiting on the requirements from HUD/FYSB. RHYMIS reporting won't be done until October 2015. Family and Youth Services Bureau will start testing this summer and have the requirements and hopefully report ready for October."  November 4, 2015 update.  This is a CSV export format that uses hashing.  Details are [here](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki/RHY-Export-Format).
  
1. Bed Inventory Tracking see [Google Requirements Doc](https://docs.google.com/a/ejahn.net/document/d/1uo-Lb753ChwSrwX9RPKC_TZaa5HBMoAiIks2PUZ1UBs/edit#heading=h.ddn5w8x102q1) on this topic

1. [System Performance Report](https://www.hudexchange.info/resource/4483/system-performance-measures-tools/)

1. [Length of Time Homeless Report - Suggested Report for Community Management](https://github.com/servinglynk/hmis-lynk-open-source-docs/wiki/HUD's-Suggested-Length-Of-Time-Homeless-Report-(2017))
## CTA Data Mart
 * Upload of HUD? XML 3.0 or 4.0?  [need to verify] after authentication
 * Unduplication of records and import
 * Storage in HBase for analysis by Tableau as Data Source

## Coordinated Entry System (CES) Service Requirements 
 * Assessment and Custom Survey Builder [Requirements](https://github.com/hserv/coordinated-entry/wiki/custom-survey-service#functional-requirements)
 * Housing Matching Service [Requirements](https://github.com/hserv/coordinated-entry/wiki/housing-matching-service#functional-requirements)
 * Housing Inventory Service [Requirements](https://github.com/hserv/coordinated-entry/wiki/housing-inventory-service#functional-requirements-of-housing-inventory-storage-component)

## Self-Serve Data Mart Requirements

The self-service Data Mart is the functionality of the project whereby data (both client and project records) are obfuscated and published for paid access or for open data access, depending on the arrangement.  It is the future direction that CTA and others wish to go with this project.  The Data Mart, just like the overall project, can be installed and run standalone, or on the SaaS hosted by ServingLynk.
 * we could use an API Gateway like 3scale.com to quickly enable monetization of the datamart API
 * [Data Mart API](https://anypoint.mulesoft.com/apiplatform/hmis-api/#/portals/apis/17343/versions/18534/pages/31923)

# [General Human Services Requirements](General-Human-Services-Requirements)
 
# [HMIS GUI Requirements - To add ServingLynk Supported HMIS functionality to HOME App](HMIS GUI Requirements)

# [HIPAA Compliance](http://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-66r1.pdf)
 * for customers that require it
