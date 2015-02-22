Welcome to the compstat-vs-moving-violation-enforcement wiki!


Crime Data
-------
The public ComSTAT data (drive.google.com/folderview?id=0B9CQYN9fzgbqUDJqcEIySUY5N28&usp=drive_web) doesn't seem to be by precinct, BUT we can reverse engineer http://maps.nyc.gov/crime/ to get by precinct data. (http://maps.nyc.gov/crime/)
For example: http://maps.nyc.gov/crime/js/data.js (not sure if we can harness this: https://github.com/tlevine/nyc-crime-map)


Traffic Data
-------
We can use akilism's nice API to get traffice data - https://github.com/akilism/nyc-moving-violations, this is the API endpoint: http://uturn.wolvesintheserverroom.com/api/precinct/083?year=2013&violation=Speeding

These are the 3 violations we care about:
Not Giving R of W to Pedes
Speeding
Disobey Steady Red Signal

