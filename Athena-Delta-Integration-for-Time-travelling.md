# Introduction
The delta connector for athena is available as mentioned the official delta lake [documentation](https://docs.delta.io/0.7.0/presto-integration.html)
However, it supports only querying the latest version of the data, not every other version of the delta lake table, which is being referred to as **time travel query**, in this page.

# Idea
The idea is to create an external athena table pointing to the delta lake table's sym link directory with _**version**_ as a partition column along with the other partition columns of the actual data table. Post that, we can generate the sym link manifests for each of the version under the respective version's directory. Essentially, this is how the s2 directory structure looks like -

`s3://poc-bucket-rb/SamplePartitioned/__custom_symlink_format_manifest__/`

`                                                                        |`
