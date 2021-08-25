# FAQ:

### Can I use Botd for free

Yes, you can. Currently, we create a free token for everyone and look forward to your feedback.

### What are your API rate limits? What if I exhaust a 1M per month quota?

We declare a 1M per month quota, we won't block you until you exceed the month quota several times.

### My token can be stolen because all request information that is sent from the client's browser is open. How to prevent it?

We will have a token management service where you can do request filtering, e.x. allow using the token only from example.com. It will be announced as soon as ready.

### Can you provide a server code to host it on my own server?

Unfortunately, server code is closed source, otherwise, hackers can use it to avoid our system. So, we don't have any on-premise solutions for now.

### Any users see the request to botd.fpapi.io from my web service. How to avoid it?

You can use your own endpoint which will forward the request to botd.fpapi.io. It's easy to do it if you use cloud integration, e.x. [Cloudflare](https://github.com/fingerprintjs/botd-integrations/tree/main/cloudflare).

### Can Botd return false-positive results? What's the accuracy?

We don't have exact numbers for now. We are improving our Botd every day. If a false-positive result is critical for you, we suggest to give a chance for the user (if Botd says that it's a bot) by asking captcha or any other challenges. 


 

