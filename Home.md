Python on HDFS problems to solve:

* Native HDFS 
  * Decide on a route forward (cython, ctypes, c extension API)
  * Move project over to ContinuumIO or blaze github account
  * Make a libhdfs3 conda package
    * Reduce code base?
  * How do we test the python package?  
    * Daniel’s code has a nice docker setup
  * Verify kerberos works well
  * What remains to be done on the python source?
    * full libhdfs3 coverage
    * safeguards?
    * split external API from wrapping
  * Small amount of documentation
  * Clean up and expose internal functions (docstrings, type checking, etc.)
* Deployment
  * What is the status on YARN, how can others help?
* Distributed + HDFS
  * Need function: HDFS location -> Futures of bytes
  * Playtest/fix dask+distributed
  * Add convenience functions for common formats (json/avro/csv/…)