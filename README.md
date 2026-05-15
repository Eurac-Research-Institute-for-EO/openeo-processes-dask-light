# openeo-processes-dask-light
This repository aims to keep openeo-processes-dask-light modular by adopting an xr.Dataset-based model instead of an xr.DataArray-centric approach, enforcing strict process-profile-based implementations, enabling monkey-patchable load_stac, and offloading complex dependencies and processes like IO to openeo-processes-dask-plugins.
