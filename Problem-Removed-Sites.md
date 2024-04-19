This page documents problematic or removed sites from the project and the reasons. It'll serve as the location for the "why isn't XYZ site in the project?"

Site | URL | Issue | Date Removed | Last Checked 
--- | --- | --- | --- | --- 
| `9GAG` | `https://9gag.com/u/{account}` | Received a 403 error | 2020-08-10 | 2021-01-20 |
| `AllTrails` | `https://www.alltrails.com/members/{account}` | Received a 403 error | 2023-07-08 | 2023-07-08 |
| `Angellist` | `https://angel.co/p/{account}` | Received a 403 error | 2020-08-10 | 2021-01-21 |
| `Audiomack` | `https://audiomack.com/{account}` | Requires a time stamp and OAUTH | 2020-08-10 | 2021-01-21 |
| `authorSTREAM` | `http://www.authorstream.com/{account}` | Domain parked | 2023-07-06 | 2023-07-06 |
| `Beacons` | `https://beacons.ai/{account}` | CloudFlare | 2024-04-19 | 2024-04-19 |
| `Breach Forums` | `https://breached.vc/User-{account}` | Site/Domain seized by the authorities | 2023-07-06 |
| `Canva` | `https://www.canva.com/p/{account}/` | Received a 403 error | 2020-08-10 | 2021-01-21 |
| `Cash.app` | `https://cash.app/${account}` | CloudFlare | 2024-04-19 | 2024-04-19 |
| `CloudFlare` | `https://community.cloudflare.com/u/{account}` | Received a 403 error | 2023-07-09 | 2023-07-09 |
| `Clusterdafrica` | `https://clusterdafrica.com/@{account}` | Redirects to a completely new URL | 2023-07-08 |
| `Delicious` | `https://del.icio.us/{account}` | Site is down | 2020-08-10 | 2021-01-21 |
| `DIY` | `https://diy.org/{account}` | Requires authentication | 2020-08-10 | 2021-01-21 |
| `dlive.tv` | `https://dlive.tv/{account}` | The DLiveTV site uses POSTs instead of GETs for profile data access. Because our WMN tools can only do GETs, we cannot assess this site now. In the future, if we add POST abilities, we can send something like `curl 'https://graphigo.prd.dlive.tv/' --data-binary '{"query":"query{userByDisplayName(displayname: \"Potato\") {username displayname avatar partnerStatus followers{totalCount}}}"}'` | 2021-01-20 |
| `EightBit` | `http://eightbit.me/{account}` | Requires authentication | 2020-08-10 | 2021-01-21 |
| `EToro` | `https://www.etoro.com/api/logininfo/v1.1/users/{account}` | Requires authentication | 2023-03-13 | 2023-03-12 |
| `Facebook` | `http://mbasic.facebook.com/{account}` | Requires authentication | 2021-09-12 | 2021-09-12 |
| `IGN` | `https://www.ign.com/boards/members/{account}` | Requires authentication | 2020-08-10 | 2021-01-21 |
| `Mastodon-counter.social` | `https://counter.social/@{account}` | 302's since it's behind CloudFlare now | 2023-07-09 | 2023-07-09 |
| `Instagram` | `https://www.instagram.com/{account}/` | Requires authentication to go direct to it but am using Picuki to find IG accounts. |  2020-08-10 | 2021-09-11 |
| `Oracle` | `https://community.oracle.com/people/{account}` | Requires authentication | 2021-01-21 |
| `Pixiv` | `https://www.pixiv.net/en/users/{account}/` | Requires specific numbers for users accounts | 2020-08-10 | 2021-01-21 |
| `Runkeeper` | `https://runkeeper.com/user/{account}/` | Requires authentication | 2020-08-10 | 2021-01-21 |
| `Spotify` | `https://open.spotify.com/user/{account}` | False positive | 2020-08-10 | 2021-01-21 |
| `Stunited` | `http://stunited.org/profile/{account}` | Requires authentication | 2020-08-10 | 2021-01-21 |








