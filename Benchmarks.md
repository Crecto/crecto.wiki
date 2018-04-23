Vs raw [crystal-pg](https://github.com/will/crystal-pg)
---
* Mac OS
* 2.8GHz i7
* 16 GB 1600MHz DDR3
---
* Postgres 9.6
* Crystal 0.24.2
* Crecto 0.8.5
* Crystal-pg 0.14.1
---
```
                           user     system      total        real
insert crecto :        0.560000   0.230000   0.790000 (  3.740793)
insert crystal-pg :    0.130000   0.130000   0.260000 (  3.066058)
                          user     system      total        real
update crecto :       0.800000   0.260000   1.060000 (  5.067525)
update crystal-pg :   0.170000   0.170000   0.340000 (  4.194156)
                           user     system      total        real
delete crecto :        0.500000   0.340000   0.840000 (  6.174741)
delete crystal-pg :    0.130000   0.170000   0.300000 (  4.179074)
                               user     system      total        real
select where crecto:       0.240000   0.170000   0.410000 (  2.301125)
select where crystal-pg:   0.110000   0.150000   0.260000 (  2.021921)
```