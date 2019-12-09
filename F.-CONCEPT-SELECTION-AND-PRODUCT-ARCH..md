# WEIGHTS ASSIGNED TO PRIORITIZED  OBJECTIVES
 |OBJECTIVES|WEIGHTAGES|
|----------|----------|
|SAFETY|10|
| USER-FRIENDLY |9|
|ECONOMY|8|
|PORTABILITY|7|

# PUGH CHART
|OBJECTIVES|DESIGN 1|DESIGN 2|DESIGN 3|
|----------|-------|-------|-------|
|SAFETY|++|DATUM|+|
| USER-FRIENDLY |+|DATUM|+|
|ECONOMY|--|DATUM|-|
|PORTABLE|-|DATUM|-|
|+SCORE|29|0|19|
|-SCORE|23|0|15|
|TOTAL|06|0|4|

# JUSTIFICATION OF PUGH CHART
|DESIGN IDEA NO.|OBJECTIVES|GIVEN SCORE|JUSTIFICATION|
|-------------|----------|----------|-------------|
|1|SAFETY|++|as it is a closed system there are fewer chances for accidents to take place|
|| USER-FRIENDLY |+|easy to operate irrespective of user's knowledge|
||ECONOMY|--|due to the presence of some sensors cost comes beyond the budget of the user|
||PORTABLE|-|due to the size|
|3|SAFETY|+|because of material i.e.,  the wood used in the system|
|| USER-FRIENDLY |+|easy to use because display shows the required instructions to operate the machine|
||ECONOMY|-|many materials are used in this system|
||PORTABLE|-|machine is huge as it is inclined vertically to the ground|

# IDENTIFIED LIST OF SUBSYSTEMS
## 1. Power Unit
## 2. Indication Unit: Blinking led on Bluetooth module indicates the on and off condition of the machine
## 3. Rotating Unit
## 4. Wrapping Unit

# CLUSTERING OF SUBSYSTEMS
![](https://github.com/G-division-2019-2020-odd/Repo-07/blob/master/CLUSTERING.png)

# INERACTIONS BETWEEN SUBSYSTEMS
## 1.Power unit
|Interactions|Power unit|Indication unit|Rotating unit|Wrapping unit|
|------------|---------|--------------|------------|------------|
|Material|No|Yes|Yes|Yes|
|Energy|Yes|No|No|No|
|Data|No|Yes|No|No|
|Spatial arrangement|No|No|Yes|Yes|
 ## 2. Indication unit
|Interactions|Power unit|Indication unit|Rotating unit|Wrapping unit|
|------------|---------|--------------|------------|------------|
|Material|No|No|No|No|
|Energy|Yes|Yes|No|Yes|
|Data|No|Yes|Yes|No|
|Spatial arrangement|No|No|Yes|Yes|
## 3.Rotating unit
|Interactions|Power unit|Indication unit|Rotating unit|Wrapping unit|
|------------|---------|--------------|------------|------------|
|Material|No|Yes|Yes|No|
|Energy|Yes|No|Yes|Yes|
|Data|No|Yes|No|No|
|Spatial arrangement|Yes|No|Yes|Yes|
## 4.Spatial arrangement
|Interactions|Power unit|Indication unit|Rotating unit|Wrapping unit|
|------------|---------|--------------|------------|------------|
|Material|Yes|No|Yes|Yes|
|Energy|No|Yes|Yes|Yes|
|Data|No|Yes|No|No|
|Spatial arrangement|No|No|Yes|Yes|