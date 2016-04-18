## Introduction
Often when dealing with important client information in the HUD xml file which is potentially shared across different vendors there are possibilities of such information being misused. The client delidentification is a process where important client information can be stripped out from HUD 4.0 and 4.1 xml.This is achieved via an executable Jar file. On running this process important client related fields like First Name, Last Name, SSN will be stripped from the file and DOB will be rounded to the first of the month. For example of the DOB of a client is listed as (1970-03-05) the output file generated will contain a DOB of 197-03-01.
## Download location:
 [Click here](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/hmis-client-deidentify/hmis-client-deidentify.jar) or navigate to 
https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/hmis-client-deidentify/hmis-client-deidentify.jar
## How to run the process:
It is very easy to run this process, you need to download this executable jar file then run the following command after navigating to location where the executable .jar file is via command prompt on your windows machine or Terminal on Mac.

java -jar hmis-client-deidentify.jar <filePath><br></br>
                           or <br></br>
java -jar hmis-client-deidentify.jar /c/temp/HUD_4_0__6.xml<br></br>

Once you run the above command you will see a new file created in the same location where your .jar file and with name something like HUD_1461013719015_deidentified_out.xml where 1461013719015 is the current timestamp.
## Different responses:
* On successful run of the process you may see a message like this:<br></br>
 _Success: Deidentified the clients in the output file :c:\AWS\HUD_1461013719015_deidentified_out.xml_
* When an input file is not specified you may get an error message: <br></br>
 _Error:Please specify the file name._
* For other exception and error conditions you may receive an error message: <br></br>
  _Error:Please contact hmislynk administrator or sandeep.dolia@gmail.com on why this process does not work._

## Notes:
You need to have JDK installed in your machine. Java 7 and higher versions.