This is a how-to which to create/update SQLAlchemy (ORM) definitions for the postgreSQL database.
It was taken from [#8](https://github.com/openego/ego.io/issues/8#issuecomment-302099463)

0. **Create new branch**, e.g. `feature/release_v0.x.y`
1. **Add Geoalchemy2's Geometry types to sqlacodegen**
Geom columns are translated into NullTypes since sqlacodegen (v1.1.6) doesn't support geometry columns by default. To fix this you have to add the import of Geoalchemy2's Geometry type to codegen.py locally on your installation (e.g. in /usr/local/lib/python3.4/dist-packages/sqlacodegen/codegen.py): `from geoalchemy2 import Geometry` ([source](http://stackoverflow.com/questions/34594165/sqlacodegen-issue-with-geometry-type)).

2. **Run [codegen](https://github.com/openego/ego.io/blob/dev/egoio/tools/sqlacodegen_oedb.sh)**
Add user, pass, server and port to script and run.
I got some warnings which I ignored (not sure if there will result any problems..): \
**Hint** run the shell script from inside your virtual environment.
```
Write table schemas for demand
Write table schemas for economic
Write table schemas for emission
Write table schemas for environmental
/usr/local/lib/python3.4/dist-packages/sqlalchemy/dialects/postgresql/base.py:2783: SAWarning: Skipped unsupported reflection of expression-based index ecjrc_glc2000_rast_idx
  % idx_name)
/usr/local/lib/python3.4/dist-packages/sqlalchemy/dialects/postgresql/base.py:2783: SAWarning: Skipped unsupported reflection of expression-based index noaa_globe_rast_idx
  % idx_name)
Write table schemas for grid
Write table schemas for openstreetmap
/usr/local/lib/python3.4/dist-packages/sqlalchemy/dialects/postgresql/base.py:2790: SAWarning: Predicate of partial index osm_deu_ways_idx ignored during reflection
  % idx_name)
/usr/local/lib/python3.4/dist-packages/sqlalchemy/dialects/postgresql/base.py:2790: SAWarning: Predicate of partial index osm_deu_rels_idx ignored during reflection
  % idx_name)
Write table schemas for political_boundary
Write table schemas for reference
Write table schemas for scenario
Write table schemas for social
Write table schemas for supply
Write table schemas for weather
Write table schemas for model_draft
/usr/local/lib/python3.4/dist-packages/sqlalchemy/dialects/postgresql/base.py:2783: SAWarning: Skipped unsupported reflection of expression-based index enforce_spatially_unique_ioer_urban_share_industrial_rast
  % idx_name)
/usr/local/lib/python3.4/dist-packages/sqlalchemy/dialects/postgresql/base.py:2783: SAWarning: Skipped unsupported reflection of expression-based index ioer_urban_share_industrial_gix
  % idx_name)
```
**Do not forget no stash your credentials!**

3. **Bugfix: Add psql-specific modules / data types**
Some datatypes are not written by sqlacodegen which are to be added manually (example fix [here](https://github.com/openego/ego.io/pull/20/commits/139780a7a976f8b6164fcf9d2a68ca71b1e54249)).

4. ~~_**Bugfix: Map reserved 'metadata' to 'meta_data**
In EgoScenarioLog the attribute `metadata` is used. The attribute collides with the MetaData instance. So to avoid renaming the table column "metadata" in `model_draft.ego_scenario_log` (and accessing scripts) I mapped the table name using "meta_data" (example fix [here](https://github.com/openego/ego.io/pull/20/commits/bcf51a74c9fff659dc865db7f2741a910c976844))._
**UPDATE: Should be fixed, please re-check in next run and if so, delete this paragraph.**~~

5. **Bugfix: Tables ending with `Bus` are translated into `Bu`**
No idea where this *Bu bug (see [here](https://github.com/openego/ego.io/issues/14#issuecomment-291530214)) comes from -> add missing `s`
Occurrences: `model_draft.py` and `grid.py`
(example fix [here](https://github.com/openego/ego.io/pull/20/commits/573e7563231bd1c32ca45cd29d12a338e8e26a17), [here](https://github.com/openego/ego.io/pull/20/commits/5fcc006bf8fc8dc467466faebd4803e161574dfd), [here](https://github.com/openego/ego.io/pull/20/commits/7c175cbf4f994d72fccfafdce2b9f8645121d518)) \
**Update** occurrences can be identified by searching project-wide for "Bu'" and "Bu(" (_please amend list_)

6. **Bugfix: Missing representation of columns in EgoPfHvLoadPqSet.**
The cause of error is unfortunately not known. (example fix [here](https://github.com/openego/ego.io/commit/6fc170aacf3d0acea896c0d7132ab4facdf4e9e8)) 
**UPDATE: Works now. Please re-check in next run and if so, delete this paragraph.**

7. **Adjust [setup.py](https://github.com/openego/ego.io/blob/dev/setup.py)** (example [here](https://github.com/openego/ego.io/pull/20/commits/5a6038cd2ce76a94ac60963b2697fd3cdaeac7c4))
8. **Test it**
9. **Create pull request (to `dev`)**
And give it some time to be tested by other users. (**how long?**)
10. **Merge pull request**
11. Delete obsolete branch `feature/release_v0.x.y`

Further steps concerning the release see [[How to release]].

If you stumble upon any issues with this How-To, please amend this documentation (you may create an issue).