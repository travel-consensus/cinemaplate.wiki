    var NetflixRoulette = require('netflix-roulette');

    NetflixRoulette.title('The Boondocks', callbackFunc(error, data), 2005); // 'Year' param is optional


This is also a simple open API, requests in form of:

http://netflixroulette.net/api/api.php?title=The%20Boondocks&year=2005

returns: 

{
  "unit":7474,
  "show_id":70153391,
  "show_title":"The Boondocks",
  "release_year":"2005",
  "rating":"4.0",
  "category":"TV Shows",
  "show_cast":"Regina King, John Witherspoon, Cedric Yarbrough, Gary Anthony Williams, Jill Talley, Gabby Soleil",
  "director":"",
  "summary":"Based on the comic strip by Aaron McGruder, this satirical animated series follows the socially     conscious misadventures of Huey Freeman, a preternaturally smart 10-year-old who relocates from inner-city Chicago to the suburbs.",
  "poster":"http:\/\/netflixroulette.net\/api\/posters\/70153391.jpg","mediatype":1,"runtime":"20 min"
}

Docs: 
  - http://netflixroulette.net/api/
  - https://www.npmjs.com/package/netflix-roulette