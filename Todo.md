* Basics
  - [x] Explanation of Raw, Epochs, Evoked
  - [ ] Add explanation of attributes/fields to docstrings
* Manipulating data
  - [ ] Indexing behavior (~~Raw~~, Epochs, Evoked)
  - [ ] Dropping/Adding channels (~~Raw~~, Epochs, Evoked)
  - [ ] Concatenating (Raw, Epochs, Evoked)
  - [ ] Create from scratch (~~Raw~~, ~~Epochs~~, ~~Evoked~~)
* Info structure
  - [ ] ~~Adding channels~~ - not worth implementing now
  - [x] Creating from scratch (~~Raw~~, ~~Epochs~~, ~~Evoked~~)
  - [ ] Fields in docstring
* Processing
  - [ ] Baselining
  - [x] Filtering
  - [x] Applying a custom function (Hilbert transform amp/phase)
  - [ ] Acting on the raw data (Raw, Epochs, Evoked)
* **Data I/O**
* Exporting
  - [ ] arrays, dataframes, nitime,
  - [ ] hdf5
  - [ ] FIFF
  - [ ] Opening in matlab etc
* Importing
  - [ ] edf, bdf, gdf, etc
  - [ ] fiff (~~Raw~~, Epochs, Evoked)
  - [ ] hdf5

# Future
* Visualization (maybe do this as we explain things in above tutorials)
* All data types
  - [ ] SourceEstimate
  - [ ] AverageTFR

# Chapters to write

 - [ ] Manual page about the statistics API
 - [ ] Tutorial on raw to source estimate
 - [ ] In-depth tutorial on a sample dataset.
     - [ ] Stats in sensor and source space.
     - [ ] Emulate a group study.
 - [ ] Tutorial on covariance estimation and whitening