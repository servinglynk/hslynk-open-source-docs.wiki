### Client merge/unmerge in HsLynk

HSLynk uses Open EMPIs master patent index algorithm to determine a global client id to uniquely identify a client. This algorithm is robust and works according the required specification. However, there may be anamolies in the source data which could cause the dedup client id (global client id) to be incorrect and hence there's a need to merge/unmerge those clients. 

### Client Merge

### 1. Use cases:
We use the following attributes to determine a client's dedup Id and It is highly possible that when creating a client some essential client information may have been missed or written incorrectly and this may then result in a different dedup client id for a client.
1) First Name
2) Last Name
3) DOB
4) SSN

**For example:**
  ![](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/merge.png)

### Client UnMerge

### 1. Use cases:
We use the following attributes to determine a client's dedup Id and It is highly possible that when creating a client some essential client information may have been missed or written incorrectly and this may then result in a different dedup client id for a client.
**For example:**
  ![](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/unmerge.png)

### Technical perspective

