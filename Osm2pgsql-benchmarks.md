Here are a few [osm2pgsql](https://github.com/openstreetmap/osm2pgsql/) import benchmarks. All tests are run in a VM with two cores running on a Macbook Pro (2016) and importing the [Ile de France](https://download.geofabrik.de/europe/france/ile-de-france.html), [Nord-Pas-de-Calais](https://download.geofabrik.de/europe/france/nord-pas-de-calais.html) and [Auvergne](https://download.geofabrik.de/europe/france/auvergne.html) Geofabrik exports (the three PBF files are first merged together into a single one with `osmium`).

## 8GB of RAM, default config

As a reference, the default VM + osm2pgsql config is 8GB of RAM for the VM, default PostgreSQL configuration from Ubuntu 18.04 LTS and default osm2pgsql configuration (2 cores, 800MB of cache).

The run time for the import is 654s for parsing and a total of 2500s.


## 8GB of RAM, overcommit, more cache and PostgreSQL tuning

First, we can follow the [switch2osm](https://switch2osm.org/loading-osm-data/) guide for loading OSM data. Setting `maintenance_work_mem=128MB` and `work_mem=16MB` in the PostgreSQL configuration, enabling overcommit and running osm2pgsql with `--cache 1000`, the resulting run time is a lot smaller.

The run time for the import is 572s for parsing and a total of 2134s.


## 8GB of RAM, more PostgreSQL tuning

On top of the previous configuration and following [this OSM wiki page](https://wiki.openstreetmap.org/wiki/User:Species/PostGIS_Tuning), I set `fsync off`, `synchronous_commits off` and `autovacuum off` in PostgreSQL configuration. Note that `autovacuum off` is fine for importing data but should be turned back on afterwards. Setting `fsync off` and `synchronous_commits off` should only be set if you don't care about your data (which should be fine for a dev machine).

The run time for the import is 388s for parsing and a total of 1693s.


## 11 GB of RAM

Next, we can try to provide more RAM to the VM. Keeping the same configuration as before, the RAM is increased to 11GB.

The run time for the import is not improved by much, down to a total run time of 1364s.


## 4 GB of RAM

Next, keeping the same configuration, I was wondering whether 4GB of RAM were enough. This is fine, but quite long.

The total run time for the import is 3123s.