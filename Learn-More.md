## 1. Data-set

### `DiskIODataset`

We glob the source directory, sort image and cut off images (by setting `max_num` and `start_idx`) when defining data-set. Don't worry about the shuffling; it is done in data-loader.

If you want to test all images, set `max_num=-1` and `start=0`.

### `create_dataloader`

Since we only support single-process testing with a batch size being one, we set the `batch_size` of test data-loader to be one.

As a result, the input test data is with (B=1, C, H, W) in default.

## 2. Algorithm

This section is strongly associated with [PowerQE](https://github.com/RyanXingQL/PowerQE/wiki/Learn-More). If you want to know how to use it, check it.

### Multi-stage training

Each stage is independent of other stages. Thus, the loss functions, optimizers and schedulers should be assigned for each stage, respectively. Note that the network is the same for all stages.

### Multi-optimizer

You can assign different optimizers for different loss functions. For example, at the second stage of training GANs, the generator and the discriminator possess their own optimizers. We say we have two groups of losses named `dis` and `gen`.

Note that in default, all optimizers possesses all parameters. If you want each optimizer to possess different parameters, edit your own algorithm, especially `create_optimizer` function.

### Deep supervision & dynamic structure

Edit your own algorithm, especially `update_params` function. Check RBQE algorithm in PowerQE for a template.
