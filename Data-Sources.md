Crime Data
-------
The public ComSTAT data doesn't seem to be by precinct, we are reverse engineering http://maps.nyc.gov/crime/ to get the data by precinct data. (http://maps.nyc.gov/crime/) The work is being done in the nyc-crime-map-scraper directory

After this scrape is complete, I do think this is very a valuable API that is hidden behind an obscure source. We will create a nice API for this so people can have programmatic access to the monthly ComSTAT data in the future.

Alternatives:
https://github.com/tlevine/nyc-crime-map is available but it requires too much tweaking, our needs are very simple

(There are also data files here: http://small.dada.pink/nyc-crime-map-data/ but they do not get updated)


Traffic Data
-------
We can use akilism's nice API to get traffice data - https://github.com/akilism/nyc-moving-violations, this is the API endpoint: http://uturn.wolvesintheserverroom.com/api/precinct/083?year=2013&violation=Speeding

These are the violations we care about:  
1 Not Giving RoW to Peds  
2 Speeding  
3 Disobey Steady Red Signal  

Budget Data
-------

Data is available at: https://github.com/BetaNYC/budgetBuddyData

    select responsibility_center_name, sum(value)
    from 'all'
    where budget_period = 'EXECUTIVE BUDGET FY14' and
          agency_name = 'POLICE DEPARTMENT' and
          key = 'AMOUNT' and
          responsibility_center_name like '%PREC%' and
          description like '%UNIF%'
    group by responsibility_center_name
    order by sum(value);

Conditional Fields
-------
* murder
* felony-assault
* not-giving-right-of-way
* speeding
* disobey-steady-red-signal
* staffing-hours
* fatal-crash

(all fields are grouped by month and precinct)