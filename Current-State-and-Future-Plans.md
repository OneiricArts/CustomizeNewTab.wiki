## Current State
Currently, I have three widgets: NFL, NBA, and Links. They show live scores and the current schedule (week for NFL, day for NBA). NBA also has the standings. The Links widget allows custom links, as well as shows the chrome top sites (from the default new tab page).

Basic Google Analytics support so I can see which functionality is used, and which is not (e.g. do people even really realize the feature is there?).

What I have now built is proof that my idea was practical, useful, and something that myself, and other people, enjoy. The code is at a great place to build off. 

## Future Plans

* Widgets
    - MLB
    - NHL
    - Google Tasks/Calendar
    - flickr pictures for background
* improvements
    - Better design for schedule. I thought a table would be the easiest way to present a simple way, but its not responsive horizontally for my needs, and its not flexible in the information I can show.
        + and need a way to easily show other time frames (last week, tomorrow, etc.)
    - Better Widget handler (Bootstrap grid + cards + something), currently my implementation won't be able to handle lots of widgets
    - ~~change coding workflow so can pre-compile handlebars templates~~ (Done!)
    - performance
        + ~~minify everything?~~ (Done!)
        + require.js?
        + profile
    - native integration
        + notifications apis are nice now
* more quanitified user interaction
    - rely on subjective feedback right now (reddit)
    - surveys + A/B testing + smarter Google Analytics?
* Firefox: just waiting on webextensions
* Safari: Lol. $$$ needed for free extension