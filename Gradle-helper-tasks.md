**manualInit** can trigger the folder structure creation manually if needed.

**cleanUp** tries to delete all folders and caches created, though it may be possible that it fails with a permission error, then one can run the clean.sh with elevation like so: `sudo ./scripts/clean.sh`.

**dockerReboot**, **dockerClean**, **dockerReset** do cleanup tasks in different intensitys.
(Delete Containers only, delete containers and images, delete everything including volumes)