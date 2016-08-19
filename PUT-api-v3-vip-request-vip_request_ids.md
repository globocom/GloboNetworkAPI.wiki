# Update list of vip request in database

URL:
<pre><code>/api/v3/vip-request/[vip_request_ids]/</code></pre>
**vip_request_ids** is the identifier of vip request. Can use multiple ids separate by ";". 

Example with Parameter IDs:

One ID:
<pre><code>/api/v3/vip-request/1/</code></pre>
Many IDs:
<pre><code>/api/v3/vip-request/1;3;8/</code></pre>

Request body:
<pre><code>{
    "vips": [{
        "business": [string],
        "created": [boolean],
        "environmentvip": [environmentvip_id],
        "id": [vip_id],
        "ipv4": [ipv4_id],
        "ipv6": [ipv6_id],
        "name": [string],
        "options": {
            "cache_group": [optionvip_id],
            "persistence": [optionvip_id],
            "timeout": [optionvip_id],
            "traffic_return": [optionvip_id]
        },
        "ports": [{
            "id": [vip_port_id],
            "options": {
                "l4_protocol": [optionvip_id],
                "l7_protocol": [optionvip_id]
            },
            "pools": [{
                    "l7_rule": [optionvip_id],
                    "l7_value": [string],
                    "order": [interger],
                    "server_pool": [server_pool_id]
                },..],
            "port": [integer]
            },..],
        "service": [string]
    },..]
}</code></pre>


URL Examples:
<pre><code>/api/v3/vip-request/1/</code></pre>