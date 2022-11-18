Cambrian is a command line interface. It requires that the user passes a spec file and an objective function program. Additionally, the user may provide optional arguments. The following arguments are defined:

- `-h` or `--help`: prints help
  
- `-V` or `--version`: prints the version
  
- `-v` or `--verbose`: enables logging on the standard error
  
- `-s` or `--spec-file`: specifies the path of the spec file
  
- `-o` or `--out-dir`: specifies an output directory where reporting files are to be written. See [Output](https://github.com/ssgier/cambrian/wiki/Output) for more details.
  
- `-f` or `--force`: if this option is set, and the output directory already exists (e.g. because of an earlier run), cambrian will overwrite it, which results in the existing reporting files being deleted. If this option is not set and the output directory already exists, cambrian will abort with an error message.
  
- `--no-signal-result`: by default, when the user hits Ctrl-C (or sends SIGINT), cambrian will interpret this as a termination criterion, collect the result and print it on the standard output before terminating. Setting this option disables this, i.e. it will cause cambrian abnormally and there will be no result available on the standard output. However, other information that was written in real time to files in the output directory will still be available if the user specified an `--out-dir`.
  
- `--num-concurrent`: Allows the user to enable parallelism by specifying how many objective function processes can be run in concurrently. By default, this number is set to 1 (sequential mode).
  
- `-k` or `--kill-obj-func-after`: sets a timeout for the objective function program. If a run of the objective function program reaches the timeout, cambrian will kill the process and treat the result as a rejected parameter instance. **Note:** cambrian launches the objective function program as a separate process group. It will also kill the entire process group by sending SIGKILL when a timeout is reached. If you use a wrapper script as objective function program and this option is set, make sure to fork child processes (grandchildren of cambrian) within the same process group, or else cambrian can make no guarantee about killing them. If grandchildren survive the process group, they will keep piling up as orphaned processes in the background, exhausting the system resources. They will also survive cambrian itself. Wrapper scripts are an advanced usage pattern and if the `-k` option is used in combination with them, it is best to check that it works as expected, for instance by using `ps`.
  
- `--initial-guess`: Although initial guess hints are specified in the spec file via `init` attributes, this does not offer full flexibility in providing initial guesses for anonymous maps. This option allows the user to specify the initial guess explicitly in form of a JSON in the same structure as the argument passed to the objective function program.
  
- `--sample-size`: This allows the user to run cambrian in _stochastic mode_. This should be used if the result of the objective function computation is non-deterministic (e.g. subject to noise). If this option is set to a number `n`, cambrian will require the same individual to be evaluated `n` times before it becomes eligible as a _best seen individual_. However, re-evaluations are not guaranteed to happen. They depend on the objective function result of the preceeding runs: low objective function values make re-evaluation likely. By default, this option is set to 1, which implies _deterministic mode_.
  
- `--quantile`: Related to `--sample-size`: this option specifies how multiple objective function values are to be summarized into one by using a quantile with linear interpolation. E.g. if the sample size is 4 and the quantile is 0.5 (this is equivalent to the median), the values 0.5, 1.0, 2.0, 3.0 will summarize info 1.5. By default, this option is set to 0.5.
  
- `-t` or `--target-obj-func-val`: instructs termination after an objective function value equal to or less than the specified value has been observed. If _stochastic mode_ is used, this applies to the summarized objective function value.
  
- `-n` or `--max-obj-func-eval`: instructs termination after a specified number of objective function evaluations.
  
- `--terminate-after`: instructs termination after a specified amount of time has been passed. E.g. `--terminate-after 1h` or `--terminate-after 30s`.

##### Examples
Store output in a directory called "out" within the current working directory. Terminate as soon as an objective function value of 0.01 or less has been observed but no later than after 10min:
```
cambrian ./obj_func.sh \
    -s spec.yaml       \
    -o out             \
    -t 0.01            \
    --terminate-after 10min
```

Run 8 objective function processes concurrently. Require 5 evaluations to become eligible as _best seen individual_. Use a quantile of 0.75:
```
cambrian ./obj_func.sh \
    -s spec.yaml       \
    --num-concurrent 8 \
    --sample-size 5    \
    --quantile 0.75
```

Use an explicit initial guess:
```
cambrian ./obj_func.sh -s spec.yaml --initial-guess '{"x":1.0,"y":1.0}'
```
