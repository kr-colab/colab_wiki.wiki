# UO Cloud Backup
We have an easily accessible cloud backup that is mounted from one of the [data transfer nodes on talapas](https://hpcrcf.atlassian.net/wiki/spaces/TCP/pages/600276999/Data+Movement#Data-Transfer-Nodes) from which you
can move data from talapas (or anywhere) onto the UO Cloud storage. This is meant to be _cold_ storage, meaning
it is a place to put data that you will not access frequently. By way of example

```
# login to talapas, below is my alias to ssh adkern@talapas-ln2.uoregon.edu
$ talapas
# from talapas log in to the data transfer node
$ ssh dtn01
# a welcome message from this node follows
$ df -h /uocloud/kernlab/
Filesystem                             Size  Used Avail Use% Mounted on
10.223.40.4:/racs_nfs_kernlab/kernlab  9.8T  5.3T  4.5T  55% /uocloud/kernlab
```

make your own directories in there, preferably under your own username. we can expand this space as needed.
