# Puma vs Raptor Simulation

Run ID: `20261116-032417`

## Environment

- Ruby: `ruby 4.0.9 (2026-10-23 revision 3e93b23afc) +PRISM [x86_64-linux]`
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
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.114 | 16.109 | 1000 | 0 | 62.058 | 40.992 | 41.922 | 42.318 | 29.734 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.106 | 16.107 | 1000 | 0 | 62.088 | 40.993 | 41.843 | 42.085 | 29.75 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.12 | 1000 | 0 | 62.051 | 40.995 | 41.896 | 42.167 | 29.77 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.119 | 16.123 | 1000 | 0 | 62.037 | 40.994 | 41.862 | 42.287 | 29.84 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.117 | 16.103 | 1000 | 0 | 62.047 | 40.992 | 41.898 | 42.481 | 29.84 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.115 | 16.119 | 1000 | 0 | 62.056 | 40.991 | 41.83 | 42.308 | 30.215 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.134 | 1000 | 0 | 62.071 | 40.997 | 41.806 | 42.155 | 30.215 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.119 | 16.194 | 1000 | 0 | 62.039 | 40.991 | 41.924 | 42.321 | 30.746 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.618 | 11.309 | 1000 | 0 | 73.432 | 40.971 | 41.883 | 42.071 | 30.746 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.735 | 11.43 | 1000 | 0 | 78.523 | 40.971 | 41.873 | 42.084 | 30.746 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.001 | 21299 | 0 | 4258.844 | 0.666 | 1.118 | 4.875 | 31.066 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.339 | 11.842 | 1000 | 0 | 74.968 | 40.979 | 41.821 | 42.295 | 40.113 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.417 | 10.542 | 1000 | 0 | 87.589 | 40.952 | 41.846 | 42.444 | 40.113 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.56 | 12.056 | 1000 | 0 | 86.507 | 40.969 | 41.955 | 42.779 | 40.113 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.001 | 15216 | 0 | 3042.286 | 0.881 | 1.419 | 40.831 | 40.113 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.57 | 11.98 | 1000 | 0 | 79.553 | 41.026 | 42.102 | 42.956 | 56.117 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.724 | 12.185 | 1000 | 0 | 85.298 | 41.242 | 42.352 | 43.327 | 56.117 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.865 | 12.585 | 1000 | 0 | 84.284 | 41.112 | 42.203 | 43.234 | 56.117 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 10115 | 0 | 2022.207 | 1.313 | 2.521 | 8.101 | 56.117 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.434 | 14.436 | 1000 | 0 | 69.28 | 41.957 | 42.843 | 43.421 | 69.57 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.041 | 14.296 | 1000 | 0 | 71.218 | 41.966 | 42.935 | 43.823 | 69.57 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.989 | 13.092 | 1000 | 0 | 76.986 | 41.964 | 43.116 | 44.977 | 69.57 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.015 | 2.005 | 6461 | 0 | 1288.31 | 2.076 | 4.09 | 13.141 | 69.57 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.928 | 15.165 | 1000 | 0 | 66.988 | 42.813 | 44.108 | 45.316 | 73.039 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.732 | 14.746 | 1000 | 0 | 72.823 | 42.971 | 45.195 | 47.599 | 67.711 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.499 | 15.105 | 1000 | 0 | 68.971 | 42.987 | 45.414 | 47.932 | 67.711 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.006 | 4348 | 0 | 868.637 | 3.345 | 4.572 | 9.273 | 73.676 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.51 | 16.478 | 1000 | 0 | 64.476 | 44.086 | 47.149 | 49.56 | 87.711 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 28.999 | 28.779 | 363 | 0 | 12.518 | 241.757 | 242.911 | 19602.761 | 87.344 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.421 | 19.189 | 243 | 0 | 12.512 | 241.844 | 242.821 | 12809.358 | 87.359 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.624 | 14.391 | 183 | 0 | 12.514 | 241.735 | 242.761 | 10027.941 | 87.375 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.836 | 9.596 | 123 | 0 | 12.505 | 241.909 | 243.013 | 5236.384 | 87.379 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.835 | 9.594 | 103 | 0 | 10.473 | 241.925 | 242.579 | 5135.185 | 87.383 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 4.795 | 63 | 0 | 12.511 | 241.666 | 242.417 | 243.003 | 87.387 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 4.799 | 42 | 0 | 8.337 | 241.816 | 242.4 | 242.764 | 87.387 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.006 | 2.017 | 122 | 0 | 24.373 | 41.98 | 42.209 | 43.017 | 87.402 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.025 | 2.008 | 111 | 0 | 22.09 | 46.842 | 47.197 | 47.261 | 87.465 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.048 | 2.031 | 99 | 0 | 19.611 | 51.084 | 52.036 | 52.134 | 87.504 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.002 | 2.067 | 55 | 0 | 10.996 | 91.941 | 92.107 | 92.183 | 87.504 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.054 | 2.086 | 36 | 0 | 7.123 | 141.125 | 142.104 | 142.662 | 87.508 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.031 | 2.377 | 21 | 0 | 4.174 | 241.222 | 242.025 | 242.078 | 87.516 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.097 | 16.084 | 1000 | 0 | 62.122 | 40.99 | 41.786 | 42.12 | 29.227 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.106 | 16.088 | 1000 | 0 | 62.09 | 40.991 | 41.906 | 42.197 | 29.707 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.095 | 16.084 | 1000 | 0 | 62.133 | 40.985 | 41.792 | 42.058 | 29.75 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.084 | 1000 | 0 | 62.052 | 40.993 | 41.867 | 42.098 | 29.832 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.103 | 16.081 | 1000 | 0 | 62.098 | 40.987 | 41.814 | 42.138 | 29.832 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.104 | 16.085 | 1000 | 0 | 62.095 | 40.99 | 41.93 | 42.114 | 29.875 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.125 | 16.088 | 1000 | 0 | 62.016 | 40.991 | 41.95 | 42.175 | 29.895 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.127 | 16.128 | 1000 | 0 | 62.007 | 40.993 | 41.947 | 42.165 | 31.023 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.413 | 10.964 | 1000 | 0 | 74.556 | 40.974 | 41.796 | 42.116 | 31.023 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.984 | 12.355 | 1000 | 0 | 77.016 | 40.97 | 41.891 | 42.058 | 31.023 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.001 | 21125 | 0 | 4223.718 | 0.671 | 1.137 | 4.193 | 31.168 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.083 | 12.206 | 1000 | 0 | 76.433 | 40.976 | 41.923 | 42.808 | 39.387 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.47 | 10.954 | 1000 | 0 | 87.184 | 40.972 | 41.957 | 42.84 | 37.398 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 9.281 | 11.873 | 1001 | 0 | 107.855 | 40.908 | 41.929 | 42.689 | 37.398 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.002 | 14617 | 0 | 2922.581 | 0.931 | 1.488 | 39.634 | 37.398 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.65 | 13.291 | 1000 | 0 | 79.051 | 41.004 | 42.02 | 42.879 | 48.293 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.825 | 12.875 | 1000 | 0 | 92.38 | 41.025 | 42.192 | 43.118 | 48.293 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.652 | 12.486 | 1000 | 0 | 79.042 | 41.125 | 42.352 | 43.349 | 48.293 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.002 | 10205 | 0 | 2040.43 | 1.29 | 2.463 | 9.77 | 48.293 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.623 | 13.962 | 1000 | 0 | 73.407 | 41.946 | 42.936 | 43.659 | 56.969 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.483 | 14.553 | 1000 | 0 | 74.165 | 41.97 | 43.066 | 44.354 | 56.969 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.091 | 14.853 | 1000 | 0 | 70.965 | 41.97 | 42.994 | 44.295 | 54.563 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.004 | 6656 | 0 | 1330.493 | 2.007 | 3.812 | 10.92 | 54.563 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.341 | 15.079 | 1000 | 0 | 69.731 | 42.883 | 44.911 | 46.878 | 66.945 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.171 | 14.905 | 1000 | 0 | 70.568 | 42.992 | 46.338 | 49.444 | 60.762 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.459 | 13.661 | 1000 | 0 | 74.301 | 43.057 | 45.874 | 48.458 | 60.762 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.007 | 3993 | 0 | 797.85 | 3.631 | 5.174 | 13.979 | 66.773 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.355 | 16.347 | 1000 | 0 | 65.125 | 44.693 | 48.637 | 52.401 | 79.063 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.013 | 28.785 | 363 | 0 | 12.512 | 241.85 | 242.874 | 19617.615 | 79.336 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.428 | 19.194 | 243 | 0 | 12.508 | 241.863 | 243.179 | 12806.628 | 79.348 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.631 | 14.402 | 183 | 0 | 12.508 | 241.883 | 242.793 | 10033.952 | 79.371 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.834 | 9.595 | 123 | 0 | 12.507 | 241.849 | 242.524 | 5237.76 | 79.375 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.827 | 9.594 | 103 | 0 | 10.481 | 241.631 | 242.428 | 5128.541 | 79.375 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.033 | 4.797 | 63 | 0 | 12.517 | 241.556 | 242.282 | 242.384 | 79.375 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.04 | 4.799 | 42 | 0 | 8.334 | 241.862 | 242.323 | 242.745 | 79.379 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.005 | 2.018 | 122 | 0 | 24.374 | 41.975 | 42.178 | 42.931 | 79.391 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.044 | 2.047 | 112 | 0 | 22.204 | 46.335 | 47.122 | 47.234 | 79.391 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 2.031 | 98 | 0 | 19.447 | 51.93 | 52.12 | 52.827 | 79.395 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.012 | 2.073 | 55 | 0 | 10.974 | 91.926 | 92.323 | 92.907 | 79.41 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.071 | 2.09 | 36 | 0 | 7.099 | 141.957 | 142.313 | 142.692 | 79.41 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 2.382 | 21 | 0 | 4.168 | 241.877 | 242.855 | 242.962 | 79.41 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.102 | 16.096 | 1000 | 0 | 62.106 | 40.987 | 41.869 | 42.121 | 30.066 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.138 | 16.098 | 1000 | 0 | 61.965 | 41.003 | 41.963 | 42.508 | 30.148 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.136 | 16.134 | 1000 | 0 | 61.971 | 41.0 | 41.942 | 42.445 | 30.211 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.148 | 16.167 | 1000 | 0 | 61.926 | 41.015 | 41.92 | 42.395 | 30.395 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.131 | 16.17 | 1000 | 0 | 61.991 | 40.998 | 41.932 | 42.347 | 30.395 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.164 | 16.173 | 1000 | 0 | 61.865 | 41.017 | 41.995 | 42.53 | 30.395 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.137 | 16.167 | 1000 | 0 | 61.971 | 40.999 | 41.935 | 42.164 | 30.406 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.155 | 16.186 | 1000 | 0 | 61.901 | 41.004 | 42.007 | 42.736 | 31.734 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.785 | 11.977 | 1000 | 0 | 78.214 | 40.972 | 41.891 | 42.169 | 31.734 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.546 | 10.947 | 1000 | 0 | 79.708 | 40.973 | 41.84 | 42.517 | 31.734 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.002 | 19931 | 0 | 3985.434 | 0.709 | 1.26 | 3.973 | 31.973 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.143 | 12.229 | 1000 | 0 | 76.084 | 40.984 | 41.965 | 42.722 | 41.586 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 8.52 | 10.01 | 1001 | 0 | 117.483 | 40.801 | 42.05 | 43.18 | 38.551 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 9.597 | 6.918 | 1000 | 0 | 104.197 | 40.955 | 42.188 | 43.023 | 38.551 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.001 | 13730 | 0 | 2745.151 | 0.984 | 1.708 | 33.725 | 38.563 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.283 | 12.264 | 1000 | 0 | 88.628 | 41.449 | 42.63 | 43.44 | 48.656 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.163 | 11.721 | 1001 | 0 | 98.498 | 41.108 | 42.663 | 43.884 | 48.656 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.478 | 12.077 | 1000 | 0 | 87.121 | 41.697 | 42.314 | 43.328 | 48.656 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.003 | 9870 | 0 | 1973.021 | 1.355 | 2.37 | 11.457 | 48.656 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.653 | 13.945 | 1000 | 0 | 73.246 | 41.937 | 42.978 | 44.226 | 58.785 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.536 | 14.768 | 1000 | 0 | 73.877 | 41.98 | 43.236 | 44.685 | 58.785 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.983 | 14.432 | 1000 | 0 | 71.513 | 41.98 | 43.118 | 44.205 | 58.785 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.005 | 6311 | 0 | 1260.855 | 2.11 | 3.844 | 13.557 | 59.207 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.071 | 15.34 | 1000 | 0 | 66.351 | 42.977 | 44.955 | 50.243 | 70.012 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.298 | 14.722 | 1000 | 0 | 69.94 | 43.025 | 45.793 | 48.006 | 66.09 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.824 | 14.143 | 1000 | 0 | 72.338 | 43.147 | 45.804 | 47.347 | 66.09 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.007 | 4033 | 0 | 805.629 | 3.606 | 4.961 | 14.051 | 70.098 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.682 | 16.195 | 1000 | 0 | 63.766 | 44.968 | 49.335 | 51.019 | 78.813 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.017 | 28.784 | 363 | 0 | 12.51 | 241.887 | 243.021 | 19623.006 | 79.07 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.409 | 19.19 | 243 | 0 | 12.52 | 241.651 | 242.978 | 12800.122 | 79.129 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.627 | 14.394 | 183 | 0 | 12.511 | 241.858 | 242.897 | 10031.381 | 79.141 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.835 | 9.591 | 123 | 0 | 12.506 | 241.903 | 242.636 | 5236.055 | 79.145 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.83 | 9.593 | 103 | 0 | 10.478 | 241.801 | 242.235 | 5131.598 | 79.152 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.033 | 4.799 | 63 | 0 | 12.518 | 241.352 | 242.304 | 243.187 | 79.16 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.033 | 4.795 | 42 | 0 | 8.344 | 241.722 | 242.324 | 242.548 | 79.16 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.004 | 2.017 | 122 | 0 | 24.38 | 41.986 | 42.172 | 42.913 | 79.16 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.021 | 2.031 | 111 | 0 | 22.106 | 46.888 | 47.212 | 47.632 | 79.219 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.045 | 2.034 | 99 | 0 | 19.624 | 51.044 | 52.0 | 52.102 | 79.223 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.002 | 2.068 | 55 | 0 | 10.996 | 91.887 | 92.125 | 92.676 | 79.234 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.07 | 2.09 | 36 | 0 | 7.101 | 141.925 | 142.362 | 142.989 | 79.238 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.042 | 2.379 | 21 | 0 | 4.165 | 241.963 | 242.146 | 242.176 | 79.238 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31060 | 0 | 6211.27 | 0.757 | 1.142 | 1.387 | 66.484 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.0 | 2.001 | 30411 | 0 | 6081.633 | 0.776 | 1.156 | 1.367 | 66.121 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31341 | 0 | 6267.493 | 0.752 | 1.123 | 1.324 | 66.117 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 29927 | 0 | 5984.746 | 0.779 | 1.244 | 1.507 | 65.965 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 29706 | 0 | 5940.491 | 0.788 | 1.233 | 1.464 | 66.875 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 25760 | 0 | 5151.378 | 0.924 | 1.362 | 1.581 | 68.125 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30601 | 0 | 6119.533 | 0.77 | 1.154 | 1.386 | 68.934 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.0 | 2.001 | 29769 | 0 | 5953.231 | 0.79 | 1.22 | 1.501 | 69.449 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 22101 | 0 | 4419.43 | 1.082 | 1.489 | 1.737 | 79.035 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 11252 | 0 | 2249.661 | 2.176 | 2.738 | 2.977 | 72.813 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 22004 | 0 | 4399.889 | 1.087 | 1.485 | 1.757 | 77.992 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.033 | 21007 | 0 | 4193.934 | 0.648 | 1.264 | 40.678 | 71.316 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 13448 | 0 | 2688.361 | 1.671 | 2.851 | 4.262 | 109.566 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 5858 | 0 | 1170.991 | 4.226 | 5.009 | 5.414 | 77.098 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14362 | 0 | 2871.663 | 1.555 | 2.687 | 3.887 | 72.898 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 14753 | 0 | 2949.887 | 1.522 | 2.526 | 3.659 | 72.711 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10066 | 0 | 2012.487 | 2.174 | 3.922 | 11.962 | 122.102 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.006 | 3519 | 0 | 703.063 | 7.073 | 8.161 | 8.563 | 80.977 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 10567 | 0 | 2111.998 | 2.058 | 3.802 | 11.152 | 78.938 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10607 | 0 | 2120.424 | 2.058 | 3.735 | 11.242 | 78.938 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.01 | 6464 | 0 | 1291.959 | 3.447 | 5.65 | 14.772 | 136.414 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.61 | 1892 | 0 | 377.622 | 13.152 | 15.065 | 15.89 | 84.719 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6632 | 0 | 1325.626 | 3.387 | 5.226 | 14.399 | 84.773 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6965 | 0 | 1392.117 | 3.179 | 5.183 | 14.3 | 84.773 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.005 | 3790 | 0 | 756.857 | 6.409 | 10.639 | 12.373 | 126.578 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.023 | 5.099 | 1010 | 0 | 201.091 | 24.834 | 27.746 | 29.338 | 85.691 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 4436 | 0 | 886.189 | 5.515 | 6.79 | 7.729 | 84.734 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.005 | 4631 | 0 | 925.469 | 5.283 | 6.52 | 7.469 | 84.738 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.221 | 51.409 | 360 | 0 | 7.028 | 2560.759 | 2583.803 | 2592.831 | 105.758 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.115 | 34.292 | 240 | 0 | 7.035 | 1704.989 | 1718.403 | 1722.445 | 106.27 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.597 | 25.705 | 180 | 0 | 7.032 | 1279.689 | 1290.384 | 1294.691 | 111.465 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.069 | 17.153 | 120 | 0 | 7.03 | 854.201 | 863.454 | 868.821 | 107.625 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.282 | 14.296 | 100 | 0 | 7.002 | 825.26 | 854.366 | 859.161 | 111.566 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.544 | 8.578 | 60 | 0 | 7.023 | 426.8 | 437.905 | 441.341 | 108.441 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.699 | 5.698 | 40 | 0 | 7.019 | 283.545 | 290.113 | 295.667 | 108.441 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 3519 | 0 | 703.628 | 1.38 | 1.583 | 1.795 | 118.398 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.003 | 913 | 0 | 182.465 | 5.444 | 5.767 | 5.964 | 120.898 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.003 | 485 | 0 | 96.953 | 10.264 | 10.539 | 10.732 | 121.711 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.018 | 2.035 | 99 | 0 | 19.731 | 50.608 | 50.906 | 50.98 | 121.711 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.039 | 2.02 | 50 | 0 | 9.922 | 100.722 | 100.897 | 100.999 | 121.711 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.023 | 2.01 | 25 | 0 | 4.977 | 200.828 | 201.024 | 201.458 | 121.711 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30411 | 0 | 6081.462 | 0.769 | 1.178 | 1.484 | 66.105 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 28967 | 0 | 5792.507 | 0.806 | 1.248 | 1.597 | 66.09 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30152 | 0 | 6029.724 | 0.773 | 1.209 | 1.554 | 65.824 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 29069 | 0 | 5812.953 | 0.795 | 1.297 | 1.676 | 65.965 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 28166 | 0 | 5632.465 | 0.818 | 1.349 | 1.76 | 66.742 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 23909 | 0 | 4780.922 | 0.978 | 1.557 | 1.97 | 66.59 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 28965 | 0 | 5792.284 | 0.804 | 1.241 | 1.74 | 68.941 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 28506 | 0 | 5700.399 | 0.816 | 1.294 | 1.586 | 69.707 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20830 | 0 | 4165.333 | 1.139 | 1.633 | 1.951 | 78.688 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 10650 | 0 | 2129.049 | 2.284 | 2.994 | 3.339 | 72.309 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20665 | 0 | 4132.113 | 1.147 | 1.666 | 1.977 | 77.922 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.038 | 2.037 | 20788 | 0 | 4126.514 | 0.703 | 1.361 | 40.472 | 68.535 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13179 | 0 | 2635.215 | 1.705 | 2.831 | 4.553 | 112.508 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 5570 | 0 | 1113.392 | 4.444 | 5.372 | 5.817 | 79.801 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13443 | 0 | 2688.012 | 1.655 | 2.788 | 4.626 | 73.625 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.007 | 13908 | 0 | 2780.897 | 1.594 | 2.701 | 4.267 | 73.25 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9273 | 0 | 1853.936 | 2.327 | 4.226 | 13.827 | 121.73 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.006 | 3301 | 0 | 659.079 | 7.537 | 8.819 | 9.309 | 82.004 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.002 | 9559 | 0 | 1910.036 | 2.236 | 4.187 | 13.634 | 77.363 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 9572 | 0 | 1913.759 | 2.215 | 4.165 | 13.921 | 77.363 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 5937 | 0 | 1186.724 | 3.82 | 5.816 | 16.216 | 118.895 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.013 | 2.709 | 1784 | 0 | 355.872 | 14.028 | 15.974 | 16.581 | 86.434 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6376 | 0 | 1274.422 | 3.517 | 5.232 | 15.773 | 83.773 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 6530 | 0 | 1305.363 | 3.339 | 5.66 | 16.183 | 83.777 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.008 | 3494 | 0 | 697.619 | 6.923 | 11.3 | 13.329 | 130.914 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.508 | 5.501 | 1000 | 0 | 181.561 | 27.314 | 30.83 | 32.273 | 84.566 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 3759 | 0 | 751.048 | 6.507 | 8.173 | 8.916 | 85.273 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 4153 | 0 | 829.799 | 5.934 | 7.163 | 7.978 | 85.273 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.235 | 51.432 | 360 | 0 | 7.026 | 2561.2 | 2585.081 | 2595.244 | 106.598 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.143 | 34.289 | 240 | 0 | 7.029 | 1707.815 | 1721.684 | 1726.749 | 106.734 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.603 | 25.71 | 180 | 0 | 7.03 | 1279.626 | 1294.307 | 1299.235 | 106.805 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.071 | 17.139 | 120 | 0 | 7.029 | 854.513 | 864.335 | 867.627 | 106.809 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.246 | 14.289 | 100 | 0 | 7.019 | 815.623 | 840.824 | 846.922 | 107.313 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.535 | 8.579 | 60 | 0 | 7.03 | 426.955 | 431.785 | 433.916 | 107.316 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.667 | 5.727 | 40 | 0 | 7.059 | 282.896 | 288.553 | 289.831 | 107.379 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 3551 | 0 | 710.048 | 1.369 | 1.569 | 1.726 | 107.383 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.003 | 919 | 0 | 183.78 | 5.41 | 5.674 | 5.929 | 108.07 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.007 | 484 | 0 | 96.748 | 10.291 | 10.592 | 10.789 | 112.633 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.026 | 99 | 0 | 19.785 | 50.481 | 50.753 | 50.979 | 113.883 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.035 | 2.014 | 50 | 0 | 9.93 | 100.627 | 100.968 | 101.172 | 113.883 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.02 | 2.009 | 25 | 0 | 4.98 | 200.694 | 201.155 | 201.473 | 113.883 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31231 | 0 | 6245.358 | 0.755 | 1.109 | 1.353 | 64.617 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30625 | 0 | 6124.231 | 0.771 | 1.129 | 1.364 | 64.574 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31422 | 0 | 6283.696 | 0.75 | 1.098 | 1.326 | 65.105 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30785 | 0 | 6156.286 | 0.761 | 1.153 | 1.444 | 64.902 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30680 | 0 | 6135.294 | 0.769 | 1.105 | 1.383 | 73.566 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 25826 | 0 | 5164.39 | 0.925 | 1.294 | 1.59 | 72.633 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30353 | 0 | 6069.972 | 0.773 | 1.15 | 1.429 | 73.637 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 29053 | 0 | 5809.763 | 0.802 | 1.256 | 1.607 | 74.105 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21142 | 0 | 4227.757 | 1.127 | 1.579 | 1.943 | 92.453 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10885 | 0 | 2176.081 | 2.235 | 2.911 | 3.289 | 81.738 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21640 | 0 | 4327.312 | 1.104 | 1.518 | 1.894 | 90.863 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.032 | 2.026 | 22114 | 0 | 4394.85 | 0.723 | 1.227 | 2.378 | 75.238 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13848 | 0 | 2768.791 | 1.597 | 2.75 | 4.56 | 116.621 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.006 | 5942 | 0 | 1187.526 | 4.156 | 4.951 | 5.315 | 84.871 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.013 | 2.005 | 14064 | 0 | 2805.547 | 1.565 | 2.831 | 4.503 | 77.637 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14053 | 0 | 2809.888 | 1.545 | 2.814 | 4.505 | 77.512 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9848 | 0 | 1968.849 | 2.202 | 3.827 | 13.707 | 137.344 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.006 | 3417 | 0 | 682.469 | 7.276 | 8.444 | 8.927 | 84.855 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.002 | 10094 | 0 | 2016.101 | 2.119 | 4.011 | 14.078 | 82.559 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 9904 | 0 | 1979.038 | 2.15 | 3.915 | 13.917 | 82.559 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.005 | 6146 | 0 | 1228.543 | 3.596 | 5.998 | 17.037 | 136.742 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.014 | 2.589 | 1889 | 0 | 376.781 | 13.184 | 15.152 | 15.84 | 88.688 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 6883 | 0 | 1375.95 | 3.19 | 5.311 | 15.642 | 89.426 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.003 | 6974 | 0 | 1393.515 | 3.142 | 5.106 | 16.306 | 89.426 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.006 | 3885 | 0 | 776.327 | 6.245 | 10.381 | 11.935 | 123.934 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.082 | 5.064 | 1000 | 0 | 196.773 | 25.143 | 28.911 | 30.107 | 93.305 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 4505 | 0 | 900.185 | 5.471 | 6.626 | 7.21 | 94.188 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 5173 | 0 | 1033.732 | 4.722 | 5.749 | 6.467 | 94.352 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.212 | 51.422 | 360 | 0 | 7.03 | 2561.114 | 2578.48 | 2582.512 | 111.754 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.15 | 34.282 | 240 | 0 | 7.028 | 1705.504 | 1730.69 | 1738.138 | 116.512 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.609 | 25.708 | 180 | 0 | 7.029 | 1280.36 | 1295.121 | 1300.551 | 118.203 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.075 | 17.145 | 120 | 0 | 7.028 | 853.425 | 864.387 | 871.217 | 118.207 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.292 | 14.3 | 100 | 0 | 6.997 | 814.641 | 853.343 | 858.108 | 125.137 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.537 | 8.582 | 60 | 0 | 7.028 | 426.642 | 434.672 | 435.879 | 126.531 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.678 | 5.751 | 40 | 0 | 7.045 | 283.583 | 289.559 | 290.467 | 126.531 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 3493 | 0 | 698.461 | 1.387 | 1.613 | 1.83 | 134.566 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.002 | 915 | 0 | 182.846 | 5.436 | 5.743 | 5.876 | 134.57 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.007 | 484 | 0 | 96.727 | 10.289 | 10.573 | 10.714 | 136.949 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.015 | 2.032 | 99 | 0 | 19.74 | 50.602 | 50.905 | 51.052 | 136.949 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.045 | 2.02 | 50 | 0 | 9.91 | 100.812 | 101.328 | 101.413 | 136.949 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.024 | 2.01 | 25 | 0 | 4.976 | 200.821 | 201.363 | 201.448 | 136.949 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.136 | 1000 | 0 | 62.062 | 40.989 | 41.906 | 42.204 | 29.422 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.098 | 16.1 | 1000 | 0 | 62.121 | 40.989 | 41.867 | 42.198 | 29.602 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.103 | 16.088 | 1000 | 0 | 62.098 | 40.99 | 41.87 | 42.055 | 29.793 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.114 | 16.084 | 1000 | 0 | 62.059 | 40.989 | 41.946 | 42.335 | 30.109 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.101 | 16.088 | 1000 | 0 | 62.108 | 40.992 | 41.871 | 42.134 | 30.16 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.103 | 16.081 | 1000 | 0 | 62.101 | 40.995 | 41.845 | 42.086 | 30.164 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.097 | 16.083 | 1000 | 0 | 62.125 | 40.987 | 41.664 | 42.187 | 30.172 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.092 | 1000 | 0 | 62.081 | 40.997 | 41.935 | 42.279 | 30.742 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.16 | 12.269 | 1000 | 0 | 82.235 | 40.971 | 41.869 | 42.204 | 30.754 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.877 | 12.066 | 1000 | 0 | 84.199 | 40.969 | 41.895 | 42.027 | 30.766 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.001 | 20703 | 0 | 4139.821 | 0.679 | 1.18 | 4.384 | 31.125 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.855 | 13.9 | 1000 | 0 | 77.79 | 40.978 | 41.925 | 42.249 | 35.395 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.342 | 10.382 | 1008 | 0 | 97.465 | 40.942 | 41.946 | 42.688 | 35.395 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 9.07 | 9.643 | 1000 | 0 | 110.252 | 40.891 | 41.766 | 42.754 | 35.395 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.014 | 2.002 | 13074 | 0 | 2607.251 | 0.986 | 1.757 | 40.133 | 35.395 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.232 | 11.583 | 1000 | 0 | 89.029 | 40.991 | 42.091 | 42.991 | 39.5 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.911 | 12.315 | 1000 | 0 | 91.654 | 40.99 | 42.116 | 44.543 | 39.305 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.327 | 12.173 | 1000 | 0 | 96.836 | 41.012 | 42.19 | 43.681 | 39.305 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.011 | 2.003 | 9745 | 0 | 1944.818 | 1.346 | 2.467 | 14.574 | 40.652 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.921 | 13.36 | 1000 | 0 | 77.392 | 41.929 | 42.976 | 44.445 | 48.379 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.005 | 13.817 | 1000 | 0 | 83.3 | 41.952 | 43.365 | 46.117 | 48.379 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.236 | 13.811 | 1000 | 0 | 70.243 | 41.963 | 42.979 | 43.972 | 48.379 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.006 | 6181 | 0 | 1235.34 | 2.088 | 4.008 | 16.404 | 48.977 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.141 | 14.513 | 1000 | 0 | 66.044 | 42.613 | 44.214 | 46.393 | 52.355 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.806 | 13.819 | 1000 | 0 | 72.433 | 42.934 | 44.583 | 47.719 | 50.313 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.942 | 12.96 | 1000 | 0 | 77.27 | 42.959 | 45.137 | 47.502 | 50.313 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.006 | 4097 | 0 | 818.5 | 3.484 | 5.079 | 12.512 | 56.324 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.609 | 15.235 | 1000 | 0 | 68.449 | 44.116 | 48.681 | 50.38 | 94.578 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.0 | 28.78 | 363 | 0 | 12.517 | 241.727 | 243.237 | 19603.513 | 95.02 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.42 | 19.183 | 243 | 0 | 12.513 | 241.798 | 242.507 | 12810.245 | 95.031 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.617 | 14.38 | 183 | 0 | 12.52 | 241.773 | 242.781 | 10021.117 | 95.063 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.822 | 9.591 | 123 | 0 | 12.524 | 241.268 | 242.549 | 5229.36 | 95.066 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.828 | 9.584 | 103 | 0 | 10.481 | 241.702 | 242.561 | 5130.659 | 95.078 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.042 | 4.794 | 63 | 0 | 12.496 | 241.987 | 242.661 | 242.798 | 95.082 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 4.793 | 42 | 0 | 8.342 | 241.742 | 242.212 | 243.032 | 95.082 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.02 | 2.036 | 122 | 0 | 24.303 | 41.998 | 42.942 | 43.126 | 95.121 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.031 | 2.041 | 112 | 0 | 22.262 | 45.969 | 46.985 | 47.122 | 95.152 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.045 | 2.048 | 99 | 0 | 19.624 | 51.231 | 52.064 | 52.131 | 95.172 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.072 | 55 | 0 | 10.984 | 91.91 | 92.119 | 92.544 | 95.184 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.064 | 2.083 | 36 | 0 | 7.109 | 141.917 | 142.143 | 142.167 | 95.184 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 2.381 | 21 | 0 | 4.168 | 241.914 | 242.589 | 242.904 | 95.184 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.117 | 16.108 | 1000 | 0 | 62.048 | 40.994 | 41.909 | 42.296 | 30.754 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.092 | 1000 | 0 | 62.081 | 40.988 | 41.873 | 42.038 | 31.207 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.101 | 16.106 | 1000 | 0 | 62.109 | 40.987 | 41.766 | 42.13 | 31.637 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.105 | 1000 | 0 | 62.064 | 40.988 | 41.865 | 42.193 | 31.781 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.117 | 16.122 | 1000 | 0 | 62.048 | 40.993 | 41.875 | 42.156 | 31.852 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.12 | 16.112 | 1000 | 0 | 62.034 | 40.994 | 41.901 | 42.205 | 31.875 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.12 | 1000 | 0 | 62.068 | 40.989 | 41.903 | 42.25 | 31.891 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.131 | 16.128 | 1000 | 0 | 61.991 | 40.997 | 41.977 | 42.495 | 32.406 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.166 | 12.515 | 1000 | 0 | 75.952 | 40.973 | 41.839 | 42.16 | 32.484 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.596 | 12.351 | 1000 | 0 | 79.392 | 40.971 | 41.926 | 42.186 | 32.488 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.001 | 21206 | 0 | 4240.368 | 0.665 | 1.129 | 5.012 | 33.012 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.584 | 13.268 | 1000 | 0 | 79.469 | 40.969 | 41.905 | 42.654 | 39.199 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 8.815 | 9.438 | 1000 | 0 | 113.443 | 40.845 | 41.904 | 42.706 | 39.199 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 8.486 | 8.346 | 1000 | 0 | 117.842 | 40.863 | 41.844 | 43.408 | 39.199 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.001 | 12721 | 0 | 2543.322 | 1.006 | 1.818 | 40.26 | 39.199 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.413 | 10.985 | 1000 | 0 | 96.038 | 40.992 | 42.192 | 43.195 | 47.406 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.062 | 11.129 | 1000 | 0 | 99.381 | 41.007 | 42.404 | 43.744 | 47.406 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 9.626 | 11.472 | 1000 | 0 | 103.885 | 40.98 | 42.772 | 44.423 | 47.406 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.005 | 9513 | 0 | 1901.176 | 1.37 | 2.558 | 15.632 | 47.406 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.401 | 12.645 | 1000 | 0 | 74.624 | 41.946 | 43.223 | 44.832 | 52.672 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.832 | 13.156 | 1000 | 0 | 84.518 | 41.932 | 43.224 | 45.921 | 52.484 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.451 | 13.653 | 1000 | 0 | 80.316 | 41.958 | 43.509 | 46.142 | 52.484 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.004 | 6206 | 0 | 1240.457 | 2.062 | 4.124 | 17.325 | 53.961 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.744 | 14.47 | 1000 | 0 | 67.826 | 42.722 | 44.696 | 46.264 | 61.281 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.664 | 13.927 | 1000 | 0 | 73.187 | 42.964 | 45.41 | 48.092 | 61.281 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.272 | 14.065 | 1000 | 0 | 75.348 | 42.976 | 45.619 | 47.68 | 61.281 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.006 | 4009 | 0 | 800.913 | 3.604 | 5.294 | 9.636 | 65.289 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.628 | 15.492 | 1000 | 0 | 63.988 | 44.095 | 48.421 | 50.344 | 81.965 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.015 | 28.787 | 363 | 0 | 12.511 | 241.842 | 243.306 | 19623.322 | 82.488 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.424 | 19.19 | 243 | 0 | 12.511 | 241.818 | 242.808 | 12811.305 | 82.492 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.63 | 14.399 | 183 | 0 | 12.508 | 241.87 | 242.739 | 10031.921 | 82.5 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.831 | 9.598 | 123 | 0 | 12.512 | 241.688 | 242.48 | 5235.693 | 82.5 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.831 | 9.593 | 103 | 0 | 10.477 | 241.839 | 242.504 | 5137.733 | 82.5 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 4.792 | 63 | 0 | 12.507 | 241.716 | 242.334 | 243.126 | 82.508 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.04 | 4.796 | 42 | 0 | 8.333 | 241.881 | 242.454 | 243.233 | 82.508 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.005 | 2.012 | 121 | 0 | 24.176 | 42.046 | 43.04 | 43.774 | 82.508 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.001 | 2.04 | 111 | 0 | 22.196 | 45.996 | 47.003 | 47.863 | 82.551 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.022 | 2.022 | 98 | 0 | 19.516 | 51.867 | 52.304 | 52.971 | 82.563 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.006 | 2.075 | 55 | 0 | 10.987 | 91.804 | 92.19 | 92.29 | 82.574 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.071 | 2.091 | 36 | 0 | 7.099 | 141.964 | 142.18 | 142.536 | 82.59 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 2.379 | 21 | 0 | 4.168 | 241.873 | 242.199 | 242.257 | 82.594 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.128 | 16.119 | 1000 | 0 | 62.004 | 40.997 | 41.926 | 42.32 | 30.855 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.106 | 16.101 | 1000 | 0 | 62.087 | 40.992 | 41.856 | 42.215 | 31.035 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.104 | 1000 | 0 | 62.086 | 40.989 | 41.878 | 42.169 | 31.375 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.1 | 16.097 | 1000 | 0 | 62.113 | 40.986 | 41.843 | 42.243 | 31.637 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.1 | 16.081 | 1000 | 0 | 62.112 | 40.987 | 41.778 | 42.121 | 31.852 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.098 | 16.087 | 1000 | 0 | 62.121 | 40.99 | 41.708 | 42.022 | 31.852 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.082 | 1000 | 0 | 62.071 | 40.988 | 41.873 | 42.211 | 31.871 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.082 | 1000 | 0 | 62.063 | 40.995 | 41.877 | 42.306 | 32.957 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.45 | 11.897 | 1000 | 0 | 87.339 | 40.957 | 41.918 | 42.282 | 33.008 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.368 | 12.257 | 1000 | 0 | 87.969 | 40.971 | 41.347 | 42.228 | 33.008 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.001 | 22179 | 0 | 4435.081 | 0.64 | 1.045 | 4.141 | 33.023 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.163 | 12.629 | 1000 | 0 | 82.216 | 40.978 | 41.922 | 42.304 | 41.352 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 9.297 | 10.495 | 1000 | 0 | 107.565 | 40.853 | 41.939 | 42.919 | 41.352 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.134 | 9.32 | 1000 | 0 | 98.679 | 40.934 | 41.815 | 42.716 | 41.352 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.011 | 13533 | 0 | 2705.967 | 0.931 | 1.706 | 40.866 | 41.371 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.385 | 11.199 | 1000 | 0 | 96.296 | 40.971 | 42.024 | 42.865 | 50.117 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.931 | 10.854 | 1000 | 0 | 91.487 | 40.985 | 42.129 | 44.265 | 46.313 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.732 | 10.97 | 1000 | 0 | 93.181 | 40.982 | 42.263 | 43.762 | 46.313 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.003 | 9708 | 0 | 1940.969 | 1.335 | 2.474 | 17.199 | 46.313 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.367 | 14.088 | 1000 | 0 | 74.808 | 41.946 | 43.004 | 44.179 | 54.859 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.087 | 12.85 | 1000 | 0 | 82.735 | 41.961 | 43.42 | 45.102 | 54.859 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.162 | 13.665 | 1000 | 0 | 75.979 | 41.965 | 43.308 | 45.634 | 54.859 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.003 | 6585 | 0 | 1315.924 | 1.946 | 3.712 | 17.009 | 55.02 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.788 | 14.876 | 1000 | 0 | 67.621 | 42.294 | 44.441 | 46.46 | 62.469 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.755 | 13.521 | 1000 | 0 | 72.701 | 42.971 | 45.98 | 57.526 | 57.0 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.515 | 14.128 | 1000 | 0 | 73.991 | 42.958 | 44.984 | 51.698 | 57.0 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.006 | 4238 | 0 | 846.584 | 3.388 | 4.96 | 11.192 | 63.012 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.835 | 15.779 | 1000 | 0 | 67.41 | 44.073 | 48.175 | 50.161 | 78.762 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 28.983 | 28.753 | 363 | 0 | 12.525 | 241.538 | 242.478 | 19598.715 | 77.102 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.397 | 19.16 | 243 | 0 | 12.528 | 241.428 | 242.74 | 12794.659 | 77.121 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.627 | 14.389 | 183 | 0 | 12.511 | 241.856 | 242.712 | 10028.97 | 77.121 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.826 | 9.588 | 123 | 0 | 12.517 | 241.684 | 242.889 | 5231.925 | 77.129 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.817 | 9.582 | 103 | 0 | 10.492 | 241.195 | 242.24 | 5127.82 | 77.133 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 4.792 | 63 | 0 | 12.508 | 241.781 | 242.338 | 242.404 | 77.141 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.033 | 4.786 | 42 | 0 | 8.345 | 241.639 | 242.178 | 242.235 | 77.141 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.014 | 2.03 | 122 | 0 | 24.33 | 41.991 | 42.981 | 43.113 | 77.188 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.01 | 2.032 | 112 | 0 | 22.356 | 45.955 | 46.469 | 46.937 | 77.207 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.034 | 2.013 | 99 | 0 | 19.666 | 51.024 | 52.108 | 52.888 | 77.207 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.085 | 2.073 | 56 | 0 | 11.013 | 91.603 | 92.106 | 92.259 | 77.211 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.056 | 2.082 | 36 | 0 | 7.12 | 141.413 | 142.16 | 142.766 | 77.211 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.034 | 2.379 | 21 | 0 | 4.172 | 241.914 | 242.041 | 242.144 | 77.211 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 33398 | 0 | 6678.864 | 0.711 | 0.955 | 1.2 | 68.93 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 32240 | 0 | 6447.32 | 0.736 | 1.014 | 1.266 | 69.168 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.0 | 2.001 | 33111 | 0 | 6621.606 | 0.718 | 0.992 | 1.225 | 69.379 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 32325 | 0 | 6464.263 | 0.731 | 1.048 | 1.301 | 69.969 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31897 | 0 | 6378.55 | 0.739 | 1.08 | 1.372 | 71.383 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 27204 | 0 | 5440.078 | 0.879 | 1.196 | 1.484 | 72.441 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 32519 | 0 | 6502.996 | 0.729 | 1.013 | 1.289 | 73.469 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.0 | 2.001 | 31162 | 0 | 6231.808 | 0.758 | 1.101 | 1.422 | 73.559 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 22352 | 0 | 4469.62 | 1.071 | 1.425 | 1.684 | 82.359 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 11172 | 0 | 2233.182 | 2.188 | 2.787 | 3.145 | 77.973 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 22628 | 0 | 4524.628 | 1.058 | 1.418 | 1.683 | 82.0 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.029 | 2.035 | 23331 | 0 | 4639.637 | 0.852 | 1.265 | 1.709 | 74.734 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.013 | 13954 | 0 | 2789.744 | 1.562 | 2.793 | 4.233 | 107.391 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 6100 | 0 | 1219.323 | 4.056 | 4.838 | 5.18 | 82.5 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14430 | 0 | 2885.433 | 1.477 | 2.794 | 4.536 | 76.418 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14863 | 0 | 2971.995 | 1.448 | 2.751 | 3.971 | 76.594 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.003 | 9805 | 0 | 1960.49 | 2.158 | 3.866 | 16.461 | 118.09 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.007 | 3607 | 0 | 720.745 | 6.91 | 7.883 | 8.256 | 84.781 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10285 | 0 | 2056.308 | 2.062 | 3.777 | 15.495 | 81.871 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9932 | 0 | 1985.792 | 2.081 | 4.056 | 16.232 | 81.961 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6179 | 0 | 1235.092 | 3.514 | 6.03 | 19.926 | 124.543 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.602 | 1910 | 0 | 381.242 | 13.084 | 14.785 | 15.384 | 87.172 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6679 | 0 | 1335.05 | 3.211 | 5.483 | 18.809 | 80.719 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.005 | 6870 | 0 | 1373.215 | 3.055 | 5.802 | 18.845 | 80.719 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 4146 | 0 | 828.43 | 5.766 | 8.91 | 10.909 | 131.098 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.095 | 5.05 | 1000 | 0 | 196.253 | 25.334 | 28.642 | 32.312 | 86.254 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.004 | 4207 | 0 | 840.328 | 5.78 | 7.408 | 8.173 | 88.695 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 4509 | 0 | 900.93 | 5.32 | 7.001 | 7.638 | 88.695 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.413 | 51.635 | 360 | 0 | 7.002 | 2570.311 | 2578.288 | 2581.478 | 107.184 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.244 | 34.411 | 240 | 0 | 7.009 | 1710.916 | 1721.186 | 1724.391 | 107.309 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.693 | 25.751 | 180 | 0 | 7.006 | 1283.994 | 1291.919 | 1293.07 | 112.508 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.126 | 17.172 | 120 | 0 | 7.007 | 856.076 | 863.877 | 865.511 | 112.508 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.306 | 14.436 | 100 | 0 | 6.99 | 840.707 | 855.602 | 858.282 | 112.574 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.572 | 8.602 | 60 | 0 | 7.0 | 427.882 | 432.862 | 433.815 | 112.574 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.689 | 5.735 | 40 | 0 | 7.031 | 283.621 | 289.296 | 289.655 | 112.578 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.004 | 1244 | 0 | 248.734 | 3.998 | 4.26 | 4.399 | 114.891 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.012 | 2.011 | 383 | 0 | 76.417 | 13.093 | 13.373 | 13.481 | 114.953 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.012 | 2.016 | 303 | 0 | 60.454 | 16.539 | 16.783 | 17.043 | 114.953 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.028 | 2.019 | 95 | 0 | 18.894 | 52.889 | 53.161 | 53.259 | 114.953 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.03 | 2.013 | 50 | 0 | 9.94 | 100.53 | 100.806 | 100.91 | 114.953 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.019 | 2.007 | 25 | 0 | 4.981 | 200.676 | 200.829 | 200.846 | 114.953 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 33147 | 0 | 6628.682 | 0.714 | 0.979 | 1.25 | 69.043 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.0 | 2.001 | 32139 | 0 | 6427.172 | 0.738 | 1.016 | 1.297 | 69.367 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 32752 | 0 | 6549.708 | 0.721 | 1.034 | 1.308 | 69.621 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 32157 | 0 | 6430.538 | 0.733 | 1.069 | 1.348 | 69.98 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.0 | 2.001 | 32506 | 0 | 6500.571 | 0.728 | 1.01 | 1.317 | 72.426 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 27334 | 0 | 5465.878 | 0.878 | 1.178 | 1.465 | 72.203 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.0 | 31622 | 0 | 6323.591 | 0.744 | 1.07 | 1.446 | 72.273 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.0 | 2.001 | 30727 | 0 | 6144.873 | 0.764 | 1.138 | 1.497 | 72.93 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 22100 | 0 | 4419.3 | 1.083 | 1.461 | 1.734 | 80.727 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 11249 | 0 | 2248.913 | 2.172 | 2.754 | 3.095 | 79.25 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21976 | 0 | 4394.439 | 1.088 | 1.473 | 1.718 | 85.316 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.025 | 23080 | 0 | 4615.147 | 0.999 | 1.383 | 1.671 | 74.309 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13394 | 0 | 2678.043 | 1.598 | 2.933 | 5.069 | 103.18 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 5987 | 0 | 1196.726 | 4.133 | 4.955 | 5.356 | 82.699 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13774 | 0 | 2754.078 | 1.564 | 2.774 | 4.895 | 74.77 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13720 | 0 | 2743.373 | 1.549 | 2.946 | 4.439 | 74.582 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 9340 | 0 | 1867.432 | 2.231 | 4.225 | 18.429 | 120.762 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 3573 | 0 | 713.756 | 6.959 | 8.071 | 8.561 | 85.078 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.011 | 9718 | 0 | 1942.922 | 2.12 | 4.11 | 17.557 | 81.633 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.002 | 10289 | 0 | 2056.095 | 2.009 | 4.024 | 16.351 | 81.695 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 6393 | 0 | 1277.988 | 3.406 | 5.652 | 19.882 | 151.648 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.012 | 2.511 | 1919 | 0 | 382.916 | 12.956 | 14.796 | 16.06 | 89.527 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6778 | 0 | 1354.85 | 3.167 | 5.326 | 19.226 | 82.602 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 6881 | 0 | 1375.556 | 3.032 | 5.868 | 19.682 | 82.602 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.006 | 3930 | 0 | 785.346 | 6.301 | 8.222 | 9.906 | 102.469 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.174 | 4.979 | 1000 | 0 | 193.275 | 25.813 | 28.896 | 33.183 | 88.625 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 4416 | 0 | 882.174 | 5.585 | 6.845 | 7.549 | 87.16 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 4734 | 0 | 945.894 | 5.173 | 6.575 | 7.223 | 87.16 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.416 | 51.596 | 360 | 0 | 7.002 | 2570.051 | 2581.695 | 2586.191 | 102.906 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.311 | 34.372 | 240 | 0 | 6.995 | 1715.229 | 1724.251 | 1728.638 | 110.09 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.718 | 25.806 | 180 | 0 | 6.999 | 1285.342 | 1294.303 | 1297.113 | 110.66 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.118 | 17.184 | 120 | 0 | 7.01 | 855.047 | 862.501 | 863.417 | 110.785 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.33 | 14.362 | 100 | 0 | 6.978 | 838.291 | 857.189 | 860.221 | 110.852 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.571 | 8.587 | 60 | 0 | 7.0 | 428.364 | 432.771 | 434.027 | 110.852 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.68 | 5.715 | 40 | 0 | 7.042 | 283.652 | 287.004 | 288.335 | 110.852 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.003 | 1292 | 0 | 258.239 | 3.971 | 4.293 | 4.507 | 115.23 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.011 | 376 | 0 | 75.176 | 13.324 | 13.548 | 13.742 | 117.121 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.011 | 296 | 0 | 59.188 | 16.884 | 17.219 | 17.458 | 117.809 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.045 | 2.046 | 94 | 0 | 18.631 | 53.609 | 53.922 | 54.034 | 120.371 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.035 | 2.017 | 50 | 0 | 9.93 | 100.651 | 100.898 | 100.962 | 120.371 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.021 | 2.008 | 25 | 0 | 4.979 | 200.772 | 201.045 | 201.083 | 120.371 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 32110 | 0 | 6421.318 | 0.732 | 1.034 | 1.369 | 70.703 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31290 | 0 | 6257.303 | 0.752 | 1.074 | 1.43 | 70.98 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31348 | 0 | 6268.86 | 0.743 | 1.107 | 1.463 | 71.121 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30472 | 0 | 6093.613 | 0.763 | 1.152 | 1.511 | 71.445 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 29958 | 0 | 5990.952 | 0.777 | 1.184 | 1.566 | 73.07 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 25721 | 0 | 5143.321 | 0.925 | 1.306 | 1.706 | 73.375 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31170 | 0 | 6233.314 | 0.753 | 1.077 | 1.497 | 73.453 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30269 | 0 | 6053.107 | 0.775 | 1.126 | 1.541 | 74.461 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21938 | 0 | 4386.783 | 1.094 | 1.455 | 1.729 | 84.031 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 11215 | 0 | 2242.321 | 2.186 | 2.765 | 3.09 | 78.883 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21859 | 0 | 4371.148 | 1.094 | 1.465 | 1.777 | 82.734 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.026 | 2.032 | 22292 | 0 | 4435.069 | 0.79 | 1.295 | 1.886 | 73.793 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13265 | 0 | 2652.326 | 1.643 | 2.771 | 4.342 | 103.207 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 5701 | 0 | 1139.44 | 4.342 | 5.262 | 5.65 | 84.508 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 13108 | 0 | 2620.714 | 1.614 | 3.011 | 5.305 | 78.332 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13557 | 0 | 2710.813 | 1.578 | 2.822 | 4.972 | 78.457 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.002 | 8696 | 0 | 1737.843 | 2.401 | 4.453 | 20.536 | 121.141 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 3214 | 0 | 642.062 | 7.77 | 9.038 | 9.581 | 88.285 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 9327 | 0 | 1864.307 | 2.231 | 4.078 | 19.571 | 80.055 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 9137 | 0 | 1826.709 | 2.249 | 4.115 | 20.561 | 80.141 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 5495 | 0 | 1097.743 | 3.941 | 6.486 | 23.323 | 141.527 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.013 | 2.881 | 1752 | 0 | 349.493 | 14.264 | 16.331 | 17.155 | 95.539 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 5839 | 0 | 1167.187 | 3.609 | 6.322 | 23.226 | 91.375 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 6105 | 0 | 1219.533 | 3.448 | 5.944 | 22.595 | 91.375 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 3359 | 0 | 671.088 | 7.366 | 8.935 | 9.636 | 105.617 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.567 | 5.386 | 1000 | 0 | 179.627 | 27.784 | 30.638 | 32.099 | 98.629 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.005 | 3377 | 0 | 674.421 | 7.388 | 8.801 | 9.293 | 92.457 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.007 | 3751 | 0 | 749.483 | 6.6 | 8.028 | 8.55 | 92.457 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.498 | 51.694 | 360 | 0 | 6.991 | 2573.543 | 2590.081 | 2596.621 | 109.93 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.276 | 34.403 | 240 | 0 | 7.002 | 1713.766 | 1726.651 | 1729.378 | 118.109 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.706 | 25.806 | 180 | 0 | 7.002 | 1285.346 | 1294.585 | 1300.714 | 118.109 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.136 | 17.161 | 120 | 0 | 7.003 | 856.627 | 866.956 | 869.402 | 115.34 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.331 | 14.389 | 100 | 0 | 6.978 | 801.656 | 853.478 | 858.929 | 115.656 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.568 | 8.598 | 60 | 0 | 7.003 | 428.545 | 433.706 | 434.873 | 115.719 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.684 | 5.705 | 40 | 0 | 7.037 | 283.373 | 287.299 | 288.717 | 115.719 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.004 | 1188 | 0 | 237.569 | 4.192 | 4.447 | 4.632 | 120.887 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.013 | 2.006 | 362 | 0 | 72.213 | 13.854 | 14.159 | 14.296 | 123.906 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.016 | 2.01 | 292 | 0 | 58.213 | 17.16 | 17.419 | 17.541 | 123.906 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.049 | 2.008 | 93 | 0 | 18.419 | 54.263 | 54.515 | 54.632 | 123.906 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.026 | 2.014 | 50 | 0 | 9.948 | 100.457 | 100.709 | 100.878 | 123.973 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.014 | 2.005 | 25 | 0 | 4.986 | 200.498 | 200.703 | 200.715 | 123.973 | 20 |

## Caveats

- This harness uses a built-in Ruby HTTP client, so it is a practical local simulation rather than a replacement for wrk/wrk2.
- Latency is closed-loop request latency. Use a constant-rate load tool before making production tail-latency claims.
- RSS sampling depends on `ps`; sandboxed environments may mark memory metrics unavailable.
- GC deltas are reported only when before/after probes hit the same worker. Puma cluster rows keep raw sampled metrics but leave aggregate GC deltas blank until per-worker aggregation exists.
- Compare absolute values first. Percent deltas are only meaningful with the raw latency, throughput, CPU, RSS, and GC numbers beside them.
