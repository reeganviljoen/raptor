# Puma vs Raptor Simulation

Run ID: `20261116-032412`

## Environment

- Ruby: `ruby 4.0.9 (2026-10-23 revision 3e93b23afc) +PRISM [aarch64-linux]`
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
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.139 | 16.109 | 1000 | 0 | 61.963 | 40.985 | 41.978 | 42.433 | 29.543 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.095 | 1000 | 0 | 62.075 | 40.979 | 41.973 | 42.296 | 29.637 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.102 | 1000 | 0 | 62.079 | 40.979 | 41.958 | 42.129 | 29.66 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.099 | 1000 | 0 | 62.051 | 40.977 | 41.975 | 42.359 | 29.844 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.106 | 16.113 | 1000 | 0 | 62.088 | 40.977 | 41.969 | 42.219 | 29.844 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.099 | 1000 | 0 | 62.063 | 40.979 | 41.981 | 42.293 | 29.844 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.102 | 1000 | 0 | 62.071 | 40.978 | 41.96 | 42.379 | 29.844 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.121 | 1000 | 0 | 62.051 | 40.977 | 41.954 | 42.343 | 30.574 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.348 | 14.855 | 1000 | 0 | 65.156 | 40.959 | 41.948 | 42.18 | 30.574 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.294 | 14.542 | 1000 | 0 | 65.385 | 40.963 | 41.973 | 42.274 | 30.574 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.002 | 11808 | 0 | 2360.897 | 1.123 | 2.272 | 7.915 | 30.902 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.396 | 14.812 | 1000 | 0 | 69.464 | 40.975 | 42.042 | 42.94 | 42.426 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.449 | 10.731 | 1000 | 0 | 80.33 | 41.699 | 42.565 | 43.162 | 42.426 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.609 | 13.013 | 1000 | 0 | 73.482 | 41.783 | 42.769 | 43.507 | 42.426 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.002 | 9319 | 0 | 1861.035 | 1.36 | 2.843 | 42.073 | 42.426 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.211 | 14.635 | 1000 | 0 | 70.37 | 41.94 | 42.914 | 43.458 | 51.551 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.405 | 13.998 | 1000 | 0 | 69.419 | 41.941 | 42.913 | 43.518 | 51.551 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.839 | 14.257 | 1000 | 0 | 72.259 | 41.941 | 42.916 | 43.395 | 51.551 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.003 | 7312 | 0 | 1461.512 | 1.766 | 3.747 | 14.577 | 51.551 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.851 | 15.342 | 1000 | 0 | 67.336 | 41.983 | 43.384 | 44.729 | 61.266 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.345 | 15.203 | 1000 | 0 | 69.711 | 42.821 | 45.077 | 47.803 | 61.266 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.233 | 15.299 | 1000 | 0 | 70.261 | 42.936 | 44.852 | 47.813 | 61.266 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.004 | 5079 | 0 | 1014.899 | 2.54 | 5.388 | 20.67 | 61.266 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.72 | 16.377 | 1000 | 0 | 63.613 | 42.982 | 44.965 | 49.244 | 71.805 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.459 | 16.137 | 1000 | 0 | 60.757 | 43.973 | 46.271 | 49.22 | 71.473 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.099 | 16.326 | 1000 | 0 | 62.118 | 43.98 | 46.864 | 48.835 | 71.473 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.007 | 3522 | 0 | 703.409 | 3.958 | 7.312 | 16.659 | 71.594 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 17.364 | 17.637 | 1000 | 0 | 57.59 | 45.51 | 50.296 | 53.602 | 88.781 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.011 | 28.763 | 363 | 0 | 12.512 | 241.918 | 243.058 | 19615.567 | 89.133 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.421 | 19.176 | 243 | 0 | 12.512 | 241.872 | 242.971 | 12800.463 | 89.152 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.635 | 14.374 | 183 | 0 | 12.505 | 241.907 | 242.999 | 10026.838 | 89.164 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.84 | 9.584 | 123 | 0 | 12.5 | 241.968 | 242.984 | 5234.884 | 89.176 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.825 | 9.585 | 103 | 0 | 10.484 | 241.571 | 242.756 | 5130.171 | 89.18 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.03 | 4.788 | 63 | 0 | 12.525 | 241.26 | 242.161 | 242.597 | 89.184 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.032 | 4.79 | 42 | 0 | 8.347 | 241.252 | 242.099 | 242.262 | 89.188 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.009 | 2.018 | 122 | 0 | 24.358 | 41.964 | 42.142 | 43.037 | 89.219 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.009 | 2.018 | 109 | 0 | 21.761 | 46.969 | 47.947 | 47.977 | 89.262 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 2.017 | 99 | 0 | 19.663 | 50.977 | 51.989 | 52.07 | 89.262 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.011 | 2.074 | 55 | 0 | 10.977 | 91.954 | 92.061 | 92.118 | 89.273 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.071 | 2.09 | 36 | 0 | 7.1 | 141.955 | 142.947 | 143.15 | 89.273 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 2.376 | 21 | 0 | 4.169 | 241.927 | 242.096 | 242.287 | 89.277 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.114 | 16.104 | 1000 | 0 | 62.058 | 40.978 | 41.974 | 42.238 | 27.789 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.107 | 1000 | 0 | 62.071 | 40.977 | 41.967 | 42.23 | 27.789 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.119 | 16.099 | 1000 | 0 | 62.039 | 40.979 | 41.984 | 42.521 | 27.789 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.11 | 1000 | 0 | 62.07 | 40.977 | 41.972 | 42.292 | 27.824 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.104 | 16.096 | 1000 | 0 | 62.097 | 40.98 | 41.949 | 42.135 | 27.832 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.102 | 1000 | 0 | 62.078 | 40.978 | 41.968 | 42.339 | 27.836 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.101 | 16.099 | 1000 | 0 | 62.109 | 40.977 | 41.962 | 42.277 | 27.855 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.092 | 1000 | 0 | 62.062 | 40.981 | 41.968 | 42.413 | 28.199 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.164 | 15.235 | 1000 | 0 | 65.946 | 40.969 | 41.96 | 42.246 | 28.254 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.2 | 15.352 | 1000 | 0 | 65.787 | 40.968 | 41.97 | 42.07 | 28.305 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 12661 | 0 | 2531.337 | 1.049 | 2.072 | 7.829 | 28.891 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.236 | 14.706 | 1000 | 0 | 65.635 | 40.974 | 41.971 | 42.876 | 32.742 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.385 | 13.373 | 1000 | 0 | 69.519 | 41.004 | 42.203 | 43.11 | 32.742 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.948 | 12.472 | 1000 | 0 | 83.698 | 41.409 | 42.71 | 43.213 | 32.742 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 9509 | 0 | 1900.993 | 1.31 | 2.784 | 41.881 | 32.945 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.511 | 13.213 | 1000 | 0 | 68.913 | 41.942 | 42.94 | 43.394 | 39.988 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.235 | 14.314 | 1000 | 0 | 70.248 | 41.952 | 42.978 | 43.603 | 38.57 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.352 | 13.711 | 1000 | 0 | 69.676 | 41.947 | 42.975 | 43.95 | 38.57 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.003 | 7387 | 0 | 1476.703 | 1.731 | 3.657 | 12.916 | 39.73 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.247 | 15.535 | 1000 | 0 | 65.589 | 41.977 | 43.755 | 44.835 | 44.535 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.904 | 15.376 | 1000 | 0 | 67.098 | 42.888 | 44.737 | 46.362 | 43.418 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.915 | 15.583 | 1000 | 0 | 67.045 | 42.941 | 44.757 | 46.079 | 43.418 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.004 | 5167 | 0 | 1032.514 | 2.545 | 5.179 | 30.041 | 46.906 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.048 | 16.431 | 1000 | 0 | 62.315 | 43.022 | 46.377 | 47.933 | 54.207 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.946 | 16.014 | 1000 | 0 | 62.71 | 43.986 | 48.122 | 50.097 | 51.855 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.049 | 15.915 | 1000 | 0 | 62.31 | 44.29 | 48.12 | 50.916 | 51.855 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.007 | 3454 | 0 | 689.972 | 4.066 | 7.429 | 20.564 | 57.867 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.518 | 17.555 | 1000 | 0 | 60.541 | 45.935 | 50.242 | 53.017 | 62.832 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.002 | 28.755 | 363 | 0 | 12.516 | 241.805 | 242.985 | 19609.579 | 63.043 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.417 | 19.182 | 243 | 0 | 12.515 | 241.845 | 242.574 | 12803.641 | 63.07 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.631 | 14.378 | 183 | 0 | 12.507 | 241.912 | 243.015 | 10021.888 | 63.07 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.833 | 9.583 | 123 | 0 | 12.509 | 241.779 | 242.426 | 5232.601 | 63.074 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.837 | 9.586 | 103 | 0 | 10.471 | 241.934 | 242.922 | 5134.666 | 63.078 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 4.796 | 63 | 0 | 12.506 | 241.946 | 242.296 | 242.861 | 63.078 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 4.792 | 42 | 0 | 8.341 | 241.728 | 242.269 | 242.526 | 63.082 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.018 | 122 | 0 | 24.367 | 41.965 | 42.143 | 42.983 | 63.102 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.004 | 2.024 | 109 | 0 | 21.783 | 46.961 | 47.066 | 47.88 | 63.133 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.044 | 2.021 | 99 | 0 | 19.628 | 51.008 | 52.012 | 52.848 | 63.219 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.02 | 2.073 | 55 | 0 | 10.957 | 91.957 | 92.069 | 92.95 | 63.223 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.073 | 2.09 | 36 | 0 | 7.097 | 141.963 | 142.096 | 142.597 | 63.223 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 2.376 | 21 | 0 | 4.168 | 241.953 | 241.993 | 242.753 | 63.223 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.115 | 16.11 | 1000 | 0 | 62.055 | 40.976 | 41.981 | 42.295 | 27.551 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.121 | 16.118 | 1000 | 0 | 62.032 | 40.976 | 41.966 | 42.297 | 27.574 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.113 | 1000 | 0 | 62.074 | 40.975 | 41.955 | 42.284 | 27.809 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.117 | 16.113 | 1000 | 0 | 62.047 | 40.976 | 41.984 | 42.273 | 27.855 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.114 | 16.126 | 1000 | 0 | 62.057 | 40.972 | 41.969 | 42.378 | 27.859 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.122 | 16.122 | 1000 | 0 | 62.028 | 40.975 | 41.974 | 42.575 | 27.887 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.114 | 16.124 | 1000 | 0 | 62.059 | 40.971 | 41.968 | 42.313 | 27.902 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.136 | 1000 | 0 | 62.072 | 40.973 | 41.965 | 42.295 | 28.25 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.574 | 14.531 | 1000 | 0 | 68.617 | 40.963 | 41.96 | 42.694 | 28.25 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.635 | 14.812 | 1000 | 0 | 68.329 | 40.959 | 41.957 | 42.19 | 28.367 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 11923 | 0 | 2383.583 | 1.105 | 2.248 | 8.038 | 28.918 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.088 | 13.921 | 1000 | 0 | 66.279 | 40.976 | 42.021 | 42.928 | 35.105 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.248 | 10.786 | 1000 | 0 | 88.907 | 41.41 | 42.729 | 43.777 | 35.105 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.727 | 11.579 | 1000 | 0 | 85.27 | 41.707 | 42.895 | 43.77 | 35.105 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 8644 | 0 | 1728.039 | 1.405 | 3.02 | 42.223 | 35.105 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.71 | 12.98 | 1000 | 0 | 67.981 | 41.937 | 42.881 | 43.021 | 43.016 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.637 | 13.262 | 1000 | 0 | 73.33 | 41.947 | 43.029 | 44.152 | 43.016 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.175 | 14.048 | 1000 | 0 | 75.902 | 41.938 | 43.202 | 44.96 | 43.016 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.003 | 7175 | 0 | 1434.204 | 1.756 | 3.826 | 14.626 | 43.703 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.009 | 15.489 | 1000 | 0 | 66.629 | 41.967 | 43.321 | 45.09 | 47.926 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.835 | 14.748 | 1000 | 0 | 67.407 | 42.913 | 44.625 | 46.893 | 46.051 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.51 | 14.551 | 1000 | 0 | 68.92 | 42.937 | 45.06 | 48.037 | 46.051 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.015 | 2.005 | 4825 | 0 | 962.08 | 2.667 | 5.756 | 19.51 | 49.176 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.051 | 16.51 | 1000 | 0 | 62.303 | 43.183 | 46.06 | 48.287 | 54.871 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.399 | 15.989 | 1000 | 0 | 64.939 | 43.989 | 47.971 | 55.402 | 51.844 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.941 | 16.357 | 1000 | 0 | 62.73 | 44.002 | 48.265 | 51.046 | 51.844 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.008 | 2.007 | 3283 | 0 | 655.57 | 4.214 | 7.972 | 19.648 | 57.855 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.894 | 17.17 | 1000 | 0 | 59.193 | 45.965 | 50.937 | 60.027 | 80.375 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.013 | 28.768 | 363 | 0 | 12.512 | 241.922 | 242.995 | 19608.383 | 80.656 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.432 | 19.17 | 243 | 0 | 12.505 | 241.923 | 242.981 | 12802.402 | 80.676 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.629 | 14.384 | 183 | 0 | 12.509 | 241.928 | 242.867 | 10022.987 | 80.695 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.83 | 9.586 | 123 | 0 | 12.513 | 241.76 | 242.461 | 5234.452 | 80.703 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.831 | 9.58 | 103 | 0 | 10.477 | 241.858 | 242.537 | 5135.322 | 80.703 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 4.792 | 63 | 0 | 12.508 | 241.408 | 242.279 | 243.211 | 80.719 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 4.789 | 42 | 0 | 8.34 | 241.766 | 242.219 | 242.279 | 80.719 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.018 | 122 | 0 | 24.366 | 41.968 | 42.136 | 42.969 | 80.73 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 2.027 | 110 | 0 | 21.839 | 46.964 | 47.118 | 47.915 | 80.734 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 2.025 | 99 | 0 | 19.655 | 50.976 | 52.033 | 52.952 | 80.734 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.01 | 2.069 | 55 | 0 | 10.979 | 91.942 | 92.146 | 92.619 | 80.734 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.072 | 2.085 | 36 | 0 | 7.098 | 141.963 | 142.308 | 143.057 | 80.734 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 2.378 | 21 | 0 | 4.168 | 241.958 | 241.997 | 242.042 | 80.734 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17566 | 0 | 3512.561 | 1.344 | 1.908 | 2.404 | 64.379 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17503 | 0 | 3499.849 | 1.348 | 1.939 | 2.42 | 64.336 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17636 | 0 | 3526.415 | 1.336 | 1.94 | 2.33 | 64.238 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16720 | 0 | 3343.274 | 1.416 | 2.248 | 2.713 | 64.445 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17269 | 0 | 3453.22 | 1.36 | 2.011 | 2.435 | 65.91 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15139 | 0 | 3027.116 | 1.561 | 2.29 | 2.874 | 65.219 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17012 | 0 | 3401.653 | 1.377 | 2.088 | 2.551 | 65.781 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16102 | 0 | 3219.688 | 1.456 | 2.33 | 2.851 | 68.355 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12931 | 0 | 2585.22 | 1.807 | 2.907 | 3.426 | 77.492 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7100 | 0 | 1419.172 | 3.39 | 5.59 | 6.448 | 70.234 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12849 | 0 | 2568.921 | 1.81 | 3.014 | 3.548 | 77.109 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.025 | 2.001 | 13293 | 0 | 2645.23 | 1.643 | 2.525 | 3.414 | 70.086 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10063 | 0 | 2011.721 | 2.218 | 3.759 | 5.835 | 104.828 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.005 | 3999 | 0 | 798.761 | 6.068 | 10.378 | 11.745 | 75.297 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9316 | 0 | 1862.378 | 2.326 | 4.344 | 6.749 | 74.5 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9567 | 0 | 1912.647 | 2.26 | 4.285 | 6.357 | 74.813 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 7645 | 0 | 1528.349 | 2.9 | 5.011 | 14.354 | 121.59 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.048 | 2400 | 0 | 479.095 | 10.139 | 17.281 | 19.171 | 82.879 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 7264 | 0 | 1452.034 | 2.891 | 5.626 | 14.866 | 78.777 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7021 | 0 | 1403.447 | 3.007 | 5.939 | 15.179 | 78.777 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 4849 | 0 | 968.979 | 4.805 | 7.926 | 17.935 | 141.023 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.015 | 3.936 | 1270 | 0 | 253.235 | 19.438 | 23.618 | 35.586 | 82.465 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4955 | 0 | 990.275 | 4.365 | 8.474 | 18.037 | 85.121 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 4834 | 0 | 965.866 | 4.457 | 8.623 | 18.517 | 85.129 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.009 | 2659 | 0 | 530.81 | 9.366 | 14.788 | 16.938 | 101.703 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.498 | 7.414 | 1000 | 0 | 133.362 | 37.309 | 40.5 | 67.19 | 88.082 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.006 | 3238 | 0 | 646.741 | 7.195 | 13.113 | 14.74 | 88.313 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 3184 | 0 | 635.99 | 7.251 | 13.346 | 14.923 | 88.195 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.837 | 50.908 | 360 | 0 | 7.081 | 2541.782 | 2562.22 | 2574.171 | 103.238 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.885 | 33.918 | 240 | 0 | 7.083 | 1693.599 | 1708.111 | 1717.032 | 112.258 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.421 | 25.433 | 180 | 0 | 7.081 | 1271.633 | 1285.038 | 1288.057 | 112.266 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.958 | 16.956 | 120 | 0 | 7.076 | 847.645 | 865.373 | 869.477 | 112.336 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.24 | 14.139 | 100 | 0 | 7.023 | 812.215 | 848.859 | 851.643 | 112.336 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.464 | 8.475 | 60 | 0 | 7.088 | 422.993 | 426.195 | 431.275 | 112.336 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.647 | 5.649 | 40 | 0 | 7.084 | 282.202 | 283.323 | 283.493 | 112.34 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.001 | 3499 | 0 | 699.578 | 1.378 | 1.581 | 1.831 | 126.883 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.003 | 937 | 0 | 187.281 | 5.298 | 5.421 | 5.605 | 128.199 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.007 | 2.008 | 482 | 0 | 96.268 | 10.34 | 10.471 | 10.617 | 129.531 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.01 | 2.026 | 99 | 0 | 19.762 | 50.544 | 50.686 | 50.72 | 130.926 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.032 | 2.018 | 50 | 0 | 9.936 | 100.556 | 100.749 | 100.894 | 132.07 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.016 | 2.009 | 25 | 0 | 4.984 | 200.539 | 200.594 | 200.747 | 132.07 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17026 | 0 | 3404.321 | 1.382 | 1.999 | 2.484 | 64.07 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 16908 | 0 | 3380.282 | 1.394 | 2.023 | 2.484 | 64.41 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17114 | 0 | 3422.127 | 1.378 | 2.019 | 2.509 | 64.57 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15851 | 0 | 3169.31 | 1.504 | 2.336 | 2.808 | 65.063 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16635 | 0 | 3326.248 | 1.413 | 2.094 | 2.571 | 66.551 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14847 | 0 | 2968.517 | 1.6 | 2.339 | 2.909 | 66.902 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16937 | 0 | 3386.435 | 1.385 | 2.078 | 2.534 | 67.004 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 15551 | 0 | 3109.326 | 1.513 | 2.413 | 2.956 | 68.555 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12782 | 0 | 2555.537 | 1.838 | 2.848 | 3.423 | 78.141 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7041 | 0 | 1407.296 | 3.377 | 5.743 | 6.587 | 72.473 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12741 | 0 | 2547.412 | 1.819 | 3.04 | 3.57 | 76.949 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.041 | 2.036 | 13289 | 0 | 2636.307 | 1.721 | 2.707 | 3.374 | 68.719 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9950 | 0 | 1989.166 | 2.23 | 3.772 | 5.854 | 105.703 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 3990 | 0 | 797.098 | 5.996 | 10.545 | 11.824 | 78.438 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9508 | 0 | 1900.784 | 2.262 | 4.227 | 6.136 | 72.656 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.002 | 9484 | 0 | 1895.42 | 2.264 | 4.234 | 6.393 | 72.906 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 7638 | 0 | 1527.024 | 2.957 | 4.846 | 15.601 | 128.371 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.06 | 2402 | 0 | 479.557 | 10.112 | 17.608 | 19.161 | 82.586 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7485 | 0 | 1496.184 | 2.818 | 5.467 | 15.231 | 78.813 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7321 | 0 | 1463.406 | 2.908 | 5.619 | 15.56 | 78.816 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4880 | 0 | 975.24 | 4.833 | 7.854 | 18.201 | 128.398 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.016 | 3.924 | 1288 | 0 | 256.786 | 19.17 | 29.843 | 35.007 | 85.395 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4994 | 0 | 997.991 | 4.271 | 8.365 | 19.802 | 77.391 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.006 | 4958 | 0 | 990.637 | 4.364 | 8.35 | 19.563 | 77.395 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.011 | 2.009 | 2588 | 0 | 516.48 | 9.57 | 14.945 | 16.945 | 97.695 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.547 | 7.405 | 1000 | 0 | 132.511 | 37.441 | 59.306 | 68.101 | 90.242 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.006 | 3312 | 0 | 661.287 | 7.021 | 12.674 | 14.047 | 86.934 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.006 | 3319 | 0 | 662.888 | 7.158 | 12.711 | 14.291 | 86.934 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.941 | 51.088 | 360 | 0 | 7.067 | 2547.502 | 2563.586 | 2573.093 | 104.02 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.965 | 34.03 | 240 | 0 | 7.066 | 1698.132 | 1714.438 | 1721.244 | 110.734 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.458 | 25.534 | 180 | 0 | 7.071 | 1272.305 | 1286.215 | 1292.424 | 110.926 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.982 | 17.021 | 120 | 0 | 7.066 | 848.79 | 858.579 | 859.92 | 110.996 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.166 | 14.178 | 100 | 0 | 7.059 | 816.929 | 849.616 | 851.262 | 111.059 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.486 | 8.502 | 60 | 0 | 7.071 | 424.263 | 426.605 | 426.768 | 111.063 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.658 | 5.668 | 40 | 0 | 7.07 | 282.847 | 284.039 | 284.753 | 111.063 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.0 | 3463 | 0 | 692.513 | 1.395 | 1.573 | 1.854 | 117.398 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.005 | 2.005 | 931 | 0 | 186.007 | 5.324 | 5.485 | 5.663 | 119.871 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.01 | 480 | 0 | 95.993 | 10.375 | 10.484 | 10.667 | 121.938 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.009 | 2.028 | 99 | 0 | 19.764 | 50.525 | 50.688 | 50.869 | 121.941 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.032 | 2.014 | 50 | 0 | 9.937 | 100.557 | 100.726 | 100.863 | 121.941 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.017 | 2.008 | 25 | 0 | 4.983 | 200.574 | 200.708 | 200.935 | 121.941 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17172 | 0 | 3433.615 | 1.378 | 1.967 | 2.341 | 64.031 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16823 | 0 | 3363.788 | 1.405 | 2.001 | 2.488 | 64.125 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 16979 | 0 | 3394.381 | 1.387 | 2.013 | 2.468 | 64.074 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16391 | 0 | 3277.366 | 1.444 | 2.266 | 2.752 | 64.672 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 16681 | 0 | 3334.971 | 1.41 | 2.08 | 2.526 | 66.031 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14939 | 0 | 2987.056 | 1.588 | 2.358 | 2.92 | 66.219 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16988 | 0 | 3396.91 | 1.383 | 2.064 | 2.505 | 66.156 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15643 | 0 | 3127.74 | 1.491 | 2.424 | 2.99 | 68.313 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12654 | 0 | 2530.003 | 1.85 | 2.942 | 3.552 | 77.602 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6899 | 0 | 1378.922 | 3.417 | 5.935 | 6.736 | 71.996 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 12584 | 0 | 2516.092 | 1.833 | 3.133 | 3.645 | 77.559 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12913 | 0 | 2581.781 | 1.801 | 2.875 | 3.489 | 67.742 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 9150 | 0 | 1828.994 | 2.371 | 4.169 | 7.374 | 100.992 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 4019 | 0 | 802.922 | 5.931 | 10.548 | 11.568 | 76.645 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8983 | 0 | 1795.727 | 2.362 | 4.498 | 6.746 | 68.922 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9270 | 0 | 1853.199 | 2.293 | 4.319 | 7.418 | 69.172 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.011 | 2.003 | 7255 | 0 | 1447.862 | 3.036 | 5.321 | 17.253 | 119.121 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.065 | 2360 | 0 | 471.137 | 10.423 | 17.175 | 19.377 | 81.391 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 6964 | 0 | 1391.987 | 2.948 | 5.98 | 17.73 | 76.371 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6869 | 0 | 1373.015 | 3.041 | 5.959 | 17.829 | 76.371 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 4586 | 0 | 916.317 | 5.098 | 8.355 | 20.626 | 126.621 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.019 | 4.051 | 1256 | 0 | 250.232 | 19.737 | 21.658 | 35.89 | 82.969 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.018 | 2.005 | 4761 | 0 | 948.825 | 4.455 | 8.863 | 21.487 | 75.652 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 4741 | 0 | 947.192 | 4.552 | 8.643 | 21.167 | 75.719 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.011 | 2.011 | 2525 | 0 | 503.914 | 9.756 | 15.486 | 17.802 | 104.457 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.619 | 7.587 | 1000 | 0 | 131.25 | 37.768 | 39.428 | 69.082 | 86.91 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.008 | 2935 | 0 | 586.239 | 8.053 | 14.275 | 16.338 | 85.848 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.007 | 3044 | 0 | 607.999 | 7.819 | 13.75 | 15.461 | 85.852 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.861 | 50.965 | 360 | 0 | 7.078 | 2542.464 | 2562.052 | 2578.559 | 105.93 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.902 | 33.963 | 240 | 0 | 7.079 | 1694.289 | 1708.238 | 1719.446 | 106.441 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.42 | 25.484 | 180 | 0 | 7.081 | 1270.349 | 1279.68 | 1281.283 | 113.906 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.963 | 16.99 | 120 | 0 | 7.074 | 848.307 | 859.307 | 863.211 | 113.973 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.123 | 14.144 | 100 | 0 | 7.081 | 814.452 | 848.062 | 849.241 | 113.977 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.474 | 8.513 | 60 | 0 | 7.08 | 423.574 | 428.622 | 432.589 | 114.164 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.651 | 5.653 | 40 | 0 | 7.078 | 282.576 | 284.138 | 284.538 | 114.164 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 3493 | 0 | 698.49 | 1.384 | 1.528 | 1.832 | 120.875 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.005 | 2.001 | 933 | 0 | 186.423 | 5.314 | 5.471 | 5.63 | 115.547 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.008 | 479 | 0 | 95.747 | 10.379 | 10.598 | 10.912 | 115.672 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.005 | 2.026 | 99 | 0 | 19.781 | 50.496 | 50.627 | 50.724 | 115.672 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.032 | 2.014 | 50 | 0 | 9.937 | 100.562 | 100.729 | 100.86 | 115.672 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.018 | 2.008 | 25 | 0 | 4.983 | 200.62 | 200.761 | 200.899 | 115.672 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.137 | 1000 | 0 | 62.067 | 40.976 | 41.974 | 42.262 | 29.34 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.122 | 16.123 | 1000 | 0 | 62.027 | 40.979 | 41.964 | 42.28 | 29.48 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.119 | 16.121 | 1000 | 0 | 62.04 | 40.976 | 41.974 | 42.25 | 29.75 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.111 | 1000 | 0 | 62.07 | 40.976 | 41.938 | 42.173 | 29.898 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.105 | 1000 | 0 | 62.079 | 40.977 | 41.973 | 42.393 | 29.949 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.104 | 1000 | 0 | 62.066 | 40.975 | 41.954 | 42.302 | 29.973 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.103 | 16.1 | 1000 | 0 | 62.099 | 40.975 | 41.949 | 42.219 | 30.016 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.105 | 16.116 | 1000 | 0 | 62.093 | 40.972 | 41.96 | 42.253 | 30.359 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.555 | 13.894 | 1000 | 0 | 64.289 | 40.96 | 41.962 | 42.795 | 30.359 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.365 | 15.323 | 1000 | 0 | 65.083 | 40.959 | 41.961 | 42.58 | 30.414 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 12244 | 0 | 2447.921 | 1.093 | 2.129 | 7.536 | 30.91 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.526 | 14.544 | 1000 | 0 | 68.842 | 40.97 | 41.992 | 42.549 | 34.496 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.42 | 12.473 | 1000 | 0 | 87.569 | 41.001 | 42.679 | 43.504 | 34.496 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 10.818 | 11.334 | 1000 | 0 | 92.441 | 41.004 | 42.412 | 43.234 | 34.496 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 8800 | 0 | 1759.266 | 1.416 | 3.034 | 42.232 | 34.555 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.073 | 13.639 | 1000 | 0 | 76.495 | 41.912 | 42.982 | 44.348 | 40.887 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.508 | 13.597 | 1000 | 0 | 79.951 | 41.935 | 43.039 | 45.382 | 40.656 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.665 | 13.89 | 1000 | 0 | 73.181 | 41.939 | 42.971 | 44.453 | 40.656 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.004 | 6960 | 0 | 1391.126 | 1.819 | 3.841 | 19.853 | 40.68 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.454 | 14.713 | 1000 | 0 | 69.183 | 41.97 | 43.354 | 44.627 | 50.293 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.693 | 14.844 | 1000 | 0 | 68.057 | 41.984 | 44.157 | 46.764 | 50.293 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.738 | 15.475 | 1000 | 0 | 67.852 | 42.321 | 44.235 | 53.071 | 50.293 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.005 | 4628 | 0 | 924.89 | 2.719 | 5.886 | 25.289 | 50.293 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.789 | 16.129 | 1000 | 0 | 63.336 | 43.247 | 45.836 | 47.661 | 54.785 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.067 | 15.485 | 1000 | 0 | 66.371 | 43.95 | 47.322 | 51.868 | 54.785 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.479 | 15.8 | 1000 | 0 | 64.602 | 44.03 | 47.992 | 58.942 | 54.785 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.006 | 3343 | 0 | 667.687 | 4.205 | 7.728 | 17.346 | 60.797 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.597 | 17.385 | 1000 | 0 | 60.252 | 45.936 | 49.963 | 57.946 | 85.078 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.005 | 28.76 | 363 | 0 | 12.515 | 241.775 | 242.877 | 19608.718 | 85.527 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.416 | 19.174 | 243 | 0 | 12.515 | 241.726 | 242.854 | 12801.243 | 85.57 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.621 | 14.377 | 183 | 0 | 12.516 | 241.715 | 242.639 | 10022.333 | 85.578 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.83 | 9.585 | 123 | 0 | 12.513 | 241.745 | 242.693 | 5234.136 | 85.578 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.816 | 9.582 | 103 | 0 | 10.493 | 241.213 | 242.3 | 5129.381 | 85.578 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 4.791 | 63 | 0 | 12.512 | 241.533 | 242.431 | 242.975 | 85.578 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.03 | 4.79 | 42 | 0 | 8.35 | 241.137 | 242.221 | 242.956 | 85.582 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.011 | 2.02 | 122 | 0 | 24.347 | 41.966 | 42.916 | 42.968 | 85.656 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.02 | 2.031 | 114 | 0 | 22.709 | 44.968 | 45.925 | 46.097 | 85.707 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.006 | 2.04 | 97 | 0 | 19.377 | 51.962 | 52.053 | 52.875 | 85.707 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.071 | 2.059 | 56 | 0 | 11.043 | 90.987 | 91.971 | 92.29 | 85.707 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.041 | 2.079 | 36 | 0 | 7.141 | 140.961 | 141.996 | 142.008 | 85.707 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.032 | 2.378 | 21 | 0 | 4.173 | 241.116 | 242.104 | 242.379 | 85.707 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.142 | 1000 | 0 | 62.066 | 40.975 | 41.97 | 42.172 | 29.223 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.112 | 1000 | 0 | 62.071 | 40.974 | 41.951 | 42.541 | 29.656 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.115 | 1000 | 0 | 62.051 | 40.975 | 41.976 | 42.256 | 29.758 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.115 | 1000 | 0 | 62.063 | 40.973 | 41.969 | 42.37 | 29.887 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.114 | 16.113 | 1000 | 0 | 62.06 | 40.972 | 41.956 | 42.301 | 29.953 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.099 | 1000 | 0 | 62.062 | 40.976 | 41.954 | 42.081 | 29.965 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.115 | 16.111 | 1000 | 0 | 62.054 | 40.976 | 41.97 | 42.236 | 29.977 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.12 | 16.121 | 1000 | 0 | 62.035 | 40.978 | 41.972 | 42.199 | 30.629 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.806 | 15.038 | 1000 | 0 | 67.541 | 40.958 | 41.96 | 42.47 | 30.664 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.203 | 15.161 | 1000 | 0 | 65.777 | 40.959 | 41.95 | 42.364 | 30.664 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 11912 | 0 | 2381.595 | 1.123 | 2.184 | 7.021 | 30.988 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.813 | 14.67 | 1000 | 0 | 67.51 | 40.969 | 41.981 | 42.939 | 36.242 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.014 | 10.947 | 1000 | 0 | 90.792 | 40.993 | 42.573 | 45.76 | 36.25 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.693 | 11.143 | 1000 | 0 | 85.522 | 41.268 | 42.631 | 43.787 | 36.25 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 8604 | 0 | 1720.062 | 1.45 | 3.113 | 21.316 | 36.34 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.741 | 13.671 | 1000 | 0 | 78.488 | 41.911 | 42.964 | 44.13 | 40.484 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.161 | 13.994 | 1000 | 0 | 75.98 | 41.93 | 43.101 | 44.706 | 40.484 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.191 | 13.604 | 1000 | 0 | 75.807 | 41.934 | 42.942 | 44.01 | 40.484 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.003 | 6806 | 0 | 1360.044 | 1.842 | 4.026 | 20.726 | 40.984 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.537 | 14.444 | 1000 | 0 | 68.791 | 41.969 | 43.531 | 45.475 | 47.953 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.267 | 14.849 | 1000 | 0 | 70.092 | 42.012 | 44.164 | 58.181 | 47.73 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.331 | 15.295 | 1000 | 0 | 69.779 | 42.716 | 44.855 | 58.047 | 47.73 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.004 | 4739 | 0 | 946.732 | 2.67 | 5.736 | 25.627 | 50.113 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.745 | 15.996 | 1000 | 0 | 63.514 | 43.878 | 46.16 | 47.945 | 56.008 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.425 | 15.881 | 1000 | 0 | 64.83 | 44.005 | 47.595 | 49.588 | 53.074 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.549 | 15.756 | 1000 | 0 | 64.313 | 43.979 | 46.936 | 51.263 | 53.074 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.007 | 3202 | 0 | 639.609 | 4.397 | 8.17 | 13.853 | 59.086 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.645 | 17.221 | 1000 | 0 | 60.077 | 45.953 | 50.189 | 54.531 | 84.824 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 28.991 | 28.788 | 363 | 0 | 12.521 | 241.687 | 242.757 | 19602.452 | 85.266 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.417 | 19.172 | 243 | 0 | 12.515 | 241.755 | 242.661 | 12804.468 | 85.277 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.618 | 14.384 | 183 | 0 | 12.519 | 241.691 | 242.601 | 10023.36 | 85.309 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.824 | 9.586 | 123 | 0 | 12.521 | 241.369 | 242.568 | 5229.498 | 85.344 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.825 | 9.586 | 103 | 0 | 10.484 | 241.707 | 242.323 | 5134.286 | 85.348 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 4.793 | 63 | 0 | 12.51 | 241.752 | 242.298 | 242.405 | 85.348 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.03 | 4.79 | 42 | 0 | 8.35 | 241.083 | 242.257 | 242.273 | 85.348 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.016 | 2.018 | 122 | 0 | 24.322 | 41.968 | 42.96 | 42.999 | 85.406 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.017 | 2.032 | 114 | 0 | 22.723 | 44.961 | 45.457 | 45.987 | 85.43 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.009 | 2.038 | 97 | 0 | 19.366 | 51.963 | 52.206 | 52.947 | 85.469 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.067 | 2.065 | 56 | 0 | 11.053 | 90.981 | 91.936 | 91.994 | 85.496 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.046 | 2.077 | 36 | 0 | 7.134 | 140.974 | 142.002 | 142.066 | 85.496 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 2.379 | 21 | 0 | 4.168 | 241.953 | 242.012 | 242.059 | 85.496 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.119 | 16.148 | 1000 | 0 | 62.038 | 40.977 | 41.969 | 42.376 | 29.359 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.114 | 1000 | 0 | 62.082 | 40.973 | 41.958 | 42.155 | 29.52 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.111 | 1000 | 0 | 62.082 | 40.974 | 41.968 | 42.339 | 29.691 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.119 | 1000 | 0 | 62.073 | 40.976 | 41.958 | 42.307 | 29.867 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.104 | 1000 | 0 | 62.06 | 40.975 | 41.964 | 42.151 | 29.926 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.111 | 1000 | 0 | 62.051 | 40.97 | 41.967 | 42.643 | 29.926 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.101 | 16.107 | 1000 | 0 | 62.109 | 40.969 | 41.941 | 42.197 | 29.934 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.122 | 1000 | 0 | 62.065 | 40.975 | 41.971 | 42.472 | 30.293 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.278 | 15.436 | 1000 | 0 | 65.453 | 40.959 | 41.962 | 42.328 | 30.402 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.735 | 15.08 | 1000 | 0 | 67.868 | 40.962 | 41.966 | 42.361 | 30.445 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.002 | 12116 | 0 | 2422.502 | 1.109 | 2.173 | 7.693 | 30.969 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.016 | 14.517 | 1000 | 0 | 66.596 | 40.971 | 41.991 | 42.924 | 34.539 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.677 | 12.55 | 1000 | 0 | 85.635 | 40.968 | 42.239 | 43.16 | 34.543 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 9.883 | 11.587 | 1000 | 0 | 101.189 | 41.049 | 42.886 | 43.879 | 34.543 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 8488 | 0 | 1696.906 | 1.471 | 3.103 | 43.696 | 34.828 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.442 | 13.481 | 1000 | 0 | 74.394 | 41.928 | 42.98 | 44.759 | 39.566 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.331 | 13.487 | 1000 | 0 | 75.013 | 41.942 | 42.973 | 43.95 | 39.566 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.257 | 13.365 | 1000 | 0 | 81.585 | 41.939 | 43.353 | 48.278 | 39.566 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.004 | 6995 | 0 | 1398.198 | 1.801 | 3.788 | 21.87 | 40.574 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.038 | 15.177 | 1000 | 0 | 71.235 | 41.976 | 43.814 | 44.906 | 49.488 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.176 | 15.285 | 1000 | 0 | 70.542 | 42.0 | 44.651 | 46.444 | 49.488 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.173 | 15.034 | 1000 | 0 | 70.559 | 42.632 | 44.313 | 47.092 | 49.488 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.004 | 4739 | 0 | 947.026 | 2.661 | 5.632 | 25.777 | 50.996 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.48 | 16.104 | 1000 | 0 | 64.6 | 43.161 | 45.952 | 49.313 | 55.48 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.727 | 15.604 | 1000 | 0 | 63.586 | 43.958 | 47.419 | 50.155 | 53.07 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.233 | 15.721 | 1000 | 0 | 65.648 | 43.982 | 47.882 | 52.273 | 53.07 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.008 | 2.007 | 3223 | 0 | 643.633 | 4.383 | 8.025 | 19.703 | 59.082 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.71 | 17.322 | 1000 | 0 | 59.846 | 45.899 | 50.836 | 52.913 | 92.137 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 28.996 | 28.781 | 363 | 0 | 12.519 | 241.664 | 243.051 | 19609.406 | 92.551 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.429 | 19.18 | 243 | 0 | 12.507 | 241.86 | 243.003 | 12804.722 | 81.582 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.626 | 14.39 | 183 | 0 | 12.512 | 241.805 | 242.868 | 10030.369 | 81.586 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.825 | 9.592 | 123 | 0 | 12.519 | 241.514 | 242.642 | 5230.629 | 81.59 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.823 | 9.588 | 103 | 0 | 10.486 | 241.322 | 242.79 | 5134.327 | 81.594 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 4.795 | 63 | 0 | 12.506 | 241.723 | 242.447 | 243.042 | 81.594 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 4.792 | 42 | 0 | 8.339 | 241.745 | 242.295 | 243.019 | 81.594 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.005 | 2.018 | 122 | 0 | 24.376 | 41.965 | 42.069 | 42.814 | 81.688 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.02 | 2.031 | 114 | 0 | 22.71 | 44.966 | 45.926 | 45.977 | 81.711 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.008 | 2.04 | 97 | 0 | 19.369 | 51.967 | 52.153 | 52.973 | 81.805 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.069 | 2.06 | 56 | 0 | 11.048 | 90.982 | 91.966 | 91.985 | 81.805 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.043 | 2.081 | 36 | 0 | 7.139 | 140.968 | 141.992 | 142.027 | 81.805 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 2.38 | 21 | 0 | 4.168 | 241.96 | 242.344 | 242.532 | 81.809 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17429 | 0 | 3485.124 | 1.345 | 2.028 | 2.546 | 68.34 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17168 | 0 | 3432.821 | 1.366 | 2.087 | 2.556 | 68.543 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 17298 | 0 | 3458.662 | 1.355 | 2.056 | 2.556 | 68.68 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17043 | 0 | 3407.827 | 1.39 | 2.037 | 2.508 | 68.844 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17015 | 0 | 3402.384 | 1.376 | 2.117 | 2.591 | 70.449 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14828 | 0 | 2964.795 | 1.572 | 2.515 | 3.1 | 70.633 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16957 | 0 | 3390.445 | 1.381 | 2.141 | 2.6 | 70.676 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16620 | 0 | 3323.153 | 1.411 | 2.176 | 2.71 | 72.918 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12464 | 0 | 2491.952 | 1.87 | 3.059 | 3.688 | 82.172 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6837 | 0 | 1366.598 | 3.5 | 5.851 | 6.9 | 76.547 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12324 | 0 | 2464.007 | 1.883 | 3.22 | 3.729 | 82.734 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.015 | 2.031 | 12734 | 0 | 2539.053 | 1.543 | 2.522 | 3.862 | 71.242 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.003 | 8785 | 0 | 1754.769 | 2.407 | 4.508 | 6.825 | 112.578 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.006 | 3891 | 0 | 777.543 | 6.259 | 10.582 | 12.139 | 82.035 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 8963 | 0 | 1791.356 | 2.382 | 4.418 | 6.971 | 76.266 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.002 | 9047 | 0 | 1807.439 | 2.336 | 4.402 | 6.923 | 76.516 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7040 | 0 | 1407.048 | 2.947 | 5.771 | 22.236 | 122.324 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.063 | 2325 | 0 | 464.173 | 10.647 | 16.263 | 20.006 | 86.047 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6921 | 0 | 1383.473 | 2.985 | 5.871 | 22.238 | 79.594 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6923 | 0 | 1383.761 | 3.015 | 5.771 | 22.399 | 79.695 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.004 | 4680 | 0 | 934.781 | 4.494 | 8.687 | 26.107 | 123.285 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.022 | 3.987 | 1239 | 0 | 246.737 | 20.145 | 22.215 | 36.218 | 89.605 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.003 | 4801 | 0 | 959.315 | 4.423 | 8.476 | 25.371 | 82.758 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4678 | 0 | 934.89 | 4.499 | 8.591 | 25.612 | 82.758 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.009 | 3068 | 0 | 612.875 | 7.959 | 12.856 | 14.49 | 146.898 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.73 | 7.538 | 1000 | 0 | 129.366 | 38.377 | 40.107 | 70.118 | 90.637 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 3117 | 0 | 622.614 | 7.559 | 13.436 | 15.435 | 82.602 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.007 | 3101 | 0 | 619.193 | 7.744 | 13.141 | 15.275 | 82.602 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.904 | 50.896 | 360 | 0 | 7.072 | 2544.864 | 2547.132 | 2549.226 | 101.305 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.926 | 33.913 | 240 | 0 | 7.074 | 1695.901 | 1699.089 | 1701.408 | 105.617 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.446 | 25.436 | 180 | 0 | 7.074 | 1271.979 | 1275.266 | 1275.436 | 106.188 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.964 | 16.967 | 120 | 0 | 7.074 | 847.873 | 851.264 | 851.617 | 106.25 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.256 | 14.133 | 100 | 0 | 7.014 | 844.593 | 848.411 | 848.822 | 106.25 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.485 | 8.481 | 60 | 0 | 7.072 | 424.117 | 425.384 | 425.69 | 106.996 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.655 | 5.655 | 40 | 0 | 7.073 | 282.661 | 283.08 | 283.626 | 110.75 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.003 | 1866 | 0 | 373.136 | 2.651 | 2.831 | 3.095 | 112.777 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.001 | 564 | 0 | 112.794 | 8.814 | 8.987 | 9.118 | 115.438 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.007 | 404 | 0 | 80.77 | 12.336 | 12.461 | 12.841 | 115.5 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.005 | 2.02 | 99 | 0 | 19.782 | 50.498 | 50.623 | 50.676 | 115.5 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.03 | 2.016 | 50 | 0 | 9.939 | 100.536 | 100.638 | 100.648 | 115.5 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.017 | 2.007 | 25 | 0 | 4.983 | 200.568 | 200.738 | 200.823 | 115.5 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16749 | 0 | 3348.996 | 1.4 | 2.121 | 2.613 | 68.309 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16567 | 0 | 3312.561 | 1.417 | 2.151 | 2.652 | 68.441 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16867 | 0 | 3372.669 | 1.389 | 2.128 | 2.582 | 68.563 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 16549 | 0 | 3308.909 | 1.427 | 2.109 | 2.635 | 68.766 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16509 | 0 | 3301.084 | 1.417 | 2.185 | 2.653 | 70.387 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14506 | 0 | 2900.467 | 1.612 | 2.54 | 3.11 | 70.652 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 16383 | 0 | 3275.794 | 1.423 | 2.255 | 2.74 | 70.691 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15933 | 0 | 3185.804 | 1.474 | 2.288 | 2.854 | 73.199 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 12391 | 0 | 2477.525 | 1.886 | 3.042 | 3.713 | 82.563 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6763 | 0 | 1351.73 | 3.562 | 5.835 | 6.899 | 76.844 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12030 | 0 | 2404.927 | 1.923 | 3.197 | 3.84 | 82.113 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12805 | 0 | 2560.158 | 1.553 | 2.562 | 3.718 | 72.793 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 8872 | 0 | 1773.39 | 2.402 | 4.424 | 7.063 | 102.82 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 3852 | 0 | 769.522 | 6.358 | 10.44 | 12.087 | 84.73 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8674 | 0 | 1734.079 | 2.464 | 4.611 | 7.157 | 78.523 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 8980 | 0 | 1794.963 | 2.393 | 4.432 | 6.13 | 78.461 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 6958 | 0 | 1390.97 | 2.999 | 5.616 | 23.798 | 125.129 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.118 | 2316 | 0 | 462.28 | 10.749 | 12.396 | 19.742 | 87.68 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6915 | 0 | 1382.039 | 3.011 | 5.753 | 23.688 | 85.73 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6714 | 0 | 1342.01 | 3.105 | 5.928 | 23.947 | 85.824 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 4935 | 0 | 986.322 | 4.308 | 8.068 | 26.367 | 143.25 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.017 | 4.043 | 1210 | 0 | 241.179 | 20.686 | 22.588 | 37.346 | 90.172 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 4613 | 0 | 921.673 | 4.599 | 8.766 | 27.089 | 80.711 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.006 | 4632 | 0 | 925.576 | 4.614 | 8.685 | 26.71 | 80.711 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.008 | 2912 | 0 | 581.488 | 8.34 | 13.394 | 15.443 | 119.219 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.567 | 7.6 | 1000 | 0 | 132.159 | 37.498 | 39.831 | 68.491 | 90.168 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.006 | 3031 | 0 | 605.227 | 7.882 | 13.696 | 15.562 | 82.215 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.007 | 2994 | 0 | 597.975 | 8.083 | 13.809 | 15.692 | 82.215 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.927 | 50.906 | 360 | 0 | 7.069 | 2545.435 | 2548.412 | 2549.868 | 103.023 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.927 | 33.922 | 240 | 0 | 7.074 | 1695.919 | 1700.369 | 1700.948 | 108.363 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.446 | 25.445 | 180 | 0 | 7.074 | 1272.12 | 1274.321 | 1274.6 | 108.613 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.966 | 16.961 | 120 | 0 | 7.073 | 848.049 | 852.345 | 852.447 | 108.863 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.198 | 14.136 | 100 | 0 | 7.043 | 838.365 | 848.377 | 848.643 | 108.863 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.482 | 8.479 | 60 | 0 | 7.073 | 424.041 | 425.89 | 426.126 | 108.863 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.655 | 5.651 | 40 | 0 | 7.074 | 282.544 | 283.199 | 283.763 | 108.992 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.002 | 1937 | 0 | 387.258 | 2.537 | 2.678 | 2.996 | 112.051 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.001 | 575 | 0 | 114.914 | 8.643 | 8.876 | 9.186 | 114.898 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.001 | 409 | 0 | 81.75 | 12.186 | 12.344 | 12.492 | 114.961 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.026 | 99 | 0 | 19.785 | 50.479 | 50.63 | 50.799 | 114.961 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.028 | 2.015 | 50 | 0 | 9.944 | 100.492 | 100.654 | 100.688 | 114.961 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.015 | 2.007 | 25 | 0 | 4.985 | 200.511 | 200.65 | 200.661 | 115.023 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17193 | 0 | 3437.847 | 1.365 | 2.044 | 2.563 | 68.203 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16474 | 0 | 3293.946 | 1.402 | 2.189 | 2.737 | 68.313 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 17130 | 0 | 3425.35 | 1.368 | 2.095 | 2.589 | 68.375 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16902 | 0 | 3379.648 | 1.397 | 2.068 | 2.61 | 68.715 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16818 | 0 | 3362.887 | 1.393 | 2.139 | 2.591 | 70.117 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 14806 | 0 | 2960.296 | 1.586 | 2.467 | 3.054 | 76.594 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16721 | 0 | 3343.49 | 1.394 | 2.218 | 2.651 | 77.918 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16615 | 0 | 3322.072 | 1.414 | 2.172 | 2.729 | 80.863 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12716 | 0 | 2542.418 | 1.836 | 2.993 | 3.591 | 107.207 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7015 | 0 | 1402.153 | 3.431 | 5.487 | 6.724 | 92.98 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12775 | 0 | 2554.097 | 1.832 | 2.884 | 3.563 | 109.219 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.014 | 2.002 | 12964 | 0 | 2585.551 | 1.745 | 2.564 | 3.571 | 85.289 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 9043 | 0 | 1807.873 | 2.322 | 4.365 | 7.036 | 118.02 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3995 | 0 | 798.12 | 6.11 | 10.097 | 11.914 | 100.68 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 9145 | 0 | 1827.923 | 2.31 | 4.352 | 6.413 | 96.359 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 9304 | 0 | 1860.159 | 2.26 | 4.322 | 6.433 | 95.984 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7207 | 0 | 1440.394 | 2.864 | 5.455 | 24.459 | 139.465 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.097 | 2351 | 0 | 469.231 | 10.494 | 16.95 | 19.816 | 106.09 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.003 | 7088 | 0 | 1416.13 | 2.906 | 5.694 | 24.249 | 103.34 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7208 | 0 | 1440.852 | 2.846 | 5.575 | 23.857 | 103.691 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 5206 | 0 | 1040.131 | 4.069 | 7.458 | 27.283 | 156.961 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.017 | 3.95 | 1241 | 0 | 247.351 | 19.941 | 30.461 | 36.959 | 126.25 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.005 | 4775 | 0 | 954.332 | 4.451 | 8.496 | 27.696 | 127.793 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.006 | 4710 | 0 | 941.169 | 4.495 | 8.585 | 27.396 | 127.855 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 3093 | 0 | 617.869 | 7.614 | 13.406 | 15.067 | 137.234 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.625 | 7.549 | 1000 | 0 | 131.149 | 37.724 | 40.197 | 69.274 | 134.168 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.007 | 3070 | 0 | 613.159 | 7.815 | 13.742 | 15.233 | 139.398 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.006 | 3222 | 0 | 643.231 | 7.444 | 12.673 | 14.3 | 115.5 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.911 | 50.904 | 360 | 0 | 7.071 | 2544.834 | 2549.465 | 2551.3 | 141.688 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.936 | 33.926 | 240 | 0 | 7.072 | 1696.123 | 1702.486 | 1704.939 | 146.379 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.452 | 25.443 | 180 | 0 | 7.072 | 1272.205 | 1276.433 | 1279.733 | 146.379 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.968 | 16.967 | 120 | 0 | 7.072 | 848.28 | 852.644 | 854.375 | 146.441 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.206 | 14.137 | 100 | 0 | 7.039 | 844.042 | 848.938 | 849.321 | 153.105 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.483 | 8.482 | 60 | 0 | 7.073 | 424.122 | 426.165 | 426.995 | 153.105 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.655 | 5.654 | 40 | 0 | 7.074 | 282.618 | 284.392 | 284.693 | 153.105 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.002 | 1914 | 0 | 382.772 | 2.56 | 2.757 | 2.976 | 157.922 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.004 | 564 | 0 | 112.711 | 8.828 | 8.97 | 9.177 | 157.922 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.011 | 2.011 | 407 | 0 | 81.224 | 12.289 | 12.443 | 12.656 | 157.922 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.024 | 99 | 0 | 19.789 | 50.467 | 50.638 | 50.85 | 157.922 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.03 | 2.016 | 50 | 0 | 9.941 | 100.51 | 100.65 | 100.994 | 157.922 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.015 | 2.007 | 25 | 0 | 4.985 | 200.514 | 200.627 | 200.637 | 157.922 | 20 |

## Caveats

- This harness uses a built-in Ruby HTTP client, so it is a practical local simulation rather than a replacement for wrk/wrk2.
- Latency is closed-loop request latency. Use a constant-rate load tool before making production tail-latency claims.
- RSS sampling depends on `ps`; sandboxed environments may mark memory metrics unavailable.
- GC deltas are reported only when before/after probes hit the same worker. Puma cluster rows keep raw sampled metrics but leave aggregate GC deltas blank until per-worker aggregation exists.
- Compare absolute values first. Percent deltas are only meaningful with the raw latency, throughput, CPU, RSS, and GC numbers beside them.
