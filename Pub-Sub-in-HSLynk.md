# Publish and Subscribe in HSLynk

<p>How it works, is that each data source in HSLynk securely publishes its data.  Trusted 3rd party apps can subscribe to that data feed.  When new data comes in, authorized users in trusted apps get notified.   The app users no longer have to keep checking for new information. </p>
<p>We're going to use this for a lot of things:</p>
<ul>
<li>
<p><strong>coordinated entry matches </strong>(right now, notifications are pushed with email only)</p>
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
<p style="text-align: left;">Here are some diagrams of use cases.  We should be rolling this out within the month, and all existing customers will see new <a href="https://api.hslynk.com/?urls.primaryName=Global%20Api" data-linktype="external" data-val="https://api.hslynk.com/?urls.primaryName=Global%20Api">APIs</a> they can use to leverage this new feature.</p>
<ul>
<li style="text-align: left;">
<p>The first use case shows one users updates getting pushed out to other users listening for changes across the customer account or sharing partners.</p>
</li>
</ul>
<p><img class="image-inline" title="update sharing use case" src="../../resolveuid/2f9f6e8c8219440eb66c574711d29efa" alt="" data-linktype="image" data-scale="" data-val="2f9f6e8c8219440eb66c574711d29efa" /></p>
<ul>
<li>
<p>The second use case shows the alerting system listening for certain error messages happening within HSLynk, and sending those out, via Slack or email, to support staff and users, inside or outside HSLynk.</p>
</li>
</ul>
<p><img class="image-inline" title="alerts use case" src="../../resolveuid/b4001f748d6d428696c273dfe56d14d9" alt="" data-linktype="image" data-scale="" data-val="b4001f748d6d428696c273dfe56d14d9" /></p>