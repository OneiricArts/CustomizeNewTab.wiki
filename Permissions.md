## Current Chrome permissions

To be really diligent, look in [manifest.json](https://github.com/OneiricArts/CustomizeNewTab/blob/master/Chrome/manifest.json) for the most up-to-date permissions (might contain some permissions I am testing and not pushed to extension yet) and then compare with [Chrome Developer docs](https://developer.chrome.com/apps/declare_permissions) for the use.

```
"permissions": [
	"storage",
	"http://www.nfl.com/",
	"http://*.nba.com/*",
	"http://*.nhle.com/*",
	"http://*.mlb.com/*",
	"topSites"
],
"content_security_policy": "script-src 'self' https://www.google-analytics.com/analytics.js 'unsafe-eval'; object-src 'self'"
```

### storage

Needed to store snapshot of schedule/scores to display information if there is no internet connection, but also to display data instantly on new tab page open, since data retrieval can sometimes be slow.

### urls (nfl/nba/nhle/mlb)

(`http://www.nfl.com/`, `http://*.nba.com/*`, `http://*.nhle.com/*`, `http://*.mlb.com/*`)

Needed for access to retrieve schedule/scores from these domains, for corresponding sports. This is better than requesting access like so: `http://*/*`", `https://*/*` which would give permission for all domains. 

### topSites

Needed for access to the top sites on Chrome's standard new tab page. Used in the `Links` widget.

### content_security_policy

Used for Google Analytics. I use this data to see how much each feature is used. This allows me to focus on the aspects that most users care about, or access how I can better implement a feature that is not often used.