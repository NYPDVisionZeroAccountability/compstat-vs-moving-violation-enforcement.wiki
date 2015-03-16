Array of months, with each month containing an array of police precincts.  Each police precinct array will contain attributes for each of the 7 compstat crimes and moving traffic violations.

Month [
  Precinct [
    Murder:
    Rape:
    Robbery:
    Felony Assault: 
    Burglary: 
    Grand Larceny: 
    Grand Larceny of Motor Vehicles:

          
example:
```
[
 {"month": 10,
  "precincts":[
     {"id": 100
      "data": [{"type": "murder",
                "val": 20},
               {"type": "felony-assult",
                "val": 4},
               {"type": "not-giving-right-of-way",
                "val": 5},
               {"type": "speeding"
                "val": 40},
               {"type": "disobey-steady-red-signal"
                "val": 20},
               {"type": "fatal-crash"
                "val": 20},
               {"type": "staffing-hours"
                "val": 10000}],
     {"id": 112
      "data": [{"type": "murder",
                "val": 20},
               {"type": "felony-assult",
                "val": 4},
               {"type": "not-giving-right-of-way",
                "val": 5},
               {"type": "speeding"
                "val": 40},
               {"type": "disobey-steady-red-signal"
                "val": 20},
               {"type": "fatal-crash"
                "val": 20},
               {"type": "staffing-hours"
                "val": 10000}],
  ],
{"month": 11,
  "precincts":[
     {"id": 100
      "data": [{"type": "murder",
                "val": 22},
               {"type": "felony-assult",
                "val": 5},
               {"type": "not-giving-right-of-way",
                "val": 6},
               {"type": "speeding"
                "val": 42},
               {"type": "disobey-steady-red-signal"
                "val": 23},
               {"type": "fatal-crash"
                "val": 22},
               {"type": "staffing-hours"
                "val": 11000}],
     {"id": 112
      "data": [{"type": "murder",
                "val": 13},
               {"type": "felony-assult",
                "val": 3},
               {"type": "not-giving-right-of-way",
                "val": 2},
               {"type": "speeding"
                "val": 10},
               {"type": "disobey-steady-red-signal"
                "val": 7},
               {"type": "fatal-crash"
                "val": 10},
               {"type": "staffing-hours"
                "val": 8000}],
  ]}
 }
]
```