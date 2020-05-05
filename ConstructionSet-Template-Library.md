The library of ConstructionSet templates is fairly straightforward in its structure.  There are 3 things that define the template: Vintage, Climate Zone, and Construction Type.  The different variations of these three things are described below with the text to the left of the "=" being the human-readable name and the text to the right being the syntax used in the actual name of the ConstructionSet.  The names of the ConstructionSets are a combination of these 3 variables separated by two semicolons (eg. `'2013::ClimateZone1::SteelFramed'`)

VINTAGES:
```
ASHRAE 90.1 2013  |  IECC 2015 = "2013"
ASHRAE 90.1 2010  |  IECC 2012 = "2010"
ASHRAE 90.1 2007  |  IECC 2009 = "2007"
ASHRAE 90.1 2004  |  IECC 2006 = "2004"
1980-2004 (CBECS)              = "1980_2004"
Pre-1980 (CBECS)               = "pre_1980"
```

CLIMATE ZONES:
```
1 - Very Hot    = "ClimateZone1"
2 - Hot         = "ClimateZone2"
3 - Warm        = "ClimateZone3"
4 - Mixed       = "ClimateZone4"
5 - Cool        = "ClimateZone5"
6 - Cold        = "ClimateZone6"
7 - Very Cold   = "ClimateZone7"
8 - Subarctic   = "ClimateZone8"
```

CONSTRUCTION TYPES:
```
SteelFramed     = "SteelFramed"
WoodFramed      = "WoodFramed"
Mass            = "Mass"
Metal Building  = "Metal Building"
```