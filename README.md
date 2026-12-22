# decoh

Container memory limit diagnostic tool: decoh explains why a process was killed for memory and how close the survivors are to the same fate.

## Symptom

A service restarts with exit code 137 and an empty log. The application never saw an error, because the kernel ended it from outside once the group it belongs to crossed its ceiling.

## Usage

```sh
decoh inspect api
```

```
limit            512 MiB
current          471 MiB
  heap and stacks   301 MiB
  file cache        138 MiB  (reclaimable)
  kernel            32 MiB
peak             512 MiB
kills            3 since start, last 14 min ago
pressure         some 18% over 60s
```

## Reading it

Current usage includes file cache, which the kernel drops when needed, so a container near its limit is not necessarily in trouble. The anonymous portion, meaning heap and stacks, cannot be discarded without swap. When that alone approaches the ceiling a kill is near.

The pressure figure is the share of time tasks stalled waiting for memory. Sustained values above ten percent mean the program is already slow before anything dies.

## Runtimes that guess wrong

Some language runtimes size their heaps from the whole machine. On a 64 GB host inside a 512 MiB container that goes badly. decoh recognises Java, Node and Go processes, shows the heap ceiling each one chose and suggests the setting that fits: `-XX:MaxRAMPercentage`, `--max-old-space-size` or `GOMEMLIMIT`.

## Watching

`decoh watch api --every 5s` appends one line per sample and marks the moment of any kill, with the largest processes in the group just before it. Leave it running while you reproduce the load.

## Install

A static binary built with `go build`. It reads the control group files under `/sys/fs/cgroup`, version two, and needs to run on the host or with that tree mounted.

## Options

| Option | Effect |
|---|---|
| `--csv` | samples suitable for plotting |
| `--all` | table of every group on the host, closest to limit first |
| `--alert 90` | exit 1 when anonymous memory passes this percentage |
| `--top 5` | processes to list per group |

## Exit status

0 healthy, 1 above the alert level or kills recorded, 2 group not found.

## Limits

History starts when the group was created; a replaced container takes its counters with it, so capture them from the host or ship samples somewhere durable. Memory on a graphics card is not accounted here. Kills triggered because the whole machine ran out, not your container, look similar from inside, and decoh says which of the two it was by checking the host log when permitted.

Raising the limit is a fine first response and a poor final one. If usage climbs steadily under constant load, you have a leak and more room only delays it.

## Choosing a limit

Measure under realistic load for at least one full cycle of your traffic, take the highest anonymous figure and add a margin of about a third. Batch jobs need the peak of their largest input, so feed them that input deliberately. Setting requests and limits far above need wastes capacity, while setting them at the average guarantees a restart on the first busy afternoon.
