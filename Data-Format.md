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
[{"month": 10,
  "precincts":[
     {"id": 100
      "data": [{"type": "murder",
                "val": 10},
               {"type": "rape",
                "val": 4},
               {"type": "fatal-crash",
                "val": 5},
               {"type": "staffing-hours"
                "val": 1000},
     {"id": 112
      "data": [{"type": "murder",
                "val": 5},
               {"type": "rape",
                "val": 2},
               {"type": "fatal-crash",
                "val": 3},
               {"type": "staffing-hours"
                "val": 2300}]
  ]}]