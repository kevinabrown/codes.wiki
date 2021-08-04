> Using:  
>  ROSS 7.1.1  
>  CODES 1.2 (master)

I'm trying to trace events for a very simple CODES sim that sends a single packet to a node on the same router. I followed the [tracing instructions](https://ross-org.github.io/instrumentation/event-tracing.html) and ran the simulations as shown:

```shell
$ ../model-net-synthetic-dragonfly-all --num_messages=1 --synch=1 --traffic=800 --lp-io-dir=riodir --lp-io-use-suffix=1 --payload_sz=16 --arrival_time=1 --event-trace=1 -- ../conf/dfd1k_min.conf
$ ls -l stats-output/
total 3328
-rw-r--r-- 1 kabrown jlse 3365180 Aug  4 18:39 ross-stats-evtrace.bin
```

But [running the reader](https://github.com/caitlinross/ross-binary-reader) gives me a segfault.
```console
$ ~/src/ross-binary-reader/ross-reader -f ~/devel-fs0/vc-sizing/default/stats-output/ross-stats-evtrace.bin
Segmentation fault
```

I can't find the `ross-stats-README.txt` or `lp-mapping.txt` anywhere on the system, which is where the script fails. I confirmed using `gdb` that the reader segfaults when searching for the ross-stats* files.

```console
$ gdb ~/src/ross-binary-reader/ross-reader
...
...
(gdb) run -f /gpfs/jlse-fs0/users/kabrown/development/vc-sizing/default/stats-output/ross-stats-evtrace.bin
Starting program: /home/kabrown/src/ross-binary-reader/ross-reader -f /gpfs/jlse-fs0/users/kabrown/development/vc-sizing/default/stats-output/ross-stats-evtrace.bin

Program received signal SIGSEGV, Segmentation fault.
0x00007ffff7a73a94 in getdelim () from /lib64/libc.so.6
(gdb) bt
#0  0x00007ffff7a73a94 in getdelim () from /lib64/libc.so.6
#1  0x000000000040201c in read_metadata (path=0x7ffffffe8f80 "gpfs/jlse-fs0/users/kabrown/development/vc-sizing/default/stats-output/", prefix=0x4096b0 "ross-stats-")
    at reader.c:383
#2  0x000000000040131f in main (argc=3, argv=0x7ffffffea8e8) at reader.c:210
```