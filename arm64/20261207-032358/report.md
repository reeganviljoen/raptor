# Puma vs Raptor Simulation

Run ID: `20261207-032358`

## Environment

- Ruby: `ruby 4.0.10 (2026-11-19 revision a704b7cd95) +PRISM [aarch64-linux]`
- Git SHA: `78b569a`
- CPU count: `4`
- Rack: `3.2.6`
- Puma: `8.0.2`
- Raptor: `0.1.0`

## Benchmark Quality Warnings

- **caution** (`closed_loop_client`): This harness uses a closed-loop Ruby Net::HTTP client. Confirm production tail-latency claims with a constant-rate load tool.

## Benchmark Source Coverage

| family | source | scenarios | runtimes |
| --- | --- | ---: | --- |
| puma-long-tail-hey | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | 7 | yjit-off, yjit-on |
| puma-response-time-wrk | puma/benchmarks/local/response_time_wrk | 28 | yjit-off, yjit-on |
| puma-sleep-fibonacci-test | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | 6 | yjit-off, yjit-on |

## Summary

| runtime | scenario | source | server | capacity | duration s | warmup s | completed | errors | rps | p50 ms | p95 ms | p99 ms | rss peak MB | samples |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.12 | 16.103 | 1000 | 0 | 62.036 | 40.981 | 41.958 | 42.378 | 28.148 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.094 | 16.095 | 1000 | 0 | 62.135 | 40.979 | 41.899 | 42.189 | 28.16 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.097 | 16.09 | 1000 | 0 | 62.124 | 40.982 | 41.926 | 42.318 | 28.16 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.095 | 16.101 | 1000 | 0 | 62.13 | 40.981 | 41.931 | 42.173 | 28.23 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.102 | 16.097 | 1000 | 0 | 62.104 | 40.979 | 41.958 | 42.152 | 28.23 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.098 | 16.092 | 1000 | 0 | 62.12 | 40.982 | 41.956 | 42.102 | 28.23 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.097 | 16.089 | 1000 | 0 | 62.124 | 40.976 | 41.938 | 42.157 | 28.242 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.1 | 1000 | 0 | 62.077 | 40.979 | 41.966 | 42.618 | 28.629 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.405 | 15.509 | 1000 | 0 | 64.916 | 40.967 | 41.964 | 42.418 | 28.629 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.76 | 15.545 | 1000 | 0 | 63.452 | 40.967 | 41.957 | 42.373 | 28.641 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.001 | 13051 | 0 | 2609.512 | 1.013 | 2.054 | 6.091 | 28.867 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.416 | 15.442 | 1000 | 0 | 64.867 | 40.97 | 41.982 | 42.782 | 33.285 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.764 | 12.729 | 1000 | 0 | 78.344 | 40.983 | 42.071 | 43.092 | 33.285 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.239 | 12.632 | 1000 | 0 | 75.533 | 40.976 | 41.98 | 42.859 | 33.285 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.002 | 10264 | 0 | 2050.826 | 1.204 | 2.496 | 41.527 | 33.285 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.482 | 12.291 | 1000 | 0 | 74.172 | 41.887 | 42.81 | 43.168 | 42.551 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.492 | 14.769 | 1000 | 0 | 69.004 | 41.963 | 42.948 | 43.385 | 42.551 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.575 | 14.123 | 1000 | 0 | 68.61 | 41.958 | 42.934 | 43.986 | 42.551 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.003 | 7837 | 0 | 1566.081 | 1.642 | 3.39 | 13.006 | 42.551 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.852 | 15.386 | 1000 | 0 | 67.332 | 41.976 | 43.169 | 44.433 | 50.867 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.052 | 15.563 | 1000 | 0 | 66.435 | 42.025 | 43.974 | 45.74 | 50.867 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.956 | 15.842 | 1000 | 0 | 66.862 | 42.81 | 44.291 | 46.156 | 50.867 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.003 | 5575 | 0 | 1114.108 | 2.346 | 4.763 | 18.562 | 50.867 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.694 | 16.059 | 1000 | 0 | 63.719 | 43.006 | 45.758 | 47.386 | 54.219 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.976 | 16.572 | 1000 | 0 | 62.592 | 43.987 | 47.84 | 49.796 | 52.598 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.305 | 16.871 | 1000 | 0 | 61.33 | 43.985 | 47.281 | 49.329 | 52.598 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.006 | 3576 | 0 | 714.345 | 3.836 | 7.354 | 14.974 | 62.457 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.936 | 17.121 | 1000 | 0 | 59.045 | 45.844 | 50.911 | 53.981 | 87.637 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.023 | 28.752 | 363 | 0 | 12.507 | 241.952 | 243.004 | 19613.088 | 87.953 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.419 | 19.159 | 243 | 0 | 12.514 | 241.806 | 242.955 | 12800.664 | 87.977 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.625 | 14.367 | 183 | 0 | 12.513 | 241.857 | 242.892 | 10021.555 | 88.0 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.824 | 9.578 | 123 | 0 | 12.521 | 241.474 | 242.441 | 5225.52 | 88.012 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.827 | 9.58 | 103 | 0 | 10.482 | 241.608 | 242.386 | 5130.802 | 88.078 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 4.791 | 63 | 0 | 12.504 | 241.941 | 242.231 | 242.983 | 88.078 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.028 | 4.79 | 42 | 0 | 8.353 | 241.003 | 242.199 | 242.504 | 88.078 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.011 | 2.018 | 122 | 0 | 24.347 | 41.981 | 42.935 | 42.98 | 88.098 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.002 | 2.018 | 109 | 0 | 21.792 | 46.976 | 47.94 | 47.982 | 88.098 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.017 | 2.002 | 99 | 0 | 19.732 | 50.977 | 51.634 | 51.972 | 88.098 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.006 | 2.063 | 55 | 0 | 10.987 | 91.958 | 92.085 | 92.969 | 88.098 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.069 | 2.087 | 36 | 0 | 7.102 | 141.962 | 142.167 | 142.722 | 88.098 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 2.379 | 21 | 0 | 4.168 | 241.928 | 242.08 | 242.122 | 88.098 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.092 | 1000 | 0 | 62.066 | 40.98 | 41.974 | 42.27 | 27.406 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.094 | 16.084 | 1000 | 0 | 62.135 | 40.979 | 41.958 | 42.084 | 27.418 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.094 | 16.088 | 1000 | 0 | 62.135 | 40.977 | 41.94 | 42.021 | 27.43 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.105 | 16.096 | 1000 | 0 | 62.093 | 40.981 | 41.973 | 42.121 | 27.516 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.102 | 16.089 | 1000 | 0 | 62.104 | 40.98 | 41.911 | 42.116 | 27.52 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.105 | 16.083 | 1000 | 0 | 62.091 | 40.978 | 41.956 | 42.249 | 27.75 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.101 | 16.095 | 1000 | 0 | 62.108 | 40.977 | 41.974 | 42.164 | 27.77 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.106 | 16.09 | 1000 | 0 | 62.089 | 40.98 | 41.967 | 42.245 | 28.109 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.473 | 15.464 | 1000 | 0 | 64.628 | 40.969 | 41.962 | 42.009 | 28.301 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.315 | 15.506 | 1000 | 0 | 65.295 | 40.968 | 41.974 | 42.119 | 28.34 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 12975 | 0 | 2594.22 | 1.029 | 2.028 | 7.618 | 28.844 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.217 | 14.995 | 1000 | 0 | 65.718 | 40.97 | 41.968 | 42.907 | 34.91 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.879 | 11.75 | 1000 | 0 | 77.643 | 40.976 | 42.012 | 42.991 | 34.91 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.089 | 12.618 | 1000 | 0 | 82.722 | 40.979 | 42.224 | 43.237 | 34.91 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.011 | 9896 | 0 | 1978.441 | 1.24 | 2.607 | 42.184 | 35.254 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.105 | 11.928 | 1000 | 0 | 76.308 | 41.742 | 42.257 | 43.004 | 39.891 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.813 | 13.927 | 1000 | 0 | 67.508 | 41.963 | 42.952 | 43.531 | 39.891 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.729 | 14.916 | 1000 | 0 | 67.893 | 41.964 | 42.94 | 43.317 | 39.891 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.002 | 7911 | 0 | 1581.238 | 1.629 | 3.43 | 13.769 | 39.891 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.993 | 15.14 | 1000 | 0 | 66.698 | 41.986 | 43.253 | 44.926 | 45.98 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.562 | 15.533 | 1000 | 0 | 68.673 | 42.244 | 44.822 | 53.35 | 43.707 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.053 | 15.678 | 1000 | 0 | 66.431 | 42.924 | 44.53 | 47.853 | 43.707 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.004 | 5289 | 0 | 1057.034 | 2.478 | 5.032 | 16.924 | 45.199 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.173 | 15.412 | 1000 | 0 | 65.908 | 42.984 | 44.936 | 46.338 | 51.258 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.933 | 16.519 | 1000 | 0 | 62.763 | 43.967 | 45.988 | 49.297 | 51.207 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.197 | 15.898 | 1000 | 0 | 61.741 | 43.978 | 46.364 | 50.507 | 51.207 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.005 | 3645 | 0 | 728.003 | 3.863 | 7.124 | 20.399 | 57.219 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.619 | 16.696 | 1000 | 0 | 60.171 | 45.059 | 49.033 | 51.339 | 83.387 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 28.992 | 28.753 | 363 | 0 | 12.521 | 241.613 | 242.976 | 19601.744 | 83.684 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.417 | 19.166 | 243 | 0 | 12.515 | 241.756 | 242.715 | 12794.423 | 83.738 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.622 | 14.382 | 183 | 0 | 12.516 | 241.792 | 242.972 | 10021.165 | 83.754 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.818 | 9.586 | 123 | 0 | 12.527 | 241.239 | 242.478 | 5226.468 | 83.758 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.821 | 9.585 | 103 | 0 | 10.488 | 241.271 | 242.354 | 5130.169 | 83.777 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 4.787 | 63 | 0 | 12.504 | 241.717 | 242.395 | 242.991 | 83.781 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.034 | 4.794 | 42 | 0 | 8.344 | 241.191 | 242.724 | 242.905 | 83.781 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.01 | 2.018 | 122 | 0 | 24.352 | 41.984 | 42.929 | 42.978 | 83.781 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.004 | 2.026 | 109 | 0 | 21.783 | 46.978 | 47.958 | 47.985 | 83.805 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.014 | 2.001 | 99 | 0 | 19.745 | 50.978 | 51.13 | 51.835 | 83.902 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.082 | 2.07 | 56 | 0 | 11.02 | 91.025 | 92.089 | 92.617 | 83.926 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.07 | 2.089 | 36 | 0 | 7.101 | 141.967 | 142.057 | 142.651 | 83.926 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.04 | 2.38 | 21 | 0 | 4.167 | 241.943 | 242.044 | 242.074 | 83.93 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.092 | 16.091 | 1000 | 0 | 62.143 | 40.982 | 41.723 | 42.131 | 27.625 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.096 | 16.088 | 1000 | 0 | 62.127 | 40.981 | 41.958 | 42.225 | 27.652 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.098 | 16.091 | 1000 | 0 | 62.121 | 40.98 | 41.82 | 42.22 | 27.664 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.102 | 16.087 | 1000 | 0 | 62.105 | 40.983 | 41.959 | 42.249 | 27.723 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.101 | 16.088 | 1000 | 0 | 62.108 | 40.98 | 41.966 | 42.103 | 27.75 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.103 | 16.092 | 1000 | 0 | 62.1 | 40.979 | 41.955 | 42.213 | 27.754 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.101 | 16.089 | 1000 | 0 | 62.107 | 40.98 | 41.969 | 42.185 | 27.77 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.091 | 16.099 | 1000 | 0 | 62.147 | 40.979 | 41.947 | 42.034 | 28.465 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.717 | 15.735 | 1000 | 0 | 63.627 | 40.97 | 41.97 | 42.144 | 28.535 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.762 | 15.776 | 1000 | 0 | 63.444 | 40.972 | 41.971 | 42.936 | 28.535 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.001 | 13477 | 0 | 2694.492 | 0.999 | 1.911 | 9.004 | 28.887 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.641 | 15.908 | 1000 | 0 | 63.934 | 40.972 | 41.965 | 42.289 | 34.781 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.577 | 12.03 | 1000 | 0 | 73.654 | 40.976 | 42.001 | 42.957 | 34.781 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.205 | 12.413 | 1000 | 0 | 75.728 | 40.982 | 42.046 | 42.947 | 34.781 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.01 | 2.002 | 9611 | 0 | 1918.243 | 1.282 | 2.699 | 41.465 | 34.781 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.458 | 11.97 | 1000 | 0 | 87.273 | 41.768 | 42.611 | 43.294 | 40.305 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.29 | 14.801 | 1000 | 0 | 69.98 | 41.96 | 42.924 | 44.052 | 40.305 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.689 | 14.435 | 1000 | 0 | 68.078 | 41.959 | 42.927 | 43.358 | 40.305 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.005 | 7940 | 0 | 1586.995 | 1.62 | 3.331 | 18.722 | 40.305 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.149 | 15.22 | 1000 | 0 | 66.012 | 41.971 | 42.975 | 43.951 | 45.543 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.056 | 15.504 | 1000 | 0 | 66.42 | 41.99 | 43.958 | 45.273 | 45.543 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.786 | 15.414 | 1000 | 0 | 67.632 | 42.001 | 44.223 | 51.958 | 45.543 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.005 | 5331 | 0 | 1065.434 | 2.422 | 5.072 | 18.259 | 46.445 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.679 | 15.834 | 1000 | 0 | 63.779 | 43.002 | 45.305 | 51.83 | 52.375 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.117 | 15.913 | 1000 | 0 | 62.046 | 43.974 | 46.376 | 49.313 | 50.352 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.362 | 16.268 | 1000 | 0 | 61.117 | 43.994 | 47.118 | 49.264 | 50.352 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.008 | 3558 | 0 | 710.692 | 3.964 | 7.386 | 12.597 | 56.363 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 17.025 | 16.917 | 1000 | 0 | 58.739 | 45.932 | 51.1 | 53.309 | 83.227 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.002 | 28.766 | 363 | 0 | 12.516 | 241.764 | 242.886 | 19611.047 | 83.496 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.406 | 19.172 | 243 | 0 | 12.522 | 241.561 | 242.977 | 12798.752 | 83.539 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.615 | 14.372 | 183 | 0 | 12.521 | 241.22 | 242.638 | 10017.138 | 83.547 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.823 | 9.577 | 123 | 0 | 12.522 | 241.528 | 242.719 | 5230.485 | 83.551 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.825 | 9.57 | 103 | 0 | 10.484 | 241.649 | 242.777 | 5128.076 | 83.555 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.04 | 4.794 | 63 | 0 | 12.5 | 241.933 | 242.775 | 243.171 | 83.559 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.027 | 4.79 | 42 | 0 | 8.355 | 241.002 | 242.188 | 242.29 | 83.59 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.011 | 2.017 | 122 | 0 | 24.347 | 41.978 | 42.156 | 43.093 | 83.594 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.047 | 2.028 | 110 | 0 | 21.795 | 46.977 | 47.033 | 47.178 | 83.598 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.017 | 2.051 | 99 | 0 | 19.733 | 50.982 | 51.954 | 52.012 | 83.598 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.012 | 2.074 | 55 | 0 | 10.974 | 91.968 | 92.022 | 92.032 | 83.605 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.071 | 2.088 | 36 | 0 | 7.099 | 141.97 | 142.072 | 142.727 | 83.617 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.041 | 2.384 | 21 | 0 | 4.166 | 241.959 | 242.047 | 242.857 | 83.617 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 19927 | 0 | 3984.624 | 1.19 | 1.638 | 2.056 | 63.828 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 19600 | 0 | 3919.386 | 1.21 | 1.677 | 2.094 | 64.074 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 19909 | 0 | 3981.054 | 1.191 | 1.672 | 2.045 | 64.203 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 19210 | 0 | 3841.117 | 1.25 | 1.868 | 2.228 | 64.516 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 19615 | 0 | 3922.35 | 1.209 | 1.719 | 2.084 | 66.141 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16789 | 0 | 3357.045 | 1.418 | 2.014 | 2.555 | 66.23 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 19356 | 0 | 3870.234 | 1.216 | 1.728 | 2.234 | 66.336 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18530 | 0 | 3705.177 | 1.289 | 1.942 | 2.32 | 68.438 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 14254 | 0 | 2849.934 | 1.659 | 2.423 | 3.099 | 77.258 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7596 | 0 | 1518.158 | 3.185 | 4.316 | 6.067 | 71.531 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14310 | 0 | 2861.291 | 1.644 | 2.448 | 3.151 | 76.523 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14656 | 0 | 2930.468 | 1.434 | 2.157 | 3.054 | 67.527 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10424 | 0 | 2084.091 | 2.112 | 3.593 | 6.264 | 103.387 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 4270 | 0 | 853.126 | 5.751 | 9.365 | 10.866 | 77.738 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10110 | 0 | 2021.204 | 2.163 | 3.981 | 6.428 | 72.363 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10528 | 0 | 2104.887 | 2.066 | 3.788 | 6.297 | 72.363 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 8152 | 0 | 1629.352 | 2.748 | 4.659 | 12.63 | 121.375 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.009 | 2528 | 0 | 504.618 | 9.837 | 11.061 | 18.414 | 81.063 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 8024 | 0 | 1603.814 | 2.642 | 5.095 | 13.51 | 76.063 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7830 | 0 | 1565.335 | 2.722 | 5.228 | 13.445 | 76.063 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 5154 | 0 | 1029.996 | 4.525 | 7.688 | 16.579 | 130.152 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.016 | 3.714 | 1351 | 0 | 269.341 | 18.316 | 23.451 | 33.436 | 83.781 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.003 | 5592 | 0 | 1117.195 | 3.866 | 7.382 | 16.246 | 80.617 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 5453 | 0 | 1089.666 | 3.965 | 7.581 | 16.912 | 80.621 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.01 | 2898 | 0 | 578.694 | 8.447 | 13.751 | 15.828 | 122.57 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.099 | 7.123 | 1000 | 0 | 140.856 | 35.09 | 56.753 | 64.288 | 81.098 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.006 | 3524 | 0 | 703.772 | 6.676 | 11.906 | 13.416 | 83.184 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3506 | 0 | 700.371 | 6.712 | 11.862 | 13.793 | 83.188 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.851 | 50.803 | 360 | 0 | 7.079 | 2541.892 | 2562.833 | 2573.465 | 102.43 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.909 | 33.871 | 240 | 0 | 7.078 | 1695.393 | 1715.304 | 1717.623 | 103.191 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.416 | 25.405 | 180 | 0 | 7.082 | 1270.471 | 1282.289 | 1290.267 | 103.32 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.941 | 16.935 | 120 | 0 | 7.083 | 846.762 | 860.159 | 866.482 | 103.387 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.119 | 14.118 | 100 | 0 | 7.083 | 815.653 | 847.145 | 847.249 | 103.387 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.468 | 8.466 | 60 | 0 | 7.086 | 423.242 | 425.214 | 426.008 | 103.391 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.647 | 5.649 | 40 | 0 | 7.083 | 282.239 | 283.665 | 287.163 | 103.395 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.001 | 3659 | 0 | 731.772 | 1.336 | 1.43 | 1.601 | 103.395 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.004 | 944 | 0 | 188.662 | 5.262 | 5.385 | 5.487 | 103.395 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.001 | 483 | 0 | 96.565 | 10.302 | 10.495 | 10.733 | 103.395 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.021 | 99 | 0 | 19.799 | 50.445 | 50.658 | 50.73 | 103.395 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.032 | 2.015 | 50 | 0 | 9.937 | 100.556 | 100.688 | 100.766 | 103.395 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.015 | 2.008 | 25 | 0 | 4.985 | 200.52 | 200.632 | 200.688 | 103.398 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18887 | 0 | 3776.639 | 1.248 | 1.78 | 2.242 | 64.402 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18319 | 0 | 3663.005 | 1.291 | 1.815 | 2.309 | 64.445 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18715 | 0 | 3742.166 | 1.258 | 1.827 | 2.262 | 64.68 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18248 | 0 | 3648.635 | 1.305 | 2.009 | 2.437 | 64.883 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 19030 | 0 | 3805.324 | 1.243 | 1.755 | 2.198 | 66.586 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 16657 | 0 | 3330.178 | 1.427 | 1.999 | 2.593 | 66.742 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18878 | 0 | 3774.836 | 1.246 | 1.805 | 2.273 | 66.75 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 17927 | 0 | 3584.132 | 1.326 | 2.012 | 2.403 | 68.234 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14171 | 0 | 2833.368 | 1.666 | 2.445 | 3.108 | 77.539 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7610 | 0 | 1521.309 | 3.184 | 4.644 | 6.036 | 72.664 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 14045 | 0 | 2808.202 | 1.664 | 2.649 | 3.193 | 77.152 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.035 | 2.001 | 14500 | 0 | 2880.059 | 1.53 | 2.248 | 3.095 | 69.945 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10317 | 0 | 2062.623 | 2.126 | 3.689 | 7.027 | 99.691 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 4315 | 0 | 862.079 | 5.702 | 9.23 | 10.789 | 76.539 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9880 | 0 | 1975.278 | 2.169 | 4.023 | 7.219 | 69.133 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.002 | 10436 | 0 | 2085.47 | 2.058 | 3.861 | 6.46 | 69.133 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.008 | 7988 | 0 | 1596.812 | 2.762 | 4.818 | 11.6 | 126.492 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.012 | 2546 | 0 | 508.296 | 9.76 | 10.985 | 17.943 | 79.07 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8027 | 0 | 1604.62 | 2.62 | 5.2 | 9.892 | 75.066 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.004 | 7747 | 0 | 1548.807 | 2.724 | 5.312 | 14.681 | 75.066 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 5145 | 0 | 1028.216 | 4.483 | 7.672 | 17.809 | 147.418 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.019 | 3.732 | 1328 | 0 | 264.576 | 18.528 | 30.402 | 34.393 | 81.242 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 5449 | 0 | 1088.995 | 3.995 | 7.599 | 17.648 | 75.758 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 5439 | 0 | 1087.027 | 4.021 | 7.492 | 18.158 | 75.758 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.008 | 2803 | 0 | 559.453 | 8.846 | 14.182 | 15.955 | 146.996 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.33 | 7.022 | 1000 | 0 | 136.425 | 35.983 | 59.854 | 67.091 | 87.113 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 3639 | 0 | 726.896 | 6.493 | 11.442 | 13.033 | 86.289 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3622 | 0 | 723.46 | 6.602 | 11.109 | 13.126 | 86.289 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.803 | 50.858 | 360 | 0 | 7.086 | 2539.589 | 2562.697 | 2578.199 | 101.594 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.877 | 33.876 | 240 | 0 | 7.084 | 1694.005 | 1716.733 | 1724.636 | 101.855 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.394 | 25.4 | 180 | 0 | 7.088 | 1269.24 | 1279.821 | 1295.257 | 102.238 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.922 | 16.958 | 120 | 0 | 7.091 | 845.55 | 853.325 | 864.107 | 102.305 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.175 | 14.181 | 100 | 0 | 7.055 | 805.691 | 848.296 | 850.203 | 102.684 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.467 | 8.469 | 60 | 0 | 7.087 | 422.986 | 426.147 | 429.402 | 102.684 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.643 | 5.643 | 40 | 0 | 7.088 | 281.931 | 283.152 | 288.527 | 102.684 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 3603 | 0 | 720.473 | 1.353 | 1.465 | 1.721 | 114.641 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.004 | 941 | 0 | 188.035 | 5.272 | 5.437 | 5.77 | 116.828 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.004 | 484 | 0 | 96.728 | 10.301 | 10.402 | 10.624 | 116.828 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.047 | 2.021 | 100 | 0 | 19.813 | 50.425 | 50.518 | 50.652 | 116.832 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.029 | 2.011 | 50 | 0 | 9.942 | 100.512 | 100.652 | 100.807 | 116.832 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.016 | 2.007 | 25 | 0 | 4.984 | 200.535 | 200.7 | 200.803 | 116.832 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 19089 | 0 | 3817.126 | 1.237 | 1.747 | 2.164 | 64.0 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18460 | 0 | 3691.232 | 1.273 | 1.806 | 2.341 | 64.086 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 19174 | 0 | 3834.031 | 1.236 | 1.73 | 2.145 | 64.203 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18631 | 0 | 3725.574 | 1.289 | 1.93 | 2.336 | 64.434 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 19482 | 0 | 3895.531 | 1.216 | 1.695 | 2.096 | 66.129 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16964 | 0 | 3392.026 | 1.409 | 1.909 | 2.546 | 66.238 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 19182 | 0 | 3835.638 | 1.234 | 1.747 | 2.197 | 66.527 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18037 | 0 | 3606.653 | 1.318 | 2.001 | 2.39 | 68.277 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14506 | 0 | 2900.552 | 1.62 | 2.466 | 3.059 | 77.066 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7631 | 0 | 1525.252 | 3.163 | 4.716 | 6.034 | 71.957 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14303 | 0 | 2859.775 | 1.638 | 2.614 | 3.148 | 76.551 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 14447 | 0 | 2888.539 | 1.569 | 2.371 | 3.132 | 67.531 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9974 | 0 | 1993.832 | 2.187 | 3.823 | 6.856 | 97.594 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.006 | 3805 | 0 | 760.209 | 6.275 | 10.929 | 12.337 | 76.379 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 8918 | 0 | 1782.517 | 2.371 | 4.541 | 7.42 | 68.422 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 9076 | 0 | 1814.025 | 2.314 | 4.492 | 7.56 | 68.359 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.004 | 7376 | 0 | 1474.519 | 3.0 | 5.265 | 16.006 | 119.078 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.032 | 2434 | 0 | 485.829 | 9.921 | 17.191 | 19.099 | 78.613 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 7737 | 0 | 1546.714 | 2.686 | 5.27 | 16.005 | 73.266 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.004 | 7562 | 0 | 1511.716 | 2.759 | 5.363 | 16.093 | 73.27 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 4989 | 0 | 997.263 | 4.669 | 7.729 | 20.036 | 131.406 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.016 | 3.709 | 1308 | 0 | 260.75 | 18.578 | 31.126 | 34.704 | 79.754 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 5346 | 0 | 1068.288 | 4.027 | 7.68 | 19.368 | 78.566 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 5314 | 0 | 1062.036 | 4.075 | 7.794 | 19.758 | 78.566 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.011 | 2.009 | 2738 | 0 | 546.395 | 9.108 | 14.188 | 16.061 | 121.984 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.37 | 7.189 | 1000 | 0 | 135.692 | 36.484 | 64.578 | 66.807 | 84.875 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 3425 | 0 | 684.195 | 6.742 | 12.397 | 13.931 | 84.305 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 3448 | 0 | 688.805 | 6.731 | 12.239 | 13.719 | 84.367 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.906 | 50.894 | 360 | 0 | 7.072 | 2546.172 | 2568.944 | 2584.607 | 104.168 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.933 | 33.916 | 240 | 0 | 7.073 | 1695.793 | 1717.531 | 1723.846 | 103.695 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.444 | 25.443 | 180 | 0 | 7.074 | 1271.927 | 1291.352 | 1302.896 | 104.648 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.963 | 16.951 | 120 | 0 | 7.074 | 847.999 | 867.498 | 872.149 | 104.777 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.137 | 14.13 | 100 | 0 | 7.074 | 789.102 | 848.566 | 854.293 | 105.473 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.483 | 8.483 | 60 | 0 | 7.073 | 423.987 | 435.091 | 441.023 | 106.422 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.658 | 5.655 | 40 | 0 | 7.07 | 282.809 | 291.751 | 291.988 | 106.422 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.001 | 3570 | 0 | 713.944 | 1.364 | 1.49 | 1.769 | 113.434 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.005 | 2.005 | 946 | 0 | 189.027 | 5.255 | 5.366 | 5.68 | 115.516 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.005 | 2.009 | 485 | 0 | 96.903 | 10.275 | 10.431 | 10.603 | 118.559 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.044 | 2.016 | 100 | 0 | 19.824 | 50.385 | 50.592 | 50.706 | 118.559 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.026 | 2.012 | 50 | 0 | 9.948 | 100.468 | 100.594 | 100.646 | 118.559 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.013 | 2.007 | 25 | 0 | 4.987 | 200.469 | 200.668 | 200.729 | 118.559 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.096 | 16.123 | 1000 | 0 | 62.127 | 40.98 | 41.964 | 42.11 | 29.172 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.093 | 16.099 | 1000 | 0 | 62.138 | 40.981 | 41.966 | 42.103 | 29.559 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.094 | 16.093 | 1000 | 0 | 62.134 | 40.981 | 41.755 | 42.147 | 29.664 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.1 | 16.085 | 1000 | 0 | 62.111 | 40.981 | 41.917 | 42.202 | 29.805 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.087 | 16.085 | 1000 | 0 | 62.162 | 40.98 | 41.894 | 42.093 | 29.887 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.098 | 16.088 | 1000 | 0 | 62.118 | 40.981 | 41.937 | 42.093 | 29.895 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.095 | 16.086 | 1000 | 0 | 62.131 | 40.98 | 41.938 | 42.018 | 29.91 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.098 | 16.083 | 1000 | 0 | 62.12 | 40.983 | 41.97 | 42.328 | 30.25 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.913 | 15.533 | 1000 | 0 | 62.841 | 40.974 | 41.96 | 42.037 | 30.371 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.72 | 15.499 | 1000 | 0 | 63.613 | 40.975 | 41.966 | 42.144 | 30.379 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.001 | 13871 | 0 | 2773.346 | 0.977 | 1.814 | 6.642 | 30.891 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.719 | 15.746 | 1000 | 0 | 63.618 | 40.973 | 41.97 | 42.139 | 35.074 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.579 | 13.544 | 1000 | 0 | 73.643 | 40.971 | 41.971 | 42.785 | 35.074 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.416 | 12.087 | 1000 | 0 | 74.536 | 40.983 | 42.097 | 43.178 | 35.082 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.002 | 9941 | 0 | 1987.044 | 1.258 | 2.581 | 41.883 | 35.105 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.675 | 12.419 | 1000 | 0 | 85.652 | 40.99 | 42.047 | 43.076 | 42.746 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.737 | 14.692 | 1000 | 0 | 72.796 | 41.946 | 42.839 | 44.034 | 42.746 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.244 | 13.117 | 1000 | 0 | 70.205 | 41.954 | 42.932 | 43.33 | 42.746 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.018 | 2.002 | 7572 | 0 | 1509.092 | 1.683 | 3.481 | 19.485 | 43.34 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.032 | 15.002 | 1000 | 0 | 66.525 | 41.971 | 42.997 | 44.681 | 51.664 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.311 | 15.254 | 1000 | 0 | 65.313 | 41.982 | 43.622 | 46.076 | 51.672 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.496 | 15.424 | 1000 | 0 | 64.534 | 41.984 | 43.066 | 44.797 | 51.672 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.003 | 5410 | 0 | 1081.254 | 2.381 | 4.894 | 20.795 | 54.023 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.518 | 15.596 | 1000 | 0 | 64.44 | 42.981 | 44.987 | 48.068 | 60.285 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.219 | 15.969 | 1000 | 0 | 65.709 | 43.258 | 46.127 | 50.35 | 60.285 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.876 | 16.556 | 1000 | 0 | 62.99 | 43.972 | 46.06 | 47.707 | 60.285 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.006 | 3666 | 0 | 732.329 | 3.813 | 6.98 | 24.465 | 63.32 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.689 | 16.902 | 1000 | 0 | 59.921 | 45.381 | 50.28 | 52.74 | 84.391 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 28.996 | 28.77 | 363 | 0 | 12.519 | 241.672 | 242.907 | 19599.402 | 84.879 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.398 | 19.163 | 243 | 0 | 12.527 | 241.352 | 242.558 | 12790.848 | 84.902 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.621 | 14.369 | 183 | 0 | 12.516 | 241.705 | 242.847 | 10026.612 | 84.949 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.829 | 9.587 | 123 | 0 | 12.514 | 241.731 | 242.639 | 5234.853 | 84.949 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.826 | 9.587 | 103 | 0 | 10.482 | 241.702 | 242.517 | 5133.902 | 84.953 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.034 | 4.793 | 63 | 0 | 12.515 | 241.498 | 242.215 | 242.491 | 84.953 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.03 | 4.788 | 42 | 0 | 8.35 | 241.108 | 242.247 | 242.281 | 84.953 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.006 | 2.018 | 122 | 0 | 24.372 | 41.973 | 42.129 | 42.962 | 84.965 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.013 | 2.031 | 114 | 0 | 22.741 | 44.971 | 45.078 | 45.959 | 84.965 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.008 | 2.039 | 97 | 0 | 19.369 | 51.977 | 52.208 | 52.988 | 84.965 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.059 | 2.059 | 56 | 0 | 11.07 | 90.963 | 91.146 | 91.954 | 84.965 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.043 | 2.082 | 36 | 0 | 7.139 | 140.971 | 141.974 | 141.997 | 84.965 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.043 | 2.376 | 21 | 0 | 4.164 | 241.96 | 242.975 | 242.982 | 84.965 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.101 | 16.13 | 1000 | 0 | 62.108 | 40.976 | 41.968 | 42.268 | 29.211 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.097 | 16.102 | 1000 | 0 | 62.122 | 40.98 | 41.96 | 42.293 | 29.652 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.106 | 16.102 | 1000 | 0 | 62.09 | 40.971 | 41.95 | 42.257 | 29.727 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.118 | 1000 | 0 | 62.084 | 40.968 | 41.962 | 42.15 | 29.848 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.11 | 1000 | 0 | 62.075 | 40.97 | 41.972 | 42.158 | 29.887 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.097 | 16.092 | 1000 | 0 | 62.122 | 40.981 | 41.963 | 42.178 | 29.934 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.103 | 16.101 | 1000 | 0 | 62.1 | 40.98 | 41.964 | 42.187 | 29.945 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.101 | 16.091 | 1000 | 0 | 62.107 | 40.982 | 41.919 | 42.223 | 30.672 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.312 | 15.494 | 1000 | 0 | 65.308 | 40.973 | 41.97 | 42.214 | 30.703 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.64 | 15.358 | 1000 | 0 | 63.94 | 40.972 | 41.969 | 42.163 | 30.727 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.001 | 13257 | 0 | 2650.628 | 1.01 | 1.942 | 6.845 | 31.16 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.439 | 15.555 | 1000 | 0 | 64.77 | 40.974 | 41.97 | 42.44 | 37.195 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.222 | 13.318 | 1000 | 0 | 75.634 | 40.972 | 42.002 | 43.134 | 37.203 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.47 | 13.004 | 1000 | 0 | 80.192 | 40.973 | 42.026 | 43.023 | 37.203 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.014 | 2.002 | 10031 | 0 | 2000.723 | 1.229 | 2.594 | 41.642 | 37.328 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.9 | 13.271 | 1000 | 0 | 77.522 | 41.87 | 42.936 | 43.482 | 42.07 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.96 | 15.096 | 1000 | 0 | 71.635 | 41.954 | 43.019 | 44.439 | 42.07 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.607 | 14.146 | 1000 | 0 | 68.46 | 41.955 | 42.959 | 44.454 | 42.07 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.002 | 7457 | 0 | 1489.394 | 1.699 | 3.566 | 20.155 | 42.84 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.617 | 15.378 | 1000 | 0 | 68.415 | 41.965 | 43.346 | 49.613 | 48.41 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.653 | 15.293 | 1000 | 0 | 68.244 | 41.998 | 44.019 | 49.457 | 48.41 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.254 | 15.361 | 1000 | 0 | 65.554 | 42.025 | 44.204 | 54.562 | 48.414 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.007 | 5116 | 0 | 1022.369 | 2.498 | 5.196 | 22.478 | 49.828 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.753 | 16.296 | 1000 | 0 | 63.48 | 43.032 | 46.088 | 55.226 | 55.895 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.879 | 16.258 | 1000 | 0 | 62.976 | 43.951 | 46.968 | 49.319 | 55.895 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.849 | 15.942 | 1000 | 0 | 63.094 | 43.975 | 46.843 | 49.166 | 55.895 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.007 | 3472 | 0 | 693.632 | 3.996 | 7.627 | 22.443 | 61.906 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.821 | 17.046 | 1000 | 0 | 59.451 | 45.951 | 51.068 | 58.958 | 84.422 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 28.998 | 28.761 | 363 | 0 | 12.518 | 241.652 | 242.991 | 19602.692 | 84.93 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.406 | 19.19 | 243 | 0 | 12.522 | 241.544 | 242.478 | 12795.386 | 84.945 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.615 | 14.37 | 183 | 0 | 12.522 | 241.598 | 242.478 | 10017.121 | 84.957 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.82 | 9.589 | 123 | 0 | 12.526 | 241.36 | 242.431 | 5230.713 | 84.961 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.823 | 9.58 | 103 | 0 | 10.486 | 241.536 | 242.494 | 5132.481 | 84.988 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 4.793 | 63 | 0 | 12.513 | 241.518 | 242.413 | 242.634 | 84.992 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 4.793 | 42 | 0 | 8.341 | 241.2 | 242.303 | 245.089 | 84.992 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.009 | 2.019 | 122 | 0 | 24.356 | 41.972 | 42.12 | 42.987 | 85.055 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.014 | 2.031 | 114 | 0 | 22.736 | 44.978 | 45.274 | 45.989 | 85.164 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.04 | 97 | 0 | 19.373 | 51.975 | 52.147 | 52.976 | 85.359 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.068 | 2.058 | 56 | 0 | 11.05 | 90.974 | 91.981 | 91.996 | 85.359 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.048 | 2.079 | 36 | 0 | 7.132 | 140.969 | 141.978 | 144.406 | 85.359 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 2.377 | 21 | 0 | 4.171 | 241.894 | 242.085 | 242.306 | 85.359 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.101 | 16.147 | 1000 | 0 | 62.108 | 40.979 | 41.951 | 42.177 | 29.172 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.128 | 1000 | 0 | 62.084 | 40.98 | 41.944 | 42.254 | 29.578 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.1 | 16.122 | 1000 | 0 | 62.113 | 40.975 | 41.914 | 42.239 | 29.656 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.121 | 16.167 | 1000 | 0 | 62.031 | 40.977 | 41.969 | 42.396 | 29.844 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.091 | 16.153 | 1000 | 0 | 62.147 | 40.978 | 41.939 | 42.106 | 29.883 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.104 | 16.149 | 1000 | 0 | 62.098 | 40.98 | 41.97 | 42.25 | 29.883 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.099 | 16.117 | 1000 | 0 | 62.114 | 40.98 | 41.966 | 42.311 | 29.895 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.147 | 1000 | 0 | 62.082 | 40.98 | 41.971 | 42.286 | 30.277 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.59 | 15.726 | 1000 | 0 | 64.145 | 40.968 | 41.959 | 42.182 | 30.305 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.412 | 15.455 | 1000 | 0 | 64.885 | 40.97 | 41.967 | 42.239 | 30.332 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.001 | 13216 | 0 | 2642.413 | 1.012 | 1.972 | 7.309 | 30.848 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.208 | 15.271 | 1000 | 0 | 65.754 | 40.969 | 41.972 | 42.952 | 37.059 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.444 | 13.457 | 1000 | 0 | 80.36 | 40.972 | 42.005 | 42.972 | 37.059 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.356 | 12.859 | 1000 | 0 | 74.875 | 40.974 | 42.01 | 42.952 | 37.063 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.003 | 9341 | 0 | 1867.469 | 1.296 | 2.766 | 42.169 | 37.086 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.212 | 11.838 | 1000 | 0 | 81.888 | 41.275 | 42.724 | 43.237 | 42.027 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.223 | 14.232 | 1000 | 0 | 75.628 | 41.95 | 42.973 | 43.931 | 41.758 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.075 | 13.691 | 1000 | 0 | 71.049 | 41.956 | 42.955 | 44.042 | 41.758 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.002 | 7469 | 0 | 1492.971 | 1.677 | 3.613 | 25.717 | 41.922 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.071 | 15.42 | 1000 | 0 | 71.067 | 41.98 | 43.187 | 44.714 | 47.234 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.682 | 15.192 | 1000 | 0 | 68.112 | 41.983 | 43.699 | 45.962 | 44.941 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.086 | 15.261 | 1000 | 0 | 66.285 | 41.992 | 43.951 | 45.477 | 44.941 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.005 | 5047 | 0 | 1008.595 | 2.516 | 5.359 | 25.704 | 47.039 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.768 | 16.058 | 1000 | 0 | 63.42 | 42.976 | 44.722 | 47.39 | 56.746 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.345 | 15.995 | 1000 | 0 | 65.168 | 43.928 | 46.202 | 53.431 | 56.746 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.662 | 16.142 | 1000 | 0 | 68.204 | 43.975 | 47.54 | 56.578 | 54.238 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.007 | 3499 | 0 | 698.901 | 3.94 | 7.317 | 26.99 | 60.25 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.565 | 16.548 | 1000 | 0 | 60.367 | 45.006 | 48.955 | 51.45 | 85.207 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 28.995 | 28.759 | 363 | 0 | 12.52 | 241.644 | 242.983 | 19595.932 | 83.008 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.404 | 19.162 | 243 | 0 | 12.523 | 241.526 | 242.405 | 12796.862 | 83.035 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.634 | 14.37 | 183 | 0 | 12.505 | 241.797 | 242.941 | 10035.158 | 83.039 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.83 | 9.585 | 123 | 0 | 12.513 | 241.757 | 242.471 | 5234.15 | 83.055 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.824 | 9.601 | 103 | 0 | 10.485 | 241.551 | 242.489 | 5130.323 | 83.055 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.033 | 4.788 | 63 | 0 | 12.517 | 241.495 | 242.31 | 242.47 | 83.055 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.03 | 4.793 | 42 | 0 | 8.35 | 241.189 | 242.206 | 242.302 | 83.059 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.012 | 2.022 | 122 | 0 | 24.343 | 41.972 | 42.953 | 42.991 | 83.141 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.013 | 2.03 | 114 | 0 | 22.742 | 44.974 | 45.082 | 45.961 | 83.141 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.009 | 2.041 | 97 | 0 | 19.366 | 51.97 | 52.408 | 52.951 | 83.141 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.062 | 2.057 | 56 | 0 | 11.063 | 90.973 | 91.848 | 91.974 | 83.141 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.046 | 2.08 | 36 | 0 | 7.135 | 140.975 | 142.016 | 142.227 | 83.145 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 2.389 | 21 | 0 | 4.171 | 241.909 | 242.141 | 242.323 | 83.148 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18711 | 0 | 3741.389 | 1.249 | 1.939 | 2.405 | 68.5 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18492 | 0 | 3697.452 | 1.267 | 1.948 | 2.434 | 68.797 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18938 | 0 | 3786.929 | 1.239 | 1.9 | 2.361 | 68.926 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 18813 | 0 | 3761.29 | 1.252 | 1.9 | 2.346 | 69.227 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18512 | 0 | 3701.522 | 1.265 | 1.999 | 2.403 | 70.789 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16282 | 0 | 3255.591 | 1.432 | 2.368 | 2.824 | 71.125 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18722 | 0 | 3743.577 | 1.248 | 1.967 | 2.413 | 71.168 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18667 | 0 | 3732.637 | 1.254 | 1.941 | 2.39 | 72.891 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14027 | 0 | 2804.708 | 1.658 | 2.847 | 3.292 | 81.375 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7405 | 0 | 1480.134 | 3.193 | 5.501 | 6.314 | 77.121 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 13555 | 0 | 2710.103 | 1.681 | 2.999 | 3.521 | 81.68 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.024 | 2.002 | 14356 | 0 | 2857.758 | 1.35 | 2.315 | 3.322 | 72.285 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 9678 | 0 | 1934.86 | 2.161 | 4.137 | 7.347 | 100.699 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 4204 | 0 | 839.869 | 5.739 | 9.919 | 11.207 | 81.184 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 9375 | 0 | 1873.84 | 2.21 | 4.261 | 8.497 | 75.352 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 9841 | 0 | 1966.849 | 2.123 | 4.024 | 7.451 | 75.227 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7522 | 0 | 1503.568 | 2.72 | 5.367 | 20.544 | 116.789 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.012 | 2434 | 0 | 486.055 | 10.065 | 17.204 | 19.283 | 86.27 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.003 | 7376 | 0 | 1472.534 | 2.756 | 5.62 | 20.341 | 80.223 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.002 | 7277 | 0 | 1453.655 | 2.813 | 5.647 | 20.548 | 80.395 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 5098 | 0 | 1018.896 | 4.1 | 7.976 | 24.289 | 133.977 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.014 | 3.86 | 1283 | 0 | 255.873 | 18.899 | 32.94 | 35.839 | 88.09 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 5093 | 0 | 1017.882 | 4.008 | 8.223 | 24.912 | 83.348 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 5106 | 0 | 1020.492 | 4.054 | 7.997 | 24.308 | 83.41 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.009 | 3207 | 0 | 640.748 | 7.602 | 12.139 | 13.964 | 132.438 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.482 | 7.484 | 1000 | 0 | 133.656 | 36.906 | 60.059 | 67.596 | 92.797 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.006 | 3282 | 0 | 655.213 | 7.031 | 12.831 | 14.675 | 94.117 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.006 | 3192 | 0 | 637.235 | 7.283 | 13.337 | 15.241 | 94.117 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.901 | 50.883 | 360 | 0 | 7.073 | 2544.496 | 2549.894 | 2551.256 | 109.625 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.931 | 33.918 | 240 | 0 | 7.073 | 1696.276 | 1700.867 | 1702.384 | 109.941 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.466 | 25.437 | 180 | 0 | 7.068 | 1272.852 | 1277.351 | 1279.504 | 110.027 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.963 | 16.956 | 120 | 0 | 7.074 | 848.049 | 851.4 | 852.333 | 104.883 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.186 | 14.138 | 100 | 0 | 7.049 | 831.733 | 849.38 | 850.356 | 113.449 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.484 | 8.48 | 60 | 0 | 7.072 | 424.05 | 426.873 | 427.787 | 113.449 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.652 | 5.654 | 40 | 0 | 7.077 | 282.522 | 282.974 | 283.803 | 113.449 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 1915 | 0 | 382.929 | 2.552 | 2.765 | 3.115 | 122.047 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.006 | 2.004 | 568 | 0 | 113.456 | 8.771 | 8.92 | 9.177 | 122.172 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.008 | 2.012 | 406 | 0 | 81.065 | 12.273 | 12.589 | 12.902 | 122.172 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.02 | 99 | 0 | 19.789 | 50.47 | 50.603 | 50.933 | 122.172 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.028 | 2.014 | 50 | 0 | 9.945 | 100.506 | 100.557 | 100.601 | 122.172 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.016 | 2.007 | 25 | 0 | 4.984 | 200.535 | 200.679 | 200.744 | 122.172 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17742 | 0 | 3547.374 | 1.314 | 2.075 | 2.537 | 67.898 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17312 | 0 | 3461.729 | 1.351 | 2.094 | 2.575 | 68.195 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17225 | 0 | 3444.294 | 1.356 | 2.149 | 2.61 | 68.086 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16775 | 0 | 3354.042 | 1.398 | 2.157 | 2.63 | 68.406 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15934 | 0 | 3185.984 | 1.454 | 2.384 | 2.844 | 70.367 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13801 | 0 | 2759.474 | 1.664 | 2.808 | 3.355 | 69.633 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16249 | 0 | 3249.122 | 1.431 | 2.341 | 2.807 | 70.637 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 15321 | 0 | 3063.104 | 1.503 | 2.468 | 3.077 | 72.613 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 12143 | 0 | 2427.897 | 1.889 | 3.343 | 3.889 | 82.836 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7112 | 0 | 1421.633 | 3.342 | 5.746 | 6.546 | 75.391 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 11763 | 0 | 2351.763 | 1.944 | 3.443 | 4.052 | 82.055 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 13493 | 0 | 2697.715 | 1.639 | 2.824 | 3.467 | 72.059 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 9217 | 0 | 1842.164 | 2.269 | 4.331 | 6.739 | 106.586 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.006 | 3975 | 0 | 794.217 | 6.081 | 10.531 | 11.87 | 80.258 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 9121 | 0 | 1823.279 | 2.262 | 4.391 | 7.549 | 77.211 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9033 | 0 | 1805.798 | 2.319 | 4.406 | 6.729 | 77.461 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7359 | 0 | 1471.04 | 2.804 | 5.391 | 22.182 | 118.922 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.078 | 2362 | 0 | 471.491 | 10.324 | 17.835 | 19.889 | 84.332 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 7226 | 0 | 1444.601 | 2.795 | 5.679 | 22.294 | 79.918 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7141 | 0 | 1427.577 | 2.874 | 5.638 | 22.299 | 80.035 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.026 | 2.004 | 4921 | 0 | 979.043 | 4.286 | 8.092 | 26.371 | 121.781 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.017 | 3.925 | 1243 | 0 | 247.75 | 20.022 | 22.479 | 36.613 | 87.637 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 4965 | 0 | 992.025 | 4.184 | 8.213 | 26.3 | 85.629 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.006 | 4840 | 0 | 967.332 | 4.322 | 8.514 | 25.745 | 85.629 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.006 | 3253 | 0 | 649.944 | 7.44 | 12.169 | 14.117 | 134.488 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.73 | 7.513 | 1000 | 0 | 129.365 | 38.057 | 61.945 | 69.592 | 88.34 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.007 | 3208 | 0 | 640.551 | 7.137 | 13.299 | 14.66 | 89.73 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.008 | 3147 | 0 | 628.516 | 7.384 | 13.682 | 15.102 | 89.793 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.895 | 50.874 | 360 | 0 | 7.073 | 2544.418 | 2547.035 | 2548.773 | 105.934 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.926 | 33.91 | 240 | 0 | 7.074 | 1695.759 | 1700.185 | 1702.007 | 109.938 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.452 | 25.432 | 180 | 0 | 7.072 | 1272.168 | 1276.53 | 1276.865 | 109.961 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.96 | 16.951 | 120 | 0 | 7.075 | 847.602 | 851.771 | 852.616 | 110.023 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.2 | 14.13 | 100 | 0 | 7.042 | 840.598 | 848.62 | 849.719 | 115.652 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.481 | 8.481 | 60 | 0 | 7.075 | 423.903 | 425.616 | 425.799 | 116.715 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.653 | 5.65 | 40 | 0 | 7.076 | 282.524 | 283.003 | 283.09 | 116.715 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.0 | 1882 | 0 | 376.25 | 2.646 | 2.784 | 3.083 | 121.18 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.003 | 570 | 0 | 113.943 | 8.736 | 8.883 | 9.109 | 123.68 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.006 | 2.004 | 406 | 0 | 81.1 | 12.265 | 12.603 | 12.957 | 123.68 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.025 | 99 | 0 | 19.794 | 50.466 | 50.579 | 50.703 | 123.68 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.029 | 2.012 | 50 | 0 | 9.943 | 100.509 | 100.608 | 100.753 | 123.68 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.014 | 2.008 | 25 | 0 | 4.986 | 200.477 | 200.586 | 200.626 | 123.68 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17757 | 0 | 3550.58 | 1.313 | 2.098 | 2.546 | 68.09 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17273 | 0 | 3453.752 | 1.352 | 2.15 | 2.611 | 68.309 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.003 | 17679 | 0 | 3535.071 | 1.319 | 2.09 | 2.538 | 68.199 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17467 | 0 | 3492.571 | 1.345 | 2.055 | 2.529 | 68.543 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17424 | 0 | 3483.91 | 1.338 | 2.175 | 2.592 | 70.457 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15335 | 0 | 3066.223 | 1.514 | 2.486 | 2.98 | 70.633 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17352 | 0 | 3469.672 | 1.344 | 2.182 | 2.602 | 70.781 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17354 | 0 | 3470.135 | 1.349 | 2.099 | 2.585 | 72.988 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13265 | 0 | 2652.314 | 1.733 | 3.05 | 3.484 | 82.086 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 7055 | 0 | 1410.059 | 3.347 | 5.745 | 6.674 | 76.645 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12627 | 0 | 2524.517 | 1.787 | 3.172 | 3.895 | 81.395 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.036 | 2.027 | 13135 | 0 | 2608.198 | 1.404 | 2.743 | 4.371 | 72.465 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 8985 | 0 | 1796.319 | 2.282 | 4.452 | 8.185 | 103.434 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 4038 | 0 | 806.749 | 5.912 | 10.458 | 11.718 | 81.047 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9114 | 0 | 1821.985 | 2.242 | 4.436 | 8.066 | 77.316 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.006 | 9541 | 0 | 1907.538 | 2.144 | 4.183 | 7.946 | 77.508 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.021 | 2.002 | 7091 | 0 | 1412.289 | 2.887 | 5.748 | 23.592 | 120.215 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.086 | 2403 | 0 | 479.672 | 9.925 | 17.591 | 19.563 | 84.523 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 7055 | 0 | 1410.311 | 2.829 | 5.864 | 23.429 | 80.234 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 6962 | 0 | 1391.719 | 2.903 | 5.851 | 23.643 | 80.332 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.005 | 5073 | 0 | 1013.967 | 4.138 | 7.765 | 27.424 | 123.711 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.016 | 3.926 | 1268 | 0 | 252.79 | 19.301 | 32.999 | 36.848 | 86.371 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 4720 | 0 | 943.307 | 4.284 | 8.738 | 28.222 | 87.008 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 4930 | 0 | 985.198 | 4.254 | 8.261 | 26.403 | 87.008 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.007 | 3312 | 0 | 661.358 | 7.273 | 12.013 | 13.582 | 110.797 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.552 | 7.37 | 1000 | 0 | 132.41 | 36.938 | 65.156 | 68.966 | 89.738 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3155 | 0 | 630.185 | 7.242 | 13.474 | 15.486 | 91.332 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3446 | 0 | 688.331 | 6.792 | 12.199 | 14.022 | 91.395 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.876 | 50.886 | 360 | 0 | 7.076 | 2543.279 | 2546.868 | 2547.561 | 106.895 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.918 | 33.898 | 240 | 0 | 7.076 | 1695.346 | 1699.412 | 1703.289 | 107.453 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.437 | 25.436 | 180 | 0 | 7.076 | 1271.555 | 1274.99 | 1276.14 | 107.453 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.958 | 16.951 | 120 | 0 | 7.076 | 847.65 | 850.35 | 850.744 | 107.516 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.188 | 14.127 | 100 | 0 | 7.048 | 840.74 | 848.084 | 848.464 | 107.516 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.481 | 8.479 | 60 | 0 | 7.075 | 423.868 | 425.065 | 425.388 | 107.516 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.654 | 5.65 | 40 | 0 | 7.074 | 282.615 | 283.158 | 283.82 | 107.516 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.001 | 1891 | 0 | 378.166 | 2.644 | 2.75 | 2.924 | 107.516 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.007 | 2.003 | 571 | 0 | 114.036 | 8.726 | 8.871 | 9.019 | 107.516 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.01 | 406 | 0 | 81.148 | 12.281 | 12.415 | 12.633 | 107.516 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.05 | 2.022 | 100 | 0 | 19.802 | 50.438 | 50.557 | 50.889 | 107.516 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.029 | 2.014 | 50 | 0 | 9.942 | 100.492 | 100.87 | 100.908 | 107.516 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.016 | 2.009 | 25 | 0 | 4.984 | 200.546 | 200.637 | 200.658 | 107.516 | 20 |

## Caveats

- This harness uses a built-in Ruby HTTP client, so it is a practical local simulation rather than a replacement for wrk/wrk2.
- Latency is closed-loop request latency. Use a constant-rate load tool before making production tail-latency claims.
- RSS sampling depends on `ps`; sandboxed environments may mark memory metrics unavailable.
- GC deltas are reported only when before/after probes hit the same worker. Puma cluster rows keep raw sampled metrics but leave aggregate GC deltas blank until per-worker aggregation exists.
- Compare absolute values first. Percent deltas are only meaningful with the raw latency, throughput, CPU, RSS, and GC numbers beside them.
