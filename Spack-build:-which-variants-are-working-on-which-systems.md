| Variant      | Darwin | Cori (NERSC) | Laptop | T5 |
| :---         |     :---:      |     :---:      | :---:      |     ---: |
| Default   | <ul><li>[x] works</li><li>[ ] does not work</li></ul> | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>     | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>    | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>    |
| Static   | <ul><li>[ ] works</li><li>[x] does not work</li></ul> | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>     | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>    | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>    |
| Geochemistry   | <ul><li>[x] works</li><li>[ ] does not work</li></ul> | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>     | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>    | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>    |
| Structured   | <ul><li>[x] works</li><li>[ ] does not work</li></ul> | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>     | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>    | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>    |
| ATS Physics   | <ul><li>[x] works</li><li>[ ] does not work</li></ul> | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>     | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>    | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>    |
| I/O    | <ul><li>[x] works</li><li>[ ] does not work</li></ul> | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>     | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>    | <ul><li>[ ] works</li><li>[ ] does not work</li></ul>    |

**Legend**

Default:  `data_model=eptra` + `mesh_type=unstructured` + `mesh_framework=mstk` + `+hypre` + `+shared`

Static: `-shared`

Geochemistry: `+geochemistry`

Structured: `mesh_type=structured`

ATS Physics: `physics=ats`

I/O: `+silo`

**Notes**

On Darwin, the module `openmpi/4.1.2-gcc_11.2.0` was loaded. 

The explicit dependency on the above module was always requested during the installation, doing `^openmpi@4.1.2`


See also [ISSUE#643](https://github.com/amanzi/amanzi/issues/643) for further info.