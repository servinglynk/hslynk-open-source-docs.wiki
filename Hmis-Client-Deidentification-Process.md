## Introduction
Often when dealing with important client information in the HUD xml file which is potentially shared across different vendors there are possibilities of such information being misused. The client delidentification is a process where important client information can be stripped out from HUD 4.0 and 4.1 xml.This is achieved via an executable Jar file. On running this process important client related fields like First Name, Last Name, SSN will be stripped from the file and DOB will be rounded to the first of the month. For example of the DOB of a client is listed as (1970-03-05) the output file generated will contain a DOB of 197-03-01.

## How to run the process:
It is very easy to run this process, you need to download this executable jar file then run the following command after navigating to location where the executable .jar file is via command prompt on your windows machine or Terminal on Mac.

java -jar hmis-client-deidentify.jar HUD_4_0__6.xml
or 
java -jar hmis-client-deidentify.jar /c/temp/HUD_4_0__6.xml

## Notes:
You need to have JDK installed in your machine. Java 7 and higher versions.
