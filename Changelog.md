## New version changelogs in [releases] (https://github.com/OneiricArts/CustomizeNewTab/releases) along with each corresponding built chrome extension zip. 

### v0.9.3 April 13, 2016
- Hotfix! NBA returns 404 on days w/o scheduled games, wasn't handled because I'm an idiot. Will put a real fix for these situations soon.
- More speed - all css inlined into HTML (since not worried about caching, but one time load)

### v0.9.2 April 10, 2016
- Speed! Focused on compression/uglify/efficiency. Removed libraries not needed, or currently in use.
  - Background: now gradient. can easily change (or allow for customization). faster.
- behind the scenes: build process with Gulp. 
  - dev button on top bar, easy access to resetting (doesn't do much yet)

### v0.9.1 April 4, 2016
- Widget resizing completely changed. No longer stretch, change a little depending on screen width instead.
- Little tune-ups for UI.
- Lots of behind the scene code revamp for future changes.

### v0.9.0 March 14, 2016
- NFL draft date fixed
- NBA close game bug fix (less than a minute left, wouldn't mark close games as close games)
- Widget visual code all put into .handlebars files, fixes some of the flash (elements being moved/hidden/shown) on pageload
- Google Analytics tracking pageLoad, start studies on optimization
- code side: local_dev flag for internal features, can turn this into an alpha/beta opt-in in the future

### v0.8.9 March 6, 2016
- Urgent Bug fix --- had a type error in NBA.js, accidentally renamed var and somehow missed typeerror ... so dumb, idiotic, argh
- Scroll through dates! Have added buttons to view yesterday's games, tomorrow's games (can keep clicking to go back and forward indefinitely), and a button to get back to today

### v0.8.5 March 4, 2016
- I have made a change log! since I run the dev branch on my computer its hard to remember what I've changed, and sometimes even to push updates at all!
- Visuals
  - Background of a nice shade of blue, tiles. good enough for now, had to do something about all that grey, its Spring!
- analytics.js
  - upgraded from ga.js
  - exception reporting so I can see bugs I might have missed
- NBA
  - close game highlighting (4th qtr/OT, 5 mins left, within 5)
- Bug Fixes
  - NBA game row highlight bug fix (would highlight the same rows when you opened new tab right after)
- Some additions in least few versions:
  - precompliled handlebars templates
  - material design (FAB)