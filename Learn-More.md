## Data-set

### `DiskIODataset`

- We glob the source directory, sort image and cut off images (by setting `max_num` and `start_idx`) when defining data-set. Don't worry about the shuffling; it is done in data-loader.
- If you want to test all images, set `max_num=-1` and `start=0`.
