### Can I use Botd for free

Yes, you can. Currently, we create a free token for everyone and look forward to your feedback.

### What are your API rate limits? What if I exhaust a 3M per month quota?

We don't have a rate limit while in beta.
We have a soft monthly quota of 3M API calls per month, but we won't block your token even if you exceed it without discussing with you first.

### My token can be stolen because all request information that is sent from the end-user's browser is open. How to prevent it?

We will have a token management solution where you'll be able to do request filtering, i.e. allow using your token only from your domain (e.g. example.com). It will be announced as soon as it's ready.

### Can you provide your server API code for self-hosting?

Currently our server-side code is not open, otherwise, hackers could read it to learn how to avoid our system. We might have an on-premises solution later.

### My end-users can see your server-side API URL in developer tools. Is there a way to avoid it?

It's easy to do with our [cloud integrations](https://github.com/fingerprintjs/botd-integrations). 
For example you can set up a [CloudFlare](https://github.com/fingerprintjs/botd-integrations/tree/main/cloudflare) worker on your own subdomain and send all requests there.

### Can Botd return false positives? What's your accuracy?

We don't have exact accuracy numbers for now; even though false positive identifications are possible, they are very rare.
We are improving our bot detection daily and have a dedicated R&D team that is always looking for new ways to improve our JavaScript bot detection. 

### What range of probability scores can I consider the client to be a human?

We can divide range [0.0 - 1.0] into 4 blocks:
* [0.0, 0.25) - human
* [0.25, 0.5) - possibly human
* [0.5, 0.75) - possibly bot
* [0.75, 1.0] - bot

Then, you can make your decision depends on your use case.


 

