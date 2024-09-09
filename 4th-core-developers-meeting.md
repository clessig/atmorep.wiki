# 2024-09-09: Minutes from the 4th core developers meeting

### Participants: 
Christian, Nishant, Ankit, Michael T., Julius, Ilaria, Michael L.

### Notes
- update by Nishant: 
    - first tests with running the code
    - started with the evaluation script (using publicy available voricity singleformer)
    - continue with training soon
    - has access to Juwels Booster
-update by Julius
    - access to Juwels Booster
    - work on data downloading and preprocessing 
- pull requests
    - [#35](https://github.com/clessig/atmorep/pull/35):
         - can be performed (await Kacper's action)
    - [#37](https://github.com/clessig/atmorep/pull/37)
         - Kacper suggested to use xarray to ease timestamp-handling
         - xarray also supports dask, but demonstration that reading performance is not degraded with xaaray
    - [#23](https://github.com/clessig/atmorep/pull/23):
         - can be performed
- several open issues, more or less all are assigned
- Nishant mentions that queuing time on Juwels Booster are currently very long
    - use `develbooster` for testing
    - also consider `hdfml` and `juwels` -> Ankit and Asma made the code work there
    - another alternative: Levante, contact Tobias Weigl 