# Delete list of vip request in database

URL:
<pre><code>/api/v3/vip-request/[vip_request_ids]/</code></pre>
**vip_request_ids** is the identifier of vip request. Can use multiple ids separate by ";". 

Example with Parameter IDs:

One ID:
<pre><code>/api/v3/vip-request/1/</code></pre>
Many IDs:
<pre><code>/api/v3/vip-request/1;3;8/</code></pre>
GET Param:
<pre><code>keepip=[0|1]</code></pre>

**keepip** = [0|1 - optional]

1 - Keep ip in database

0 - Delete ip in database when hasn't other relationship


***

URL Examples:

Without param **keepip**(Same action keepip=0) 
<pre><code>/api/v3/vip-request/1/</code></pre>
With param **keepip**
<pre><code>/api/v3/vip-request/1/?keepip=[0|1]</code></pre>