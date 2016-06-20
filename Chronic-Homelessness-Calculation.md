# **2014 and 2015 Standards**
published July 31, 2012, in the Federal Register (77 FR 45422) 

## Prose from [here](https://www.hudexchange.info/resources/documents/DefiningChronicHomeless.pdf):“either (1) an unaccompanied homeless individual with a disabling condition who
has been continuously homeless for a year or more, OR (2) an unaccompanied
individual with a disabling condition who has had at least four episodes of
homelessness in the past three years.” T


## Pseudocode:

IF: [Age @ Entry] >=18 

AND IF: [disabling condition] = yes

AND 
 * IF: [Residence Prior to Project Entry] = Place not meant for habitation (HUD)"
 * OR IF: [Residence Prior to Project Entry] = "Emergency shelter, including hotel or motel paid for with emergency shelter voucher(HUD)"
 * OR IF: [Residence Prior to Project Entry] = "Safe Haven (HUD)"
 

AND 
 * IF: [Continuously Homeless for at Least One Year]="Yes" 
 * OR IF: [Total Number of Times the Client has been on the streets in ES, or SH in the Past Three Years including today]="4 or more"



# **2016 Standards**
published December 4, 2015, in the Federal Register (80 FR 75791) 

## Prose:
2016 in prose from [here](https://sakai.lampschools.org/access/content/group/44c5c653-66cd-47c3-9c06-44d89ed087ff/Minutes%20Agendas%20and%20Recordings/2016%20Software%20Vendor%20Forums/2016%201%2007%20Software%20Provider%20Meeting%20Synopsis.pdf): 
**Chronic Homelessness Definition Review**
A “chronically homeless” individual is defined to mean a homeless individual with a disability who lives either in a place not meant for human habitation, a safe haven, or in an emergency shelter, or, in an institutional care facility if the individual has been living in the facility for fewer than 90 days and had been living in a place not meant for human habitation, a safe haven, or in an emergency shelter immediately before entering the institutional care facility.

In order to meet the “chronically homeless” definition, the individual also must have been living as described above continuously for at least 12 months, or on at least four separate
occasions in the last 3 years, where the combined occasions total a length of time of at least 12 months. Each period separating the occasions must include at least seven nights of
living in a situation other than a place not meant for human habitation, in an emergency shelter, or in a safe haven. 

## Pseudocode:

IF: [Age @ Entry] >=18 

AND IF: [disabling condition] = "yes"

AND 
 * IF: [client entering from the streets, es or sh] = "yes"
 * OR IF: [project type] = "1", "4" or "8"


AND 
 * IF: [approximate date started living on streets or in that project type 1, 4, or 8] <= [project entry date] – 365 days
 * OR: 
  * IF: ( [regardless of where they stayed last night, that the number of times the client has been on the
streets, in es, or sh in the past three years including today] = "4" 
  * AND
    * IF: [total number of months homeless on the street, in ES, or SH in the past three years] >= 113 (More than 12 months)

  * AND 
    * IF: Each period separating the occasions must include at least seven nights of living in a situation other than a place not meant for human habitation, in an emergency shelter, or in a safe haven.)