| Variant      | Darwin | Cori (NERSC) | Laptop | T5 |
| :---         |     :---:      |     :---:      | :---:      |     ---: |
| Default   | <ul><li>[x] builds</li><li>[ ] tests pass </li></ul> |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>    |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |   <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>    |
| Static   | <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul> |  N/A  |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |
| Geochemistry   | <ul><li>[x] builds</li><li>[ ] tests pass </li></ul> |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>    |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |
| Structured   | <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul> |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>    |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |
| ATS Physics   | <ul><li>[x] builds</li><li>[ ] tests pass </li></ul> |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>    |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |
| I/O   | <ul><li>[x] builds</li><li>[ ] tests pass </li></ul> |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>    |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |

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