The benchmark.zip that is on the repository contain scripts to benchmark execution time between a normal execution and a Docker execution of a program.

The results of the benchmarks indicate that there is almost no difference in executing a program in a docker container or outside them. Without considering the creation time of the image not the build time.

Now, the files that are in the benchmark zip are useful to estimate execution time of some calculations in the lab. To use, follow the instructions in the readme file. Just execute the 'benchmark_run.sh' script for direct testing, and the 'run.sh' script for the Docker testing.

Please keep in mind that the whole testing process takes about 9 to 10 hours to complete.