# Puma vs Raptor Simulation

Run ID: `20261123-032312`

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
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.131 | 16.107 | 1000 | 0 | 61.994 | 40.988 | 41.965 | 42.378 | 28.508 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.11 | 1000 | 0 | 62.072 | 40.982 | 41.952 | 42.459 | 28.73 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.119 | 16.102 | 1000 | 0 | 62.039 | 40.986 | 41.958 | 42.351 | 28.734 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.127 | 16.1 | 1000 | 0 | 62.009 | 40.99 | 41.976 | 42.344 | 28.734 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.1 | 1000 | 0 | 62.066 | 40.985 | 41.929 | 42.093 | 28.758 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.115 | 16.105 | 1000 | 0 | 62.056 | 40.985 | 41.93 | 42.387 | 28.762 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.121 | 16.101 | 1000 | 0 | 62.029 | 40.985 | 41.966 | 42.149 | 28.781 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.118 | 16.108 | 1000 | 0 | 62.044 | 40.987 | 41.943 | 42.175 | 29.074 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.24 | 14.872 | 1000 | 0 | 65.618 | 40.979 | 41.984 | 42.542 | 29.16 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.866 | 14.7 | 1000 | 0 | 72.118 | 40.98 | 41.998 | 42.894 | 29.211 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.002 | 11810 | 0 | 2361.304 | 1.201 | 1.97 | 4.309 | 29.559 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.977 | 14.295 | 1000 | 0 | 66.771 | 40.998 | 42.01 | 42.97 | 33.238 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.786 | 14.34 | 1000 | 0 | 67.633 | 41.946 | 42.927 | 43.753 | 33.238 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.622 | 15.448 | 1000 | 0 | 64.013 | 41.951 | 42.233 | 43.222 | 33.238 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 9480 | 0 | 1895.372 | 1.484 | 2.363 | 37.559 | 33.258 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.723 | 16.214 | 1000 | 0 | 63.599 | 41.971 | 42.954 | 43.55 | 38.246 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.544 | 15.396 | 1000 | 0 | 64.335 | 41.989 | 43.139 | 44.111 | 38.246 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.88 | 16.335 | 1000 | 0 | 62.974 | 41.999 | 43.129 | 44.26 | 38.246 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.003 | 7502 | 0 | 1499.561 | 1.83 | 3.201 | 11.126 | 38.445 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.267 | 15.801 | 1000 | 0 | 65.501 | 42.963 | 44.336 | 49.585 | 45.469 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.048 | 15.729 | 1000 | 0 | 62.315 | 43.923 | 45.013 | 46.069 | 45.469 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.212 | 16.055 | 1000 | 0 | 61.681 | 43.921 | 45.01 | 48.385 | 45.469 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.004 | 4838 | 0 | 966.684 | 2.864 | 5.12 | 15.518 | 47.113 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.813 | 16.736 | 1000 | 0 | 59.479 | 44.036 | 45.964 | 47.424 | 54.746 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.684 | 17.399 | 1000 | 0 | 59.936 | 46.912 | 49.038 | 52.788 | 54.746 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.956 | 17.517 | 1000 | 0 | 58.977 | 46.943 | 48.846 | 51.013 | 54.746 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.008 | 2.082 | 2839 | 0 | 566.913 | 5.106 | 7.317 | 15.627 | 62.504 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 17.846 | 18.013 | 1000 | 0 | 56.035 | 48.126 | 51.993 | 55.976 | 67.527 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.001 | 28.767 | 363 | 0 | 12.517 | 241.747 | 242.904 | 19608.803 | 67.461 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.42 | 19.176 | 243 | 0 | 12.513 | 241.835 | 242.983 | 12804.504 | 67.477 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.621 | 14.388 | 183 | 0 | 12.516 | 241.502 | 243.159 | 10013.138 | 67.484 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.836 | 9.591 | 123 | 0 | 12.505 | 241.861 | 242.916 | 5237.996 | 67.496 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.836 | 9.597 | 103 | 0 | 10.472 | 241.957 | 242.978 | 5132.601 | 67.496 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 4.792 | 63 | 0 | 12.506 | 241.181 | 242.258 | 242.96 | 67.5 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.034 | 4.789 | 42 | 0 | 8.344 | 241.47 | 242.253 | 242.664 | 67.504 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.005 | 2.018 | 122 | 0 | 24.377 | 41.972 | 42.078 | 42.997 | 67.52 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.005 | 2.02 | 109 | 0 | 21.779 | 46.976 | 47.104 | 47.96 | 67.52 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.029 | 2.023 | 98 | 0 | 19.488 | 51.925 | 52.02 | 52.142 | 67.547 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.013 | 2.07 | 55 | 0 | 10.972 | 91.953 | 92.034 | 92.64 | 67.547 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.06 | 2.088 | 36 | 0 | 7.115 | 141.873 | 142.94 | 142.987 | 67.551 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 2.374 | 21 | 0 | 4.169 | 241.931 | 242.062 | 242.786 | 67.551 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.095 | 1000 | 0 | 62.074 | 40.984 | 41.951 | 42.121 | 29.227 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.114 | 16.085 | 1000 | 0 | 62.057 | 40.989 | 41.954 | 42.38 | 29.449 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.119 | 16.098 | 1000 | 0 | 62.038 | 40.988 | 41.954 | 42.29 | 29.461 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.105 | 16.089 | 1000 | 0 | 62.091 | 40.986 | 41.94 | 42.081 | 29.926 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.105 | 16.091 | 1000 | 0 | 62.094 | 40.988 | 41.932 | 42.08 | 29.934 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.123 | 16.087 | 1000 | 0 | 62.024 | 40.991 | 41.959 | 42.101 | 29.934 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.092 | 1000 | 0 | 62.049 | 40.984 | 41.933 | 42.162 | 29.957 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.11 | 1000 | 0 | 62.061 | 40.984 | 41.943 | 42.208 | 31.113 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.396 | 13.719 | 1000 | 0 | 64.951 | 40.98 | 41.98 | 42.891 | 31.113 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.498 | 15.156 | 1000 | 0 | 64.525 | 40.981 | 41.975 | 42.169 | 31.113 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.001 | 12438 | 0 | 2486.2 | 1.123 | 1.816 | 5.062 | 31.305 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.768 | 15.408 | 1000 | 0 | 63.418 | 40.987 | 41.978 | 42.501 | 41.625 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.306 | 15.277 | 1000 | 0 | 65.335 | 41.944 | 42.738 | 43.229 | 41.625 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.496 | 14.971 | 1000 | 0 | 64.533 | 41.953 | 42.952 | 43.123 | 41.625 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 9801 | 0 | 1959.273 | 1.44 | 2.362 | 11.994 | 41.625 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.724 | 15.841 | 1000 | 0 | 63.598 | 41.972 | 42.956 | 43.02 | 46.695 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.084 | 15.956 | 1000 | 0 | 66.297 | 42.009 | 43.26 | 44.314 | 46.695 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.1 | 16.208 | 1000 | 0 | 66.225 | 42.363 | 43.592 | 45.699 | 46.695 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.003 | 7348 | 0 | 1468.758 | 1.88 | 3.212 | 12.264 | 46.695 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.069 | 16.049 | 1000 | 0 | 62.232 | 42.948 | 43.96 | 44.317 | 59.609 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.091 | 16.308 | 1000 | 0 | 62.147 | 43.931 | 45.013 | 46.652 | 59.609 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.698 | 16.175 | 1000 | 0 | 63.704 | 43.936 | 45.192 | 46.275 | 59.609 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.005 | 4646 | 0 | 927.811 | 2.915 | 5.619 | 16.438 | 60.406 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.24 | 16.773 | 1000 | 0 | 61.578 | 44.906 | 46.403 | 47.561 | 68.535 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.564 | 17.264 | 1000 | 0 | 60.371 | 46.922 | 49.226 | 54.073 | 68.535 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.843 | 17.257 | 1000 | 0 | 59.373 | 46.932 | 48.969 | 50.497 | 68.535 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.008 | 2.009 | 2922 | 0 | 583.449 | 4.993 | 6.782 | 14.522 | 72.543 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 18.175 | 18.043 | 1000 | 0 | 55.021 | 47.972 | 50.984 | 53.71 | 86.344 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.006 | 28.762 | 363 | 0 | 12.515 | 241.761 | 243.166 | 19607.119 | 86.613 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.415 | 19.174 | 243 | 0 | 12.516 | 241.745 | 243.046 | 12798.596 | 86.641 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.627 | 14.377 | 183 | 0 | 12.511 | 241.728 | 242.865 | 10020.538 | 86.668 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.826 | 9.588 | 123 | 0 | 12.518 | 241.647 | 242.808 | 5231.508 | 86.668 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.827 | 9.586 | 103 | 0 | 10.482 | 241.55 | 242.883 | 5130.949 | 86.68 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.033 | 4.794 | 63 | 0 | 12.517 | 241.453 | 242.44 | 242.546 | 86.68 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.032 | 4.789 | 42 | 0 | 8.347 | 241.215 | 242.145 | 242.193 | 86.68 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.017 | 122 | 0 | 24.366 | 41.978 | 42.133 | 43.007 | 86.68 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.027 | 109 | 0 | 21.77 | 46.977 | 47.583 | 47.994 | 86.727 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.015 | 98 | 0 | 19.573 | 51.054 | 52.03 | 52.979 | 86.883 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.002 | 2.069 | 55 | 0 | 10.997 | 91.924 | 92.04 | 92.439 | 86.883 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.052 | 2.08 | 36 | 0 | 7.126 | 141.036 | 141.986 | 142.018 | 86.883 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 2.376 | 21 | 0 | 4.171 | 241.921 | 242.054 | 242.061 | 86.891 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.104 | 16.092 | 1000 | 0 | 62.095 | 40.985 | 41.949 | 42.098 | 29.605 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.119 | 16.084 | 1000 | 0 | 62.039 | 40.989 | 41.967 | 42.081 | 29.789 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.086 | 1000 | 0 | 62.08 | 40.984 | 41.943 | 42.189 | 29.809 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.115 | 16.085 | 1000 | 0 | 62.055 | 40.987 | 41.953 | 42.14 | 29.855 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.105 | 16.098 | 1000 | 0 | 62.093 | 40.984 | 41.929 | 42.069 | 29.875 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.117 | 16.082 | 1000 | 0 | 62.047 | 40.986 | 41.979 | 42.201 | 29.887 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.117 | 16.084 | 1000 | 0 | 62.047 | 40.989 | 41.961 | 42.301 | 29.906 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.106 | 16.087 | 1000 | 0 | 62.089 | 40.988 | 41.94 | 42.094 | 30.957 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.311 | 15.742 | 1000 | 0 | 65.313 | 40.98 | 41.975 | 42.924 | 30.957 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.315 | 14.572 | 1000 | 0 | 69.857 | 40.988 | 42.012 | 43.077 | 30.957 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 12136 | 0 | 2426.318 | 1.145 | 1.967 | 7.377 | 31.102 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.607 | 13.005 | 1000 | 0 | 68.461 | 41.022 | 42.079 | 42.91 | 41.215 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.99 | 15.338 | 1000 | 0 | 66.712 | 41.943 | 42.717 | 43.94 | 38.195 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.824 | 14.486 | 1000 | 0 | 67.457 | 41.95 | 42.927 | 43.289 | 38.195 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.003 | 10024 | 0 | 2003.851 | 1.378 | 2.277 | 12.94 | 38.195 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.606 | 16.034 | 1000 | 0 | 64.079 | 41.976 | 42.96 | 43.475 | 48.563 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.745 | 15.919 | 1000 | 0 | 63.514 | 41.982 | 43.023 | 44.018 | 48.563 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.528 | 15.675 | 1000 | 0 | 64.399 | 41.993 | 43.097 | 44.083 | 48.563 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.004 | 7544 | 0 | 1507.148 | 1.823 | 3.109 | 12.246 | 48.563 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.448 | 16.215 | 1000 | 0 | 64.733 | 42.94 | 43.974 | 44.999 | 58.777 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.634 | 16.207 | 1000 | 0 | 63.963 | 43.916 | 45.042 | 47.278 | 58.777 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.031 | 16.1 | 1000 | 0 | 62.379 | 43.943 | 45.091 | 48.346 | 58.777 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.004 | 4751 | 0 | 949.438 | 2.909 | 4.702 | 16.097 | 59.77 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.448 | 16.815 | 1000 | 0 | 60.798 | 44.819 | 46.223 | 48.081 | 69.91 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 17.252 | 17.531 | 1000 | 0 | 57.965 | 46.951 | 49.09 | 51.176 | 69.91 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 17.082 | 17.215 | 1000 | 0 | 58.542 | 46.951 | 48.987 | 50.873 | 69.91 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.008 | 2.074 | 2792 | 0 | 557.508 | 5.312 | 6.898 | 12.787 | 73.918 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 17.992 | 18.194 | 1000 | 0 | 55.579 | 48.191 | 51.167 | 54.045 | 78.977 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.024 | 28.781 | 363 | 0 | 12.507 | 241.899 | 242.939 | 19621.303 | 79.273 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.426 | 19.182 | 243 | 0 | 12.509 | 241.77 | 242.993 | 12806.241 | 79.297 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.625 | 14.392 | 183 | 0 | 12.513 | 241.722 | 242.872 | 10023.257 | 79.324 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.842 | 9.596 | 123 | 0 | 12.497 | 241.881 | 243.014 | 5234.201 | 79.336 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.839 | 9.596 | 103 | 0 | 10.469 | 241.91 | 242.653 | 5136.86 | 79.34 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.041 | 4.798 | 63 | 0 | 12.498 | 241.914 | 242.814 | 243.12 | 79.344 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.041 | 4.793 | 42 | 0 | 8.332 | 241.964 | 242.283 | 242.318 | 79.348 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.009 | 2.018 | 122 | 0 | 24.358 | 41.955 | 42.136 | 42.965 | 79.352 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.047 | 2.001 | 110 | 0 | 21.796 | 46.944 | 47.522 | 47.982 | 79.352 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.004 | 2.04 | 97 | 0 | 19.386 | 51.953 | 52.583 | 52.978 | 79.352 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.01 | 2.073 | 55 | 0 | 10.979 | 91.942 | 92.03 | 92.445 | 79.352 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.061 | 2.089 | 36 | 0 | 7.114 | 141.938 | 142.035 | 142.136 | 79.352 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 2.375 | 21 | 0 | 4.168 | 241.934 | 242.031 | 242.034 | 79.352 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15898 | 0 | 3178.986 | 1.497 | 2.095 | 2.551 | 65.117 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15468 | 0 | 3092.964 | 1.537 | 2.178 | 2.703 | 65.281 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15826 | 0 | 3164.62 | 1.5 | 2.149 | 2.662 | 65.41 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15481 | 0 | 3095.667 | 1.543 | 2.196 | 2.737 | 66.246 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15635 | 0 | 3126.249 | 1.517 | 2.203 | 2.717 | 67.414 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13517 | 0 | 2702.764 | 1.762 | 2.509 | 3.196 | 67.977 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15579 | 0 | 3115.237 | 1.522 | 2.221 | 2.74 | 68.051 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 15285 | 0 | 3056.342 | 1.556 | 2.307 | 2.852 | 68.488 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 12595 | 0 | 2518.278 | 1.914 | 2.492 | 3.099 | 84.441 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 6189 | 0 | 1236.911 | 4.001 | 4.822 | 5.211 | 75.652 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 12327 | 0 | 2464.81 | 1.968 | 2.498 | 2.989 | 84.676 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.035 | 12520 | 0 | 2503.151 | 1.866 | 2.454 | 3.125 | 71.656 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8983 | 0 | 1795.742 | 2.487 | 4.24 | 8.299 | 106.746 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 3441 | 0 | 687.336 | 7.277 | 8.66 | 9.379 | 79.754 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 9194 | 0 | 1838.214 | 2.467 | 3.807 | 6.967 | 76.531 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8885 | 0 | 1776.39 | 2.538 | 4.071 | 7.231 | 76.531 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 6704 | 0 | 1340.005 | 3.308 | 5.855 | 14.378 | 159.754 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.011 | 2.542 | 1976 | 0 | 394.36 | 12.608 | 15.238 | 16.427 | 83.957 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.002 | 7087 | 0 | 1416.129 | 3.114 | 5.625 | 14.345 | 83.723 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 6760 | 0 | 1351.328 | 3.255 | 5.68 | 10.477 | 83.723 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.004 | 4311 | 0 | 861.142 | 5.267 | 9.626 | 18.306 | 166.324 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.023 | 4.794 | 1015 | 0 | 202.076 | 24.841 | 28.676 | 30.181 | 85.348 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4549 | 0 | 909.073 | 5.042 | 7.677 | 18.352 | 85.637 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4550 | 0 | 909.299 | 5.025 | 7.604 | 18.151 | 85.637 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.084 | 2473 | 0 | 493.851 | 9.417 | 18.215 | 21.611 | 132.191 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 9.206 | 8.83 | 1000 | 0 | 108.626 | 45.579 | 53.161 | 56.159 | 88.473 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.011 | 2.008 | 2818 | 0 | 562.314 | 8.701 | 10.655 | 11.676 | 85.789 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.01 | 2863 | 0 | 571.8 | 8.543 | 10.48 | 11.615 | 85.789 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.97 | 50.995 | 360 | 0 | 7.063 | 2548.222 | 2610.382 | 2640.571 | 107.598 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.017 | 33.987 | 240 | 0 | 7.055 | 1697.087 | 1753.178 | 1772.959 | 111.477 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.513 | 25.475 | 180 | 0 | 7.055 | 1270.744 | 1324.892 | 1335.805 | 111.484 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.984 | 17.001 | 120 | 0 | 7.066 | 842.503 | 895.114 | 899.096 | 111.676 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.177 | 14.184 | 100 | 0 | 7.054 | 741.504 | 846.425 | 851.502 | 111.68 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.499 | 8.502 | 60 | 0 | 7.06 | 423.548 | 446.686 | 461.197 | 111.68 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.66 | 5.665 | 40 | 0 | 7.068 | 282.223 | 289.507 | 295.909 | 111.684 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.001 | 3632 | 0 | 726.337 | 1.342 | 1.495 | 1.767 | 123.828 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.001 | 940 | 0 | 187.984 | 5.277 | 5.395 | 5.727 | 125.777 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.007 | 2.002 | 482 | 0 | 96.273 | 10.336 | 10.54 | 10.784 | 125.781 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.014 | 2.026 | 99 | 0 | 19.743 | 50.583 | 50.696 | 51.094 | 125.973 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.035 | 2.015 | 50 | 0 | 9.93 | 100.617 | 100.743 | 101.163 | 125.973 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.018 | 2.008 | 25 | 0 | 4.982 | 200.624 | 200.702 | 200.807 | 125.973 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15856 | 0 | 3170.359 | 1.503 | 2.068 | 2.584 | 64.898 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15471 | 0 | 3093.576 | 1.537 | 2.134 | 2.725 | 65.004 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15899 | 0 | 3179.198 | 1.499 | 2.101 | 2.632 | 65.121 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15573 | 0 | 3113.974 | 1.539 | 2.162 | 2.675 | 65.551 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15901 | 0 | 3179.495 | 1.498 | 2.109 | 2.565 | 67.023 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 13852 | 0 | 2769.734 | 1.728 | 2.379 | 2.892 | 67.289 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15912 | 0 | 3181.671 | 1.497 | 2.097 | 2.583 | 67.457 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15497 | 0 | 3098.602 | 1.54 | 2.2 | 2.79 | 68.094 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12630 | 0 | 2524.935 | 1.913 | 2.505 | 3.027 | 85.699 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 6310 | 0 | 1261.018 | 3.932 | 4.782 | 5.296 | 76.859 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 12384 | 0 | 2476.087 | 1.964 | 2.496 | 2.934 | 86.238 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.013 | 2.001 | 12562 | 0 | 2505.856 | 1.496 | 2.317 | 40.901 | 73.23 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 9353 | 0 | 1869.486 | 2.401 | 3.999 | 6.586 | 107.148 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3475 | 0 | 694.141 | 7.205 | 8.712 | 9.386 | 80.469 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.015 | 9264 | 0 | 1852.08 | 2.433 | 3.78 | 7.135 | 77.223 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 8998 | 0 | 1798.871 | 2.528 | 3.883 | 7.004 | 77.535 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.004 | 6963 | 0 | 1392.04 | 3.203 | 5.498 | 14.834 | 134.004 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.011 | 2.51 | 1999 | 0 | 398.92 | 12.522 | 15.021 | 16.378 | 118.156 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7175 | 0 | 1434.061 | 3.053 | 5.578 | 15.328 | 116.078 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7041 | 0 | 1407.55 | 3.156 | 5.213 | 15.513 | 116.328 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4366 | 0 | 872.508 | 5.258 | 8.083 | 18.841 | 143.465 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.02 | 4.641 | 1056 | 0 | 210.341 | 23.762 | 28.403 | 29.995 | 127.598 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 4394 | 0 | 877.937 | 5.132 | 8.348 | 21.106 | 129.645 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.005 | 4691 | 0 | 936.843 | 4.814 | 7.821 | 18.374 | 129.648 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.007 | 2586 | 0 | 516.412 | 9.574 | 11.291 | 12.089 | 138.75 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 8.776 | 8.264 | 1000 | 0 | 113.95 | 42.709 | 52.006 | 55.276 | 132.457 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.007 | 2924 | 0 | 583.894 | 8.437 | 9.832 | 11.0 | 129.695 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.007 | 3014 | 0 | 601.743 | 8.11 | 9.872 | 10.95 | 129.637 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.973 | 50.985 | 360 | 0 | 7.063 | 2546.956 | 2600.098 | 2622.046 | 151.793 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.002 | 33.981 | 240 | 0 | 7.058 | 1697.56 | 1752.61 | 1768.92 | 156.875 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.517 | 25.501 | 180 | 0 | 7.054 | 1275.61 | 1324.618 | 1335.448 | 156.883 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.024 | 17.032 | 120 | 0 | 7.049 | 848.155 | 887.858 | 898.448 | 156.949 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.181 | 14.176 | 100 | 0 | 7.052 | 714.1 | 850.417 | 868.828 | 157.141 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.505 | 8.513 | 60 | 0 | 7.055 | 424.253 | 445.594 | 449.656 | 157.141 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.664 | 5.67 | 40 | 0 | 7.063 | 283.059 | 287.355 | 294.608 | 157.141 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.0 | 3612 | 0 | 722.268 | 1.351 | 1.502 | 1.734 | 126.953 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.0 | 942 | 0 | 188.334 | 5.269 | 5.423 | 5.693 | 127.641 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.01 | 2.004 | 484 | 0 | 96.599 | 10.298 | 10.49 | 10.794 | 128.207 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.048 | 2.021 | 100 | 0 | 19.811 | 50.428 | 50.544 | 50.623 | 128.207 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.029 | 2.011 | 50 | 0 | 9.942 | 100.515 | 100.63 | 100.706 | 128.207 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.017 | 2.007 | 25 | 0 | 4.983 | 200.586 | 200.723 | 200.772 | 128.582 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16213 | 0 | 3241.679 | 1.472 | 1.998 | 2.535 | 65.039 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15880 | 0 | 3175.342 | 1.507 | 2.059 | 2.591 | 65.488 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16223 | 0 | 3243.907 | 1.473 | 2.013 | 2.47 | 64.863 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 15972 | 0 | 3193.386 | 1.507 | 2.06 | 2.574 | 65.203 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 16045 | 0 | 3207.794 | 1.484 | 2.063 | 2.58 | 67.102 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 13981 | 0 | 2795.317 | 1.714 | 2.342 | 2.889 | 66.898 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15956 | 0 | 3190.444 | 1.494 | 2.081 | 2.608 | 67.117 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15669 | 0 | 3133.059 | 1.527 | 2.139 | 2.661 | 67.715 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12823 | 0 | 2563.662 | 1.885 | 2.437 | 2.916 | 79.367 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 6297 | 0 | 1258.397 | 3.933 | 4.83 | 5.533 | 72.641 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12480 | 0 | 2495.051 | 1.948 | 2.461 | 2.866 | 79.262 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.032 | 2.001 | 12794 | 0 | 2542.319 | 1.51 | 2.22 | 3.912 | 69.715 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 9428 | 0 | 1884.703 | 2.368 | 3.947 | 6.98 | 106.363 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.006 | 3428 | 0 | 684.937 | 7.24 | 8.763 | 9.524 | 75.473 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9118 | 0 | 1823.002 | 2.464 | 3.831 | 7.515 | 72.977 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9285 | 0 | 1856.198 | 2.44 | 3.844 | 5.911 | 72.977 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6782 | 0 | 1355.551 | 3.281 | 5.815 | 16.011 | 155.238 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.449 | 1935 | 0 | 386.29 | 12.908 | 15.355 | 16.515 | 87.527 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7156 | 0 | 1430.465 | 3.07 | 5.166 | 16.461 | 77.609 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 6861 | 0 | 1371.558 | 3.17 | 5.799 | 16.886 | 77.609 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.007 | 4198 | 0 | 838.958 | 5.391 | 9.638 | 20.388 | 148.914 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.022 | 4.742 | 1046 | 0 | 208.272 | 24.025 | 28.821 | 30.355 | 79.477 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4514 | 0 | 902.119 | 5.062 | 7.463 | 21.035 | 81.926 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.003 | 4619 | 0 | 922.89 | 4.876 | 7.59 | 20.48 | 81.926 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.085 | 2405 | 0 | 480.39 | 9.688 | 19.205 | 22.213 | 124.801 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 9.076 | 8.531 | 1000 | 0 | 110.18 | 44.865 | 53.21 | 56.708 | 82.93 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.007 | 2739 | 0 | 546.968 | 8.951 | 10.876 | 12.178 | 85.875 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.007 | 2991 | 0 | 597.355 | 8.235 | 9.554 | 10.406 | 85.875 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.053 | 51.025 | 360 | 0 | 7.052 | 2552.199 | 2611.721 | 2630.928 | 104.496 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.015 | 33.992 | 240 | 0 | 7.056 | 1695.51 | 1752.019 | 1764.074 | 105.625 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.49 | 25.499 | 180 | 0 | 7.062 | 1265.424 | 1321.011 | 1327.535 | 106.133 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.997 | 16.992 | 120 | 0 | 7.06 | 841.936 | 887.859 | 898.835 | 106.199 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.17 | 14.174 | 100 | 0 | 7.057 | 693.04 | 867.76 | 873.541 | 106.203 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.488 | 8.499 | 60 | 0 | 7.069 | 423.914 | 439.294 | 452.502 | 106.328 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.662 | 5.658 | 40 | 0 | 7.065 | 282.814 | 286.631 | 294.117 | 106.332 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.0 | 3594 | 0 | 718.742 | 1.362 | 1.491 | 1.705 | 106.332 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.002 | 941 | 0 | 188.056 | 5.283 | 5.381 | 5.591 | 106.332 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.01 | 482 | 0 | 96.316 | 10.332 | 10.496 | 10.843 | 106.332 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.012 | 2.024 | 99 | 0 | 19.754 | 50.574 | 50.674 | 50.69 | 106.332 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.034 | 2.013 | 50 | 0 | 9.932 | 100.576 | 100.982 | 101.519 | 106.332 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.019 | 2.007 | 25 | 0 | 4.981 | 200.611 | 200.714 | 201.443 | 106.332 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.132 | 16.131 | 1000 | 0 | 61.987 | 40.993 | 41.987 | 42.667 | 29.645 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.12 | 16.113 | 1000 | 0 | 62.035 | 40.984 | 41.957 | 42.188 | 29.918 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.114 | 16.101 | 1000 | 0 | 62.057 | 40.986 | 41.975 | 42.268 | 30.023 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.093 | 1000 | 0 | 62.073 | 40.984 | 41.958 | 42.158 | 30.281 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.087 | 1000 | 0 | 62.074 | 40.985 | 41.953 | 42.239 | 30.316 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.118 | 16.086 | 1000 | 0 | 62.044 | 40.989 | 41.959 | 42.287 | 30.32 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.083 | 1000 | 0 | 62.063 | 40.985 | 41.97 | 42.154 | 30.332 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.158 | 16.104 | 1000 | 0 | 61.889 | 40.986 | 41.943 | 42.224 | 30.984 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.263 | 15.372 | 1000 | 0 | 65.516 | 40.984 | 41.978 | 42.396 | 31.012 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.372 | 15.538 | 1000 | 0 | 65.054 | 40.98 | 41.973 | 42.57 | 31.031 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.002 | 12306 | 0 | 2460.546 | 1.157 | 1.869 | 4.325 | 31.523 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.78 | 15.546 | 1000 | 0 | 63.371 | 40.984 | 41.977 | 42.158 | 36.75 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.081 | 15.075 | 1000 | 0 | 66.31 | 41.881 | 42.163 | 43.094 | 36.75 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.037 | 15.23 | 1000 | 0 | 66.502 | 41.921 | 42.402 | 43.02 | 36.75 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.004 | 9559 | 0 | 1910.505 | 1.426 | 2.38 | 41.417 | 36.945 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.724 | 15.005 | 1000 | 0 | 63.596 | 41.958 | 42.853 | 43.17 | 39.984 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.725 | 14.8 | 1000 | 0 | 63.592 | 41.982 | 42.991 | 44.013 | 39.359 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.134 | 15.501 | 1000 | 0 | 66.078 | 41.993 | 43.145 | 44.394 | 39.359 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.003 | 6975 | 0 | 1394.344 | 1.903 | 3.429 | 17.869 | 40.059 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.583 | 16.323 | 1000 | 0 | 64.173 | 42.637 | 43.853 | 44.662 | 45.496 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.122 | 16.078 | 1000 | 0 | 66.129 | 43.313 | 44.598 | 45.885 | 45.496 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.693 | 14.804 | 1000 | 0 | 68.059 | 43.446 | 44.931 | 47.374 | 45.496 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.003 | 4543 | 0 | 907.551 | 2.883 | 5.549 | 19.801 | 47.91 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.769 | 16.706 | 1000 | 0 | 63.414 | 43.997 | 45.972 | 51.869 | 52.531 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.798 | 17.035 | 1000 | 0 | 63.3 | 45.91 | 47.962 | 50.167 | 51.793 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.962 | 17.148 | 1000 | 0 | 58.956 | 45.977 | 47.961 | 50.686 | 51.793 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.008 | 2884 | 0 | 576.025 | 5.03 | 7.341 | 13.952 | 57.805 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 17.781 | 18.213 | 1000 | 0 | 56.238 | 47.896 | 50.918 | 54.253 | 65.68 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 28.988 | 28.755 | 363 | 0 | 12.522 | 241.578 | 242.624 | 19596.566 | 65.633 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.418 | 19.16 | 243 | 0 | 12.514 | 241.825 | 242.701 | 12807.58 | 65.645 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.62 | 14.38 | 183 | 0 | 12.517 | 241.684 | 242.516 | 10027.269 | 65.648 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.833 | 9.589 | 123 | 0 | 12.509 | 241.909 | 242.513 | 5237.068 | 65.652 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.832 | 9.592 | 103 | 0 | 10.476 | 241.75 | 242.516 | 5133.912 | 65.656 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.033 | 4.796 | 63 | 0 | 12.518 | 241.454 | 242.422 | 242.501 | 65.656 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 4.787 | 42 | 0 | 8.342 | 241.779 | 242.216 | 242.553 | 65.66 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.008 | 2.02 | 122 | 0 | 24.361 | 41.966 | 42.111 | 42.953 | 65.695 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.022 | 2.003 | 114 | 0 | 22.701 | 44.983 | 45.904 | 45.933 | 65.695 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.05 | 2.015 | 99 | 0 | 19.605 | 51.009 | 52.069 | 52.987 | 65.695 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.068 | 2.056 | 56 | 0 | 11.05 | 90.981 | 91.962 | 91.986 | 65.695 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.067 | 2.088 | 36 | 0 | 7.105 | 141.943 | 142.026 | 142.167 | 65.695 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.033 | 2.372 | 21 | 0 | 4.173 | 241.892 | 242.034 | 242.077 | 65.703 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.13 | 1000 | 0 | 62.07 | 40.986 | 41.964 | 42.133 | 29.754 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.124 | 16.096 | 1000 | 0 | 62.018 | 40.991 | 41.958 | 42.346 | 29.961 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.104 | 1000 | 0 | 62.078 | 40.976 | 41.938 | 42.139 | 30.055 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.106 | 1000 | 0 | 62.073 | 40.982 | 41.909 | 42.144 | 30.098 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.1 | 1000 | 0 | 62.083 | 40.985 | 41.95 | 42.166 | 30.113 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.119 | 16.126 | 1000 | 0 | 62.039 | 40.988 | 41.972 | 42.344 | 30.191 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.081 | 1000 | 0 | 62.075 | 40.985 | 41.961 | 42.24 | 30.281 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.161 | 16.084 | 1000 | 0 | 61.876 | 40.991 | 41.961 | 42.346 | 30.926 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.121 | 15.556 | 1000 | 0 | 66.134 | 40.974 | 41.971 | 42.018 | 30.945 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.993 | 15.956 | 1000 | 0 | 66.697 | 40.98 | 41.978 | 42.476 | 30.949 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 12255 | 0 | 2450.126 | 1.16 | 1.874 | 5.553 | 31.391 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.018 | 15.24 | 1000 | 0 | 66.585 | 40.995 | 41.995 | 42.955 | 34.777 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.79 | 15.239 | 1000 | 0 | 72.517 | 41.923 | 42.657 | 43.237 | 34.777 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.304 | 13.868 | 1000 | 0 | 65.343 | 41.925 | 42.332 | 43.156 | 34.777 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.002 | 9537 | 0 | 1906.118 | 1.411 | 2.345 | 22.713 | 34.938 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.586 | 15.321 | 1000 | 0 | 64.159 | 41.96 | 42.771 | 43.02 | 41.559 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.877 | 15.995 | 1000 | 0 | 62.985 | 41.981 | 42.981 | 46.536 | 41.559 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.0 | 15.962 | 1000 | 0 | 62.5 | 41.984 | 43.015 | 44.055 | 41.559 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.002 | 7447 | 0 | 1488.217 | 1.81 | 3.025 | 17.268 | 42.891 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.669 | 15.557 | 1000 | 0 | 63.819 | 42.534 | 43.917 | 45.366 | 48.066 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.854 | 15.62 | 1000 | 0 | 67.32 | 43.645 | 44.919 | 50.731 | 48.066 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.149 | 15.944 | 1000 | 0 | 66.011 | 43.821 | 45.012 | 48.783 | 48.066 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.004 | 4628 | 0 | 924.746 | 2.931 | 4.499 | 21.721 | 48.918 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.314 | 16.494 | 1000 | 0 | 61.297 | 44.594 | 46.232 | 48.961 | 53.723 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.254 | 16.856 | 1000 | 0 | 61.524 | 46.002 | 48.445 | 50.877 | 53.723 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.161 | 17.061 | 1000 | 0 | 61.877 | 45.965 | 48.139 | 55.273 | 53.723 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.009 | 2.015 | 2929 | 0 | 584.79 | 4.989 | 6.73 | 12.531 | 59.734 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 17.016 | 17.436 | 1000 | 0 | 58.769 | 47.932 | 51.104 | 53.49 | 85.184 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.014 | 28.785 | 363 | 0 | 12.511 | 241.86 | 243.135 | 19618.299 | 84.043 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.423 | 19.179 | 243 | 0 | 12.511 | 241.774 | 242.98 | 12808.754 | 84.082 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.632 | 14.383 | 183 | 0 | 12.507 | 241.904 | 242.944 | 10028.658 | 84.105 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.832 | 9.591 | 123 | 0 | 12.51 | 241.761 | 242.747 | 5233.385 | 84.109 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.833 | 9.585 | 103 | 0 | 10.475 | 241.803 | 242.498 | 5137.97 | 84.109 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 4.794 | 63 | 0 | 12.508 | 241.755 | 242.43 | 242.493 | 84.109 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 4.79 | 42 | 0 | 8.34 | 241.825 | 242.223 | 242.268 | 84.109 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.014 | 2.021 | 122 | 0 | 24.333 | 41.971 | 42.909 | 42.981 | 84.172 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.044 | 2.023 | 113 | 0 | 22.404 | 45.917 | 46.065 | 46.916 | 84.172 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 2.051 | 99 | 0 | 19.659 | 50.994 | 51.998 | 52.114 | 84.199 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.072 | 2.066 | 56 | 0 | 11.041 | 91.003 | 91.957 | 92.028 | 84.203 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.072 | 2.088 | 36 | 0 | 7.098 | 141.95 | 142.06 | 142.664 | 84.203 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 2.378 | 21 | 0 | 4.169 | 241.928 | 242.906 | 242.914 | 84.203 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.119 | 16.147 | 1000 | 0 | 62.039 | 40.98 | 41.951 | 42.118 | 31.07 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.124 | 16.134 | 1000 | 0 | 62.02 | 40.981 | 41.969 | 42.314 | 31.34 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.125 | 16.126 | 1000 | 0 | 62.016 | 40.988 | 41.958 | 42.268 | 31.754 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.129 | 16.129 | 1000 | 0 | 62.001 | 40.988 | 41.963 | 42.358 | 31.875 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.094 | 1000 | 0 | 62.086 | 40.984 | 41.938 | 42.264 | 31.93 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.121 | 16.086 | 1000 | 0 | 62.032 | 40.986 | 41.955 | 42.191 | 31.953 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.115 | 16.085 | 1000 | 0 | 62.055 | 40.987 | 41.946 | 42.103 | 31.969 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.092 | 1000 | 0 | 62.078 | 40.989 | 41.944 | 42.116 | 32.996 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.761 | 15.819 | 1000 | 0 | 63.449 | 40.98 | 41.954 | 42.022 | 33.055 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.649 | 15.862 | 1000 | 0 | 63.904 | 40.979 | 41.973 | 42.224 | 33.055 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.002 | 12465 | 0 | 2491.702 | 1.127 | 1.834 | 5.617 | 33.215 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.727 | 15.511 | 1000 | 0 | 63.584 | 40.982 | 41.968 | 42.021 | 39.688 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.124 | 15.065 | 1000 | 0 | 66.118 | 41.812 | 42.314 | 43.6 | 39.688 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.289 | 15.42 | 1000 | 0 | 65.407 | 41.903 | 42.226 | 43.083 | 39.699 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.002 | 9764 | 0 | 1951.534 | 1.381 | 2.352 | 37.123 | 39.711 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.797 | 15.429 | 1000 | 0 | 63.305 | 41.961 | 42.836 | 43.271 | 48.137 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.086 | 15.881 | 1000 | 0 | 62.168 | 41.981 | 42.989 | 43.996 | 48.137 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.758 | 16.058 | 1000 | 0 | 63.458 | 41.985 | 43.016 | 43.994 | 48.137 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.003 | 7398 | 0 | 1478.976 | 1.833 | 3.043 | 18.716 | 48.141 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.153 | 15.82 | 1000 | 0 | 65.994 | 42.886 | 43.929 | 45.519 | 59.547 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.248 | 15.581 | 1000 | 0 | 65.584 | 43.65 | 44.955 | 50.248 | 57.461 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.902 | 16.202 | 1000 | 0 | 62.884 | 43.44 | 44.918 | 48.078 | 57.461 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.004 | 4612 | 0 | 921.491 | 2.891 | 5.121 | 21.076 | 59.52 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.363 | 16.498 | 1000 | 0 | 61.112 | 43.98 | 45.489 | 48.047 | 65.164 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.46 | 16.404 | 1000 | 0 | 60.753 | 45.962 | 48.027 | 62.834 | 63.285 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.501 | 16.928 | 1000 | 0 | 60.603 | 45.962 | 47.968 | 50.717 | 63.285 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.009 | 2959 | 0 | 590.946 | 4.939 | 6.828 | 14.134 | 67.293 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 17.516 | 17.724 | 1000 | 0 | 57.089 | 47.095 | 49.978 | 51.466 | 78.168 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 28.993 | 28.745 | 363 | 0 | 12.52 | 241.602 | 243.05 | 19602.584 | 78.625 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.408 | 19.167 | 243 | 0 | 12.521 | 241.595 | 242.98 | 12802.728 | 78.656 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.617 | 14.374 | 183 | 0 | 12.519 | 241.666 | 242.658 | 10011.417 | 78.668 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.828 | 9.581 | 123 | 0 | 12.516 | 241.778 | 242.554 | 5231.7 | 78.668 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.827 | 9.579 | 103 | 0 | 10.481 | 241.743 | 242.41 | 5134.2 | 78.668 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.029 | 4.79 | 63 | 0 | 12.528 | 241.166 | 242.273 | 242.472 | 78.668 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.034 | 4.793 | 42 | 0 | 8.343 | 241.724 | 242.063 | 242.185 | 78.668 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.02 | 122 | 0 | 24.366 | 41.982 | 42.081 | 42.973 | 78.699 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.019 | 2.039 | 114 | 0 | 22.715 | 44.981 | 45.902 | 45.97 | 78.762 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.012 | 2.002 | 98 | 0 | 19.554 | 51.933 | 52.051 | 52.248 | 78.781 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.073 | 2.053 | 56 | 0 | 11.039 | 90.996 | 91.995 | 92.106 | 78.797 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.059 | 2.088 | 36 | 0 | 7.116 | 141.923 | 142.089 | 142.752 | 78.797 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.027 | 2.375 | 21 | 0 | 4.178 | 241.007 | 242.058 | 242.062 | 78.797 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16543 | 0 | 3307.907 | 1.447 | 1.905 | 2.319 | 69.246 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16204 | 0 | 3240.146 | 1.48 | 1.948 | 2.352 | 70.563 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16495 | 0 | 3298.313 | 1.453 | 1.921 | 2.301 | 71.527 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16280 | 0 | 3255.234 | 1.47 | 1.966 | 2.44 | 71.266 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16269 | 0 | 3253.061 | 1.471 | 1.96 | 2.427 | 73.066 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 14249 | 0 | 2849.086 | 1.681 | 2.215 | 2.756 | 72.383 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16249 | 0 | 3249.129 | 1.471 | 1.982 | 2.452 | 72.898 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16191 | 0 | 3237.494 | 1.477 | 1.987 | 2.427 | 73.461 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 13049 | 0 | 2609.013 | 1.858 | 2.354 | 2.648 | 82.469 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6420 | 0 | 1283.251 | 3.842 | 4.591 | 4.958 | 77.867 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12992 | 0 | 2597.605 | 1.866 | 2.375 | 2.709 | 82.137 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12899 | 0 | 2578.833 | 1.801 | 2.345 | 2.824 | 75.516 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9202 | 0 | 1839.498 | 2.392 | 3.925 | 7.21 | 115.785 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3542 | 0 | 707.588 | 7.03 | 8.384 | 9.072 | 86.246 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9454 | 0 | 1889.97 | 2.359 | 3.682 | 6.175 | 82.086 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9146 | 0 | 1828.535 | 2.439 | 3.774 | 6.445 | 81.961 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 6987 | 0 | 1396.822 | 3.101 | 5.183 | 20.0 | 120.402 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.321 | 2074 | 0 | 414.059 | 11.958 | 14.465 | 15.427 | 89.805 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7356 | 0 | 1470.435 | 2.953 | 4.93 | 19.597 | 87.031 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7072 | 0 | 1413.83 | 3.103 | 5.04 | 19.661 | 87.141 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.007 | 4466 | 0 | 892.592 | 4.971 | 8.14 | 24.143 | 144.246 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.018 | 4.45 | 1091 | 0 | 217.417 | 22.771 | 27.232 | 28.855 | 101.973 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.013 | 4545 | 0 | 908.131 | 4.874 | 8.004 | 23.377 | 104.695 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4625 | 0 | 924.228 | 4.752 | 8.017 | 23.115 | 104.758 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.006 | 2695 | 0 | 538.235 | 9.141 | 11.039 | 12.044 | 114.148 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 8.894 | 8.464 | 1000 | 0 | 112.431 | 44.696 | 52.598 | 54.77 | 110.227 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.007 | 2863 | 0 | 571.726 | 8.616 | 10.236 | 11.278 | 109.934 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.006 | 2943 | 0 | 587.782 | 8.431 | 9.652 | 10.355 | 109.934 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.154 | 51.15 | 360 | 0 | 7.038 | 2556.18 | 2597.014 | 2618.751 | 127.402 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.102 | 34.098 | 240 | 0 | 7.038 | 1705.275 | 1739.277 | 1746.663 | 136.918 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.572 | 25.569 | 180 | 0 | 7.039 | 1277.984 | 1300.651 | 1308.511 | 136.918 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.051 | 17.045 | 120 | 0 | 7.038 | 851.91 | 873.305 | 875.577 | 136.918 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.251 | 14.228 | 100 | 0 | 7.017 | 796.339 | 855.566 | 859.999 | 136.918 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.526 | 8.523 | 60 | 0 | 7.037 | 425.984 | 440.91 | 444.39 | 137.105 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.683 | 5.678 | 40 | 0 | 7.039 | 283.736 | 290.964 | 293.499 | 137.168 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.002 | 1842 | 0 | 368.364 | 2.678 | 3.092 | 3.249 | 137.605 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.009 | 2.005 | 549 | 0 | 109.607 | 9.033 | 9.875 | 10.349 | 137.605 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.008 | 2.01 | 374 | 0 | 74.674 | 13.406 | 13.791 | 13.984 | 137.605 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.021 | 99 | 0 | 19.793 | 50.477 | 50.578 | 50.895 | 137.605 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.029 | 2.012 | 50 | 0 | 9.942 | 100.528 | 100.588 | 100.612 | 137.605 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.016 | 2.007 | 25 | 0 | 4.984 | 200.566 | 200.618 | 200.638 | 137.605 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16182 | 0 | 3235.773 | 1.475 | 1.972 | 2.486 | 69.285 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 15906 | 0 | 3180.579 | 1.501 | 2.014 | 2.528 | 69.629 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16282 | 0 | 3255.654 | 1.471 | 1.978 | 2.454 | 69.781 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16096 | 0 | 3218.528 | 1.487 | 2.022 | 2.493 | 70.203 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16084 | 0 | 3216.094 | 1.489 | 2.002 | 2.385 | 71.742 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13996 | 0 | 2798.398 | 1.713 | 2.264 | 2.824 | 71.969 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16345 | 0 | 3268.284 | 1.467 | 1.961 | 2.483 | 72.063 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16224 | 0 | 3244.177 | 1.476 | 1.965 | 2.39 | 72.656 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 12895 | 0 | 2578.408 | 1.887 | 2.356 | 2.721 | 83.352 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 6491 | 0 | 1297.553 | 3.789 | 4.594 | 4.976 | 78.207 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 12696 | 0 | 2538.53 | 1.917 | 2.387 | 2.693 | 83.605 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.014 | 12757 | 0 | 2550.443 | 1.86 | 2.343 | 2.685 | 73.969 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9519 | 0 | 1902.873 | 2.381 | 3.472 | 5.576 | 108.676 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3550 | 0 | 709.131 | 7.006 | 8.421 | 9.303 | 83.93 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 9503 | 0 | 1899.585 | 2.386 | 3.46 | 5.09 | 78.277 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9491 | 0 | 1897.609 | 2.411 | 3.287 | 4.597 | 77.902 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7209 | 0 | 1441.225 | 3.104 | 4.458 | 21.711 | 118.895 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.013 | 2.274 | 2040 | 0 | 406.943 | 12.303 | 14.587 | 16.051 | 98.477 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.02 | 7370 | 0 | 1473.277 | 2.967 | 4.591 | 21.059 | 100.41 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7051 | 0 | 1409.406 | 3.132 | 4.732 | 21.146 | 100.508 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4454 | 0 | 890.054 | 5.09 | 7.313 | 24.607 | 130.133 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.021 | 4.222 | 1078 | 0 | 214.707 | 23.052 | 27.675 | 29.594 | 101.621 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 4661 | 0 | 931.586 | 4.796 | 7.0 | 24.039 | 102.801 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.024 | 2.023 | 4715 | 0 | 938.498 | 4.754 | 7.078 | 23.964 | 102.801 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.009 | 2822 | 0 | 563.615 | 8.674 | 13.107 | 17.462 | 122.676 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 8.92 | 8.366 | 1000 | 0 | 112.111 | 44.796 | 51.62 | 54.593 | 103.273 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 2881 | 0 | 575.491 | 8.61 | 9.882 | 10.468 | 102.234 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.007 | 3039 | 0 | 606.558 | 8.159 | 9.393 | 10.304 | 102.234 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.167 | 51.175 | 360 | 0 | 7.036 | 2555.656 | 2585.764 | 2599.321 | 118.688 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.109 | 34.1 | 240 | 0 | 7.036 | 1704.181 | 1736.211 | 1742.122 | 125.184 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.578 | 25.574 | 180 | 0 | 7.037 | 1278.049 | 1302.368 | 1314.191 | 125.184 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.051 | 17.045 | 120 | 0 | 7.038 | 852.2 | 873.775 | 881.201 | 125.246 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.219 | 14.242 | 100 | 0 | 7.033 | 803.673 | 855.37 | 862.367 | 125.25 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.524 | 8.525 | 60 | 0 | 7.039 | 425.624 | 438.988 | 441.706 | 125.25 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.688 | 5.682 | 40 | 0 | 7.033 | 284.297 | 289.315 | 289.939 | 125.25 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 1798 | 0 | 359.544 | 2.753 | 3.124 | 3.328 | 125.25 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.006 | 2.003 | 547 | 0 | 109.266 | 9.081 | 9.852 | 10.412 | 123.48 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.006 | 2.008 | 373 | 0 | 74.511 | 13.394 | 13.893 | 13.989 | 123.48 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.037 | 2.016 | 100 | 0 | 19.853 | 50.325 | 50.416 | 50.586 | 123.48 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.023 | 2.009 | 50 | 0 | 9.955 | 100.383 | 100.52 | 100.628 | 123.48 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.014 | 2.006 | 25 | 0 | 4.986 | 200.484 | 200.545 | 200.547 | 123.48 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16456 | 0 | 3290.445 | 1.459 | 1.908 | 2.393 | 69.082 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16164 | 0 | 3232.178 | 1.479 | 1.931 | 2.378 | 69.41 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 16480 | 0 | 3295.244 | 1.459 | 1.915 | 2.344 | 69.496 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16344 | 0 | 3268.106 | 1.465 | 1.945 | 2.421 | 69.633 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16397 | 0 | 3278.5 | 1.458 | 1.928 | 2.435 | 71.273 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14115 | 0 | 2822.444 | 1.7 | 2.228 | 2.761 | 71.563 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16320 | 0 | 3263.209 | 1.469 | 1.953 | 2.386 | 71.73 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16149 | 0 | 3229.097 | 1.484 | 1.983 | 2.437 | 72.445 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 12836 | 0 | 2566.436 | 1.9 | 2.361 | 2.746 | 83.641 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6429 | 0 | 1285.148 | 3.837 | 4.635 | 5.033 | 78.465 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 12898 | 0 | 2578.912 | 1.881 | 2.36 | 2.671 | 83.02 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 12878 | 0 | 2574.884 | 1.868 | 2.332 | 2.666 | 72.551 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9032 | 0 | 1805.715 | 2.423 | 4.022 | 7.139 | 107.516 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 3559 | 0 | 711.02 | 7.007 | 8.32 | 8.886 | 87.273 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.003 | 9270 | 0 | 1853.197 | 2.369 | 3.787 | 7.096 | 85.469 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9088 | 0 | 1816.926 | 2.449 | 3.845 | 5.935 | 85.094 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7145 | 0 | 1428.368 | 3.023 | 5.129 | 22.067 | 123.453 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.011 | 2.221 | 2035 | 0 | 406.146 | 12.324 | 14.483 | 15.728 | 87.699 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7156 | 0 | 1430.475 | 2.942 | 5.475 | 22.387 | 85.863 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.022 | 2.004 | 6657 | 0 | 1325.478 | 3.226 | 5.619 | 22.82 | 85.941 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.003 | 4411 | 0 | 881.127 | 5.065 | 7.757 | 25.636 | 139.355 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.019 | 4.342 | 1088 | 0 | 216.769 | 22.781 | 27.297 | 28.76 | 90.449 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 4529 | 0 | 904.971 | 4.894 | 7.449 | 26.364 | 89.719 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.005 | 4594 | 0 | 918.11 | 4.777 | 7.733 | 25.978 | 89.719 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.007 | 2574 | 0 | 513.886 | 9.664 | 11.016 | 11.78 | 100.371 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 8.851 | 8.371 | 1000 | 0 | 112.98 | 43.33 | 52.357 | 54.438 | 94.242 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.009 | 2918 | 0 | 582.583 | 8.496 | 9.754 | 10.38 | 91.242 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.007 | 2947 | 0 | 588.249 | 8.376 | 9.642 | 10.361 | 91.242 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.167 | 51.182 | 360 | 0 | 7.036 | 2556.555 | 2594.031 | 2606.681 | 114.172 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.121 | 34.108 | 240 | 0 | 7.034 | 1706.469 | 1736.596 | 1747.353 | 117.559 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.59 | 25.58 | 180 | 0 | 7.034 | 1278.295 | 1300.912 | 1306.875 | 117.559 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.06 | 17.055 | 120 | 0 | 7.034 | 854.555 | 876.867 | 882.333 | 118.875 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.253 | 14.223 | 100 | 0 | 7.016 | 797.784 | 853.512 | 865.127 | 118.875 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.529 | 8.526 | 60 | 0 | 7.035 | 427.004 | 438.264 | 441.625 | 118.875 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.688 | 5.68 | 40 | 0 | 7.032 | 284.049 | 289.777 | 294.686 | 118.875 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.002 | 1803 | 0 | 360.453 | 2.748 | 3.205 | 3.318 | 118.875 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.007 | 531 | 0 | 106.106 | 9.35 | 10.162 | 10.52 | 118.875 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.009 | 2.013 | 367 | 0 | 73.268 | 13.626 | 14.08 | 14.322 | 120.184 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.049 | 2.014 | 100 | 0 | 19.806 | 50.366 | 50.843 | 51.354 | 120.184 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.029 | 2.013 | 50 | 0 | 9.942 | 100.482 | 100.963 | 101.341 | 120.184 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.014 | 2.007 | 25 | 0 | 4.986 | 200.485 | 200.545 | 200.972 | 120.184 | 20 |

## Caveats

- This harness uses a built-in Ruby HTTP client, so it is a practical local simulation rather than a replacement for wrk/wrk2.
- Latency is closed-loop request latency. Use a constant-rate load tool before making production tail-latency claims.
- RSS sampling depends on `ps`; sandboxed environments may mark memory metrics unavailable.
- GC deltas are reported only when before/after probes hit the same worker. Puma cluster rows keep raw sampled metrics but leave aggregate GC deltas blank until per-worker aggregation exists.
- Compare absolute values first. Percent deltas are only meaningful with the raw latency, throughput, CPU, RSS, and GC numbers beside them.
