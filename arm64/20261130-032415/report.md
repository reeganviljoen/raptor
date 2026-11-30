# Puma vs Raptor Simulation

Run ID: `20261130-032415`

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
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.123 | 16.101 | 1000 | 0 | 62.024 | 40.979 | 41.979 | 42.57 | 29.152 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.118 | 16.102 | 1000 | 0 | 62.042 | 40.978 | 41.968 | 42.449 | 29.164 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.101 | 1000 | 0 | 62.079 | 40.978 | 41.973 | 42.187 | 29.496 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.122 | 16.096 | 1000 | 0 | 62.028 | 40.98 | 41.974 | 42.331 | 29.734 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.1 | 16.113 | 1000 | 0 | 62.111 | 40.976 | 41.971 | 42.253 | 29.734 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.101 | 1000 | 0 | 62.052 | 40.976 | 41.976 | 42.269 | 29.734 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.088 | 1000 | 0 | 62.07 | 40.981 | 41.983 | 42.408 | 29.734 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.1 | 1000 | 0 | 62.078 | 40.977 | 41.977 | 42.242 | 30.293 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.273 | 15.072 | 1000 | 0 | 65.476 | 40.965 | 41.958 | 42.183 | 30.328 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.038 | 15.55 | 1000 | 0 | 66.5 | 40.963 | 41.958 | 42.405 | 30.43 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 12228 | 0 | 2444.727 | 1.077 | 2.157 | 11.362 | 30.582 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.932 | 14.715 | 1000 | 0 | 66.972 | 40.971 | 41.983 | 42.595 | 38.867 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.115 | 11.993 | 1000 | 0 | 76.251 | 41.022 | 42.257 | 43.199 | 38.867 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.96 | 13.279 | 1000 | 0 | 83.61 | 41.668 | 42.737 | 43.286 | 38.867 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.003 | 9305 | 0 | 1859.722 | 1.349 | 2.792 | 43.652 | 38.867 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.335 | 13.595 | 1000 | 0 | 69.761 | 41.938 | 42.928 | 43.516 | 55.871 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.18 | 13.566 | 1000 | 0 | 75.872 | 41.942 | 43.048 | 44.93 | 48.199 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.62 | 13.311 | 1000 | 0 | 73.421 | 41.938 | 42.983 | 43.777 | 48.199 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.004 | 7054 | 0 | 1409.827 | 1.812 | 3.878 | 13.998 | 48.199 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.651 | 14.759 | 1000 | 0 | 68.253 | 41.984 | 43.411 | 45.127 | 60.609 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.114 | 15.285 | 1000 | 0 | 70.853 | 42.781 | 44.938 | 47.206 | 60.609 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.583 | 15.29 | 1000 | 0 | 68.572 | 42.909 | 44.173 | 49.941 | 60.609 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.005 | 5037 | 0 | 1006.442 | 2.601 | 5.31 | 18.498 | 60.609 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.792 | 16.39 | 1000 | 0 | 63.322 | 43.033 | 45.248 | 46.931 | 68.051 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.908 | 16.314 | 1000 | 0 | 62.863 | 43.981 | 48.187 | 51.26 | 68.051 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.091 | 16.354 | 1000 | 0 | 62.148 | 44.087 | 47.006 | 50.038 | 63.117 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.006 | 3149 | 0 | 628.988 | 4.454 | 8.287 | 19.684 | 68.363 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.715 | 17.687 | 1000 | 0 | 59.826 | 45.343 | 49.225 | 51.832 | 82.301 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.013 | 28.75 | 363 | 0 | 12.512 | 241.869 | 243.001 | 19614.35 | 82.664 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.428 | 19.171 | 243 | 0 | 12.508 | 241.893 | 242.976 | 12810.345 | 82.707 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.622 | 14.381 | 183 | 0 | 12.516 | 241.745 | 242.994 | 10019.555 | 82.719 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.829 | 9.59 | 123 | 0 | 12.514 | 241.745 | 242.725 | 5228.521 | 82.73 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.828 | 9.588 | 103 | 0 | 10.481 | 241.684 | 242.591 | 5132.944 | 82.734 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 4.79 | 63 | 0 | 12.502 | 241.85 | 242.422 | 242.667 | 82.738 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 4.79 | 42 | 0 | 8.337 | 241.751 | 242.698 | 242.799 | 82.801 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.018 | 122 | 0 | 24.367 | 41.969 | 42.111 | 43.0 | 82.801 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.01 | 2.027 | 109 | 0 | 21.757 | 46.962 | 47.917 | 47.984 | 82.848 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 2.021 | 99 | 0 | 19.651 | 50.983 | 51.976 | 52.01 | 82.863 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.019 | 2.075 | 55 | 0 | 10.959 | 91.96 | 92.084 | 92.254 | 82.863 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.071 | 2.088 | 36 | 0 | 7.1 | 141.955 | 142.108 | 142.128 | 82.863 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 2.376 | 21 | 0 | 4.168 | 241.936 | 242.386 | 242.94 | 82.867 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.121 | 16.106 | 1000 | 0 | 62.029 | 40.978 | 41.976 | 42.577 | 27.391 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.111 | 1000 | 0 | 62.05 | 40.977 | 41.966 | 42.247 | 27.645 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.105 | 1000 | 0 | 62.048 | 40.979 | 41.975 | 42.211 | 27.645 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.117 | 16.109 | 1000 | 0 | 62.047 | 40.977 | 41.966 | 42.287 | 27.77 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.098 | 16.092 | 1000 | 0 | 62.119 | 40.976 | 41.955 | 42.158 | 27.777 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.106 | 16.091 | 1000 | 0 | 62.088 | 40.977 | 41.96 | 42.256 | 27.777 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.106 | 16.104 | 1000 | 0 | 62.09 | 40.973 | 41.964 | 42.151 | 27.781 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.104 | 16.105 | 1000 | 0 | 62.098 | 40.975 | 41.965 | 42.124 | 28.563 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.171 | 14.993 | 1000 | 0 | 65.916 | 40.968 | 41.97 | 42.318 | 28.563 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.116 | 14.993 | 1000 | 0 | 66.156 | 40.966 | 41.969 | 42.338 | 28.66 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 12259 | 0 | 2450.953 | 1.07 | 2.15 | 7.343 | 29.035 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.967 | 14.49 | 1000 | 0 | 66.813 | 40.974 | 41.996 | 42.97 | 35.379 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.101 | 13.054 | 1000 | 0 | 82.641 | 41.066 | 42.38 | 43.6 | 35.379 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.426 | 12.379 | 1000 | 0 | 80.478 | 41.514 | 42.616 | 43.271 | 35.379 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 8987 | 0 | 1796.623 | 1.387 | 2.926 | 42.759 | 35.379 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.482 | 12.345 | 1000 | 0 | 69.051 | 41.937 | 42.653 | 43.591 | 44.836 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.859 | 12.963 | 1000 | 0 | 77.767 | 41.925 | 42.967 | 44.776 | 44.836 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.847 | 13.747 | 1000 | 0 | 77.839 | 41.941 | 43.119 | 44.273 | 44.836 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.003 | 7182 | 0 | 1435.647 | 1.778 | 3.741 | 14.489 | 44.836 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.654 | 15.08 | 1000 | 0 | 68.241 | 41.969 | 43.278 | 44.96 | 48.586 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.965 | 15.377 | 1000 | 0 | 66.824 | 42.863 | 44.331 | 46.21 | 48.586 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.1 | 15.224 | 1000 | 0 | 70.923 | 42.938 | 45.219 | 47.402 | 48.586 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.004 | 4854 | 0 | 969.894 | 2.703 | 5.426 | 18.64 | 48.922 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.851 | 16.19 | 1000 | 0 | 63.086 | 43.31 | 45.341 | 48.667 | 54.348 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.78 | 16.224 | 1000 | 0 | 63.37 | 43.965 | 47.072 | 49.158 | 54.031 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.393 | 16.127 | 1000 | 0 | 64.965 | 44.028 | 46.995 | 50.852 | 54.031 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.005 | 3125 | 0 | 624.163 | 4.416 | 8.463 | 37.81 | 60.043 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.342 | 17.588 | 1000 | 0 | 61.193 | 45.873 | 49.952 | 52.874 | 88.055 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.012 | 28.755 | 363 | 0 | 12.512 | 241.898 | 242.998 | 19608.334 | 88.332 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.427 | 19.159 | 243 | 0 | 12.508 | 241.92 | 242.983 | 12805.311 | 88.383 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.623 | 14.374 | 183 | 0 | 12.514 | 241.73 | 243.008 | 10020.429 | 88.398 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.829 | 9.588 | 123 | 0 | 12.515 | 241.633 | 242.802 | 5229.971 | 88.426 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.829 | 9.578 | 103 | 0 | 10.479 | 241.768 | 242.349 | 5132.508 | 88.426 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.04 | 4.789 | 63 | 0 | 12.501 | 241.943 | 242.555 | 242.962 | 88.43 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.032 | 4.795 | 42 | 0 | 8.347 | 241.138 | 242.258 | 242.819 | 88.43 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.017 | 122 | 0 | 24.367 | 41.967 | 42.2 | 42.948 | 88.469 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.001 | 2.025 | 109 | 0 | 21.797 | 46.966 | 47.36 | 47.97 | 88.566 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.004 | 2.02 | 98 | 0 | 19.585 | 50.999 | 52.038 | 52.948 | 88.566 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.015 | 2.063 | 55 | 0 | 10.968 | 91.955 | 92.046 | 92.477 | 88.566 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.068 | 2.089 | 36 | 0 | 7.104 | 141.939 | 142.141 | 142.68 | 88.566 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 2.375 | 21 | 0 | 4.168 | 241.952 | 242.048 | 242.13 | 88.566 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.116 | 1000 | 0 | 62.086 | 40.973 | 41.973 | 42.257 | 27.602 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.102 | 16.106 | 1000 | 0 | 62.105 | 40.974 | 41.939 | 42.283 | 27.668 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.118 | 16.097 | 1000 | 0 | 62.044 | 40.977 | 41.968 | 42.36 | 27.695 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.123 | 16.109 | 1000 | 0 | 62.023 | 40.977 | 41.97 | 42.177 | 27.793 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.103 | 1000 | 0 | 62.077 | 40.974 | 41.973 | 42.418 | 27.801 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.106 | 16.108 | 1000 | 0 | 62.089 | 40.974 | 41.966 | 42.312 | 27.801 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.094 | 1000 | 0 | 62.067 | 40.972 | 41.973 | 42.291 | 27.805 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.124 | 16.113 | 1000 | 0 | 62.02 | 40.977 | 41.98 | 42.246 | 28.488 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.274 | 15.493 | 1000 | 0 | 65.472 | 40.961 | 41.959 | 42.541 | 28.582 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.137 | 15.012 | 1000 | 0 | 66.063 | 40.965 | 41.979 | 42.901 | 28.582 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.002 | 11645 | 0 | 2328.373 | 1.131 | 2.297 | 7.772 | 28.953 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.55 | 14.588 | 1000 | 0 | 68.728 | 40.973 | 42.084 | 43.023 | 33.082 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.486 | 12.77 | 1000 | 0 | 74.15 | 41.636 | 42.72 | 43.409 | 33.082 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.875 | 12.597 | 1000 | 0 | 77.668 | 41.745 | 42.702 | 43.177 | 33.082 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 9148 | 0 | 1828.856 | 1.341 | 2.875 | 41.995 | 33.082 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.413 | 14.067 | 1000 | 0 | 69.384 | 41.941 | 42.911 | 43.677 | 42.188 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.393 | 14.279 | 1000 | 0 | 74.665 | 41.952 | 43.069 | 44.01 | 42.188 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.098 | 13.387 | 1000 | 0 | 70.932 | 41.952 | 42.967 | 44.052 | 42.188 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.003 | 7234 | 0 | 1445.831 | 1.748 | 3.756 | 15.258 | 42.734 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.724 | 15.384 | 1000 | 0 | 67.918 | 41.968 | 43.126 | 44.012 | 45.383 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.838 | 15.221 | 1000 | 0 | 67.396 | 42.804 | 44.775 | 46.491 | 42.676 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.158 | 15.297 | 1000 | 0 | 70.629 | 42.935 | 44.505 | 49.071 | 42.676 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.004 | 4792 | 0 | 957.666 | 2.743 | 5.671 | 20.366 | 45.844 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.93 | 16.421 | 1000 | 0 | 62.773 | 42.997 | 45.647 | 47.593 | 51.371 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.95 | 16.367 | 1000 | 0 | 62.695 | 43.976 | 47.274 | 51.037 | 51.324 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.053 | 16.023 | 1000 | 0 | 62.292 | 43.985 | 47.219 | 49.314 | 51.324 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.006 | 3258 | 0 | 650.726 | 4.224 | 8.02 | 11.458 | 57.336 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 17.213 | 17.661 | 1000 | 0 | 58.094 | 46.299 | 50.89 | 52.694 | 84.465 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 28.997 | 28.769 | 363 | 0 | 12.519 | 241.687 | 242.996 | 19599.59 | 84.734 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.417 | 19.176 | 243 | 0 | 12.515 | 241.718 | 242.85 | 12802.067 | 84.758 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.625 | 14.381 | 183 | 0 | 12.513 | 241.759 | 242.975 | 10021.848 | 84.766 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.832 | 9.583 | 123 | 0 | 12.51 | 241.741 | 242.971 | 5231.127 | 84.777 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.824 | 9.584 | 103 | 0 | 10.485 | 241.615 | 242.541 | 5127.598 | 84.785 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 4.795 | 63 | 0 | 12.503 | 241.758 | 242.494 | 243.05 | 84.801 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 4.794 | 42 | 0 | 8.341 | 241.73 | 242.237 | 242.287 | 84.805 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.013 | 2.019 | 122 | 0 | 24.335 | 41.965 | 42.945 | 43.023 | 84.816 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.004 | 2.004 | 109 | 0 | 21.784 | 46.96 | 47.066 | 47.947 | 84.828 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.017 | 2.022 | 98 | 0 | 19.534 | 51.9 | 52.012 | 52.393 | 84.828 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.016 | 2.073 | 55 | 0 | 10.965 | 91.947 | 92.086 | 92.529 | 84.832 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.069 | 2.088 | 36 | 0 | 7.102 | 141.955 | 142.018 | 142.662 | 84.832 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 2.38 | 21 | 0 | 4.169 | 241.946 | 242.053 | 242.073 | 84.836 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17098 | 0 | 3418.832 | 1.374 | 1.99 | 2.487 | 63.715 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 16285 | 0 | 3255.966 | 1.445 | 2.15 | 2.656 | 63.809 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17519 | 0 | 3503.175 | 1.343 | 1.965 | 2.446 | 63.617 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16773 | 0 | 3353.702 | 1.423 | 2.2 | 2.639 | 63.887 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17142 | 0 | 3427.606 | 1.374 | 2.029 | 2.464 | 65.992 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15230 | 0 | 3045.295 | 1.554 | 2.279 | 2.831 | 65.699 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17145 | 0 | 3428.29 | 1.369 | 2.062 | 2.544 | 65.977 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16162 | 0 | 3231.679 | 1.459 | 2.275 | 2.729 | 68.176 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12959 | 0 | 2590.853 | 1.805 | 2.841 | 3.458 | 77.355 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7002 | 0 | 1399.536 | 3.434 | 5.662 | 6.627 | 71.184 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12485 | 0 | 2496.065 | 1.864 | 3.094 | 3.655 | 76.625 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.035 | 2.002 | 12950 | 0 | 2571.811 | 1.746 | 2.774 | 3.482 | 66.883 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 9901 | 0 | 1979.158 | 2.261 | 3.774 | 5.35 | 102.363 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 3926 | 0 | 784.364 | 6.193 | 10.596 | 11.87 | 75.43 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 9545 | 0 | 1907.935 | 2.28 | 4.235 | 6.01 | 74.66 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 9213 | 0 | 1841.672 | 2.363 | 4.412 | 6.689 | 74.672 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7621 | 0 | 1523.362 | 2.922 | 4.975 | 9.072 | 126.301 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.091 | 2331 | 0 | 465.386 | 10.502 | 17.792 | 19.905 | 85.402 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7221 | 0 | 1443.444 | 2.931 | 5.7 | 9.934 | 77.582 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7147 | 0 | 1428.651 | 2.997 | 5.794 | 9.235 | 77.582 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.005 | 4858 | 0 | 970.826 | 4.838 | 8.013 | 17.047 | 128.914 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.019 | 4.099 | 1231 | 0 | 245.274 | 19.916 | 33.521 | 37.3 | 87.832 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.005 | 4515 | 0 | 902.202 | 4.838 | 9.289 | 18.564 | 85.5 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.006 | 4563 | 0 | 911.741 | 4.762 | 9.101 | 18.286 | 85.504 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.011 | 2360 | 0 | 471.33 | 10.375 | 17.117 | 20.368 | 106.773 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 8.069 | 7.832 | 1000 | 0 | 123.924 | 39.837 | 65.08 | 73.624 | 89.793 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.01 | 2871 | 0 | 573.421 | 8.132 | 14.762 | 16.358 | 87.09 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.006 | 2952 | 0 | 589.426 | 7.945 | 14.45 | 16.355 | 87.469 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.934 | 50.871 | 360 | 0 | 7.068 | 2546.751 | 2567.062 | 2593.703 | 104.441 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.94 | 33.947 | 240 | 0 | 7.071 | 1696.661 | 1716.148 | 1720.26 | 113.191 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.456 | 25.434 | 180 | 0 | 7.071 | 1272.343 | 1292.533 | 1301.249 | 113.199 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.961 | 16.971 | 120 | 0 | 7.075 | 847.743 | 863.816 | 872.122 | 113.266 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.204 | 14.19 | 100 | 0 | 7.04 | 789.426 | 849.661 | 856.579 | 113.266 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.487 | 8.476 | 60 | 0 | 7.069 | 424.162 | 433.373 | 436.598 | 113.27 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.655 | 5.655 | 40 | 0 | 7.074 | 282.682 | 283.748 | 288.878 | 113.27 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.001 | 3488 | 0 | 697.576 | 1.39 | 1.537 | 1.814 | 125.082 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.002 | 935 | 0 | 186.886 | 5.302 | 5.462 | 5.672 | 127.648 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.006 | 480 | 0 | 95.988 | 10.354 | 10.685 | 10.821 | 127.648 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.01 | 2.024 | 99 | 0 | 19.759 | 50.548 | 50.694 | 50.923 | 127.648 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.03 | 2.014 | 50 | 0 | 9.94 | 100.532 | 100.696 | 100.753 | 127.652 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.017 | 2.008 | 25 | 0 | 4.983 | 200.6 | 200.732 | 200.742 | 127.652 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17027 | 0 | 3404.683 | 1.385 | 1.995 | 2.448 | 64.074 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17150 | 0 | 3429.122 | 1.381 | 1.992 | 2.487 | 63.902 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16809 | 0 | 3361.192 | 1.399 | 2.072 | 2.539 | 64.203 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 17030 | 0 | 3405.25 | 1.406 | 2.146 | 2.617 | 64.512 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17602 | 0 | 3519.575 | 1.337 | 1.966 | 2.478 | 65.973 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15460 | 0 | 3091.198 | 1.53 | 2.257 | 2.842 | 66.34 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17450 | 0 | 3489.249 | 1.351 | 1.988 | 2.477 | 66.465 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16073 | 0 | 3213.814 | 1.472 | 2.292 | 2.78 | 68.047 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 11737 | 0 | 2346.681 | 1.988 | 3.192 | 3.831 | 77.379 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6584 | 0 | 1316.133 | 3.611 | 6.066 | 6.998 | 72.23 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 12271 | 0 | 2453.498 | 1.888 | 3.191 | 3.764 | 77.059 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.031 | 2.002 | 12536 | 0 | 2491.569 | 1.848 | 3.014 | 3.593 | 68.441 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9246 | 0 | 1848.411 | 2.393 | 4.065 | 6.749 | 106.191 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3860 | 0 | 771.02 | 6.325 | 10.618 | 11.99 | 77.672 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 9169 | 0 | 1833.198 | 2.325 | 4.389 | 7.362 | 72.926 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.004 | 9098 | 0 | 1818.955 | 2.366 | 4.427 | 7.225 | 72.613 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7445 | 0 | 1488.252 | 3.0 | 5.039 | 15.62 | 128.984 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.12 | 2331 | 0 | 465.244 | 10.569 | 17.552 | 19.798 | 82.012 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 7175 | 0 | 1434.36 | 2.943 | 5.742 | 15.533 | 76.395 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7040 | 0 | 1407.088 | 2.983 | 5.884 | 16.13 | 76.395 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.005 | 4785 | 0 | 956.363 | 4.896 | 8.178 | 18.519 | 127.004 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.02 | 3.965 | 1221 | 0 | 243.234 | 20.291 | 22.398 | 37.172 | 83.773 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4965 | 0 | 992.223 | 4.355 | 8.296 | 19.312 | 81.543 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.006 | 4745 | 0 | 948.065 | 4.586 | 8.815 | 19.045 | 81.547 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.009 | 2539 | 0 | 507.147 | 9.794 | 15.189 | 17.091 | 100.465 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.943 | 7.779 | 1000 | 0 | 125.901 | 39.387 | 62.902 | 71.975 | 85.844 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.006 | 2958 | 0 | 590.515 | 7.88 | 14.381 | 16.076 | 87.168 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 3069 | 0 | 613.04 | 7.684 | 13.686 | 15.344 | 87.168 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.94 | 50.996 | 360 | 0 | 7.067 | 2547.394 | 2567.68 | 2574.632 | 107.563 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.961 | 33.989 | 240 | 0 | 7.067 | 1698.552 | 1719.939 | 1727.262 | 108.699 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.475 | 25.51 | 180 | 0 | 7.066 | 1273.168 | 1291.051 | 1308.256 | 114.707 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.981 | 16.982 | 120 | 0 | 7.067 | 849.111 | 862.265 | 865.329 | 110.895 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.163 | 14.162 | 100 | 0 | 7.061 | 763.037 | 835.229 | 840.341 | 112.336 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.49 | 8.499 | 60 | 0 | 7.067 | 424.477 | 427.565 | 433.016 | 115.277 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.656 | 5.655 | 40 | 0 | 7.072 | 282.663 | 284.184 | 289.69 | 115.277 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 3429 | 0 | 685.723 | 1.407 | 1.561 | 1.889 | 117.344 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.004 | 930 | 0 | 185.846 | 5.327 | 5.536 | 5.828 | 117.531 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.006 | 481 | 0 | 96.143 | 10.356 | 10.488 | 10.662 | 117.531 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.011 | 2.026 | 99 | 0 | 19.755 | 50.557 | 50.745 | 50.855 | 117.535 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.032 | 2.016 | 50 | 0 | 9.936 | 100.577 | 100.75 | 100.763 | 117.535 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.016 | 2.008 | 25 | 0 | 4.984 | 200.568 | 200.622 | 200.718 | 117.535 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 17039 | 0 | 3406.771 | 1.382 | 2.013 | 2.49 | 63.824 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16682 | 0 | 3335.698 | 1.411 | 2.053 | 2.583 | 63.969 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17156 | 0 | 3430.429 | 1.371 | 2.005 | 2.522 | 64.25 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16425 | 0 | 3284.039 | 1.444 | 2.249 | 2.704 | 64.465 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16707 | 0 | 3340.508 | 1.409 | 2.1 | 2.589 | 65.801 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14369 | 0 | 2873.018 | 1.644 | 2.468 | 3.059 | 66.438 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16375 | 0 | 3274.069 | 1.434 | 2.177 | 2.65 | 67.063 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 15854 | 0 | 3169.456 | 1.485 | 2.321 | 2.772 | 67.723 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12632 | 0 | 2525.596 | 1.85 | 2.962 | 3.535 | 76.199 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6655 | 0 | 1330.108 | 3.612 | 5.989 | 7.064 | 71.488 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 11708 | 0 | 2340.811 | 1.956 | 3.374 | 3.972 | 76.02 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12347 | 0 | 2468.47 | 1.875 | 3.082 | 3.66 | 68.109 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 9391 | 0 | 1877.085 | 2.36 | 4.03 | 6.041 | 95.863 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 3808 | 0 | 760.809 | 6.269 | 10.909 | 12.225 | 76.063 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9033 | 0 | 1805.838 | 2.365 | 4.464 | 6.915 | 69.715 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9313 | 0 | 1861.916 | 2.289 | 4.304 | 6.753 | 69.59 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7469 | 0 | 1492.77 | 2.999 | 4.978 | 11.361 | 128.375 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.137 | 2283 | 0 | 455.723 | 10.623 | 18.278 | 20.511 | 78.938 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7005 | 0 | 1400.303 | 2.972 | 5.85 | 17.218 | 73.336 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.005 | 6923 | 0 | 1383.982 | 3.031 | 5.884 | 17.303 | 73.336 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 4744 | 0 | 947.722 | 4.953 | 8.039 | 19.71 | 128.781 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.017 | 4.142 | 1211 | 0 | 241.387 | 20.334 | 33.232 | 37.594 | 79.949 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.005 | 4756 | 0 | 950.467 | 4.562 | 8.651 | 20.297 | 80.688 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4727 | 0 | 944.627 | 4.629 | 8.736 | 20.236 | 80.688 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.008 | 2597 | 0 | 518.654 | 9.55 | 15.253 | 16.898 | 107.184 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.701 | 7.737 | 1000 | 0 | 129.848 | 38.219 | 62.534 | 70.205 | 86.672 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.009 | 3066 | 0 | 612.26 | 7.635 | 13.763 | 15.146 | 88.684 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.006 | 3160 | 0 | 630.971 | 7.524 | 13.393 | 14.603 | 88.684 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.87 | 50.845 | 360 | 0 | 7.077 | 2543.398 | 2574.623 | 2588.939 | 104.547 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.909 | 33.872 | 240 | 0 | 7.078 | 1695.639 | 1713.74 | 1727.562 | 105.371 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.435 | 25.405 | 180 | 0 | 7.077 | 1271.262 | 1289.094 | 1298.43 | 105.438 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.952 | 16.926 | 120 | 0 | 7.079 | 847.05 | 870.039 | 879.876 | 105.504 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.168 | 14.123 | 100 | 0 | 7.058 | 806.775 | 847.287 | 848.229 | 113.004 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.473 | 8.474 | 60 | 0 | 7.081 | 423.618 | 429.585 | 432.691 | 113.008 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.65 | 5.642 | 40 | 0 | 7.08 | 282.244 | 290.493 | 293.498 | 113.07 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 3541 | 0 | 708.054 | 1.368 | 1.519 | 1.842 | 118.945 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.0 | 938 | 0 | 187.512 | 5.29 | 5.429 | 5.713 | 118.945 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.008 | 2.002 | 482 | 0 | 96.253 | 10.331 | 10.553 | 10.722 | 118.953 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.014 | 2.024 | 99 | 0 | 19.746 | 50.556 | 50.953 | 51.114 | 118.957 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.035 | 2.016 | 50 | 0 | 9.931 | 100.583 | 100.9 | 101.239 | 118.957 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.017 | 2.008 | 25 | 0 | 4.983 | 200.602 | 200.663 | 200.708 | 118.957 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.124 | 1000 | 0 | 62.05 | 40.978 | 41.968 | 42.495 | 29.238 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.112 | 1000 | 0 | 62.049 | 40.977 | 41.972 | 42.174 | 29.43 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.106 | 16.092 | 1000 | 0 | 62.089 | 40.976 | 41.972 | 42.252 | 29.707 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.097 | 1000 | 0 | 62.074 | 40.973 | 41.97 | 42.318 | 29.832 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.101 | 16.096 | 1000 | 0 | 62.108 | 40.974 | 41.963 | 42.124 | 29.883 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.103 | 16.098 | 1000 | 0 | 62.1 | 40.976 | 41.972 | 42.206 | 29.914 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.092 | 1000 | 0 | 62.086 | 40.975 | 41.962 | 42.171 | 29.926 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.12 | 16.11 | 1000 | 0 | 62.036 | 40.976 | 41.976 | 42.381 | 30.313 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.684 | 15.268 | 1000 | 0 | 63.761 | 40.964 | 41.964 | 42.927 | 30.313 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.093 | 15.63 | 1000 | 0 | 66.257 | 40.963 | 41.968 | 42.342 | 30.375 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 12472 | 0 | 2493.513 | 1.08 | 2.048 | 6.994 | 30.914 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.827 | 14.865 | 1000 | 0 | 67.445 | 40.969 | 41.967 | 42.903 | 37.09 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.322 | 11.799 | 1000 | 0 | 81.153 | 40.987 | 42.128 | 43.138 | 37.09 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.173 | 11.543 | 1000 | 0 | 82.152 | 40.978 | 42.187 | 43.962 | 37.098 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.002 | 9276 | 0 | 1854.104 | 1.309 | 2.73 | 41.832 | 37.254 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.363 | 13.225 | 1000 | 0 | 74.835 | 41.913 | 42.902 | 43.659 | 44.176 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.628 | 13.218 | 1000 | 0 | 73.377 | 41.948 | 42.973 | 44.087 | 44.184 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.856 | 13.083 | 1000 | 0 | 77.786 | 41.944 | 43.091 | 44.596 | 44.184 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 7244 | 0 | 1448.117 | 1.731 | 3.717 | 20.73 | 44.23 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.061 | 14.981 | 1000 | 0 | 66.398 | 41.97 | 43.129 | 44.929 | 48.797 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.414 | 15.181 | 1000 | 0 | 69.375 | 41.977 | 44.007 | 45.926 | 48.797 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.392 | 15.263 | 1000 | 0 | 69.482 | 42.631 | 44.286 | 55.12 | 48.805 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.004 | 4573 | 0 | 913.76 | 2.833 | 5.798 | 23.004 | 51.926 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.607 | 16.122 | 1000 | 0 | 64.072 | 43.018 | 45.797 | 48.688 | 56.469 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.6 | 15.941 | 1000 | 0 | 64.101 | 43.955 | 47.295 | 49.713 | 56.469 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.254 | 15.934 | 1000 | 0 | 65.556 | 43.97 | 47.633 | 51.28 | 54.332 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.008 | 2.007 | 3261 | 0 | 651.201 | 4.338 | 7.911 | 12.39 | 60.344 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 17.029 | 17.199 | 1000 | 0 | 58.725 | 45.475 | 50.769 | 54.832 | 84.996 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.008 | 28.781 | 363 | 0 | 12.514 | 241.781 | 243.038 | 19606.241 | 85.344 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.419 | 19.174 | 243 | 0 | 12.513 | 241.877 | 242.912 | 12799.899 | 85.379 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.624 | 14.378 | 183 | 0 | 12.514 | 241.833 | 242.43 | 10024.951 | 85.402 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.831 | 9.59 | 123 | 0 | 12.512 | 241.737 | 242.586 | 5234.015 | 85.406 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.827 | 9.582 | 103 | 0 | 10.481 | 241.619 | 242.504 | 5132.215 | 85.41 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.032 | 4.795 | 63 | 0 | 12.52 | 241.361 | 242.216 | 242.457 | 85.414 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.034 | 4.787 | 42 | 0 | 8.344 | 241.469 | 242.302 | 242.997 | 85.414 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.019 | 122 | 0 | 24.367 | 41.962 | 42.07 | 42.933 | 85.438 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.017 | 2.032 | 114 | 0 | 22.723 | 44.961 | 45.737 | 45.945 | 85.438 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.008 | 2.04 | 97 | 0 | 19.369 | 51.962 | 52.124 | 52.96 | 85.461 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.002 | 2.064 | 55 | 0 | 10.996 | 91.915 | 92.402 | 93.01 | 85.473 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.044 | 2.078 | 36 | 0 | 7.138 | 140.965 | 141.966 | 141.986 | 85.477 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.029 | 2.379 | 21 | 0 | 4.176 | 240.983 | 242.01 | 242.01 | 85.477 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.124 | 16.136 | 1000 | 0 | 62.019 | 40.977 | 41.981 | 42.441 | 29.199 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.123 | 16.121 | 1000 | 0 | 62.022 | 40.977 | 41.969 | 42.411 | 29.551 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.1 | 1000 | 0 | 62.062 | 40.975 | 41.975 | 42.265 | 29.613 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.106 | 1000 | 0 | 62.085 | 40.973 | 41.943 | 42.271 | 29.668 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.095 | 1000 | 0 | 62.061 | 40.974 | 41.974 | 42.309 | 29.738 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.105 | 16.098 | 1000 | 0 | 62.093 | 40.975 | 41.948 | 42.289 | 29.742 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.103 | 1000 | 0 | 62.082 | 40.974 | 41.947 | 42.283 | 29.891 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.103 | 1000 | 0 | 62.064 | 40.974 | 41.978 | 42.361 | 30.246 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.432 | 15.513 | 1000 | 0 | 64.801 | 40.963 | 41.955 | 42.289 | 30.297 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.448 | 15.01 | 1000 | 0 | 64.735 | 40.96 | 41.949 | 42.374 | 30.328 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 11363 | 0 | 2271.665 | 1.157 | 2.355 | 7.782 | 30.816 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.503 | 14.301 | 1000 | 0 | 68.953 | 40.973 | 41.992 | 42.937 | 37.148 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.986 | 12.243 | 1000 | 0 | 77.007 | 41.0 | 42.429 | 43.532 | 37.164 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.862 | 12.162 | 1000 | 0 | 92.063 | 40.985 | 42.466 | 45.015 | 37.172 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 9168 | 0 | 1832.693 | 1.316 | 2.734 | 42.129 | 37.344 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.065 | 13.321 | 1000 | 0 | 76.542 | 41.91 | 42.919 | 43.823 | 42.586 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.647 | 14.451 | 1000 | 0 | 73.275 | 41.939 | 42.949 | 43.859 | 42.586 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.633 | 13.703 | 1000 | 0 | 79.158 | 41.933 | 42.974 | 44.327 | 42.586 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.01 | 2.003 | 6866 | 0 | 1370.397 | 1.835 | 3.965 | 22.471 | 43.289 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.321 | 15.189 | 1000 | 0 | 69.828 | 41.975 | 43.689 | 45.655 | 49.484 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.028 | 14.716 | 1000 | 0 | 66.543 | 41.979 | 43.964 | 45.43 | 47.809 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.139 | 14.917 | 1000 | 0 | 70.729 | 42.589 | 44.422 | 55.109 | 47.809 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.004 | 4745 | 0 | 948.23 | 2.673 | 5.623 | 24.026 | 49.344 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.355 | 16.101 | 1000 | 0 | 65.124 | 43.013 | 45.841 | 48.519 | 55.957 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.545 | 15.456 | 1000 | 0 | 64.327 | 43.949 | 46.825 | 48.906 | 55.559 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.583 | 15.878 | 1000 | 0 | 64.171 | 43.992 | 47.752 | 52.132 | 55.559 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.007 | 3338 | 0 | 666.612 | 4.21 | 7.746 | 21.994 | 61.57 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.866 | 17.397 | 1000 | 0 | 59.293 | 45.915 | 50.75 | 53.103 | 84.137 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 28.996 | 28.778 | 363 | 0 | 12.519 | 241.709 | 243.082 | 19603.487 | 84.586 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.424 | 19.167 | 243 | 0 | 12.51 | 241.76 | 242.957 | 12803.442 | 84.617 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.622 | 14.381 | 183 | 0 | 12.516 | 241.735 | 242.57 | 10025.886 | 84.641 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.824 | 9.589 | 123 | 0 | 12.521 | 241.514 | 242.444 | 5232.289 | 84.641 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.826 | 9.577 | 103 | 0 | 10.483 | 241.665 | 242.569 | 5134.616 | 84.648 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 4.792 | 63 | 0 | 12.512 | 241.657 | 242.297 | 242.524 | 84.652 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.03 | 4.786 | 42 | 0 | 8.35 | 241.183 | 242.272 | 242.337 | 84.652 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.013 | 2.019 | 122 | 0 | 24.338 | 41.97 | 42.92 | 42.967 | 84.699 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.017 | 2.031 | 114 | 0 | 22.723 | 44.966 | 45.759 | 45.959 | 84.699 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.005 | 2.04 | 97 | 0 | 19.382 | 51.967 | 52.108 | 52.486 | 84.73 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.082 | 2.068 | 56 | 0 | 11.02 | 91.03 | 92.011 | 92.464 | 84.73 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.046 | 2.082 | 36 | 0 | 7.134 | 140.981 | 141.961 | 142.102 | 84.73 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 2.373 | 21 | 0 | 4.171 | 241.875 | 242.11 | 242.278 | 84.73 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.137 | 1000 | 0 | 62.072 | 40.975 | 41.982 | 42.228 | 29.16 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.114 | 1000 | 0 | 62.085 | 40.977 | 41.966 | 42.163 | 29.402 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.12 | 16.1 | 1000 | 0 | 62.036 | 40.979 | 41.966 | 42.238 | 29.512 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.115 | 16.112 | 1000 | 0 | 62.054 | 40.975 | 41.971 | 42.206 | 29.617 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.115 | 16.103 | 1000 | 0 | 62.054 | 40.975 | 41.965 | 42.252 | 29.867 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.088 | 1000 | 0 | 62.061 | 40.976 | 41.964 | 42.261 | 29.934 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.092 | 1000 | 0 | 62.073 | 40.976 | 41.974 | 42.195 | 29.945 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.123 | 16.12 | 1000 | 0 | 62.024 | 40.975 | 41.97 | 42.297 | 30.602 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.936 | 14.877 | 1000 | 0 | 66.952 | 40.959 | 41.955 | 42.846 | 30.602 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.359 | 15.592 | 1000 | 0 | 65.108 | 40.965 | 41.966 | 42.096 | 30.68 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.001 | 12477 | 0 | 2494.302 | 1.073 | 2.053 | 7.666 | 31.07 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.881 | 14.843 | 1000 | 0 | 67.201 | 40.971 | 41.99 | 42.972 | 36.988 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.886 | 12.763 | 1000 | 0 | 77.603 | 40.973 | 42.181 | 43.72 | 36.996 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.5 | 11.972 | 1000 | 0 | 95.235 | 40.987 | 42.365 | 43.189 | 36.996 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.004 | 9006 | 0 | 1800.555 | 1.395 | 2.85 | 41.305 | 37.02 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.144 | 13.059 | 1000 | 0 | 76.082 | 41.907 | 42.929 | 43.837 | 42.488 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.554 | 12.932 | 1000 | 0 | 73.778 | 41.942 | 43.015 | 48.65 | 42.488 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.465 | 13.967 | 1000 | 0 | 80.225 | 41.93 | 43.011 | 44.878 | 42.488 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.004 | 6729 | 0 | 1344.917 | 1.853 | 4.037 | 24.759 | 42.488 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.259 | 14.718 | 1000 | 0 | 70.13 | 41.98 | 43.919 | 45.384 | 46.887 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.067 | 15.066 | 1000 | 0 | 66.371 | 41.988 | 44.15 | 46.167 | 46.887 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.702 | 15.113 | 1000 | 0 | 68.018 | 42.705 | 44.876 | 49.839 | 46.887 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.005 | 4364 | 0 | 871.995 | 2.889 | 6.303 | 27.312 | 48.691 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.777 | 15.694 | 1000 | 0 | 63.385 | 43.047 | 45.91 | 48.794 | 58.543 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.024 | 15.273 | 1000 | 0 | 66.561 | 43.935 | 46.342 | 48.544 | 58.543 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.106 | 15.743 | 1000 | 0 | 66.2 | 43.948 | 47.735 | 51.882 | 58.543 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.01 | 2939 | 0 | 586.996 | 4.754 | 8.916 | 15.045 | 64.555 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.881 | 17.075 | 1000 | 0 | 59.239 | 45.502 | 50.525 | 53.011 | 85.195 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.009 | 28.763 | 363 | 0 | 12.513 | 241.807 | 242.992 | 19617.568 | 85.684 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.411 | 19.168 | 243 | 0 | 12.519 | 241.698 | 242.56 | 12800.806 | 85.695 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.619 | 14.369 | 183 | 0 | 12.518 | 241.691 | 242.46 | 10024.074 | 85.699 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.829 | 9.58 | 123 | 0 | 12.514 | 241.735 | 242.892 | 5235.33 | 85.699 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.821 | 9.584 | 103 | 0 | 10.488 | 241.401 | 242.265 | 5130.316 | 85.703 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 4.792 | 63 | 0 | 12.508 | 241.683 | 242.693 | 242.939 | 85.703 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.033 | 4.792 | 42 | 0 | 8.344 | 241.686 | 242.252 | 242.453 | 85.703 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.01 | 2.018 | 122 | 0 | 24.352 | 41.966 | 42.179 | 43.098 | 85.75 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.018 | 2.033 | 114 | 0 | 22.719 | 44.962 | 45.925 | 45.969 | 85.809 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.006 | 2.04 | 97 | 0 | 19.377 | 51.96 | 52.111 | 52.946 | 85.828 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.07 | 2.058 | 56 | 0 | 11.046 | 90.98 | 91.962 | 92.362 | 85.828 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.04 | 2.081 | 36 | 0 | 7.143 | 140.96 | 141.911 | 141.925 | 85.828 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.029 | 2.377 | 21 | 0 | 4.176 | 240.973 | 241.979 | 242.04 | 85.828 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17223 | 0 | 3443.985 | 1.354 | 2.143 | 2.61 | 68.125 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 16786 | 0 | 3356.121 | 1.389 | 2.195 | 2.703 | 68.27 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16995 | 0 | 3398.162 | 1.37 | 2.203 | 2.666 | 68.035 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17008 | 0 | 3400.814 | 1.379 | 2.122 | 2.624 | 68.219 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17011 | 0 | 3401.446 | 1.368 | 2.186 | 2.645 | 69.441 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14840 | 0 | 2967.246 | 1.549 | 2.649 | 3.142 | 70.063 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16973 | 0 | 3393.882 | 1.371 | 2.228 | 2.66 | 70.988 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16957 | 0 | 3390.761 | 1.387 | 2.098 | 2.56 | 71.938 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 12576 | 0 | 2514.576 | 1.824 | 3.235 | 3.682 | 79.16 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6640 | 0 | 1327.196 | 3.584 | 6.123 | 7.147 | 74.078 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12088 | 0 | 2416.868 | 1.906 | 3.371 | 3.867 | 79.152 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.039 | 12620 | 0 | 2523.292 | 1.678 | 2.968 | 3.777 | 71.098 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.011 | 8869 | 0 | 1772.962 | 2.406 | 4.459 | 6.302 | 102.48 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 3745 | 0 | 748.297 | 6.449 | 11.042 | 12.579 | 81.266 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8988 | 0 | 1796.891 | 2.375 | 4.488 | 6.276 | 77.977 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9310 | 0 | 1861.368 | 2.268 | 4.331 | 6.208 | 77.727 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.002 | 7320 | 0 | 1462.432 | 2.852 | 5.384 | 21.261 | 121.176 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.116 | 2327 | 0 | 464.578 | 10.497 | 17.986 | 20.112 | 95.105 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7271 | 0 | 1453.364 | 2.838 | 5.597 | 21.229 | 89.359 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 7047 | 0 | 1408.728 | 2.974 | 5.73 | 21.198 | 89.504 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 4708 | 0 | 940.828 | 4.505 | 8.503 | 24.921 | 122.555 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.017 | 4.12 | 1243 | 0 | 247.766 | 19.593 | 34.878 | 37.351 | 99.367 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4692 | 0 | 937.666 | 4.511 | 8.774 | 24.456 | 94.324 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 4664 | 0 | 931.818 | 4.534 | 8.89 | 25.043 | 94.324 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.007 | 3148 | 0 | 628.595 | 7.581 | 12.864 | 15.012 | 132.016 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.776 | 7.774 | 1000 | 0 | 128.599 | 38.297 | 63.617 | 71.232 | 102.895 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.006 | 3120 | 0 | 622.992 | 7.451 | 13.619 | 15.14 | 103.914 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 3081 | 0 | 615.463 | 7.627 | 13.864 | 15.358 | 103.914 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.896 | 50.903 | 360 | 0 | 7.073 | 2544.188 | 2548.168 | 2551.009 | 123.215 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.937 | 33.92 | 240 | 0 | 7.072 | 1696.522 | 1699.086 | 1701.691 | 123.723 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.449 | 25.443 | 180 | 0 | 7.073 | 1271.948 | 1275.109 | 1276.923 | 123.723 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.968 | 16.958 | 120 | 0 | 7.072 | 848.062 | 850.717 | 851.512 | 123.785 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.141 | 14.136 | 100 | 0 | 7.072 | 841.364 | 848.413 | 848.819 | 124.035 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.485 | 8.48 | 60 | 0 | 7.071 | 424.095 | 425.26 | 426.099 | 124.039 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.655 | 5.654 | 40 | 0 | 7.073 | 282.573 | 283.375 | 284.169 | 124.039 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.0 | 1889 | 0 | 377.68 | 2.639 | 2.766 | 2.976 | 124.039 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 566 | 0 | 113.166 | 8.793 | 8.934 | 9.106 | 124.039 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.011 | 2.001 | 405 | 0 | 80.829 | 12.33 | 12.482 | 12.625 | 124.039 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.025 | 99 | 0 | 19.791 | 50.468 | 50.618 | 50.696 | 124.039 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.028 | 2.014 | 50 | 0 | 9.944 | 100.48 | 100.716 | 100.936 | 124.039 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.015 | 2.007 | 25 | 0 | 4.985 | 200.509 | 200.635 | 200.642 | 124.039 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16456 | 0 | 3290.455 | 1.417 | 2.238 | 2.734 | 68.387 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16341 | 0 | 3267.458 | 1.425 | 2.289 | 2.755 | 68.676 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16297 | 0 | 3258.608 | 1.411 | 2.293 | 2.83 | 68.859 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16431 | 0 | 3285.496 | 1.432 | 2.195 | 2.707 | 69.305 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15919 | 0 | 3183.098 | 1.46 | 2.377 | 2.856 | 70.914 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14515 | 0 | 2902.326 | 1.589 | 2.687 | 3.198 | 71.133 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16625 | 0 | 3324.186 | 1.396 | 2.29 | 2.728 | 71.176 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16158 | 0 | 3231.013 | 1.441 | 2.287 | 2.785 | 73.027 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12377 | 0 | 2474.657 | 1.845 | 3.293 | 3.781 | 82.469 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6841 | 0 | 1367.248 | 3.435 | 6.004 | 6.983 | 77.168 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12242 | 0 | 2447.617 | 1.859 | 3.34 | 3.869 | 82.188 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12561 | 0 | 2511.399 | 1.774 | 3.151 | 3.722 | 74.352 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8975 | 0 | 1794.171 | 2.324 | 4.419 | 7.614 | 106.609 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.006 | 3926 | 0 | 784.449 | 6.112 | 10.602 | 11.912 | 81.996 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8853 | 0 | 1769.825 | 2.342 | 4.501 | 7.285 | 78.422 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8850 | 0 | 1769.299 | 2.337 | 4.521 | 7.802 | 78.234 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.004 | 6717 | 0 | 1342.816 | 3.047 | 6.134 | 23.217 | 119.488 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.193 | 2256 | 0 | 450.366 | 10.636 | 18.978 | 20.722 | 86.754 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.009 | 6530 | 0 | 1305.315 | 3.1 | 6.283 | 23.152 | 80.648 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 6575 | 0 | 1314.361 | 3.083 | 6.293 | 23.063 | 80.746 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 4394 | 0 | 878.109 | 4.807 | 9.282 | 27.768 | 121.785 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.019 | 4.236 | 1189 | 0 | 236.877 | 20.834 | 34.254 | 38.253 | 88.246 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.004 | 4317 | 0 | 862.136 | 4.897 | 9.443 | 28.02 | 84.063 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4195 | 0 | 838.307 | 4.981 | 9.947 | 28.083 | 84.063 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.008 | 2890 | 0 | 577.187 | 8.396 | 13.639 | 15.564 | 112.93 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.909 | 7.87 | 1000 | 0 | 126.432 | 39.11 | 62.738 | 71.524 | 109.871 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.008 | 2647 | 0 | 528.427 | 8.947 | 15.96 | 17.826 | 112.234 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.009 | 2815 | 0 | 562.099 | 8.384 | 15.065 | 16.687 | 112.359 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.914 | 50.885 | 360 | 0 | 7.071 | 2545.122 | 2547.885 | 2549.166 | 131.891 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.942 | 33.925 | 240 | 0 | 7.071 | 1696.729 | 1701.157 | 1702.117 | 109.367 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.455 | 25.441 | 180 | 0 | 7.071 | 1272.421 | 1276.93 | 1277.152 | 109.406 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.962 | 16.96 | 120 | 0 | 7.075 | 847.812 | 852.227 | 852.637 | 109.469 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.262 | 14.253 | 100 | 0 | 7.012 | 838.776 | 848.704 | 849.221 | 112.852 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.485 | 8.479 | 60 | 0 | 7.071 | 424.103 | 426.055 | 426.228 | 112.852 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.656 | 5.652 | 40 | 0 | 7.072 | 282.568 | 284.425 | 284.757 | 112.852 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.002 | 1905 | 0 | 380.815 | 2.571 | 2.78 | 2.989 | 117.375 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.002 | 560 | 0 | 111.903 | 8.87 | 9.138 | 9.457 | 117.375 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.01 | 2.001 | 407 | 0 | 81.239 | 12.287 | 12.44 | 12.607 | 118.313 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.005 | 2.024 | 99 | 0 | 19.781 | 50.487 | 50.668 | 50.852 | 118.313 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.031 | 2.016 | 50 | 0 | 9.939 | 100.538 | 100.706 | 100.749 | 118.313 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.016 | 2.007 | 25 | 0 | 4.984 | 200.553 | 200.625 | 200.634 | 118.313 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 15983 | 0 | 3195.592 | 1.452 | 2.341 | 2.844 | 68.191 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15817 | 0 | 3162.669 | 1.472 | 2.345 | 2.862 | 68.355 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16386 | 0 | 3276.42 | 1.421 | 2.285 | 2.76 | 68.504 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16055 | 0 | 3210.11 | 1.466 | 2.226 | 2.763 | 68.898 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16067 | 0 | 3212.797 | 1.445 | 2.367 | 2.842 | 70.309 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 13948 | 0 | 2788.309 | 1.653 | 2.767 | 3.308 | 70.695 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 15992 | 0 | 3197.662 | 1.452 | 2.362 | 2.799 | 70.805 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15658 | 0 | 3130.965 | 1.493 | 2.38 | 2.886 | 72.844 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12141 | 0 | 2427.306 | 1.888 | 3.339 | 3.84 | 82.824 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 6656 | 0 | 1330.379 | 3.565 | 6.157 | 7.075 | 76.758 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12244 | 0 | 2447.884 | 1.877 | 3.336 | 3.803 | 82.805 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.016 | 12655 | 0 | 2525.726 | 1.635 | 2.904 | 3.744 | 71.598 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8605 | 0 | 1720.292 | 2.414 | 4.629 | 7.3 | 105.258 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3831 | 0 | 765.244 | 6.223 | 10.99 | 12.345 | 82.391 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8543 | 0 | 1707.994 | 2.408 | 4.663 | 8.396 | 75.598 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8953 | 0 | 1790.023 | 2.305 | 4.478 | 7.508 | 75.473 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.008 | 6902 | 0 | 1379.466 | 2.962 | 5.778 | 24.16 | 120.973 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.171 | 2289 | 0 | 457.015 | 10.532 | 18.33 | 20.336 | 86.027 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.004 | 6849 | 0 | 1366.941 | 2.959 | 5.923 | 24.802 | 77.453 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6509 | 0 | 1301.043 | 3.121 | 6.288 | 24.741 | 77.566 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4236 | 0 | 846.522 | 4.915 | 9.499 | 29.8 | 123.059 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.017 | 4.088 | 1194 | 0 | 237.968 | 20.466 | 35.339 | 38.594 | 87.105 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.031 | 4610 | 0 | 921.226 | 4.496 | 8.844 | 28.527 | 80.602 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 4441 | 0 | 887.391 | 4.707 | 9.166 | 28.332 | 80.602 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.009 | 3004 | 0 | 600.022 | 8.131 | 13.111 | 15.212 | 157.336 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.888 | 7.876 | 1000 | 0 | 126.78 | 38.696 | 62.967 | 71.443 | 92.316 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.006 | 2878 | 0 | 574.707 | 8.173 | 14.854 | 16.321 | 87.211 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.008 | 2909 | 0 | 580.954 | 8.031 | 14.641 | 16.063 | 87.273 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.923 | 50.903 | 360 | 0 | 7.069 | 2545.307 | 2556.385 | 2559.794 | 104.148 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.935 | 33.932 | 240 | 0 | 7.072 | 1696.189 | 1704.293 | 1709.994 | 106.523 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.457 | 25.449 | 180 | 0 | 7.071 | 1272.38 | 1279.132 | 1281.658 | 106.902 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.972 | 16.964 | 120 | 0 | 7.07 | 847.929 | 854.628 | 856.771 | 106.965 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.193 | 14.173 | 100 | 0 | 7.046 | 836.698 | 849.854 | 853.765 | 107.027 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.486 | 8.482 | 60 | 0 | 7.071 | 424.103 | 428.037 | 428.162 | 107.027 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.658 | 5.656 | 40 | 0 | 7.07 | 282.893 | 284.473 | 284.93 | 107.027 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.002 | 1895 | 0 | 378.977 | 2.587 | 2.793 | 2.94 | 107.027 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.007 | 2.002 | 563 | 0 | 112.445 | 8.845 | 8.986 | 9.227 | 107.027 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.011 | 2.005 | 406 | 0 | 81.029 | 12.309 | 12.477 | 12.684 | 107.027 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.024 | 99 | 0 | 19.784 | 50.473 | 50.612 | 50.99 | 107.027 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.032 | 2.015 | 50 | 0 | 9.936 | 100.541 | 100.843 | 101.015 | 107.027 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.016 | 2.008 | 25 | 0 | 4.984 | 200.564 | 200.682 | 200.766 | 107.027 | 20 |

## Caveats

- This harness uses a built-in Ruby HTTP client, so it is a practical local simulation rather than a replacement for wrk/wrk2.
- Latency is closed-loop request latency. Use a constant-rate load tool before making production tail-latency claims.
- RSS sampling depends on `ps`; sandboxed environments may mark memory metrics unavailable.
- GC deltas are reported only when before/after probes hit the same worker. Puma cluster rows keep raw sampled metrics but leave aggregate GC deltas blank until per-worker aggregation exists.
- Compare absolute values first. Percent deltas are only meaningful with the raw latency, throughput, CPU, RSS, and GC numbers beside them.
