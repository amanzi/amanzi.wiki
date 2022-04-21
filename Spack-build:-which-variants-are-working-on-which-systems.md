| Variant      | Darwin (LANL) | Cori (NERSC) | Mac Laptop | Piquillo (T5) |
| :---         |     :---:      |     :---:      | :---:      |     ---: |
| Default   | <ul><li>[x] builds</li><li>[ ] tests pass </li></ul> |  <ul><li>[x] builds</li><li>[ ] tests pass </li></ul>    |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |   <ul><li>[x] builds</li><li>[ ] tests pass </li></ul>    |
| Static   | <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul> |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |
| Geochemistry   | <ul><li>[x] builds</li><li>[ ] tests pass </li></ul> |  <ul><li>[x] builds</li><li>[ ] tests pass </li></ul>    |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |  <ul><li>[x] builds</li><li>[ ] tests pass </li></ul>   |
| Structured   | <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul> |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>    |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |
| ATS Physics   | <ul><li>[x] builds</li><li>[ ] tests pass </li></ul> |  <ul><li>[x] builds</li><li>[ ] tests pass </li></ul>    |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |  <ul><li>[x] builds</li><li>[ ] tests pass </li></ul>   |
| I/O   | <ul><li>[x] builds</li><li>[ ] tests pass </li></ul> |  <ul><li>[x] builds</li><li>[ ] tests pass </li></ul>    |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |  <ul><li>[x] builds</li><li>[ ] tests pass </li></ul>   |
| Data Model   | <ul><li>[x] builds</li><li>[ ] tests pass </li></ul> |  <ul><li>[x] builds</li><li>[ ] tests pass </li></ul>    |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |  <ul><li>[x] builds</li><li>[ ] tests pass </li></ul>   |
| Mesh Framework   | <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul> |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>    |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |
| Tests Off   | <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul> |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>    |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |  <ul><li>[ ] builds</li><li>[ ] tests pass </li></ul>   |

**Legend**

Default:  `data_model=eptra` + `mesh_type=unstructured` + `mesh_framework=mstk` + `+hypre` + `+shared` + `+tests`

Static: `-shared`

Geochemistry: `+geochemistry`

Structured: `mesh_type=structured`

ATS Physics: `physics=ats`

I/O: `+silo`

Data Model: `data_model=tpetra`

Mesh Framework: `mesh_framework=moab`

Tests Off: `-tests`

**Notes**

See README.md in folder `amanzi/spack-repo` for details on what specs are used on different systems. 

See also [ISSUE#643](https://github.com/amanzi/amanzi/issues/643) for further info.