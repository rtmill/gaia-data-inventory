# Draft recipes

> **This assumes:** (1) these are **working drafts** in version i of the Gaia recipe schema, which the OHDSI GIS working group has not adopted; the `gaia:` namespace is not registered; (2) "loads" means the recipe was run against the publisher's file in a test harness (a throwaway PostGIS database), **not through gaiaDB**; nothing here is in the Gaia catalog; (3) one file per inventory dataset: where a dataset has several recipes, the one that loads is shown.

One file per inventory dataset that has a recipe which loads in the test harness, named by the inventory id. `MANIFEST.csv` lists each with its recipe id, its state (`loads` on the publisher's full file, or `loads on a sample`) and the date of its last run.

The number of files here is the "with a draft recipe" count in `build/STATE.json` and in the README's funnel. Recipes are written and tested in the working group's recipe workspace and copied here; do not edit them in this folder.

Copied on 2026-12-10.
