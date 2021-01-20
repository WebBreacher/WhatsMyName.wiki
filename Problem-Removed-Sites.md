This page documents problematic or removed sites from the project and the reasons. It'll serve as the location for the "why isn't XYZ site in the project?"

Site | URL | Issue | Date Removed
--- | --- | --- | --- 
| `9GAG` | `https://9gag.com/u/{account}` | Received a 403 error | 2020-08-10 |
| `Angellist` | `https://angel.co/p/{account}` | Received a 403 error | 2020-08-10 |
| `Audiomack` | `https://audiomack.com/{account}` | Requires a time stamp and OAUTH | 2020-08-10 |
| `Canva` | `https://www.canva.com/p/{account}/` | Received a 403 error | 2020-08-10 |
| `COLOURlovers` | `https://www.colourlovers.com/lover/{account}` | Advanced Java script code prevents detection | 2020-08-10 |
| `Delicious` | `https://del.icio.us/{account}` | Site is down | 2020-08-10 |
| `DIY` | `https://diy.org/{account}` | Requires authentication | 2020-08-10 |
| `dlive.tv` | `https://dlive.tv/{account}` | The DLiveTV site uses POSTs instead of GETs for profile data access. Because our WMN tools can only do GETs, we cannot assess this site now. In the future, if we add POST abilities, we can send something like `curl 'https://graphigo.prd.dlive.tv/' --data-binary '{"query":"query{userByDisplayName(displayname: \"Potato\") {username displayname avatar partnerStatus followers{totalCount}}}"}'` | 2021-01-20 |
| `EightBit` | `http://eightbit.me/{account}` | Requires authentication | 2020-08-10 |
| `IGN` | `https://www.ign.com/boards/members/{account}` | Requires authentication | 2020-08-10 |
| `Instagram` | `https://www.instagram.com/{account}/` | Requires authentication |  2020-08-10 |
| `Mixer` | `https://mixer.com/api/v1/channels/{account}` | Site doesn't exist anymore | 2020-08-10 |
| `Pixiv` | `https://www.pixiv.net/en/users/{account}/` | Requires specific numbers for users accounts | 2020-08-10 |
| `Runkeeper` | `https://runkeeper.com/user/{account}/` | Requires authentication | 2020-08-10 |
| `Soup.io` | `https://{account}.soup.io/rss` | Sites gets redirected to main page | 2020-08-10 |
| `Spotify` | `https://open.spotify.com/user/{account}` | False positive | 2020-08-10 |
| `Stunited` | `http://stunited.org/profile/{account}` | Requires authentication | 2020-08-10 |
| `Tinder` | `https://www.gotinder.com/@{account}` | Requires authentication | 2020-08-10 |








