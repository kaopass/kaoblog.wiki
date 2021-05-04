To create a custom domain for your blog you'll have to register a domain with a domain registrar such as Domain.com. Once you have a domain registered, add the following DNS record:

|Type|Name| Content|TTL|
---|---|---|---
|CNAME |{your domain} |shaped-krill-fusn49u0rpoovwvgh0i6za5w.herokudns.com|3600|
|TXT   |{your domain} |	look-for-the-bear-necessities| 3600|

Back in the kaoblog dashboard, add the domain to the Custom Domain field.

Note: We don't currently provide SSL cetificates, so .dev and .app domains will only work if set up through a CDN like Cloudflare with proxy enabled and set to Flexible

# Set up HTTPS on custom domain
* Create a Cloudflare account at Cloudflare.com.
* Move your domain name server to Cloudflare DNS server to the nameservers Cloudflare provides.
* Create a CNAME record as stated above.
* Go to tab SSL-TLS on the Cloudflare page and select your SSL/TLS encryption mode to Flexible.

![](https://camo.githubusercontent.com/9a1d4cae326d40cc13e34aa2b01718e21e5e14ed5d505b4bc65f33267d8821eb/68747470733a2f2f692e696d6775722e636f6d2f71553730555a762e706e67)

# Set up the www subdomain
If you would like to have a www subdomain (eg: https://www.example.com) add the following DNS record:

|Type|Name| Content|TTL|
---|---|---|---
|CNAME |www|shaped-krill-fusn49u0rpoovwvgh0i6za5w.herokudns.com|3600|

![]
(https://camo.githubusercontent.com/c7a467ca9f63204fe6902f56b206c6d7ff4d5dedb7c855318dae65d03785b7f4/68747470733a2f2f696d6775722e636f6d2f426e49304d4a4c2e706e67)