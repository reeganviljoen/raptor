# Puma vs Raptor Simulation

Run ID: `20261207-032402`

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
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.114 | 16.112 | 1000 | 0 | 62.057 | 40.999 | 41.894 | 42.31 | 29.754 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.102 | 1000 | 0 | 62.085 | 40.988 | 41.849 | 42.208 | 30.078 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.098 | 1000 | 0 | 62.086 | 40.988 | 41.853 | 42.149 | 30.207 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.128 | 16.101 | 1000 | 0 | 62.005 | 40.993 | 41.934 | 42.574 | 30.336 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.176 | 16.124 | 1000 | 0 | 61.82 | 41.006 | 41.959 | 42.307 | 30.336 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.14 | 16.125 | 1000 | 0 | 61.956 | 41.003 | 41.995 | 42.583 | 30.336 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.112 | 1000 | 0 | 62.085 | 40.99 | 41.888 | 42.151 | 30.348 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.087 | 1000 | 0 | 62.08 | 40.991 | 41.865 | 42.339 | 31.281 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.635 | 12.473 | 1000 | 0 | 79.143 | 40.973 | 41.592 | 42.084 | 31.313 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.177 | 12.365 | 1000 | 0 | 82.124 | 40.977 | 41.964 | 42.357 | 31.355 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.001 | 20472 | 0 | 4093.606 | 0.696 | 1.15 | 7.973 | 31.543 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.246 | 13.366 | 1000 | 0 | 75.497 | 40.981 | 41.927 | 42.314 | 43.277 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.053 | 8.608 | 1000 | 0 | 90.476 | 40.989 | 41.995 | 42.845 | 43.277 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.044 | 10.944 | 1000 | 0 | 99.562 | 40.966 | 42.007 | 42.869 | 43.277 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 14280 | 0 | 2854.984 | 0.927 | 1.534 | 41.05 | 43.277 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.538 | 12.377 | 1000 | 0 | 79.756 | 41.589 | 42.556 | 43.132 | 56.035 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.464 | 11.255 | 1000 | 0 | 87.23 | 41.637 | 42.591 | 43.969 | 56.035 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.84 | 10.776 | 1000 | 0 | 84.457 | 41.675 | 42.458 | 43.749 | 51.844 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.002 | 9459 | 0 | 1890.832 | 1.405 | 2.582 | 10.044 | 52.719 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.843 | 13.804 | 1000 | 0 | 77.866 | 41.943 | 43.131 | 44.623 | 63.027 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.935 | 14.051 | 1000 | 0 | 71.76 | 41.986 | 43.174 | 44.889 | 59.137 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.917 | 14.235 | 1000 | 0 | 71.857 | 41.976 | 43.132 | 44.702 | 59.137 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.003 | 6220 | 0 | 1243.279 | 2.14 | 4.049 | 12.218 | 59.844 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.102 | 14.833 | 1000 | 0 | 66.219 | 42.995 | 44.945 | 47.141 | 71.875 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.354 | 15.329 | 1000 | 0 | 69.665 | 43.091 | 45.596 | 48.613 | 67.945 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.985 | 14.649 | 1000 | 0 | 71.507 | 43.078 | 45.442 | 46.728 | 67.945 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.006 | 4293 | 0 | 857.614 | 3.39 | 4.827 | 13.765 | 72.988 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.862 | 15.903 | 1000 | 0 | 63.045 | 44.199 | 47.003 | 49.204 | 87.5 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.016 | 28.787 | 363 | 0 | 12.51 | 241.866 | 243.536 | 19617.9 | 87.914 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.421 | 19.189 | 243 | 0 | 12.512 | 241.82 | 242.888 | 12799.445 | 87.938 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.622 | 14.397 | 183 | 0 | 12.515 | 241.732 | 242.568 | 10027.163 | 87.949 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.834 | 9.596 | 123 | 0 | 12.507 | 241.845 | 242.564 | 5233.684 | 87.977 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.834 | 9.595 | 103 | 0 | 10.474 | 241.884 | 242.449 | 5135.695 | 87.977 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 4.797 | 63 | 0 | 12.503 | 241.847 | 242.432 | 242.54 | 87.977 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 4.801 | 42 | 0 | 8.339 | 241.666 | 242.312 | 242.356 | 87.98 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.009 | 2.02 | 122 | 0 | 24.356 | 41.981 | 42.73 | 42.973 | 87.984 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.033 | 2.016 | 111 | 0 | 22.055 | 46.867 | 47.29 | 47.845 | 88.004 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.038 | 98 | 0 | 19.573 | 51.309 | 52.145 | 52.486 | 88.043 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.076 | 55 | 0 | 10.985 | 91.874 | 92.238 | 92.457 | 88.086 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.069 | 2.089 | 36 | 0 | 7.102 | 141.926 | 142.403 | 142.782 | 88.105 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 2.379 | 21 | 0 | 4.168 | 241.922 | 242.058 | 242.118 | 88.109 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.099 | 1000 | 0 | 62.051 | 40.988 | 41.879 | 42.238 | 29.5 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.121 | 16.105 | 1000 | 0 | 62.031 | 40.992 | 41.933 | 42.277 | 30.184 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.139 | 16.114 | 1000 | 0 | 61.961 | 41.017 | 41.939 | 42.482 | 30.254 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.095 | 1000 | 0 | 62.063 | 40.991 | 41.878 | 42.143 | 30.34 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.123 | 1000 | 0 | 62.071 | 40.996 | 41.916 | 42.167 | 30.352 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.121 | 16.109 | 1000 | 0 | 62.031 | 40.993 | 41.849 | 42.244 | 30.352 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.129 | 1000 | 0 | 62.081 | 40.992 | 41.916 | 42.226 | 30.375 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.147 | 16.093 | 1000 | 0 | 61.932 | 40.991 | 41.843 | 42.215 | 30.996 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.994 | 12.643 | 1000 | 0 | 71.461 | 40.983 | 41.863 | 42.069 | 31.051 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.641 | 12.646 | 1000 | 0 | 79.107 | 40.971 | 41.754 | 42.122 | 31.223 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.001 | 20306 | 0 | 4060.509 | 0.701 | 1.174 | 4.687 | 31.77 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.791 | 12.656 | 1000 | 0 | 72.514 | 40.984 | 41.91 | 42.239 | 41.387 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.353 | 11.817 | 1000 | 0 | 96.586 | 40.953 | 41.938 | 42.932 | 41.387 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.123 | 11.828 | 1000 | 0 | 89.905 | 40.981 | 42.056 | 42.691 | 41.387 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.036 | 2.023 | 13404 | 0 | 2661.847 | 0.967 | 1.715 | 41.096 | 37.691 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.05 | 11.529 | 1000 | 0 | 82.988 | 41.079 | 42.232 | 43.033 | 50.742 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.729 | 11.396 | 1000 | 0 | 85.258 | 41.739 | 42.702 | 44.54 | 48.668 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.0 | 10.943 | 1000 | 0 | 90.905 | 41.774 | 42.61 | 43.207 | 48.668 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 10049 | 0 | 2008.925 | 1.351 | 2.226 | 10.391 | 48.668 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.745 | 14.179 | 1000 | 0 | 72.753 | 41.956 | 42.955 | 44.045 | 59.945 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.06 | 14.599 | 1000 | 0 | 76.568 | 41.962 | 43.239 | 44.783 | 58.77 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.061 | 14.475 | 1000 | 0 | 71.121 | 41.97 | 43.051 | 44.08 | 58.77 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.003 | 6724 | 0 | 1343.643 | 2.007 | 3.523 | 11.364 | 58.77 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.611 | 15.381 | 1000 | 0 | 68.44 | 42.926 | 44.399 | 46.342 | 68.504 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.51 | 14.62 | 1000 | 0 | 68.918 | 43.055 | 45.984 | 48.109 | 66.539 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.218 | 15.272 | 1000 | 0 | 70.334 | 42.997 | 45.448 | 48.34 | 66.539 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.006 | 4098 | 0 | 818.722 | 3.492 | 5.253 | 13.871 | 68.543 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.141 | 16.159 | 1000 | 0 | 61.956 | 44.183 | 47.756 | 49.934 | 82.355 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.005 | 28.79 | 363 | 0 | 12.515 | 241.813 | 243.133 | 19609.414 | 82.602 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.426 | 19.179 | 243 | 0 | 12.509 | 241.844 | 242.669 | 12807.432 | 82.633 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.63 | 14.4 | 183 | 0 | 12.508 | 241.849 | 242.516 | 10031.565 | 82.641 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.835 | 9.592 | 123 | 0 | 12.507 | 241.821 | 242.836 | 5236.97 | 82.648 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.828 | 9.596 | 103 | 0 | 10.48 | 241.756 | 242.451 | 5134.17 | 82.652 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 4.797 | 63 | 0 | 12.506 | 241.761 | 242.708 | 243.245 | 82.656 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 4.793 | 42 | 0 | 8.339 | 241.82 | 242.367 | 242.546 | 82.66 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.008 | 2.023 | 122 | 0 | 24.361 | 41.985 | 42.501 | 42.859 | 82.66 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.023 | 2.012 | 111 | 0 | 22.099 | 46.907 | 47.156 | 47.31 | 82.688 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.016 | 2.039 | 98 | 0 | 19.537 | 51.751 | 52.157 | 52.389 | 82.695 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.008 | 2.071 | 55 | 0 | 10.982 | 91.89 | 92.295 | 92.336 | 82.727 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.056 | 2.089 | 36 | 0 | 7.12 | 141.774 | 142.117 | 142.234 | 82.727 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 2.377 | 21 | 0 | 4.17 | 241.797 | 242.129 | 242.304 | 82.73 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.102 | 16.089 | 1000 | 0 | 62.106 | 40.993 | 41.864 | 42.124 | 29.855 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.098 | 1000 | 0 | 62.062 | 40.995 | 41.912 | 42.2 | 29.895 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.098 | 16.099 | 1000 | 0 | 62.119 | 40.988 | 41.726 | 42.018 | 30.285 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.107 | 1000 | 0 | 62.086 | 40.989 | 41.773 | 42.138 | 30.371 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.09 | 1000 | 0 | 62.062 | 40.993 | 41.853 | 42.229 | 30.402 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.117 | 16.092 | 1000 | 0 | 62.047 | 40.991 | 41.954 | 42.166 | 30.449 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.098 | 16.088 | 1000 | 0 | 62.12 | 40.993 | 41.818 | 42.119 | 30.477 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.1 | 16.101 | 1000 | 0 | 62.113 | 40.987 | 41.885 | 42.102 | 31.512 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.695 | 11.704 | 1000 | 0 | 78.769 | 40.98 | 41.814 | 42.234 | 31.512 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.453 | 13.161 | 1000 | 0 | 74.332 | 40.978 | 41.942 | 42.124 | 31.512 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.001 | 20867 | 0 | 4172.589 | 0.684 | 1.119 | 3.727 | 31.789 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.384 | 14.29 | 1000 | 0 | 74.717 | 40.981 | 41.972 | 42.601 | 42.254 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 9.773 | 7.897 | 1001 | 0 | 102.428 | 40.953 | 42.034 | 42.994 | 42.254 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.324 | 8.654 | 1000 | 0 | 88.309 | 40.966 | 41.941 | 42.562 | 42.254 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 13106 | 0 | 2619.905 | 0.995 | 1.764 | 40.791 | 42.254 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.63 | 11.954 | 1000 | 0 | 79.175 | 41.147 | 42.265 | 43.141 | 54.016 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.346 | 10.74 | 1000 | 0 | 88.134 | 41.695 | 42.549 | 44.196 | 47.926 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.825 | 11.838 | 1000 | 0 | 84.565 | 41.611 | 42.469 | 43.773 | 47.926 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 9514 | 0 | 1901.882 | 1.393 | 2.556 | 11.624 | 48.301 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.78 | 13.453 | 1000 | 0 | 72.567 | 41.949 | 42.997 | 44.217 | 58.57 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.966 | 13.665 | 1000 | 0 | 71.602 | 41.969 | 43.012 | 44.477 | 58.57 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.741 | 13.353 | 1000 | 0 | 72.777 | 41.993 | 43.351 | 45.184 | 58.57 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.003 | 6118 | 0 | 1222.703 | 2.143 | 4.154 | 13.64 | 58.609 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.323 | 14.386 | 1000 | 0 | 69.819 | 42.992 | 45.07 | 46.433 | 71.883 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.895 | 14.396 | 1000 | 0 | 71.969 | 43.005 | 45.431 | 48.285 | 71.883 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.478 | 14.921 | 1000 | 0 | 74.197 | 43.185 | 46.511 | 48.895 | 71.883 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.006 | 3820 | 0 | 763.045 | 3.81 | 5.284 | 10.199 | 73.887 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.988 | 15.748 | 1000 | 0 | 62.548 | 44.815 | 47.736 | 49.927 | 82.402 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.024 | 28.803 | 363 | 0 | 12.507 | 241.878 | 243.357 | 19619.267 | 82.656 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.425 | 19.207 | 243 | 0 | 12.51 | 241.832 | 242.975 | 12809.93 | 82.676 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.631 | 14.397 | 183 | 0 | 12.507 | 241.83 | 242.652 | 10028.622 | 82.691 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.84 | 9.604 | 123 | 0 | 12.5 | 241.873 | 242.375 | 5236.881 | 82.695 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.839 | 9.602 | 103 | 0 | 10.469 | 241.867 | 242.722 | 5136.635 | 82.699 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 4.802 | 63 | 0 | 12.506 | 241.72 | 242.392 | 242.777 | 82.699 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.04 | 4.802 | 42 | 0 | 8.333 | 241.766 | 242.726 | 243.012 | 82.699 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.015 | 2.024 | 122 | 0 | 24.328 | 41.979 | 42.817 | 43.686 | 82.699 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.041 | 2.025 | 112 | 0 | 22.218 | 45.935 | 47.2 | 47.818 | 82.703 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 2.039 | 98 | 0 | 19.45 | 51.91 | 52.137 | 52.725 | 82.754 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.019 | 2.075 | 55 | 0 | 10.959 | 91.981 | 92.438 | 92.777 | 82.758 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.072 | 2.092 | 36 | 0 | 7.098 | 141.942 | 142.494 | 142.747 | 82.758 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.041 | 2.38 | 21 | 0 | 4.166 | 241.928 | 242.263 | 242.911 | 82.762 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 29362 | 0 | 5871.482 | 0.796 | 1.23 | 1.518 | 64.621 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 28728 | 0 | 5744.78 | 0.815 | 1.273 | 1.54 | 64.734 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 29054 | 0 | 5810.145 | 0.8 | 1.281 | 1.567 | 64.313 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 28971 | 0 | 5793.467 | 0.8 | 1.295 | 1.61 | 65.633 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 29022 | 0 | 5803.537 | 0.803 | 1.268 | 1.566 | 67.477 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 24292 | 0 | 4857.505 | 0.972 | 1.508 | 1.806 | 66.488 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 28899 | 0 | 5779.111 | 0.808 | 1.249 | 1.593 | 70.602 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 27740 | 0 | 5547.032 | 0.838 | 1.335 | 1.709 | 71.633 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20592 | 0 | 4117.696 | 1.156 | 1.615 | 1.931 | 82.625 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10494 | 0 | 2097.975 | 2.327 | 3.009 | 3.371 | 73.641 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20578 | 0 | 4114.637 | 1.155 | 1.626 | 2.0 | 81.809 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.022 | 20519 | 0 | 4103.157 | 0.636 | 1.269 | 40.735 | 71.793 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 13345 | 0 | 2667.865 | 1.702 | 2.652 | 4.008 | 109.133 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 5453 | 0 | 1089.822 | 4.552 | 5.423 | 5.834 | 78.258 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13014 | 0 | 2602.131 | 1.727 | 2.799 | 4.899 | 76.879 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 13515 | 0 | 2702.432 | 1.651 | 2.735 | 4.17 | 76.941 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8898 | 0 | 1778.938 | 2.435 | 4.518 | 13.317 | 121.707 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.007 | 3179 | 0 | 634.875 | 7.841 | 9.021 | 9.562 | 81.68 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9238 | 0 | 1847.032 | 2.326 | 4.256 | 13.395 | 82.375 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 9610 | 0 | 1921.104 | 2.263 | 3.934 | 12.995 | 82.375 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.005 | 5850 | 0 | 1169.289 | 3.844 | 6.256 | 16.163 | 139.008 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.014 | 2.923 | 1702 | 0 | 339.432 | 14.661 | 16.639 | 17.574 | 84.441 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 6158 | 0 | 1230.963 | 3.598 | 5.938 | 16.109 | 85.586 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6409 | 0 | 1280.954 | 3.43 | 5.702 | 15.474 | 85.586 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3425 | 0 | 684.126 | 7.074 | 11.498 | 13.744 | 113.234 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.56 | 5.512 | 1000 | 0 | 179.866 | 27.78 | 30.713 | 32.393 | 88.391 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3869 | 0 | 772.931 | 6.312 | 7.87 | 8.791 | 87.758 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.006 | 4086 | 0 | 816.398 | 5.983 | 7.518 | 8.459 | 87.758 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.221 | 51.489 | 360 | 0 | 7.028 | 2560.664 | 2573.934 | 2577.619 | 106.926 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.136 | 34.315 | 240 | 0 | 7.031 | 1706.764 | 1720.911 | 1726.526 | 112.793 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.611 | 25.736 | 180 | 0 | 7.028 | 1280.067 | 1295.51 | 1299.671 | 112.801 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.068 | 17.146 | 120 | 0 | 7.031 | 853.264 | 865.919 | 866.56 | 112.805 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.226 | 14.296 | 100 | 0 | 7.029 | 826.724 | 854.304 | 856.534 | 112.871 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.527 | 8.576 | 60 | 0 | 7.037 | 426.04 | 436.591 | 437.213 | 112.871 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.675 | 5.723 | 40 | 0 | 7.049 | 282.962 | 290.514 | 292.375 | 112.871 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 3540 | 0 | 707.925 | 1.375 | 1.579 | 1.78 | 120.027 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.005 | 919 | 0 | 183.649 | 5.416 | 5.694 | 5.93 | 120.027 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.008 | 2.01 | 484 | 0 | 96.639 | 10.304 | 10.551 | 10.759 | 122.531 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.005 | 2.027 | 99 | 0 | 19.781 | 50.522 | 50.796 | 50.855 | 122.531 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.04 | 2.018 | 50 | 0 | 9.92 | 100.698 | 101.22 | 101.329 | 122.531 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.023 | 2.01 | 25 | 0 | 4.977 | 200.806 | 201.132 | 201.305 | 122.531 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30939 | 0 | 6187.131 | 0.763 | 1.11 | 1.365 | 64.855 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30165 | 0 | 6032.27 | 0.783 | 1.145 | 1.399 | 64.996 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30749 | 0 | 6148.998 | 0.765 | 1.146 | 1.392 | 65.297 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 29537 | 0 | 5906.579 | 0.79 | 1.238 | 1.537 | 65.516 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 29315 | 0 | 5862.312 | 0.799 | 1.224 | 1.52 | 73.227 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 24888 | 0 | 4976.925 | 0.956 | 1.406 | 1.715 | 72.414 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 29373 | 0 | 5873.963 | 0.798 | 1.219 | 1.539 | 73.469 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 28669 | 0 | 5733.068 | 0.814 | 1.264 | 1.601 | 74.488 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 20924 | 0 | 4184.037 | 1.142 | 1.57 | 1.952 | 98.355 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10851 | 0 | 2169.383 | 2.251 | 2.838 | 3.166 | 86.047 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21489 | 0 | 4297.113 | 1.112 | 1.516 | 1.799 | 98.777 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.022 | 2.031 | 20707 | 0 | 4123.62 | 0.627 | 1.218 | 40.756 | 82.008 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14099 | 0 | 2819.097 | 1.592 | 2.761 | 3.818 | 108.41 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 5795 | 0 | 1158.032 | 4.274 | 5.076 | 5.448 | 92.742 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14324 | 0 | 2864.048 | 1.569 | 2.562 | 3.638 | 82.973 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14514 | 0 | 2902.093 | 1.545 | 2.523 | 3.577 | 83.285 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9755 | 0 | 1950.199 | 2.248 | 3.985 | 13.189 | 138.055 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.007 | 3296 | 0 | 658.308 | 7.556 | 8.733 | 9.18 | 99.406 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10302 | 0 | 2059.778 | 2.135 | 3.505 | 13.258 | 92.684 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.002 | 9923 | 0 | 1982.013 | 2.185 | 3.799 | 13.39 | 92.691 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6146 | 0 | 1228.393 | 3.621 | 6.049 | 15.861 | 170.738 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.73 | 1808 | 0 | 360.869 | 13.814 | 15.611 | 16.342 | 101.84 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6720 | 0 | 1343.316 | 3.349 | 4.967 | 15.469 | 94.793 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 6836 | 0 | 1366.38 | 3.226 | 5.228 | 15.535 | 94.801 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3515 | 0 | 702.132 | 6.94 | 11.653 | 13.372 | 170.086 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.154 | 5.12 | 1000 | 0 | 194.042 | 25.662 | 29.351 | 32.152 | 107.797 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 4141 | 0 | 827.315 | 5.964 | 7.141 | 7.673 | 100.961 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4731 | 0 | 945.386 | 5.176 | 6.301 | 6.945 | 100.965 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.23 | 51.476 | 360 | 0 | 7.027 | 2558.238 | 2584.847 | 2594.901 | 123.973 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.153 | 34.312 | 240 | 0 | 7.027 | 1706.837 | 1721.417 | 1732.599 | 124.039 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.6 | 25.742 | 180 | 0 | 7.031 | 1278.414 | 1306.282 | 1319.67 | 124.047 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.076 | 17.162 | 120 | 0 | 7.027 | 851.411 | 873.421 | 880.567 | 120.176 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.28 | 14.335 | 100 | 0 | 7.003 | 768.432 | 860.262 | 864.409 | 120.242 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.531 | 8.585 | 60 | 0 | 7.034 | 426.372 | 438.766 | 443.123 | 120.242 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.667 | 5.661 | 40 | 0 | 7.058 | 282.661 | 287.835 | 289.929 | 120.246 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 3510 | 0 | 701.882 | 1.383 | 1.588 | 1.734 | 128.57 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.002 | 910 | 0 | 181.955 | 5.458 | 5.751 | 5.942 | 128.57 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.006 | 2.003 | 484 | 0 | 96.675 | 10.296 | 10.57 | 10.903 | 128.57 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.009 | 2.028 | 99 | 0 | 19.764 | 50.54 | 50.756 | 50.867 | 128.57 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.042 | 2.019 | 50 | 0 | 9.917 | 100.778 | 100.985 | 101.082 | 128.57 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.022 | 2.01 | 25 | 0 | 4.978 | 200.761 | 201.086 | 201.167 | 128.57 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 29929 | 0 | 5985.026 | 0.784 | 1.195 | 1.461 | 65.141 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30286 | 0 | 6056.147 | 0.781 | 1.133 | 1.368 | 66.684 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.0 | 30962 | 0 | 6191.756 | 0.762 | 1.125 | 1.354 | 66.418 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30303 | 0 | 6059.777 | 0.775 | 1.174 | 1.452 | 66.32 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30087 | 0 | 6016.58 | 0.783 | 1.168 | 1.43 | 67.805 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 25464 | 0 | 5092.068 | 0.938 | 1.35 | 1.581 | 67.133 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 29443 | 0 | 5887.811 | 0.796 | 1.214 | 1.557 | 70.82 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 28775 | 0 | 5754.218 | 0.814 | 1.234 | 1.641 | 71.977 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21761 | 0 | 4351.487 | 1.103 | 1.479 | 1.75 | 83.41 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 11002 | 0 | 2199.452 | 2.218 | 2.811 | 3.109 | 74.879 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21635 | 0 | 4326.34 | 1.109 | 1.503 | 1.793 | 82.23 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.029 | 2.03 | 22487 | 0 | 4471.746 | 0.749 | 1.215 | 1.784 | 69.941 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13597 | 0 | 2718.642 | 1.64 | 2.738 | 4.314 | 113.359 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 5702 | 0 | 1139.61 | 4.336 | 5.194 | 5.567 | 78.41 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 13808 | 0 | 2760.657 | 1.598 | 2.757 | 4.899 | 73.207 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14342 | 0 | 2867.713 | 1.545 | 2.683 | 4.093 | 73.02 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 9511 | 0 | 1901.531 | 2.273 | 4.184 | 14.092 | 121.336 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.006 | 3317 | 0 | 662.303 | 7.495 | 8.676 | 9.154 | 83.77 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9814 | 0 | 1961.829 | 2.164 | 4.105 | 13.6 | 77.031 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9979 | 0 | 1994.913 | 2.144 | 3.811 | 14.006 | 77.035 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 6189 | 0 | 1236.75 | 3.561 | 6.008 | 16.859 | 142.355 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.011 | 2.74 | 1790 | 0 | 357.204 | 13.95 | 15.753 | 16.461 | 84.934 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6581 | 0 | 1315.443 | 3.355 | 5.305 | 16.65 | 83.832 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7062 | 0 | 1411.702 | 3.072 | 5.09 | 15.878 | 83.832 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.007 | 3520 | 0 | 703.243 | 6.826 | 11.757 | 13.526 | 133.328 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.254 | 5.145 | 1000 | 0 | 190.33 | 26.224 | 29.298 | 32.173 | 89.754 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4300 | 0 | 859.273 | 5.735 | 6.709 | 7.183 | 88.855 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4835 | 0 | 966.252 | 5.04 | 6.273 | 7.136 | 89.113 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.247 | 51.483 | 360 | 0 | 7.025 | 2558.742 | 2600.246 | 2619.475 | 104.543 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.163 | 34.341 | 240 | 0 | 7.025 | 1705.14 | 1734.809 | 1747.609 | 114.047 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.619 | 25.767 | 180 | 0 | 7.026 | 1280.417 | 1292.533 | 1305.107 | 114.055 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.084 | 17.175 | 120 | 0 | 7.024 | 853.488 | 868.134 | 870.41 | 114.121 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.294 | 14.399 | 100 | 0 | 6.996 | 782.838 | 855.332 | 857.207 | 114.121 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.545 | 8.597 | 60 | 0 | 7.021 | 426.963 | 437.218 | 439.4 | 114.125 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.685 | 5.733 | 40 | 0 | 7.036 | 284.527 | 289.503 | 291.38 | 114.188 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.0 | 3476 | 0 | 695.039 | 1.397 | 1.602 | 1.809 | 126.695 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.005 | 2.002 | 909 | 0 | 181.611 | 5.464 | 5.75 | 6.008 | 128.758 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.011 | 479 | 0 | 95.742 | 10.389 | 10.716 | 10.881 | 131.332 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.039 | 2.042 | 99 | 0 | 19.646 | 50.806 | 51.279 | 51.458 | 131.332 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.046 | 2.021 | 50 | 0 | 9.909 | 100.86 | 101.128 | 101.268 | 131.332 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.023 | 2.011 | 25 | 0 | 4.977 | 200.817 | 201.224 | 201.248 | 131.332 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.162 | 16.184 | 1000 | 0 | 61.874 | 41.043 | 42.027 | 42.53 | 29.219 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.172 | 16.194 | 1000 | 0 | 61.836 | 41.054 | 42.033 | 42.585 | 29.598 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.154 | 16.174 | 1000 | 0 | 61.903 | 41.025 | 42.049 | 42.69 | 29.656 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.177 | 16.178 | 1000 | 0 | 61.815 | 41.03 | 42.027 | 42.632 | 29.762 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.141 | 16.146 | 1000 | 0 | 61.954 | 41.002 | 41.942 | 42.278 | 29.852 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.144 | 16.147 | 1000 | 0 | 61.942 | 41.014 | 41.951 | 42.338 | 29.852 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.149 | 16.144 | 1000 | 0 | 61.925 | 41.025 | 41.968 | 42.391 | 29.859 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.144 | 16.158 | 1000 | 0 | 61.941 | 41.002 | 41.975 | 42.476 | 30.422 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.334 | 12.745 | 1000 | 0 | 88.231 | 40.963 | 41.958 | 42.323 | 30.422 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.57 | 10.813 | 1000 | 0 | 79.553 | 40.966 | 41.84 | 42.248 | 30.465 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.001 | 20609 | 0 | 4121.086 | 0.684 | 1.192 | 5.245 | 30.867 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.753 | 12.78 | 1000 | 0 | 72.711 | 40.982 | 41.942 | 42.484 | 34.582 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.161 | 9.439 | 1000 | 0 | 98.419 | 40.948 | 41.942 | 42.867 | 34.582 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 9.059 | 10.724 | 1016 | 0 | 112.155 | 40.858 | 41.891 | 42.826 | 34.594 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.031 | 13395 | 0 | 2676.94 | 0.97 | 1.691 | 39.425 | 34.961 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.651 | 12.361 | 1000 | 0 | 85.829 | 41.066 | 42.22 | 43.098 | 40.172 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.134 | 11.659 | 1000 | 0 | 89.817 | 41.193 | 42.317 | 48.932 | 40.094 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.324 | 11.022 | 1000 | 0 | 81.141 | 41.56 | 42.676 | 43.501 | 40.094 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 9265 | 0 | 1852.202 | 1.402 | 2.67 | 15.287 | 40.168 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.759 | 13.173 | 1000 | 0 | 72.681 | 41.946 | 43.164 | 48.487 | 44.77 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.727 | 13.627 | 1000 | 0 | 72.847 | 41.966 | 42.99 | 44.316 | 44.297 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.922 | 13.786 | 1000 | 0 | 77.39 | 41.952 | 43.471 | 45.658 | 44.297 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.003 | 6454 | 0 | 1289.981 | 2.048 | 3.66 | 16.935 | 46.313 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.955 | 14.701 | 1000 | 0 | 66.867 | 42.854 | 44.004 | 45.091 | 52.621 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.426 | 12.881 | 1000 | 0 | 74.48 | 42.97 | 45.519 | 47.914 | 49.895 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.069 | 13.239 | 1000 | 0 | 76.519 | 42.968 | 44.991 | 46.472 | 49.895 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.006 | 4006 | 0 | 800.108 | 3.58 | 5.223 | 15.871 | 55.906 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.464 | 15.317 | 1000 | 0 | 64.668 | 44.327 | 48.654 | 56.449 | 63.297 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 28.99 | 28.776 | 363 | 0 | 12.522 | 241.677 | 242.623 | 19603.829 | 63.695 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.403 | 19.169 | 243 | 0 | 12.524 | 241.44 | 242.664 | 12797.972 | 63.707 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.618 | 14.377 | 183 | 0 | 12.519 | 241.637 | 242.864 | 10024.456 | 63.711 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.831 | 9.585 | 123 | 0 | 12.512 | 241.815 | 242.492 | 5233.7 | 63.715 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.834 | 9.595 | 103 | 0 | 10.474 | 241.908 | 242.503 | 5138.876 | 63.719 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 4.797 | 63 | 0 | 12.505 | 241.673 | 242.394 | 242.826 | 63.719 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.034 | 4.798 | 42 | 0 | 8.344 | 241.753 | 242.22 | 242.552 | 63.719 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.01 | 2.038 | 121 | 0 | 24.154 | 42.104 | 43.058 | 43.81 | 63.773 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.024 | 2.017 | 112 | 0 | 22.293 | 45.95 | 47.121 | 47.644 | 63.793 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.009 | 2.013 | 98 | 0 | 19.565 | 51.817 | 52.142 | 52.417 | 63.797 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.008 | 2.075 | 55 | 0 | 10.983 | 91.916 | 92.234 | 92.392 | 63.82 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.068 | 2.091 | 36 | 0 | 7.104 | 141.936 | 142.284 | 142.507 | 63.82 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.04 | 2.379 | 21 | 0 | 4.167 | 241.944 | 242.131 | 242.445 | 63.824 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.105 | 1000 | 0 | 62.084 | 40.989 | 41.879 | 42.261 | 30.801 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.103 | 16.089 | 1000 | 0 | 62.099 | 40.989 | 41.848 | 42.003 | 31.504 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.103 | 16.085 | 1000 | 0 | 62.099 | 40.988 | 41.809 | 42.079 | 31.594 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.095 | 16.087 | 1000 | 0 | 62.13 | 40.99 | 41.865 | 42.023 | 31.684 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.098 | 16.081 | 1000 | 0 | 62.119 | 40.986 | 41.862 | 42.189 | 31.734 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.106 | 16.086 | 1000 | 0 | 62.088 | 40.992 | 41.868 | 42.144 | 31.766 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.097 | 16.079 | 1000 | 0 | 62.122 | 40.987 | 41.704 | 42.094 | 31.797 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.079 | 1000 | 0 | 62.073 | 40.994 | 41.822 | 42.094 | 32.777 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.829 | 11.224 | 1000 | 0 | 84.536 | 40.973 | 41.518 | 42.098 | 32.777 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.209 | 11.307 | 1000 | 0 | 75.707 | 40.967 | 41.945 | 42.27 | 32.777 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.001 | 20818 | 0 | 4162.324 | 0.686 | 1.123 | 4.883 | 32.996 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.262 | 12.333 | 1000 | 0 | 75.404 | 40.978 | 41.912 | 42.081 | 42.434 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 9.05 | 8.777 | 1001 | 0 | 110.613 | 40.857 | 41.998 | 43.001 | 42.438 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 8.856 | 10.559 | 1000 | 0 | 112.914 | 40.877 | 41.881 | 42.353 | 42.438 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.003 | 13023 | 0 | 2603.776 | 0.978 | 1.752 | 41.511 | 42.449 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.236 | 11.934 | 1000 | 0 | 88.996 | 40.984 | 42.036 | 42.946 | 51.617 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 9.551 | 9.983 | 1001 | 0 | 104.81 | 40.967 | 42.249 | 43.915 | 49.492 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.824 | 12.168 | 1000 | 0 | 84.575 | 41.048 | 42.263 | 43.167 | 49.492 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.002 | 9415 | 0 | 1881.639 | 1.385 | 2.647 | 15.592 | 49.492 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.098 | 13.93 | 1000 | 0 | 82.656 | 41.911 | 43.108 | 44.38 | 56.121 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.082 | 12.51 | 1000 | 0 | 76.443 | 41.962 | 43.192 | 45.08 | 56.121 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.526 | 13.062 | 1000 | 0 | 79.836 | 41.963 | 43.257 | 44.871 | 56.121 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.003 | 5583 | 0 | 1115.767 | 2.254 | 4.777 | 18.288 | 57.691 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.405 | 14.42 | 1000 | 0 | 69.418 | 42.886 | 44.359 | 46.826 | 71.945 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.924 | 13.546 | 1000 | 0 | 77.377 | 42.95 | 45.515 | 47.665 | 58.77 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.599 | 13.017 | 1000 | 0 | 79.371 | 42.958 | 45.583 | 49.556 | 58.77 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.005 | 3750 | 0 | 748.952 | 3.835 | 5.531 | 10.981 | 64.781 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.349 | 15.57 | 1000 | 0 | 65.152 | 44.863 | 49.076 | 51.907 | 79.934 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.013 | 28.797 | 363 | 0 | 12.511 | 241.857 | 242.831 | 19618.362 | 80.359 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.432 | 19.19 | 243 | 0 | 12.505 | 241.862 | 242.981 | 12818.533 | 80.387 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.631 | 14.393 | 183 | 0 | 12.508 | 241.834 | 242.551 | 10029.514 | 80.391 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.835 | 9.596 | 123 | 0 | 12.506 | 241.85 | 242.743 | 5237.578 | 80.391 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.833 | 9.6 | 103 | 0 | 10.475 | 241.837 | 242.595 | 5134.983 | 80.395 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 4.797 | 63 | 0 | 12.504 | 241.828 | 242.486 | 242.733 | 80.395 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.041 | 4.801 | 42 | 0 | 8.331 | 241.858 | 242.386 | 242.436 | 80.395 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.012 | 2.011 | 121 | 0 | 24.142 | 42.103 | 43.084 | 43.64 | 80.406 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.045 | 2.042 | 112 | 0 | 22.198 | 45.986 | 47.031 | 47.772 | 80.422 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.027 | 2.026 | 98 | 0 | 19.496 | 51.832 | 52.412 | 52.872 | 80.441 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.014 | 2.07 | 55 | 0 | 10.968 | 91.925 | 92.188 | 92.373 | 80.453 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.068 | 2.09 | 36 | 0 | 7.103 | 141.93 | 142.213 | 142.616 | 80.457 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 2.379 | 21 | 0 | 4.167 | 241.895 | 242.415 | 242.476 | 80.477 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.122 | 16.182 | 1000 | 0 | 62.026 | 40.996 | 41.904 | 42.246 | 30.926 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.152 | 16.163 | 1000 | 0 | 61.91 | 41.017 | 42.01 | 42.386 | 31.066 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.146 | 16.162 | 1000 | 0 | 61.934 | 40.998 | 41.949 | 42.47 | 31.547 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.129 | 16.145 | 1000 | 0 | 61.999 | 41.0 | 41.917 | 42.187 | 31.746 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.137 | 16.113 | 1000 | 0 | 61.968 | 41.005 | 41.938 | 42.437 | 31.816 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.138 | 16.109 | 1000 | 0 | 61.965 | 41.005 | 41.962 | 42.456 | 31.816 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.149 | 16.157 | 1000 | 0 | 61.925 | 41.014 | 41.978 | 42.538 | 31.828 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.153 | 16.158 | 1000 | 0 | 61.906 | 41.016 | 42.003 | 42.554 | 32.383 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.423 | 9.511 | 1000 | 0 | 80.494 | 40.961 | 41.906 | 42.162 | 32.383 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.831 | 9.511 | 1000 | 0 | 77.935 | 40.97 | 41.892 | 42.315 | 32.469 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.001 | 20379 | 0 | 4075.125 | 0.699 | 1.172 | 4.583 | 32.793 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.802 | 13.032 | 1000 | 0 | 72.452 | 40.98 | 41.929 | 42.223 | 43.168 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 6.573 | 8.287 | 1006 | 0 | 153.043 | 1.301 | 41.96 | 42.908 | 43.18 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 8.395 | 6.669 | 1000 | 0 | 119.113 | 40.86 | 41.884 | 42.501 | 43.18 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.021 | 2.001 | 12226 | 0 | 2435.083 | 1.004 | 1.928 | 41.542 | 43.18 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.116 | 10.741 | 1000 | 0 | 98.85 | 41.002 | 42.202 | 43.331 | 54.363 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 7.518 | 11.562 | 1002 | 0 | 133.272 | 3.181 | 42.462 | 44.112 | 54.363 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.632 | 11.275 | 1000 | 0 | 94.055 | 41.394 | 42.617 | 43.313 | 54.363 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 9772 | 0 | 1953.639 | 1.336 | 2.517 | 16.883 | 48.074 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.181 | 13.659 | 1000 | 0 | 75.868 | 41.932 | 42.896 | 43.497 | 62.395 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.464 | 12.757 | 1000 | 0 | 87.23 | 41.899 | 43.243 | 46.571 | 60.352 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.249 | 13.007 | 1000 | 0 | 75.48 | 41.971 | 43.419 | 45.203 | 60.352 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.003 | 5752 | 0 | 1149.053 | 2.194 | 4.605 | 18.881 | 60.727 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.221 | 14.293 | 1000 | 0 | 70.319 | 42.659 | 44.13 | 57.065 | 69.438 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.757 | 14.021 | 1000 | 0 | 72.69 | 42.969 | 45.385 | 48.938 | 65.43 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.438 | 14.055 | 1000 | 0 | 74.415 | 42.966 | 45.203 | 48.472 | 65.43 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.005 | 3934 | 0 | 785.641 | 3.647 | 5.495 | 11.273 | 69.438 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.761 | 15.463 | 1000 | 0 | 67.747 | 44.089 | 48.322 | 51.75 | 82.172 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.012 | 28.792 | 363 | 0 | 12.512 | 241.846 | 242.948 | 19619.814 | 82.621 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.426 | 19.196 | 243 | 0 | 12.509 | 241.834 | 242.854 | 12810.381 | 82.676 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.633 | 14.391 | 183 | 0 | 12.506 | 241.889 | 242.703 | 10032.129 | 82.684 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.837 | 9.599 | 123 | 0 | 12.504 | 241.903 | 242.586 | 5237.774 | 82.684 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.828 | 9.595 | 103 | 0 | 10.48 | 241.743 | 242.55 | 5136.093 | 82.684 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 4.798 | 63 | 0 | 12.513 | 241.423 | 242.568 | 242.849 | 82.688 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 4.798 | 42 | 0 | 8.339 | 241.861 | 242.368 | 242.445 | 82.688 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.029 | 2.034 | 122 | 0 | 24.262 | 42.021 | 42.952 | 43.121 | 82.73 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.017 | 2.037 | 112 | 0 | 22.323 | 45.945 | 47.042 | 47.177 | 82.777 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.043 | 2.007 | 99 | 0 | 19.631 | 51.195 | 52.297 | 52.908 | 82.785 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.072 | 55 | 0 | 10.985 | 91.868 | 92.42 | 92.7 | 82.813 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.069 | 2.09 | 36 | 0 | 7.102 | 141.952 | 142.441 | 142.822 | 82.824 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 2.378 | 21 | 0 | 4.17 | 241.826 | 242.196 | 242.252 | 82.828 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31807 | 0 | 6360.618 | 0.741 | 1.057 | 1.334 | 68.926 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31698 | 0 | 6338.776 | 0.749 | 1.042 | 1.286 | 68.844 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 32222 | 0 | 6443.69 | 0.731 | 1.064 | 1.332 | 68.672 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31482 | 0 | 6295.552 | 0.748 | 1.098 | 1.361 | 69.805 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31570 | 0 | 6312.714 | 0.747 | 1.084 | 1.364 | 71.086 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 27290 | 0 | 5457.223 | 0.877 | 1.182 | 1.43 | 72.633 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 32410 | 0 | 6481.183 | 0.734 | 0.997 | 1.253 | 73.305 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31167 | 0 | 6232.683 | 0.76 | 1.062 | 1.343 | 73.625 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 22655 | 0 | 4530.34 | 1.057 | 1.404 | 1.741 | 82.813 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 11741 | 0 | 2347.131 | 2.096 | 2.566 | 2.831 | 74.668 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 23540 | 0 | 4707.204 | 1.019 | 1.336 | 1.622 | 81.617 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.024 | 2.021 | 23302 | 0 | 4638.39 | 0.735 | 1.171 | 1.882 | 74.145 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14734 | 0 | 2946.039 | 1.5 | 2.73 | 3.787 | 104.914 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 6097 | 0 | 1218.447 | 4.071 | 4.717 | 5.024 | 84.215 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15299 | 0 | 3059.133 | 1.435 | 2.583 | 3.427 | 77.848 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15388 | 0 | 3076.893 | 1.414 | 2.648 | 3.753 | 77.219 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.002 | 10419 | 0 | 2082.269 | 2.08 | 3.501 | 15.68 | 126.613 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3613 | 0 | 721.699 | 6.901 | 7.828 | 8.21 | 81.582 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 10853 | 0 | 2169.519 | 1.955 | 3.862 | 14.338 | 81.883 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10995 | 0 | 2198.248 | 1.922 | 3.601 | 14.341 | 81.945 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.019 | 2.002 | 6630 | 0 | 1321.004 | 3.348 | 5.048 | 18.569 | 117.461 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.54 | 1939 | 0 | 387.072 | 12.834 | 14.636 | 15.927 | 81.777 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7289 | 0 | 1457.103 | 2.997 | 4.76 | 16.859 | 84.488 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7728 | 0 | 1544.878 | 2.831 | 4.324 | 16.531 | 84.488 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 4221 | 0 | 843.246 | 5.8 | 7.102 | 7.641 | 98.699 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.019 | 4.981 | 1016 | 0 | 202.443 | 24.651 | 26.963 | 29.46 | 86.523 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 4643 | 0 | 927.958 | 5.284 | 6.295 | 6.787 | 84.785 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 5143 | 0 | 1027.543 | 4.713 | 5.784 | 6.3 | 84.785 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.396 | 51.533 | 360 | 0 | 7.004 | 2568.793 | 2584.804 | 2588.899 | 104.875 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.28 | 34.377 | 240 | 0 | 7.001 | 1713.268 | 1724.566 | 1731.493 | 104.945 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.716 | 25.761 | 180 | 0 | 7.0 | 1284.556 | 1295.933 | 1299.334 | 105.32 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.124 | 17.193 | 120 | 0 | 7.008 | 856.109 | 865.065 | 868.704 | 105.57 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.294 | 14.343 | 100 | 0 | 6.996 | 818.007 | 857.545 | 860.655 | 105.633 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.572 | 8.595 | 60 | 0 | 6.999 | 428.638 | 433.128 | 434.591 | 105.633 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.696 | 5.717 | 40 | 0 | 7.022 | 284.583 | 288.785 | 289.345 | 105.633 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.002 | 1219 | 0 | 243.777 | 4.092 | 4.349 | 4.518 | 105.633 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.012 | 2.008 | 368 | 0 | 73.426 | 13.643 | 13.939 | 14.057 | 105.633 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.016 | 2.001 | 295 | 0 | 58.813 | 17.001 | 17.28 | 17.433 | 105.633 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.04 | 2.051 | 94 | 0 | 18.652 | 53.585 | 53.817 | 54.107 | 105.633 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.033 | 2.018 | 50 | 0 | 9.935 | 100.569 | 100.824 | 100.926 | 105.633 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.019 | 2.009 | 25 | 0 | 4.981 | 200.671 | 200.871 | 200.977 | 105.633 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 32274 | 0 | 6454.064 | 0.731 | 1.012 | 1.289 | 68.746 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.0 | 2.001 | 31746 | 0 | 6348.634 | 0.746 | 1.034 | 1.286 | 68.961 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 32680 | 0 | 6535.037 | 0.724 | 1.01 | 1.287 | 69.289 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.0 | 31837 | 0 | 6366.612 | 0.74 | 1.057 | 1.329 | 69.73 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31770 | 0 | 6353.167 | 0.743 | 1.034 | 1.358 | 72.199 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 26530 | 0 | 5305.177 | 0.901 | 1.231 | 1.579 | 71.723 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 32187 | 0 | 6436.731 | 0.737 | 1.015 | 1.303 | 71.797 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31069 | 0 | 6212.925 | 0.76 | 1.066 | 1.37 | 72.418 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 22451 | 0 | 4489.26 | 1.071 | 1.405 | 1.679 | 79.758 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 11158 | 0 | 2231.017 | 2.19 | 2.763 | 3.084 | 78.617 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 22240 | 0 | 4447.364 | 1.076 | 1.423 | 1.715 | 85.664 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.025 | 2.001 | 22999 | 0 | 4577.291 | 0.872 | 1.278 | 1.721 | 73.961 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 13194 | 0 | 2637.892 | 1.618 | 3.039 | 5.153 | 103.582 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 5837 | 0 | 1166.597 | 4.236 | 5.101 | 5.537 | 82.543 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13708 | 0 | 2740.964 | 1.559 | 2.933 | 4.45 | 79.004 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 13710 | 0 | 2741.33 | 1.553 | 2.896 | 4.844 | 78.875 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.011 | 9445 | 0 | 1888.405 | 2.229 | 4.088 | 18.42 | 126.742 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.005 | 3403 | 0 | 679.698 | 7.311 | 8.412 | 8.976 | 83.742 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9720 | 0 | 1943.293 | 2.121 | 4.377 | 17.318 | 82.234 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.009 | 9945 | 0 | 1988.305 | 2.099 | 4.072 | 17.068 | 82.316 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 6074 | 0 | 1214.23 | 3.564 | 5.963 | 20.992 | 121.102 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.012 | 2.689 | 1839 | 0 | 366.93 | 13.584 | 15.388 | 16.039 | 85.316 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6431 | 0 | 1285.48 | 3.298 | 5.956 | 20.354 | 82.352 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 6718 | 0 | 1342.507 | 3.105 | 5.831 | 20.277 | 82.352 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 3781 | 0 | 755.386 | 6.455 | 8.186 | 8.777 | 97.758 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.317 | 5.104 | 1000 | 0 | 188.076 | 26.517 | 29.366 | 33.09 | 86.18 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 4141 | 0 | 827.205 | 5.913 | 7.366 | 7.931 | 88.172 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 4213 | 0 | 841.715 | 5.695 | 7.65 | 8.259 | 88.172 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.442 | 51.634 | 360 | 0 | 6.998 | 2570.293 | 2585.879 | 2591.311 | 108.258 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.288 | 34.408 | 240 | 0 | 7.0 | 1713.358 | 1724.719 | 1731.157 | 108.824 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.727 | 25.793 | 180 | 0 | 6.997 | 1285.156 | 1295.936 | 1300.018 | 108.824 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.152 | 17.201 | 120 | 0 | 6.996 | 857.388 | 865.152 | 867.289 | 108.824 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.31 | 14.407 | 100 | 0 | 6.988 | 815.437 | 856.14 | 861.703 | 109.262 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.573 | 8.597 | 60 | 0 | 6.999 | 428.577 | 433.976 | 436.177 | 109.262 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.7 | 5.753 | 40 | 0 | 7.018 | 284.239 | 289.179 | 291.157 | 109.262 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.003 | 1199 | 0 | 239.746 | 4.163 | 4.438 | 4.655 | 109.262 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.012 | 365 | 0 | 72.947 | 13.733 | 14.094 | 14.285 | 109.262 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.013 | 2.011 | 293 | 0 | 58.446 | 17.137 | 17.326 | 17.425 | 109.262 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.043 | 2.006 | 93 | 0 | 18.441 | 54.158 | 54.596 | 54.88 | 109.262 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.04 | 2.014 | 50 | 0 | 9.921 | 100.686 | 101.158 | 101.538 | 109.262 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.021 | 2.01 | 25 | 0 | 4.979 | 200.757 | 201.094 | 201.167 | 109.262 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 31015 | 0 | 6202.028 | 0.756 | 1.093 | 1.449 | 68.906 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30026 | 0 | 6004.343 | 0.781 | 1.143 | 1.517 | 68.906 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30563 | 0 | 6111.385 | 0.764 | 1.144 | 1.524 | 69.082 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30161 | 0 | 6031.411 | 0.773 | 1.163 | 1.533 | 69.336 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30073 | 0 | 6013.707 | 0.78 | 1.151 | 1.554 | 73.16 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 25529 | 0 | 5105.056 | 0.93 | 1.318 | 1.731 | 72.41 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 30519 | 0 | 6102.595 | 0.769 | 1.131 | 1.547 | 72.578 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 29325 | 0 | 5863.872 | 0.797 | 1.217 | 1.612 | 73.133 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21295 | 0 | 4258.218 | 1.124 | 1.535 | 1.853 | 81.793 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10787 | 0 | 2156.672 | 2.266 | 2.897 | 3.251 | 76.602 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 21450 | 0 | 4289.417 | 1.113 | 1.531 | 1.819 | 81.004 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.008 | 20298 | 0 | 4058.973 | 0.761 | 1.281 | 40.566 | 75.016 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13508 | 0 | 2700.813 | 1.632 | 2.743 | 3.732 | 105.887 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 5651 | 0 | 1129.495 | 4.391 | 5.328 | 5.735 | 82.539 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13630 | 0 | 2725.347 | 1.573 | 2.878 | 4.134 | 77.891 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.011 | 13976 | 0 | 2794.484 | 1.542 | 2.812 | 4.1 | 77.703 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9171 | 0 | 1833.496 | 2.296 | 4.059 | 20.02 | 126.922 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.007 | 3258 | 0 | 650.684 | 7.653 | 8.949 | 9.494 | 106.133 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9523 | 0 | 1903.939 | 2.199 | 3.786 | 19.961 | 104.188 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 9648 | 0 | 1928.45 | 2.158 | 3.732 | 19.838 | 104.281 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 5848 | 0 | 1168.878 | 3.713 | 5.884 | 22.485 | 132.855 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.012 | 2.774 | 1810 | 0 | 361.158 | 13.84 | 15.792 | 16.68 | 111.18 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 6428 | 0 | 1284.932 | 3.355 | 5.292 | 20.861 | 106.961 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 6562 | 0 | 1311.68 | 3.247 | 5.461 | 21.424 | 106.961 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.006 | 3905 | 0 | 780.224 | 6.283 | 7.838 | 8.661 | 128.883 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.369 | 5.221 | 1000 | 0 | 186.268 | 26.779 | 30.077 | 35.028 | 112.305 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.006 | 4099 | 0 | 819.055 | 5.848 | 7.505 | 8.023 | 109.418 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 4358 | 0 | 870.603 | 5.408 | 7.346 | 7.938 | 109.418 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.459 | 51.592 | 360 | 0 | 6.996 | 2572.236 | 2586.737 | 2592.626 | 127.379 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.269 | 34.406 | 240 | 0 | 7.003 | 1712.807 | 1726.604 | 1730.233 | 132.035 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.723 | 25.819 | 180 | 0 | 6.998 | 1285.611 | 1296.212 | 1299.157 | 132.043 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.14 | 17.195 | 120 | 0 | 7.001 | 857.034 | 863.921 | 864.809 | 116.34 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.347 | 14.379 | 100 | 0 | 6.97 | 837.085 | 857.933 | 860.848 | 118.18 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.586 | 8.616 | 60 | 0 | 6.988 | 429.107 | 435.651 | 436.931 | 118.18 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.693 | 5.729 | 40 | 0 | 7.026 | 283.821 | 288.805 | 291.106 | 118.18 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.004 | 1194 | 0 | 238.682 | 4.189 | 4.458 | 4.628 | 118.18 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.005 | 364 | 0 | 72.79 | 13.744 | 14.141 | 14.317 | 118.18 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.01 | 2.001 | 292 | 0 | 58.285 | 17.159 | 17.476 | 17.69 | 118.18 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.048 | 2.016 | 93 | 0 | 18.423 | 54.242 | 54.598 | 54.816 | 118.18 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.038 | 2.019 | 50 | 0 | 9.924 | 100.69 | 100.974 | 101.141 | 118.18 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.021 | 2.008 | 25 | 0 | 4.979 | 200.738 | 200.994 | 201.085 | 118.18 | 20 |

## Caveats

- This harness uses a built-in Ruby HTTP client, so it is a practical local simulation rather than a replacement for wrk/wrk2.
- Latency is closed-loop request latency. Use a constant-rate load tool before making production tail-latency claims.
- RSS sampling depends on `ps`; sandboxed environments may mark memory metrics unavailable.
- GC deltas are reported only when before/after probes hit the same worker. Puma cluster rows keep raw sampled metrics but leave aggregate GC deltas blank until per-worker aggregation exists.
- Compare absolute values first. Percent deltas are only meaningful with the raw latency, throughput, CPU, RSS, and GC numbers beside them.
