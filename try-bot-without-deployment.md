# first time
- [ ] signup to https://dashboard.ngrok.com
limitation of free plan:
> HTTP/TCP tunnels on random URLs/ports
1 online ngrok process
4 tunnels per ngrok process
40 connections / minute
- [ ] install ngrok on your computer https://dashboard.ngrok.com/get-started 
- [ ] create unpublished fb page
- [ ] create unpublished fb bot app https://developers.facebook.com/apps/
- [ ] generate Page Access Token (on fb bot app page)
- [ ] run docker-compose with settings (FB_ACCESS_TOKEN, FB_WEBHOOK_TOKEN and FB_WEBHOOK_URL_SECRET_PART) could but it all in docker-compose-dev.yaml file
- [ ] run ngrok 
```bash
ngrok http $(docker-machine ip name-of-your-docker-machine):$(APP-PORT)
# for example ngrok http 192.168.99.100:8080
```
get url to ngrok app, something like: https://314de3a3.ngrok.io
- [ ] setup Webhooks on bot app page (use FB_WEBHOOK_TOKEN and FB_WEBHOOK_URL_SECRET_PART).
webhook will be 
```bash
https://314de3a3.ngrok.io/webhook$(FB_WEBHOOK_URL_SECRET_PART)
# for example https://314de3a3.ngrok.io/webhook_secret
```

get status of connection:
- [ ] http://127.0.0.1:4040

# relaunch 
*actually on mac os ngrok still work after sleep. so there is no much sense to relaunch it, but never the less sometime it could be useful.*

each time when we run ngrok, we get new url something like: https://314de3a3.ngrok.io
so we should update webhook on fb as well (TODO: could we create script for that?)
