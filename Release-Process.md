1. Create a new branch, e.g., `release/0.1.0`
1. Bump version in `hdfs3/__init__.py` and `conda-recipes/hdfs3/meta.yaml`
1. Create and merge PR from new branch
1. Create a [new release](https://github.com/dask/hdfs3/releases) in Github and use the version, for example
   * Tag: 0.1.0
   * Release title: 0.1.0
   * Description: Version 0.1.0
1. Build and upload new conda packages [following this documentation](https://github.com/dask/hdfs3/blob/master/conda-recipes/README.md)