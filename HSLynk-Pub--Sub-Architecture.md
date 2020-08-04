# Publish and Subscribe (Pub/Sub) Framework in HSLynk

<p>How it works, is that each data source in HSLynk securely publishes its data.  Trusted 3rd party apps can subscribe to that data feed.  When new data comes in, authorized users in trusted apps get notified.   The app users no longer have to keep checking for new information. </p>
<p>We're going to use this for a lot of things:</p>
<ul>
<li>
<p><strong>coordinated entry matches </strong>(right now, coordinated entry match notifications are pushed with email only)</p>
</li>
<li>
<p><strong>client Golden View updates </strong></p>
</li>
<li>
<p><strong>configured alerts processing</strong></p>
</li>
<li>
<p><strong>APR reports availability</strong> (currently email only notifications)</p>
</li>
<li>
<p><strong>import/export file processing updates</strong></p>
</li>
</ul>
<p style="text-align: left;">Here are some diagrams of use cases.  <a href="https://api.hslynk.com/?urls.primaryName=Global%20Api" data-linktype="external" data-val="https://api.hslynk.com/?urls.primaryName=Global%20Api">APIs</a> are here.</p>
<ul>
<li style="text-align: left;">
<p>The first use case shows one users updates getting pushed out to other users listening for changes across the customer account or sharing partners.</p>
</li>
</ul>

![](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/images_for_wiki_pages/Publish-Subscribe-Use-Case-1.png)

<ul>
<li>
<p>The second use case shows the alerting system listening for certain error messages happening within HSLynk, and sending those out, via Slack or email, to support staff and users, inside or outside HSLynk.</p>
</li>
</ul>

![](https://github.com/servinglynk/hslynk-open-source-docs/blob/master/doc/WikiContent/images_for_wiki_pages/Publish-Subscribe-Use-Case-2.png)
