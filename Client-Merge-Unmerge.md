### Client merge/unmerge in HsLynk

HSLynk uses Open EMPIs master patent index algorithm to determine a global client id to uniquely identify a client. This algorithm is robust and works according the required specification. However, there may be anamolies in the source data which could cause the dedup client id (global client id) to be incorrect and hence there's a need to merge/unmerge those clients. 

### Client Merge

We use the following attributes to determine a client's dedup Id and It is highly possible that when creating a client some essential client information may have been missed or written incorrectly and this may then result in a different dedup client id for a client.
1) First Name
2) Last Name
3) DOB
4) SSN

**For example:**
  ![](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/merge.png)

### Client UnMerge
Clients are often unmerged when we identify that 2 different clients have the same dedupClientId when they should have their own unique dedupClientId.

**For example:**
  ![](https://github.com/servinglynk/hmis-lynk-open-source-docs/blob/master/doc/WikiContent/unmerge.png)

### Technical perspective

Client merge/unmerge is a 2 step process.
1) Call the merge/unmerge endpoint and you'll get an expected dedupClientId.
2) Make a call to the POST /events API to actually make the merge/unmerge.

The documentation for step 1 is below.
* https://api.hslynk.com/?urls.primaryName=Global%20Api#/default/POST_clients-clientId-dedup-merge
* https://api.hslynk.com/?urls.primaryName=Global%20Api#/default/POST_clients-clientId-dedup-unmerge

The documentation for step 2 is below.
* https://api.hslynk.com/?urls.primaryName=Global%20Api#/default/POST_events


