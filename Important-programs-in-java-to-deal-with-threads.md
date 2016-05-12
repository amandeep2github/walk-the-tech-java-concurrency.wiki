Welcome to the java-concurrency-concepts wiki!

bin > jps (to see java processes running)
bin > jstack -l [pid] > [output file] (to get thread dump in a file)
It gives clear output of whether there is any deadlock and threads with hexadecimal ids which are involved.
Each thread in deadlock will be in 'Waiting state' with having 'waiting on ...' and 'locked on ...' pointing to each other
