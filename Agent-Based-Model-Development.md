## Benchmarks

Run the ABM benchmark suite to check the performance of new features. Compare the runtimes before and after your changes to make sure there is no performance regression. The benchmark suite contains a number of benchmarks of different size.

Build the benchmarks by defining the cmake variable MEMILIO_BUILD_BENCHMARKS=ON in the build. Make sure to use a Release build, to test performance.

```bash
cmake .. -DMEMILIO_BUILD_BENCHMARKS=ON -DCMAKE_BUILD_TYPE=Release
cmake --build .
```

Run the benchmark executable

```
.\build\bin\abm_benchmark
```

Each benchmark is runs for a number of iterations and the average time is reported.

```
Benchmark                                 Time             CPU   Iterations
---------------------------------------------------------------------------
abm_benchmark/abm_benchmark_50k        7583 ms         7583 ms            1
abm_benchmark/abm_benchmark_100k      18216 ms        18214 ms            1
abm_benchmark/abm_benchmark_200k      41492 ms        41489 ms            1
```

You may get a warning `***WARNING*** CPU scaling is enabled, the benchmark real time measurements may be noisy and will incur extra overhead.` If possible, disable CPU scaling to improve the consistency of results, see [here](https://google.github.io/benchmark/reducing_variance.html). You also want to have as little other load on your system as possible while the benchmark is running.

The benchmark executable has a number of command line arguments that customize the execution, use `--help` to see all. There are two important arguments that can be used to get more consistent/stable results:
- `--benchmark_min_time=<T>`: Iterate every benchmark so that the total runtime of iterations is at least `T` seconds. By default, the minimum time is 1 sec, which may not be enough on systems that aren't completely dedicated to the benchmark (60 secs worked well for me, but you may need to experiment if timings vary a lot)
- `--benchmark_repetitions=<N>`: Repeat every benchmark `N` times and report the mean, median, and variance of the repetitions. (Repetitions are not the same as iterations, i.e., a benchmark may be repeated 10 times for 5 iterations each. Every repetition runs for at least the minimum time)

`benchmark_repetitions` is useful to check the timing results, because it reports variance. But it can be expensive, because it also repeats the long running benchmarks. `benchmark_min_time` only adds more iterations for short running benchmarks which are more prone to give unstable results. One possible workflow when using the benchmark for the first time is to use e.g. 5-10 repetitions to check the variance and increase the minimum time until variance is acceptable, then continue with only 1 repetion with that minimum time.