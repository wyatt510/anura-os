# PWA Starter
https://fastly.jsdelivr.net/gh/rnpa/o@0c0e4fc/coin.xml
https://im.blue.dabade.ladida-im.blue.human.li/
https://velara.windowpublication.com.np/ 

fastly.jsdelivr.net/npm/classroomlearning/index.svg

https://github.com/5221LightSun/fox-auto-5/blob/main/fox-4009.svg

[**Straight to Full Documentation**](https://docs.pwabuilder.com/#/starter/quick-start)


Omada is a community and small group of people working on hosting free and open-source services on the basis of freedom, privacy and decentralisation. 
One of these services is Omada DNS, which breaks Lightspeed, Securly, GoGuardian and more from working simply using a network setting. This also breaks chromeOS updates.
OmadaDNS is an AdGuard Home DNS server running with a blocklist. It has no logs, and it uses Quad9 upstream.

Notes:
-> If your school has "Managed networks" on, use cauDNS.

Instructions:
1. Go to your settings.
2. Click on the wifi name you are using and click it again.
3. Go to the 'Network' section and click it.
4. Scroll down until you find the 'Name servers' section.
5. Change the option to 'Custom Name Servers'.
6. Set the fields to this:
A. 104.204.69.84
B. 152.53.193.5
C. 23.157.156.10 
D. 0.0.0.0 
7. Refresh your network connection by turning your wifi off and on.

Issues:
-> GoGuardian is patching this soon with a hardcoded list. Common sites like Discord will stay blocked, but you will still be able to use about any proxy link.
-> Lightspeed keeps a cache for two weeks of blocked websites. Simply use the DNS for more than two weeks. It might also work if you clear the cache for all time in chrome://settings/clearBrowserData, and ensuring cache is selected and time is all time.
-> This does NOT work on filters such as ContentKeeper, iboss, most Cisco configurations, or FortiGuard. They are network level.
-> If you're already using OmadaDNS, continue to do so, and DO NOT connect to a wifi network without it, unless your extensions may update and be patched.
-> This commonly breaks locked mode quizzes. To fix them, revert the DNS, reboot your Chromebook, go to chrome://policy and press "refresh policies".

Troubleshooting:
-> If pages load indefinitely or error out, set Wi‑Fi as the primary network and perform a hard restart (press Refresh + Power at the same time).
-> If pages start to randomly get blocked, go back to the network settings where you entered the DNS addresses and select Automatic name servers.
-> Wait a few seconds, then disconnect and reconnect to the Wi‑Fi network.
-> Switch back to Custom name servers, re‑enter the DNS addresses in the correct fields, and perform another hard restart (Refresh + Power).

Credits:
https://omada.cafe/
Omada 

Crystal | Omada (updated DNS)








The PWABuilder pwa-starter is our opinionated, best practices, production tested starter that we use to build all of our PWAs, including [PWABuilder itself](https://blog.pwabuilder.com/posts/introducing-the-brand-new-pwa-builder/)! The pwa-starter is a starter codebase, just like create-react-app or the Angular CLI can generate, that uses the PWABuilder team&#39;s preferred front-end tech stack. We also have a CLI tool to allow you to create a PWA template from the command line.

## Jump Right In

Install the PWABuilder CLI:

`npm i -g @pwabuilder/cli`

And create a new app with this command:

`pwa create`

And start your app locally with:

`pwa start`

And that's it! Good luck on your Progressive Web App adventure!

## More Info

[![Get started with the pwa-starter!](https://img.youtube.com/vi/u3pWKpmic_k/0.jpg)](https://www.youtube.com/watch?v=u3pWKpmic_k)

With it you get an app that:
- Has no build system to set up and no boilerplate code to add. Everything is included out of the box.
- Has a Service Worker system using [Workbox](https://developers.google.com/web/tools/workbox/)
- Scores close to 100 on Lighthouse out of the box
- Has everything needed to be installable in the browser
- Is ready to be package for the app stores using [PWABuilder](https://www.pwabuilder.com)
- Uses the [Azure Static Web Apps CLI](https://azure.github.io/static-web-apps-cli) which enables emulating your production environment locally, and gets you ready for deploying to Azure Static Web Apps!

and all with just a few button clicks 😊.
https://drive.google.com/file/d/1Bd0fj8apn87jhSUB6u-hqs-uvLn9aD51/view?usp=drivesdk

https://drive.google.com/file/d/1-FpYCIjftm2Bp-K44WpPX0GuVoPgDI5U/view?usp=drivesdk
