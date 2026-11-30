# Puma vs Raptor Simulation

Run ID: `20261130-032402`

## Environment

- Ruby: `ruby 4.0.10 (2026-11-19 revision a704b7cd95) +PRISM [x86_64-linux]`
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
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.097 | 1000 | 0 | 62.05 | 40.987 | 41.979 | 42.26 | 29.777 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.094 | 1000 | 0 | 62.065 | 40.986 | 41.992 | 42.246 | 29.828 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.098 | 1000 | 0 | 62.08 | 40.985 | 41.97 | 42.23 | 29.828 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.1 | 16.088 | 1000 | 0 | 62.111 | 40.986 | 41.968 | 42.095 | 29.922 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.085 | 1000 | 0 | 62.065 | 40.986 | 41.976 | 42.363 | 30.172 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.089 | 1000 | 0 | 62.086 | 40.986 | 41.968 | 42.165 | 30.172 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.083 | 1000 | 0 | 62.076 | 40.988 | 41.974 | 42.118 | 30.172 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.104 | 16.093 | 1000 | 0 | 62.095 | 40.986 | 41.951 | 42.577 | 31.098 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.634 | 15.525 | 1000 | 0 | 63.961 | 40.976 | 41.97 | 42.122 | 31.098 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.598 | 15.648 | 1000 | 0 | 64.112 | 40.98 | 41.974 | 42.198 | 31.25 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.001 | 15617 | 0 | 3122.388 | 0.907 | 1.523 | 3.869 | 31.34 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.687 | 15.618 | 1000 | 0 | 63.749 | 40.976 | 41.982 | 42.069 | 43.109 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.079 | 10.918 | 1000 | 0 | 82.785 | 40.975 | 41.992 | 42.658 | 43.109 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.775 | 11.93 | 1000 | 0 | 92.808 | 40.973 | 41.978 | 42.826 | 43.109 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.034 | 10876 | 0 | 2174.363 | 1.268 | 2.025 | 42.157 | 43.109 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.526 | 12.798 | 1000 | 0 | 79.833 | 41.296 | 42.386 | 43.364 | 56.52 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.023 | 12.806 | 1000 | 0 | 76.79 | 41.935 | 42.962 | 43.798 | 56.52 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.479 | 12.798 | 1000 | 0 | 74.19 | 41.945 | 42.94 | 45.08 | 56.52 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.003 | 7831 | 0 | 1565.218 | 1.704 | 3.222 | 10.362 | 56.52 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.845 | 14.427 | 1000 | 0 | 67.361 | 41.993 | 43.162 | 44.157 | 65.367 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.237 | 15.079 | 1000 | 0 | 70.239 | 42.123 | 43.977 | 47.694 | 65.367 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.307 | 14.365 | 1000 | 0 | 69.894 | 42.549 | 43.964 | 45.515 | 65.367 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.006 | 4981 | 0 | 995.363 | 2.689 | 5.238 | 13.414 | 65.367 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.298 | 15.509 | 1000 | 0 | 65.368 | 43.023 | 45.093 | 48.589 | 69.844 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.217 | 15.579 | 1000 | 0 | 65.715 | 43.989 | 46.952 | 50.049 | 69.844 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.63 | 14.944 | 1000 | 0 | 63.978 | 44.028 | 47.057 | 49.411 | 69.844 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.006 | 3243 | 0 | 647.704 | 4.52 | 6.144 | 12.069 | 71.938 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.571 | 17.08 | 1000 | 0 | 60.345 | 45.96 | 49.66 | 51.385 | 85.605 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.02 | 28.781 | 363 | 0 | 12.508 | 241.879 | 243.523 | 19618.095 | 85.895 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.431 | 19.191 | 243 | 0 | 12.506 | 241.936 | 243.024 | 12811.988 | 85.914 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.625 | 14.395 | 183 | 0 | 12.513 | 241.806 | 242.507 | 10028.394 | 85.926 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.834 | 9.588 | 123 | 0 | 12.508 | 241.904 | 242.622 | 5235.966 | 85.934 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.828 | 9.59 | 103 | 0 | 10.48 | 241.687 | 242.543 | 5132.858 | 85.945 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 4.795 | 63 | 0 | 12.505 | 241.88 | 242.605 | 242.829 | 85.949 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 4.795 | 42 | 0 | 8.337 | 241.792 | 242.358 | 242.911 | 85.949 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.009 | 2.017 | 122 | 0 | 24.357 | 41.981 | 42.319 | 42.962 | 85.98 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.003 | 2.025 | 109 | 0 | 21.787 | 46.971 | 47.218 | 48.017 | 86.016 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.02 | 98 | 0 | 19.572 | 51.097 | 52.1 | 52.813 | 86.082 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.015 | 2.073 | 55 | 0 | 10.968 | 91.944 | 92.165 | 92.966 | 86.082 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.067 | 2.085 | 36 | 0 | 7.105 | 141.952 | 142.355 | 142.987 | 86.082 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.034 | 2.379 | 21 | 0 | 4.172 | 241.823 | 242.162 | 242.223 | 86.082 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.083 | 1000 | 0 | 62.086 | 40.983 | 41.981 | 42.175 | 29.109 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.1 | 16.085 | 1000 | 0 | 62.113 | 40.982 | 41.97 | 42.15 | 29.242 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.115 | 16.085 | 1000 | 0 | 62.055 | 40.984 | 41.969 | 42.1 | 29.27 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.087 | 1000 | 0 | 62.073 | 40.986 | 41.972 | 42.174 | 29.75 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.087 | 1000 | 0 | 62.073 | 40.982 | 41.98 | 42.194 | 29.766 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.094 | 1000 | 0 | 62.062 | 40.983 | 41.984 | 42.203 | 29.766 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.099 | 1000 | 0 | 62.062 | 40.985 | 41.98 | 42.291 | 29.773 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.092 | 1000 | 0 | 62.07 | 40.984 | 41.969 | 42.15 | 30.395 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.379 | 15.664 | 1000 | 0 | 65.023 | 40.974 | 41.98 | 42.671 | 30.523 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.489 | 15.034 | 1000 | 0 | 64.562 | 40.974 | 41.966 | 42.385 | 30.578 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.001 | 14964 | 0 | 2991.925 | 0.944 | 1.575 | 3.52 | 30.777 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.539 | 14.866 | 1000 | 0 | 64.354 | 40.98 | 41.974 | 42.221 | 38.203 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.131 | 10.714 | 1000 | 0 | 76.158 | 41.017 | 42.082 | 42.986 | 38.203 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.875 | 11.484 | 1000 | 0 | 84.212 | 40.984 | 42.021 | 42.836 | 38.203 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.003 | 10608 | 0 | 2120.782 | 1.292 | 2.052 | 41.699 | 38.375 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.807 | 12.188 | 1000 | 0 | 78.085 | 41.769 | 42.184 | 43.136 | 53.27 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.013 | 13.27 | 1000 | 0 | 76.847 | 41.942 | 42.934 | 44.313 | 53.27 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.027 | 13.505 | 1000 | 0 | 83.147 | 41.919 | 42.957 | 43.933 | 53.27 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.003 | 7609 | 0 | 1520.815 | 1.764 | 3.224 | 12.008 | 53.27 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.868 | 14.823 | 1000 | 0 | 72.111 | 41.981 | 43.129 | 44.444 | 56.16 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.814 | 14.458 | 1000 | 0 | 67.502 | 42.572 | 43.779 | 45.186 | 55.512 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.634 | 13.882 | 1000 | 0 | 73.347 | 42.397 | 44.207 | 45.972 | 55.512 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.006 | 4853 | 0 | 969.586 | 2.74 | 5.443 | 14.773 | 56.512 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.058 | 15.814 | 1000 | 0 | 66.411 | 43.502 | 45.893 | 47.982 | 67.418 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.721 | 15.8 | 1000 | 0 | 72.883 | 43.98 | 46.985 | 49.706 | 67.418 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.85 | 15.819 | 1000 | 0 | 67.34 | 44.094 | 46.862 | 50.859 | 65.426 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.008 | 2.007 | 3045 | 0 | 608.007 | 4.79 | 6.871 | 22.965 | 69.434 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.489 | 17.011 | 1000 | 0 | 60.646 | 45.952 | 49.362 | 52.892 | 79.129 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.014 | 28.786 | 363 | 0 | 12.511 | 241.837 | 243.238 | 19620.718 | 74.844 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.434 | 19.189 | 243 | 0 | 12.504 | 241.91 | 242.987 | 12816.571 | 74.871 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.629 | 14.39 | 183 | 0 | 12.51 | 241.844 | 242.973 | 10027.519 | 74.879 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.836 | 9.59 | 123 | 0 | 12.505 | 241.851 | 243.555 | 5236.325 | 74.879 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.833 | 9.593 | 103 | 0 | 10.475 | 241.731 | 242.617 | 5135.928 | 74.883 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.041 | 4.796 | 63 | 0 | 12.498 | 241.911 | 242.545 | 243.035 | 74.895 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.04 | 4.794 | 42 | 0 | 8.334 | 241.907 | 242.58 | 243.273 | 74.898 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.008 | 2.017 | 122 | 0 | 24.36 | 41.968 | 42.396 | 43.014 | 74.91 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.001 | 2.022 | 109 | 0 | 21.796 | 46.972 | 47.965 | 48.004 | 74.934 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.006 | 2.028 | 98 | 0 | 19.576 | 51.251 | 52.065 | 52.204 | 74.953 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.012 | 2.073 | 55 | 0 | 10.974 | 91.928 | 92.185 | 92.471 | 74.988 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.063 | 2.089 | 36 | 0 | 7.111 | 141.914 | 142.093 | 142.649 | 74.988 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 2.377 | 21 | 0 | 4.17 | 241.887 | 242.145 | 242.164 | 74.992 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.087 | 1000 | 0 | 62.077 | 40.983 | 41.957 | 42.193 | 29.426 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.12 | 16.087 | 1000 | 0 | 62.034 | 40.991 | 41.981 | 42.363 | 29.66 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.119 | 16.083 | 1000 | 0 | 62.04 | 40.987 | 41.987 | 42.275 | 29.715 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.106 | 16.09 | 1000 | 0 | 62.09 | 40.989 | 41.986 | 42.182 | 29.801 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.088 | 1000 | 0 | 62.066 | 40.984 | 41.976 | 42.139 | 29.813 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.104 | 16.085 | 1000 | 0 | 62.096 | 40.986 | 41.971 | 42.238 | 29.813 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.102 | 16.09 | 1000 | 0 | 62.104 | 40.982 | 41.968 | 42.081 | 29.813 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.081 | 1000 | 0 | 62.076 | 40.984 | 41.978 | 42.12 | 30.844 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.69 | 15.533 | 1000 | 0 | 63.735 | 40.976 | 41.969 | 42.492 | 30.953 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.4 | 15.749 | 1000 | 0 | 64.935 | 40.976 | 41.98 | 42.038 | 30.977 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.002 | 15662 | 0 | 3131.602 | 0.901 | 1.522 | 3.256 | 31.227 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.848 | 15.306 | 1000 | 0 | 63.1 | 40.978 | 41.979 | 42.036 | 40.969 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.206 | 12.524 | 1000 | 0 | 81.926 | 40.974 | 41.988 | 42.914 | 38.797 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.076 | 12.505 | 1000 | 0 | 90.288 | 40.979 | 42.046 | 42.986 | 38.797 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.002 | 10523 | 0 | 2103.46 | 1.268 | 2.089 | 41.641 | 38.797 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.149 | 12.721 | 1000 | 0 | 76.053 | 41.189 | 42.186 | 43.133 | 47.48 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.624 | 11.927 | 1000 | 0 | 73.402 | 41.939 | 42.93 | 43.815 | 47.48 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.783 | 13.505 | 1000 | 0 | 78.228 | 41.924 | 42.956 | 43.632 | 47.48 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.003 | 7892 | 0 | 1577.224 | 1.705 | 3.05 | 13.002 | 47.48 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.252 | 14.744 | 1000 | 0 | 70.165 | 41.976 | 43.193 | 44.477 | 60.078 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.388 | 14.562 | 1000 | 0 | 74.695 | 42.054 | 43.955 | 46.868 | 60.078 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.988 | 14.524 | 1000 | 0 | 71.488 | 42.268 | 43.999 | 46.13 | 60.078 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.004 | 5006 | 0 | 1000.348 | 2.689 | 4.874 | 14.931 | 60.957 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.18 | 15.422 | 1000 | 0 | 65.874 | 43.014 | 44.934 | 46.447 | 67.129 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.751 | 15.316 | 1000 | 0 | 67.792 | 43.982 | 47.072 | 49.055 | 67.129 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.837 | 15.366 | 1000 | 0 | 67.4 | 44.027 | 46.827 | 50.656 | 67.129 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.008 | 3213 | 0 | 641.772 | 4.514 | 6.485 | 18.614 | 71.137 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.499 | 16.614 | 1000 | 0 | 60.611 | 45.901 | 49.35 | 52.185 | 84.664 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.002 | 28.763 | 363 | 0 | 12.516 | 241.75 | 243.071 | 19610.078 | 84.953 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.415 | 19.175 | 243 | 0 | 12.516 | 241.729 | 242.949 | 12799.93 | 84.969 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.625 | 14.388 | 183 | 0 | 12.513 | 241.749 | 242.893 | 10023.594 | 84.992 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.826 | 9.587 | 123 | 0 | 12.518 | 241.513 | 242.633 | 5227.823 | 85.0 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.829 | 9.588 | 103 | 0 | 10.479 | 241.81 | 242.562 | 5134.033 | 85.008 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 4.797 | 63 | 0 | 12.503 | 241.85 | 242.502 | 242.735 | 85.016 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 4.796 | 42 | 0 | 8.34 | 241.715 | 242.307 | 242.644 | 85.02 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.009 | 2.018 | 122 | 0 | 24.356 | 41.982 | 42.8 | 43.009 | 85.023 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 2.025 | 110 | 0 | 21.843 | 46.963 | 47.64 | 48.003 | 85.047 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 2.018 | 99 | 0 | 19.654 | 51.005 | 51.996 | 52.059 | 85.055 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.013 | 2.07 | 55 | 0 | 10.972 | 91.95 | 92.364 | 92.971 | 85.059 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.067 | 2.085 | 36 | 0 | 7.105 | 141.952 | 142.362 | 142.973 | 85.059 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 2.376 | 21 | 0 | 4.171 | 241.931 | 242.022 | 242.095 | 85.059 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 22277 | 0 | 4454.685 | 1.063 | 1.52 | 1.812 | 64.781 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21686 | 0 | 4336.586 | 1.097 | 1.549 | 1.827 | 65.41 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 22298 | 0 | 4458.8 | 1.064 | 1.547 | 1.833 | 64.973 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21816 | 0 | 4362.508 | 1.086 | 1.605 | 1.918 | 65.219 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21793 | 0 | 4357.922 | 1.087 | 1.588 | 1.907 | 66.742 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18781 | 0 | 3755.649 | 1.275 | 1.772 | 2.072 | 66.273 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21817 | 0 | 4362.785 | 1.084 | 1.594 | 1.913 | 68.227 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21329 | 0 | 4264.956 | 1.115 | 1.632 | 2.001 | 69.359 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16203 | 0 | 3239.844 | 1.487 | 1.978 | 2.306 | 77.906 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 8034 | 0 | 1605.996 | 3.05 | 3.724 | 4.054 | 70.977 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 16149 | 0 | 3228.638 | 1.488 | 1.993 | 2.357 | 77.125 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.024 | 2.001 | 15817 | 0 | 3148.182 | 0.945 | 1.72 | 41.08 | 69.109 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.001 | 10482 | 0 | 2094.553 | 2.137 | 3.613 | 5.443 | 109.773 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 4338 | 0 | 866.696 | 5.729 | 6.76 | 7.326 | 76.402 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10756 | 0 | 2150.53 | 2.086 | 3.427 | 4.914 | 73.063 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10558 | 0 | 2110.68 | 2.105 | 3.628 | 5.551 | 72.938 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7710 | 0 | 1541.313 | 2.841 | 5.142 | 13.88 | 130.074 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.009 | 2521 | 0 | 503.476 | 9.873 | 11.527 | 12.303 | 78.004 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7920 | 0 | 1583.106 | 2.73 | 5.164 | 13.888 | 80.926 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7880 | 0 | 1575.212 | 2.755 | 5.065 | 13.718 | 80.926 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 4516 | 0 | 902.074 | 5.128 | 9.047 | 17.349 | 127.438 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.017 | 3.655 | 1364 | 0 | 271.85 | 18.245 | 21.141 | 22.312 | 79.477 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 5145 | 0 | 1028.114 | 4.376 | 6.601 | 17.726 | 81.941 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 5266 | 0 | 1052.397 | 4.196 | 7.234 | 17.801 | 81.945 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.006 | 2759 | 0 | 550.933 | 8.731 | 15.489 | 17.709 | 119.473 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.116 | 6.511 | 1000 | 0 | 140.527 | 35.393 | 40.173 | 42.373 | 80.219 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.006 | 3221 | 0 | 643.179 | 7.635 | 9.251 | 10.061 | 82.961 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 3498 | 0 | 698.694 | 6.99 | 8.62 | 9.556 | 82.961 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.951 | 50.941 | 360 | 0 | 7.066 | 2547.198 | 2557.137 | 2558.658 | 101.098 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.947 | 33.977 | 240 | 0 | 7.07 | 1696.519 | 1712.746 | 1715.134 | 102.359 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.455 | 25.463 | 180 | 0 | 7.071 | 1272.401 | 1288.831 | 1289.558 | 107.738 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.976 | 16.971 | 120 | 0 | 7.069 | 848.618 | 864.805 | 866.279 | 108.242 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.141 | 14.153 | 100 | 0 | 7.072 | 807.335 | 850.656 | 851.362 | 108.309 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.49 | 8.496 | 60 | 0 | 7.067 | 424.134 | 432.481 | 434.729 | 108.309 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.662 | 5.655 | 40 | 0 | 7.065 | 283.045 | 285.483 | 287.578 | 108.309 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 3649 | 0 | 729.65 | 1.394 | 1.499 | 1.661 | 110.133 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.003 | 959 | 0 | 191.649 | 5.177 | 5.323 | 5.552 | 110.133 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.003 | 487 | 0 | 97.348 | 10.229 | 10.389 | 10.746 | 110.137 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.047 | 2.021 | 100 | 0 | 19.815 | 50.405 | 50.621 | 50.881 | 110.137 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.033 | 2.012 | 50 | 0 | 9.934 | 100.593 | 100.773 | 101.195 | 110.137 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.019 | 2.008 | 25 | 0 | 4.981 | 200.667 | 200.865 | 200.884 | 110.137 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 22141 | 0 | 4426.505 | 1.07 | 1.525 | 1.853 | 64.844 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21418 | 0 | 4282.877 | 1.106 | 1.574 | 1.906 | 64.871 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21971 | 0 | 4393.151 | 1.078 | 1.556 | 1.847 | 64.672 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21191 | 0 | 4237.297 | 1.113 | 1.658 | 2.043 | 64.578 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21356 | 0 | 4270.559 | 1.105 | 1.626 | 1.941 | 66.723 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18423 | 0 | 3683.925 | 1.296 | 1.833 | 2.149 | 65.98 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21262 | 0 | 4251.647 | 1.111 | 1.636 | 1.97 | 68.305 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20970 | 0 | 4193.217 | 1.129 | 1.662 | 2.046 | 69.195 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 15831 | 0 | 3165.069 | 1.513 | 2.091 | 2.496 | 78.387 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7824 | 0 | 1564.031 | 3.119 | 3.94 | 4.396 | 71.105 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16226 | 0 | 3244.308 | 1.487 | 1.958 | 2.313 | 77.59 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.04 | 15403 | 0 | 3079.809 | 0.938 | 1.764 | 41.096 | 67.711 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10636 | 0 | 2126.489 | 2.119 | 3.528 | 4.973 | 105.289 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 4198 | 0 | 838.836 | 5.895 | 7.059 | 7.632 | 76.957 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 11009 | 0 | 2200.768 | 2.057 | 3.197 | 4.677 | 70.074 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10779 | 0 | 2155.12 | 2.085 | 3.395 | 4.94 | 70.262 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7818 | 0 | 1562.584 | 2.839 | 4.835 | 14.893 | 135.527 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.009 | 2455 | 0 | 490.233 | 10.12 | 11.899 | 12.813 | 91.754 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7729 | 0 | 1545.078 | 2.846 | 4.843 | 15.703 | 85.598 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7418 | 0 | 1482.916 | 2.908 | 5.28 | 15.604 | 85.602 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 4601 | 0 | 919.202 | 4.959 | 8.871 | 19.086 | 152.324 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.016 | 3.714 | 1314 | 0 | 261.95 | 19.033 | 22.08 | 23.453 | 92.133 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 5096 | 0 | 1018.515 | 4.348 | 7.429 | 18.778 | 86.918 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.003 | 5199 | 0 | 1038.672 | 4.207 | 7.748 | 18.551 | 86.926 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.004 | 2794 | 0 | 557.859 | 8.634 | 14.805 | 17.035 | 156.309 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.201 | 7.263 | 1000 | 0 | 138.876 | 35.618 | 41.001 | 45.827 | 91.172 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 3193 | 0 | 637.852 | 7.7 | 9.563 | 10.38 | 94.164 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 3447 | 0 | 688.556 | 7.099 | 8.996 | 9.808 | 94.168 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.974 | 50.961 | 360 | 0 | 7.062 | 2549.914 | 2567.612 | 2588.074 | 114.75 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.986 | 33.948 | 240 | 0 | 7.062 | 1700.461 | 1719.761 | 1728.821 | 115.133 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.5 | 25.476 | 180 | 0 | 7.059 | 1275.618 | 1293.346 | 1298.835 | 115.137 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.988 | 16.98 | 120 | 0 | 7.064 | 848.969 | 859.393 | 869.46 | 116.02 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.214 | 14.263 | 100 | 0 | 7.035 | 807.314 | 851.714 | 856.659 | 121.332 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.496 | 8.494 | 60 | 0 | 7.062 | 424.542 | 431.314 | 434.33 | 121.336 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.664 | 5.667 | 40 | 0 | 7.063 | 282.982 | 286.051 | 290.435 | 117.461 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.001 | 3688 | 0 | 737.534 | 1.353 | 1.508 | 1.765 | 128.102 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.005 | 947 | 0 | 189.255 | 5.23 | 5.476 | 5.927 | 130.789 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.01 | 2.003 | 485 | 0 | 96.815 | 10.282 | 10.488 | 10.634 | 126.949 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.022 | 2.028 | 99 | 0 | 19.712 | 50.663 | 50.867 | 51.219 | 126.953 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.036 | 2.017 | 50 | 0 | 9.929 | 100.658 | 100.778 | 100.836 | 129.023 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.02 | 2.009 | 25 | 0 | 4.98 | 200.669 | 200.939 | 201.568 | 130.039 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21152 | 0 | 4229.76 | 1.117 | 1.634 | 1.999 | 64.836 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20652 | 0 | 4129.736 | 1.143 | 1.674 | 2.045 | 66.363 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20852 | 0 | 4169.687 | 1.127 | 1.679 | 2.08 | 66.133 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20436 | 0 | 4086.538 | 1.147 | 1.756 | 2.206 | 66.184 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20357 | 0 | 4070.749 | 1.154 | 1.742 | 2.224 | 67.438 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17356 | 0 | 3470.546 | 1.364 | 2.036 | 2.467 | 67.391 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20343 | 0 | 4067.883 | 1.147 | 1.741 | 2.243 | 67.797 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 19933 | 0 | 3985.852 | 1.175 | 1.768 | 2.274 | 68.48 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15375 | 0 | 3074.137 | 1.558 | 2.134 | 2.633 | 81.082 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7419 | 0 | 1482.837 | 3.303 | 4.111 | 4.677 | 74.055 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15487 | 0 | 3096.66 | 1.552 | 2.077 | 2.418 | 81.004 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.023 | 2.021 | 15173 | 0 | 3020.911 | 0.887 | 1.748 | 41.204 | 68.543 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9841 | 0 | 1967.535 | 2.235 | 3.942 | 6.975 | 105.547 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 4052 | 0 | 809.502 | 6.111 | 7.327 | 7.749 | 80.426 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.012 | 9903 | 0 | 1979.597 | 2.198 | 3.957 | 6.829 | 76.063 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 9893 | 0 | 1978.076 | 2.201 | 3.98 | 6.831 | 76.0 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7258 | 0 | 1450.848 | 2.938 | 5.79 | 17.03 | 123.367 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.015 | 2.08 | 2303 | 0 | 459.233 | 10.674 | 12.809 | 18.673 | 82.922 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.002 | 7279 | 0 | 1454.523 | 2.92 | 5.717 | 16.557 | 81.27 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 7403 | 0 | 1479.992 | 2.856 | 5.575 | 16.947 | 81.27 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.016 | 2.004 | 4752 | 0 | 947.422 | 4.719 | 7.659 | 20.878 | 113.469 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.013 | 3.992 | 1343 | 0 | 267.89 | 18.606 | 21.532 | 22.566 | 98.746 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.003 | 4891 | 0 | 977.302 | 4.512 | 7.866 | 20.786 | 100.652 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 5212 | 0 | 1041.773 | 4.175 | 7.455 | 20.45 | 100.652 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.006 | 2996 | 0 | 598.603 | 7.988 | 13.595 | 16.695 | 133.844 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.3 | 6.878 | 1000 | 0 | 136.983 | 36.257 | 41.105 | 43.071 | 101.719 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.006 | 3025 | 0 | 604.122 | 7.986 | 10.209 | 13.999 | 98.926 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.008 | 3266 | 0 | 652.437 | 7.465 | 9.519 | 10.685 | 99.238 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.935 | 50.917 | 360 | 0 | 7.068 | 2546.486 | 2564.179 | 2569.866 | 119.902 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.936 | 33.942 | 240 | 0 | 7.072 | 1696.129 | 1712.583 | 1713.978 | 124.48 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.466 | 25.462 | 180 | 0 | 7.068 | 1272.694 | 1289.097 | 1292.704 | 124.676 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.984 | 16.986 | 120 | 0 | 7.066 | 848.733 | 864.289 | 865.137 | 124.68 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.215 | 14.202 | 100 | 0 | 7.035 | 817.128 | 851.085 | 852.006 | 124.809 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.486 | 8.493 | 60 | 0 | 7.07 | 424.111 | 435.526 | 436.101 | 124.813 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.662 | 5.66 | 40 | 0 | 7.064 | 282.983 | 285.796 | 286.887 | 124.813 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 3566 | 0 | 713.002 | 1.41 | 1.551 | 1.815 | 126.09 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.003 | 950 | 0 | 189.864 | 5.207 | 5.479 | 5.772 | 128.492 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.008 | 2.007 | 484 | 0 | 96.638 | 10.297 | 10.552 | 10.645 | 130.305 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.01 | 2.026 | 99 | 0 | 19.761 | 50.543 | 50.83 | 50.965 | 130.309 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.037 | 2.016 | 50 | 0 | 9.926 | 100.677 | 100.853 | 100.892 | 130.309 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.021 | 2.008 | 25 | 0 | 4.979 | 200.713 | 201.03 | 201.066 | 130.309 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.103 | 1000 | 0 | 62.049 | 40.981 | 41.945 | 42.14 | 30.855 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.097 | 1000 | 0 | 62.068 | 40.986 | 41.986 | 42.177 | 31.402 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.115 | 16.088 | 1000 | 0 | 62.056 | 40.982 | 41.967 | 42.179 | 31.555 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.121 | 16.094 | 1000 | 0 | 62.032 | 40.985 | 41.979 | 42.242 | 31.742 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.121 | 16.084 | 1000 | 0 | 62.033 | 40.99 | 41.981 | 42.208 | 31.805 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.087 | 1000 | 0 | 62.077 | 40.987 | 41.971 | 42.11 | 31.805 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.105 | 16.09 | 1000 | 0 | 62.094 | 40.985 | 41.967 | 42.065 | 31.809 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.085 | 1000 | 0 | 62.061 | 40.984 | 41.977 | 42.151 | 32.348 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.354 | 15.531 | 1000 | 0 | 65.13 | 40.977 | 41.967 | 42.055 | 32.488 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.395 | 15.895 | 1000 | 0 | 64.958 | 40.978 | 41.97 | 42.135 | 32.516 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.002 | 15290 | 0 | 3057.149 | 0.928 | 1.526 | 4.503 | 32.988 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.33 | 15.941 | 1000 | 0 | 65.231 | 40.975 | 41.972 | 42.148 | 42.801 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 9.727 | 10.516 | 1001 | 0 | 102.909 | 40.963 | 42.03 | 42.947 | 42.801 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.342 | 9.863 | 1000 | 0 | 81.023 | 40.979 | 41.99 | 42.946 | 42.805 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.003 | 9642 | 0 | 1927.655 | 1.367 | 2.341 | 41.646 | 42.805 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.109 | 10.308 | 1000 | 0 | 82.581 | 41.571 | 42.814 | 43.709 | 49.844 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.318 | 10.359 | 1000 | 0 | 88.356 | 41.856 | 42.934 | 45.1 | 46.742 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.024 | 11.487 | 1000 | 0 | 83.17 | 41.891 | 42.827 | 44.27 | 46.742 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.003 | 7563 | 0 | 1511.768 | 1.74 | 3.142 | 17.189 | 47.613 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.871 | 14.037 | 1000 | 0 | 72.092 | 41.973 | 43.294 | 45.943 | 57.566 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.46 | 14.113 | 1000 | 0 | 80.259 | 41.992 | 43.848 | 45.367 | 57.566 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.063 | 14.204 | 1000 | 0 | 76.553 | 42.312 | 44.228 | 45.95 | 57.578 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.003 | 4470 | 0 | 893.261 | 2.863 | 5.841 | 20.693 | 60.434 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.601 | 15.476 | 1000 | 0 | 68.489 | 43.118 | 45.399 | 48.109 | 70.117 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.949 | 13.807 | 1000 | 0 | 77.227 | 43.734 | 47.428 | 50.164 | 70.117 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.072 | 14.205 | 1000 | 0 | 76.501 | 43.795 | 46.847 | 53.19 | 70.117 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.007 | 3009 | 0 | 600.943 | 4.733 | 7.2 | 22.522 | 76.129 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.019 | 16.468 | 1000 | 0 | 62.426 | 45.814 | 50.069 | 53.743 | 84.547 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.002 | 28.78 | 363 | 0 | 12.516 | 241.705 | 243.042 | 19604.897 | 85.008 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.43 | 19.183 | 243 | 0 | 12.507 | 241.88 | 242.912 | 12814.012 | 85.012 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.628 | 14.385 | 183 | 0 | 12.51 | 241.832 | 242.902 | 10027.732 | 85.023 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.836 | 9.591 | 123 | 0 | 12.505 | 241.876 | 242.918 | 5239.319 | 85.039 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.832 | 9.584 | 103 | 0 | 10.476 | 241.766 | 242.626 | 5137.187 | 85.047 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 4.795 | 63 | 0 | 12.501 | 241.815 | 242.562 | 242.92 | 85.059 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.04 | 4.794 | 42 | 0 | 8.333 | 241.888 | 242.919 | 243.108 | 85.059 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.01 | 2.019 | 122 | 0 | 24.352 | 41.975 | 42.662 | 42.977 | 85.086 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 2.029 | 112 | 0 | 22.244 | 45.962 | 46.225 | 46.955 | 85.105 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.046 | 2.024 | 99 | 0 | 19.62 | 51.052 | 52.012 | 52.107 | 85.129 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.012 | 2.074 | 55 | 0 | 10.974 | 91.944 | 92.212 | 92.788 | 85.141 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.051 | 2.087 | 36 | 0 | 7.127 | 140.992 | 141.989 | 142.968 | 85.141 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.04 | 2.378 | 21 | 0 | 4.167 | 241.945 | 242.058 | 242.074 | 85.145 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.131 | 1000 | 0 | 62.061 | 40.986 | 41.965 | 42.167 | 31.043 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.122 | 16.099 | 1000 | 0 | 62.027 | 40.987 | 41.973 | 42.27 | 31.164 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.121 | 16.096 | 1000 | 0 | 62.03 | 40.984 | 41.981 | 42.171 | 31.242 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.126 | 16.102 | 1000 | 0 | 62.011 | 40.981 | 41.973 | 42.223 | 31.41 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.094 | 1000 | 0 | 62.083 | 40.98 | 41.97 | 42.176 | 31.453 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.115 | 16.094 | 1000 | 0 | 62.053 | 40.985 | 41.967 | 42.335 | 31.457 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.12 | 16.093 | 1000 | 0 | 62.035 | 40.988 | 41.96 | 42.28 | 31.766 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.119 | 16.09 | 1000 | 0 | 62.038 | 40.984 | 41.975 | 42.473 | 32.449 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.616 | 15.732 | 1000 | 0 | 68.419 | 40.975 | 41.946 | 42.099 | 32.504 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.09 | 13.888 | 1000 | 0 | 66.269 | 40.974 | 41.979 | 42.238 | 32.531 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 14910 | 0 | 2980.871 | 0.949 | 1.582 | 4.776 | 32.875 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.912 | 14.743 | 1000 | 0 | 71.878 | 40.981 | 41.998 | 42.952 | 42.973 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.32 | 11.039 | 1000 | 0 | 88.337 | 40.986 | 42.164 | 42.932 | 42.977 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.853 | 12.149 | 1000 | 0 | 92.141 | 40.973 | 42.132 | 43.006 | 42.977 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.001 | 9916 | 0 | 1982.267 | 1.317 | 2.278 | 41.525 | 42.988 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.158 | 12.228 | 1000 | 0 | 82.25 | 41.388 | 42.539 | 43.655 | 50.543 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.912 | 12.02 | 1000 | 0 | 91.639 | 41.866 | 42.935 | 44.381 | 50.543 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.121 | 12.581 | 1000 | 0 | 89.919 | 41.887 | 42.87 | 43.838 | 50.543 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.017 | 2.003 | 7479 | 0 | 1490.606 | 1.772 | 3.165 | 18.762 | 50.543 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.6 | 14.217 | 1000 | 0 | 73.529 | 41.972 | 43.371 | 44.754 | 59.359 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.099 | 13.758 | 1000 | 0 | 76.339 | 41.998 | 43.874 | 45.177 | 59.359 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.124 | 13.819 | 1000 | 0 | 82.478 | 42.161 | 43.945 | 45.903 | 59.359 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.006 | 4484 | 0 | 895.79 | 2.833 | 5.848 | 21.078 | 59.563 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.792 | 15.491 | 1000 | 0 | 67.603 | 43.766 | 46.247 | 50.4 | 66.605 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.769 | 14.311 | 1000 | 0 | 72.628 | 43.94 | 47.421 | 50.15 | 66.605 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.323 | 14.163 | 1000 | 0 | 69.816 | 43.938 | 46.952 | 50.696 | 66.605 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.007 | 3028 | 0 | 604.713 | 4.831 | 6.833 | 15.27 | 70.613 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.025 | 16.614 | 1000 | 0 | 62.403 | 45.933 | 50.667 | 55.915 | 80.699 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.013 | 28.78 | 363 | 0 | 12.511 | 241.817 | 243.012 | 19620.631 | 79.18 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.417 | 19.189 | 243 | 0 | 12.515 | 241.745 | 242.687 | 12807.462 | 79.188 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.624 | 14.386 | 183 | 0 | 12.514 | 241.79 | 242.686 | 10026.363 | 79.191 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.828 | 9.589 | 123 | 0 | 12.515 | 241.59 | 242.812 | 5233.237 | 79.191 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.827 | 9.586 | 103 | 0 | 10.482 | 241.725 | 242.418 | 5133.936 | 79.191 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 4.798 | 63 | 0 | 12.504 | 241.821 | 242.557 | 242.761 | 79.191 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.031 | 4.789 | 42 | 0 | 8.348 | 241.181 | 242.132 | 242.623 | 79.207 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.01 | 2.021 | 122 | 0 | 24.351 | 41.962 | 42.647 | 42.949 | 79.207 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.034 | 2.032 | 112 | 0 | 22.25 | 45.978 | 46.491 | 46.893 | 79.273 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.003 | 2.026 | 98 | 0 | 19.586 | 51.134 | 51.987 | 52.194 | 79.301 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.013 | 2.078 | 55 | 0 | 10.972 | 91.945 | 92.227 | 92.669 | 79.305 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.058 | 2.086 | 36 | 0 | 7.118 | 141.809 | 142.141 | 142.666 | 79.305 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.04 | 2.38 | 21 | 0 | 4.167 | 241.929 | 242.107 | 242.788 | 79.305 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.13 | 1000 | 0 | 62.073 | 40.984 | 41.949 | 42.228 | 30.926 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.095 | 1000 | 0 | 62.071 | 40.987 | 41.962 | 42.155 | 31.242 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.093 | 1000 | 0 | 62.077 | 40.985 | 41.971 | 42.143 | 31.563 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.1 | 16.092 | 1000 | 0 | 62.112 | 40.983 | 41.96 | 42.151 | 31.805 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.151 | 16.087 | 1000 | 0 | 61.916 | 40.983 | 41.974 | 42.042 | 31.906 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.098 | 1000 | 0 | 62.083 | 40.984 | 41.969 | 42.215 | 31.906 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.089 | 1000 | 0 | 62.086 | 40.987 | 41.957 | 42.343 | 31.906 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.105 | 16.084 | 1000 | 0 | 62.091 | 40.985 | 41.973 | 42.111 | 32.961 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.147 | 15.771 | 1000 | 0 | 66.019 | 40.977 | 41.966 | 42.147 | 32.98 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.315 | 14.967 | 1000 | 0 | 65.294 | 40.974 | 41.967 | 42.159 | 32.98 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.002 | 15649 | 0 | 3128.908 | 0.912 | 1.497 | 3.972 | 33.207 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.437 | 15.452 | 1000 | 0 | 64.779 | 40.98 | 41.99 | 42.83 | 40.121 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 9.4 | 10.446 | 1001 | 0 | 106.495 | 40.944 | 42.063 | 43.471 | 40.121 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.291 | 10.127 | 1000 | 0 | 88.566 | 40.976 | 42.048 | 43.03 | 40.121 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.002 | 10305 | 0 | 2059.269 | 1.272 | 2.202 | 41.846 | 40.121 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.045 | 12.728 | 1000 | 0 | 90.537 | 41.431 | 42.413 | 43.267 | 49.777 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.026 | 10.994 | 1000 | 0 | 83.151 | 41.871 | 42.885 | 44.205 | 49.348 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.248 | 12.373 | 1000 | 0 | 88.906 | 41.855 | 42.947 | 44.443 | 49.348 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 7245 | 0 | 1448.306 | 1.797 | 3.358 | 19.754 | 49.348 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.414 | 14.362 | 1000 | 0 | 69.378 | 41.967 | 43.049 | 45.75 | 57.668 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.314 | 14.666 | 1000 | 0 | 81.21 | 42.015 | 43.87 | 45.883 | 57.617 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.866 | 14.373 | 1000 | 0 | 72.118 | 42.101 | 43.502 | 45.038 | 57.621 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.005 | 4548 | 0 | 908.739 | 2.769 | 5.913 | 22.948 | 57.906 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.003 | 14.907 | 1000 | 0 | 66.651 | 43.067 | 45.57 | 54.89 | 74.629 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.803 | 14.197 | 1000 | 0 | 78.104 | 43.913 | 46.407 | 56.206 | 72.477 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.098 | 13.416 | 1000 | 0 | 70.934 | 43.96 | 46.448 | 48.709 | 72.477 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.009 | 3009 | 0 | 601.019 | 4.844 | 6.566 | 11.842 | 76.484 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.759 | 16.036 | 1000 | 0 | 63.458 | 45.942 | 49.033 | 62.491 | 82.453 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.015 | 28.784 | 363 | 0 | 12.511 | 241.807 | 243.276 | 19618.657 | 81.566 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.425 | 19.181 | 243 | 0 | 12.509 | 241.848 | 242.689 | 12807.677 | 81.574 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.622 | 14.386 | 183 | 0 | 12.516 | 241.649 | 242.982 | 10023.779 | 81.586 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.833 | 9.591 | 123 | 0 | 12.509 | 241.76 | 242.961 | 5235.648 | 81.609 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.827 | 9.591 | 103 | 0 | 10.481 | 241.657 | 242.444 | 5133.442 | 81.609 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 4.793 | 63 | 0 | 12.508 | 241.731 | 242.482 | 242.519 | 81.613 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 4.795 | 42 | 0 | 8.342 | 241.721 | 242.306 | 242.478 | 81.621 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.011 | 2.021 | 122 | 0 | 24.347 | 41.978 | 42.339 | 42.962 | 81.688 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.028 | 2.03 | 112 | 0 | 22.275 | 45.974 | 46.144 | 46.795 | 81.742 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.002 | 2.01 | 98 | 0 | 19.592 | 51.092 | 52.067 | 52.823 | 81.742 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.01 | 2.077 | 55 | 0 | 10.979 | 91.932 | 92.172 | 92.579 | 81.75 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.056 | 2.082 | 36 | 0 | 7.12 | 141.651 | 142.01 | 142.047 | 81.75 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.033 | 2.379 | 21 | 0 | 4.172 | 241.808 | 242.062 | 242.124 | 81.75 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21786 | 0 | 4356.544 | 1.08 | 1.552 | 1.867 | 69.004 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21146 | 0 | 4228.505 | 1.12 | 1.572 | 1.921 | 69.281 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21539 | 0 | 4307.149 | 1.095 | 1.549 | 1.899 | 69.777 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21340 | 0 | 4267.443 | 1.105 | 1.583 | 1.976 | 69.961 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21349 | 0 | 4269.169 | 1.101 | 1.629 | 1.973 | 71.535 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18472 | 0 | 3693.781 | 1.291 | 1.8 | 2.123 | 71.652 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20895 | 0 | 4178.287 | 1.13 | 1.61 | 2.023 | 72.551 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20972 | 0 | 4193.774 | 1.125 | 1.602 | 2.004 | 73.504 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15980 | 0 | 3195.173 | 1.504 | 1.972 | 2.303 | 82.746 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7827 | 0 | 1564.669 | 3.129 | 3.962 | 4.383 | 77.324 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15848 | 0 | 3169.012 | 1.513 | 2.014 | 2.364 | 81.918 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.025 | 2.001 | 15854 | 0 | 3154.932 | 1.204 | 1.841 | 3.155 | 73.547 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9846 | 0 | 1968.508 | 2.204 | 3.886 | 6.441 | 104.832 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 4302 | 0 | 859.623 | 5.754 | 6.84 | 7.498 | 82.0 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 10092 | 0 | 2017.719 | 2.137 | 3.833 | 5.759 | 76.973 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10151 | 0 | 2029.558 | 2.11 | 3.773 | 5.76 | 77.223 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.003 | 7204 | 0 | 1439.393 | 2.916 | 5.785 | 20.156 | 120.902 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.006 | 2499 | 0 | 498.976 | 9.963 | 11.619 | 12.447 | 84.152 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.004 | 7529 | 0 | 1505.064 | 2.79 | 5.249 | 20.336 | 84.25 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 7100 | 0 | 1419.163 | 2.911 | 5.806 | 21.391 | 84.355 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 4655 | 0 | 930.236 | 4.773 | 7.983 | 24.669 | 125.875 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.018 | 3.786 | 1305 | 0 | 260.068 | 19.162 | 21.993 | 23.417 | 93.945 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 4793 | 0 | 957.952 | 4.483 | 8.109 | 24.986 | 85.766 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.005 | 5055 | 0 | 1010.272 | 4.202 | 7.547 | 24.531 | 85.766 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 2879 | 0 | 575.165 | 8.577 | 10.474 | 11.448 | 125.355 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.359 | 6.867 | 1000 | 0 | 135.889 | 36.596 | 41.128 | 43.545 | 87.828 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3015 | 0 | 602.31 | 8.194 | 9.737 | 10.576 | 87.816 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.006 | 3169 | 0 | 632.801 | 7.745 | 9.547 | 10.733 | 87.816 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.245 | 51.253 | 360 | 0 | 7.025 | 2561.471 | 2579.656 | 2584.565 | 105.082 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.149 | 34.188 | 240 | 0 | 7.028 | 1707.608 | 1718.997 | 1722.299 | 106.832 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.623 | 25.618 | 180 | 0 | 7.025 | 1280.087 | 1295.085 | 1299.58 | 106.832 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.089 | 17.096 | 120 | 0 | 7.022 | 854.554 | 865.467 | 871.231 | 107.332 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.284 | 14.281 | 100 | 0 | 7.001 | 827.887 | 848.859 | 854.42 | 107.395 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.546 | 8.544 | 60 | 0 | 7.021 | 427.125 | 434.94 | 437.304 | 107.395 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.708 | 5.701 | 40 | 0 | 7.008 | 285.534 | 287.562 | 288.434 | 107.395 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.003 | 1496 | 0 | 299.154 | 3.357 | 3.513 | 3.726 | 107.395 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.007 | 2.006 | 447 | 0 | 89.272 | 11.213 | 11.499 | 11.622 | 107.395 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.002 | 340 | 0 | 67.969 | 14.7 | 14.969 | 15.231 | 107.395 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.019 | 99 | 0 | 19.785 | 50.481 | 50.679 | 50.79 | 107.395 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.031 | 2.013 | 50 | 0 | 9.938 | 100.547 | 100.672 | 101.103 | 107.395 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.019 | 2.006 | 25 | 0 | 4.981 | 200.7 | 200.813 | 201.003 | 107.395 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21400 | 0 | 4279.34 | 1.105 | 1.536 | 1.9 | 69.215 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21230 | 0 | 4245.234 | 1.111 | 1.596 | 1.97 | 69.469 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21210 | 0 | 4241.234 | 1.111 | 1.601 | 1.964 | 69.68 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21503 | 0 | 4300.006 | 1.094 | 1.596 | 1.987 | 69.82 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 20828 | 0 | 4164.168 | 1.134 | 1.638 | 2.038 | 71.531 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18018 | 0 | 3602.933 | 1.321 | 1.88 | 2.215 | 71.59 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20755 | 0 | 4150.262 | 1.137 | 1.653 | 2.048 | 71.727 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20939 | 0 | 4187.222 | 1.127 | 1.629 | 2.049 | 73.852 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15926 | 0 | 3184.517 | 1.507 | 2.02 | 2.328 | 82.438 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7613 | 0 | 1521.625 | 3.223 | 4.009 | 4.444 | 77.891 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 15752 | 0 | 3149.563 | 1.521 | 2.042 | 2.378 | 82.391 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.021 | 2.001 | 15327 | 0 | 3052.872 | 1.158 | 1.88 | 40.653 | 73.129 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.001 | 9958 | 0 | 1990.113 | 2.19 | 3.747 | 6.211 | 104.211 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 4128 | 0 | 824.677 | 6.006 | 7.157 | 7.722 | 82.289 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 9919 | 0 | 1982.7 | 2.185 | 3.743 | 6.196 | 78.328 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 10066 | 0 | 2011.844 | 2.126 | 3.756 | 6.133 | 78.203 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.011 | 7212 | 0 | 1441.163 | 2.984 | 5.269 | 21.903 | 117.398 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.122 | 2381 | 0 | 475.227 | 10.431 | 12.179 | 13.176 | 85.25 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.003 | 7397 | 0 | 1477.972 | 2.828 | 5.381 | 22.458 | 79.926 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7204 | 0 | 1440.019 | 2.89 | 5.819 | 22.47 | 79.984 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 4520 | 0 | 903.213 | 4.815 | 8.309 | 26.451 | 122.668 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.015 | 3.682 | 1300 | 0 | 259.21 | 19.11 | 22.168 | 24.221 | 89.402 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 4646 | 0 | 928.653 | 4.605 | 8.404 | 26.458 | 84.398 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4783 | 0 | 955.916 | 4.41 | 8.707 | 26.948 | 84.398 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.007 | 2697 | 0 | 538.647 | 9.167 | 11.337 | 12.839 | 100.68 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.503 | 7.226 | 1000 | 0 | 133.288 | 37.043 | 42.228 | 55.639 | 89.953 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.007 | 2831 | 0 | 565.349 | 8.732 | 10.359 | 12.106 | 86.711 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.007 | 3179 | 0 | 634.7 | 7.86 | 9.18 | 9.854 | 87.086 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.271 | 51.322 | 360 | 0 | 7.021 | 2563.397 | 2574.155 | 2578.331 | 102.875 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.179 | 34.208 | 240 | 0 | 7.022 | 1707.899 | 1721.1 | 1726.286 | 110.625 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.631 | 25.651 | 180 | 0 | 7.023 | 1281.201 | 1289.075 | 1293.182 | 110.633 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.088 | 17.086 | 120 | 0 | 7.023 | 853.657 | 860.714 | 862.039 | 110.633 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.261 | 14.248 | 100 | 0 | 7.012 | 825.808 | 852.555 | 856.228 | 110.695 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.539 | 8.542 | 60 | 0 | 7.026 | 426.864 | 432.137 | 433.936 | 110.695 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.706 | 5.697 | 40 | 0 | 7.01 | 285.123 | 287.951 | 290.199 | 110.695 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.003 | 1484 | 0 | 296.758 | 3.385 | 3.54 | 3.737 | 110.758 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.004 | 443 | 0 | 88.539 | 11.31 | 11.532 | 11.92 | 110.758 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.008 | 2.011 | 339 | 0 | 67.696 | 14.768 | 14.974 | 15.16 | 110.758 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.023 | 99 | 0 | 19.8 | 50.453 | 50.638 | 50.789 | 110.758 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.032 | 2.014 | 50 | 0 | 9.936 | 100.566 | 100.724 | 100.858 | 110.758 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.018 | 2.007 | 25 | 0 | 4.982 | 200.572 | 201.05 | 201.631 | 110.758 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20860 | 0 | 4171.163 | 1.133 | 1.605 | 1.966 | 68.879 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20623 | 0 | 4123.675 | 1.143 | 1.649 | 2.032 | 69.004 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20864 | 0 | 4172.235 | 1.128 | 1.637 | 2.041 | 69.254 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 21027 | 0 | 4204.757 | 1.12 | 1.633 | 2.039 | 69.523 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20302 | 0 | 4059.57 | 1.162 | 1.68 | 2.066 | 71.051 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17375 | 0 | 3474.28 | 1.372 | 1.908 | 2.338 | 71.508 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 20473 | 0 | 4093.344 | 1.151 | 1.659 | 2.073 | 72.508 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20599 | 0 | 4119.145 | 1.141 | 1.688 | 2.112 | 72.602 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15577 | 0 | 3114.497 | 1.54 | 2.063 | 2.452 | 80.445 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7571 | 0 | 1513.501 | 3.241 | 4.037 | 4.464 | 76.406 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15411 | 0 | 3081.279 | 1.55 | 2.106 | 2.491 | 80.43 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.038 | 2.001 | 15322 | 0 | 3041.303 | 1.217 | 1.939 | 32.724 | 72.727 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.003 | 9988 | 0 | 1997.26 | 2.214 | 3.587 | 5.342 | 106.352 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.005 | 4073 | 0 | 813.879 | 6.07 | 7.3 | 7.881 | 82.254 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.02 | 10126 | 0 | 2024.385 | 2.161 | 3.555 | 5.909 | 78.813 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 9968 | 0 | 1992.652 | 2.14 | 3.847 | 6.568 | 78.688 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 6966 | 0 | 1392.146 | 3.058 | 5.408 | 23.889 | 119.719 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.1 | 2372 | 0 | 473.436 | 10.483 | 12.213 | 13.105 | 86.797 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7319 | 0 | 1462.924 | 2.889 | 5.04 | 23.284 | 80.41 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.016 | 2.002 | 7339 | 0 | 1463.253 | 2.871 | 4.984 | 23.131 | 80.48 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4609 | 0 | 921.107 | 4.726 | 8.212 | 26.672 | 141.77 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.017 | 3.861 | 1292 | 0 | 257.502 | 19.223 | 22.185 | 27.989 | 98.922 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.006 | 4890 | 0 | 977.359 | 4.404 | 7.346 | 26.275 | 97.137 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 4836 | 0 | 966.525 | 4.316 | 8.143 | 26.494 | 97.137 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 2888 | 0 | 576.879 | 8.613 | 10.163 | 10.8 | 111.461 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.24 | 7.148 | 1000 | 0 | 138.119 | 35.64 | 40.734 | 57.388 | 108.453 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 2960 | 0 | 591.246 | 7.753 | 12.625 | 22.911 | 105.457 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.008 | 3488 | 0 | 697.01 | 6.975 | 8.945 | 9.555 | 105.52 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.203 | 51.229 | 360 | 0 | 7.031 | 2559.529 | 2580.117 | 2586.22 | 128.352 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.19 | 34.198 | 240 | 0 | 7.02 | 1709.437 | 1721.189 | 1725.833 | 129.949 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.66 | 25.667 | 180 | 0 | 7.015 | 1282.923 | 1292.6 | 1296.532 | 129.949 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.102 | 17.108 | 120 | 0 | 7.017 | 855.086 | 862.32 | 864.879 | 130.074 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.294 | 14.293 | 100 | 0 | 6.996 | 834.799 | 855.153 | 859.528 | 130.074 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.571 | 8.573 | 60 | 0 | 7.0 | 428.278 | 435.515 | 436.537 | 130.074 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.721 | 5.713 | 40 | 0 | 6.992 | 285.958 | 288.067 | 290.628 | 130.137 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.002 | 1441 | 0 | 288.082 | 3.474 | 3.654 | 3.864 | 130.137 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.008 | 435 | 0 | 86.934 | 11.507 | 11.787 | 11.969 | 130.137 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.008 | 2.007 | 334 | 0 | 66.699 | 14.965 | 15.279 | 15.445 | 130.137 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.016 | 99 | 0 | 19.786 | 50.487 | 50.697 | 50.866 | 130.137 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.031 | 2.008 | 50 | 0 | 9.939 | 100.542 | 100.707 | 100.783 | 130.137 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.018 | 2.008 | 25 | 0 | 4.982 | 200.613 | 200.81 | 200.86 | 130.137 | 20 |

## Caveats

- This harness uses a built-in Ruby HTTP client, so it is a practical local simulation rather than a replacement for wrk/wrk2.
- Latency is closed-loop request latency. Use a constant-rate load tool before making production tail-latency claims.
- RSS sampling depends on `ps`; sandboxed environments may mark memory metrics unavailable.
- GC deltas are reported only when before/after probes hit the same worker. Puma cluster rows keep raw sampled metrics but leave aggregate GC deltas blank until per-worker aggregation exists.
- Compare absolute values first. Percent deltas are only meaningful with the raw latency, throughput, CPU, RSS, and GC numbers beside them.
