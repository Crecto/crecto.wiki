Vs raw [crystal-pg](https://github.com/will/crystal-pg)
---
* Mac OS
* 2.8GHz i7
* 16 GB 1600MHz DDR3
---
* Postgres 9.6
* Crystal 0.41.1
* Crecto 0.8.4
* Crystal-pg 0.14.1
---
```
                           user     system      total        real
insert crecto :        0.590000   0.220000   0.810000 (  3.817000)
insert crystal-pg :    0.130000   0.130000   0.260000 (  3.046762)
                           user     system      total        real
update crecto :        0.700000   0.230000   0.930000 (  5.176854)
update crystal-pg :    0.170000   0.190000   0.360000 (  4.265107)
                           user     system      total        real
delete crecto :        0.490000   0.320000   0.810000 (  5.844786)
delete crystal-pg :    0.120000   0.170000   0.290000 (  4.066028)
```