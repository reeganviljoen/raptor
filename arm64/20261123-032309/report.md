# Puma vs Raptor Simulation

Run ID: `20261123-032309`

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
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.14 | 16.114 | 1000 | 0 | 61.959 | 40.983 | 42.028 | 42.959 | 28.031 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.114 | 16.111 | 1000 | 0 | 62.058 | 40.978 | 41.964 | 42.245 | 28.145 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.1 | 1000 | 0 | 62.078 | 40.981 | 41.956 | 42.29 | 28.152 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.104 | 16.105 | 1000 | 0 | 62.098 | 40.978 | 41.95 | 42.272 | 28.168 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.101 | 1000 | 0 | 62.065 | 40.977 | 41.97 | 42.246 | 28.211 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.105 | 16.103 | 1000 | 0 | 62.093 | 40.974 | 41.966 | 42.257 | 28.215 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.103 | 16.101 | 1000 | 0 | 62.1 | 40.978 | 41.945 | 42.193 | 28.227 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.115 | 1000 | 0 | 62.067 | 40.98 | 41.975 | 42.293 | 29.078 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.442 | 15.525 | 1000 | 0 | 64.759 | 40.968 | 41.964 | 42.186 | 29.078 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.815 | 15.158 | 1000 | 0 | 67.498 | 40.967 | 41.969 | 42.466 | 29.078 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.001 | 12645 | 0 | 2527.587 | 1.036 | 2.097 | 7.594 | 29.273 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.968 | 14.857 | 1000 | 0 | 66.809 | 40.977 | 41.985 | 42.949 | 33.676 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.098 | 12.529 | 1000 | 0 | 76.349 | 41.234 | 42.278 | 43.321 | 33.676 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.534 | 13.266 | 1000 | 0 | 79.782 | 41.002 | 42.196 | 43.118 | 33.676 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.032 | 9668 | 0 | 1932.889 | 1.272 | 2.668 | 42.085 | 33.746 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.155 | 12.862 | 1000 | 0 | 70.648 | 41.935 | 42.929 | 43.232 | 40.762 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.457 | 14.82 | 1000 | 0 | 74.31 | 41.951 | 43.112 | 44.225 | 40.762 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.102 | 14.349 | 1000 | 0 | 70.912 | 41.942 | 42.975 | 44.025 | 40.762 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.003 | 7692 | 0 | 1537.638 | 1.668 | 3.507 | 12.351 | 40.762 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.868 | 15.224 | 1000 | 0 | 67.259 | 41.971 | 43.354 | 44.658 | 48.145 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.327 | 15.417 | 1000 | 0 | 69.8 | 42.927 | 44.765 | 47.056 | 47.633 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.433 | 14.937 | 1000 | 0 | 69.286 | 42.934 | 44.895 | 46.297 | 47.633 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.018 | 2.004 | 5235 | 0 | 1043.181 | 2.49 | 5.064 | 17.86 | 49.109 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.257 | 16.164 | 1000 | 0 | 65.542 | 43.038 | 46.012 | 48.312 | 53.527 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.705 | 16.533 | 1000 | 0 | 63.673 | 43.994 | 46.967 | 49.053 | 53.324 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.344 | 16.699 | 1000 | 0 | 61.185 | 43.996 | 47.173 | 50.303 | 53.324 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.007 | 3692 | 0 | 737.566 | 3.797 | 6.959 | 14.56 | 60.023 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.552 | 17.438 | 1000 | 0 | 60.416 | 45.578 | 49.895 | 51.696 | 68.426 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.014 | 28.774 | 363 | 0 | 12.511 | 241.919 | 242.992 | 19616.599 | 68.656 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.418 | 19.163 | 243 | 0 | 12.514 | 241.782 | 242.843 | 12807.291 | 68.68 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.621 | 14.363 | 183 | 0 | 12.516 | 241.737 | 242.468 | 10022.624 | 68.688 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.828 | 9.587 | 123 | 0 | 12.515 | 241.672 | 242.431 | 5231.59 | 68.703 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.827 | 9.588 | 103 | 0 | 10.482 | 241.653 | 242.936 | 5130.546 | 68.707 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.036 | 4.792 | 63 | 0 | 12.51 | 241.725 | 242.426 | 242.452 | 68.715 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.027 | 4.79 | 42 | 0 | 8.355 | 240.977 | 242.086 | 242.242 | 68.715 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.006 | 2.017 | 122 | 0 | 24.372 | 41.968 | 42.122 | 42.932 | 68.715 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.002 | 2.042 | 109 | 0 | 21.792 | 46.965 | 47.214 | 47.955 | 68.879 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.024 | 2.008 | 99 | 0 | 19.706 | 50.969 | 51.97 | 51.995 | 68.879 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.016 | 2.077 | 55 | 0 | 10.965 | 91.953 | 92.179 | 92.991 | 68.879 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.071 | 2.088 | 36 | 0 | 7.1 | 141.958 | 141.999 | 142.619 | 68.879 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 2.375 | 21 | 0 | 4.169 | 241.919 | 242.068 | 242.072 | 68.883 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.105 | 16.105 | 1000 | 0 | 62.094 | 40.978 | 41.98 | 42.344 | 27.434 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.105 | 16.096 | 1000 | 0 | 62.093 | 40.978 | 41.964 | 42.286 | 27.68 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.103 | 16.088 | 1000 | 0 | 62.099 | 40.979 | 41.916 | 42.28 | 27.695 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.097 | 1000 | 0 | 62.066 | 40.979 | 41.971 | 42.268 | 27.754 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.102 | 1000 | 0 | 62.083 | 40.979 | 41.976 | 42.212 | 27.773 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.097 | 1000 | 0 | 62.07 | 40.978 | 41.976 | 42.278 | 27.777 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.121 | 16.092 | 1000 | 0 | 62.031 | 40.979 | 41.954 | 42.266 | 27.797 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.143 | 1000 | 0 | 62.074 | 40.968 | 41.96 | 42.148 | 28.176 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.164 | 13.906 | 1000 | 0 | 65.946 | 40.963 | 41.968 | 42.153 | 28.289 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.422 | 15.359 | 1000 | 0 | 64.841 | 40.963 | 41.97 | 42.515 | 28.324 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.002 | 12308 | 0 | 2460.862 | 1.058 | 2.176 | 7.946 | 28.828 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.21 | 14.656 | 1000 | 0 | 65.747 | 40.973 | 41.986 | 42.929 | 33.012 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.12 | 12.428 | 1000 | 0 | 76.219 | 41.061 | 42.328 | 43.142 | 33.012 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.012 | 12.527 | 1000 | 0 | 76.854 | 41.554 | 42.749 | 43.225 | 33.012 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.002 | 9378 | 0 | 1874.559 | 1.304 | 2.723 | 42.54 | 33.328 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.116 | 12.579 | 1000 | 0 | 70.842 | 41.935 | 42.908 | 43.642 | 39.734 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.335 | 14.406 | 1000 | 0 | 69.76 | 41.953 | 43.01 | 44.027 | 39.734 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.524 | 13.418 | 1000 | 0 | 68.853 | 41.945 | 42.94 | 43.996 | 39.734 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.004 | 7236 | 0 | 1446.542 | 1.789 | 3.724 | 14.941 | 39.734 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.32 | 15.282 | 1000 | 0 | 65.274 | 41.978 | 43.542 | 45.667 | 45.613 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.61 | 15.578 | 1000 | 0 | 68.448 | 42.93 | 44.81 | 46.851 | 45.613 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.235 | 15.083 | 1000 | 0 | 70.249 | 42.954 | 45.31 | 47.844 | 45.613 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.004 | 5209 | 0 | 1041.006 | 2.505 | 5.245 | 17.283 | 46.547 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.637 | 16.193 | 1000 | 0 | 63.953 | 43.046 | 45.95 | 53.676 | 52.352 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.825 | 15.85 | 1000 | 0 | 63.189 | 43.987 | 46.881 | 48.59 | 50.328 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.221 | 16.64 | 1000 | 0 | 61.647 | 43.992 | 47.2 | 49.93 | 50.328 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.006 | 3596 | 0 | 718.238 | 3.883 | 7.1 | 16.838 | 56.34 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 17.148 | 17.327 | 1000 | 0 | 58.315 | 45.911 | 49.873 | 52.956 | 83.898 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.005 | 28.762 | 363 | 0 | 12.515 | 241.788 | 242.99 | 19608.885 | 84.207 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.421 | 19.175 | 243 | 0 | 12.512 | 241.736 | 243.139 | 12800.25 | 84.25 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.63 | 14.381 | 183 | 0 | 12.508 | 241.915 | 242.896 | 10023.083 | 84.258 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.823 | 9.588 | 123 | 0 | 12.522 | 241.414 | 242.639 | 5232.891 | 84.273 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.827 | 9.591 | 103 | 0 | 10.481 | 241.732 | 242.303 | 5133.245 | 84.277 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.035 | 4.789 | 63 | 0 | 12.513 | 241.524 | 242.447 | 242.942 | 84.277 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 4.791 | 42 | 0 | 8.339 | 241.783 | 242.312 | 242.661 | 84.289 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.011 | 2.018 | 122 | 0 | 24.347 | 41.962 | 42.943 | 42.975 | 84.293 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.009 | 2.028 | 109 | 0 | 21.761 | 46.965 | 47.942 | 47.993 | 84.293 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.034 | 2.005 | 99 | 0 | 19.667 | 50.982 | 51.962 | 52.002 | 84.301 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.015 | 2.074 | 55 | 0 | 10.968 | 91.95 | 92.379 | 92.709 | 84.336 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.074 | 2.089 | 36 | 0 | 7.096 | 141.967 | 142.304 | 142.948 | 84.34 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 2.377 | 21 | 0 | 4.168 | 241.924 | 242.106 | 242.226 | 84.34 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.114 | 16.09 | 1000 | 0 | 62.057 | 40.975 | 41.972 | 42.258 | 27.453 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.11 | 1000 | 0 | 62.081 | 40.971 | 41.964 | 42.18 | 27.691 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.104 | 1000 | 0 | 62.073 | 40.975 | 41.94 | 42.281 | 27.691 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.121 | 16.12 | 1000 | 0 | 62.032 | 40.972 | 41.969 | 42.51 | 27.797 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.126 | 16.127 | 1000 | 0 | 62.011 | 40.976 | 41.989 | 42.425 | 27.797 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.124 | 16.108 | 1000 | 0 | 62.018 | 40.975 | 41.971 | 42.449 | 27.797 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.104 | 1000 | 0 | 62.074 | 40.977 | 41.967 | 42.228 | 27.809 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.109 | 1000 | 0 | 62.063 | 40.978 | 41.968 | 42.151 | 28.52 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.531 | 15.103 | 1000 | 0 | 64.388 | 40.962 | 41.969 | 42.236 | 28.52 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.378 | 15.136 | 1000 | 0 | 65.029 | 40.96 | 41.968 | 42.905 | 28.52 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.001 | 2.002 | 11990 | 0 | 2397.29 | 1.092 | 2.252 | 8.186 | 28.887 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.733 | 13.905 | 1000 | 0 | 67.876 | 40.966 | 42.004 | 42.958 | 33.039 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.603 | 12.918 | 1000 | 0 | 79.349 | 41.7 | 42.84 | 43.385 | 33.039 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.083 | 12.107 | 1000 | 0 | 76.434 | 41.732 | 42.836 | 43.479 | 33.039 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.004 | 9312 | 0 | 1861.582 | 1.32 | 2.781 | 42.306 | 33.039 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.245 | 13.081 | 1000 | 0 | 70.202 | 41.93 | 42.936 | 43.469 | 38.527 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.479 | 14.329 | 1000 | 0 | 69.064 | 41.955 | 42.975 | 44.088 | 38.527 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.967 | 15.04 | 1000 | 0 | 71.597 | 41.958 | 43.074 | 45.025 | 38.527 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.003 | 2.003 | 7391 | 0 | 1477.45 | 1.716 | 3.811 | 18.079 | 38.973 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.015 | 15.428 | 1000 | 0 | 66.601 | 41.97 | 43.333 | 44.634 | 45.395 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.884 | 15.47 | 1000 | 0 | 67.186 | 42.667 | 44.575 | 46.739 | 45.387 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.955 | 15.247 | 1000 | 0 | 66.869 | 42.947 | 44.774 | 46.612 | 45.387 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.003 | 5175 | 0 | 1034.142 | 2.502 | 5.238 | 30.948 | 46.133 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.906 | 16.24 | 1000 | 0 | 62.869 | 43.031 | 45.175 | 47.229 | 51.293 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.069 | 15.825 | 1000 | 0 | 62.232 | 43.975 | 47.24 | 50.01 | 51.293 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.805 | 15.971 | 1000 | 0 | 63.273 | 44.061 | 47.253 | 49.672 | 51.293 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.008 | 2.007 | 3417 | 0 | 682.376 | 4.037 | 7.679 | 24.136 | 57.305 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 17.193 | 17.622 | 1000 | 0 | 58.162 | 46.499 | 50.105 | 51.533 | 82.863 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.012 | 28.771 | 363 | 0 | 12.512 | 241.825 | 243.012 | 19611.587 | 78.086 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.424 | 19.184 | 243 | 0 | 12.51 | 241.903 | 242.853 | 12804.478 | 78.137 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.621 | 14.379 | 183 | 0 | 12.516 | 241.705 | 242.814 | 10024.408 | 78.152 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.824 | 9.585 | 123 | 0 | 12.52 | 241.622 | 242.437 | 5229.991 | 78.168 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.828 | 9.584 | 103 | 0 | 10.481 | 241.711 | 242.666 | 5134.638 | 78.172 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.042 | 4.793 | 63 | 0 | 12.496 | 241.959 | 242.955 | 242.992 | 78.18 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.034 | 4.793 | 42 | 0 | 8.343 | 241.694 | 242.263 | 242.288 | 78.18 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.008 | 2.018 | 122 | 0 | 24.362 | 41.963 | 42.112 | 42.959 | 78.188 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.006 | 2.029 | 109 | 0 | 21.774 | 46.963 | 47.198 | 47.986 | 78.359 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.047 | 2.015 | 99 | 0 | 19.616 | 50.986 | 51.988 | 52.822 | 78.375 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.019 | 2.074 | 55 | 0 | 10.959 | 91.96 | 92.552 | 92.99 | 78.379 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.073 | 2.089 | 36 | 0 | 7.097 | 141.962 | 142.357 | 143.083 | 78.379 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.031 | 2.377 | 21 | 0 | 4.174 | 241.08 | 241.983 | 241.995 | 78.379 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.001 | 16453 | 0 | 3288.727 | 1.432 | 2.08 | 2.569 | 63.723 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16302 | 0 | 3259.79 | 1.445 | 2.125 | 2.625 | 63.988 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16794 | 0 | 3358.091 | 1.4 | 2.099 | 2.563 | 64.078 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15614 | 0 | 3121.934 | 1.507 | 2.42 | 3.054 | 64.25 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 16308 | 0 | 3260.48 | 1.437 | 2.167 | 2.642 | 65.91 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 13889 | 0 | 2777.231 | 1.693 | 2.564 | 3.192 | 66.109 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 15848 | 0 | 3168.094 | 1.473 | 2.258 | 2.779 | 66.215 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 15057 | 0 | 3009.862 | 1.554 | 2.504 | 3.066 | 68.898 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12191 | 0 | 2437.396 | 1.901 | 3.113 | 3.708 | 79.117 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6834 | 0 | 1366.039 | 3.428 | 6.004 | 6.866 | 72.707 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 13183 | 0 | 2635.865 | 1.744 | 2.977 | 3.439 | 78.902 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13511 | 0 | 2701.499 | 1.69 | 2.774 | 3.348 | 66.652 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10224 | 0 | 2043.849 | 2.182 | 3.687 | 5.253 | 99.16 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 4060 | 0 | 811.172 | 5.861 | 10.206 | 11.464 | 76.559 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9752 | 0 | 1949.532 | 2.202 | 4.121 | 6.023 | 71.621 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9603 | 0 | 1919.767 | 2.225 | 4.144 | 6.761 | 71.246 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 7501 | 0 | 1498.932 | 2.995 | 5.03 | 14.421 | 124.43 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.163 | 2288 | 0 | 456.685 | 10.807 | 17.631 | 20.312 | 80.883 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7171 | 0 | 1433.378 | 2.916 | 5.799 | 15.089 | 77.422 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7242 | 0 | 1447.608 | 2.915 | 5.708 | 15.075 | 77.422 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.006 | 4856 | 0 | 970.461 | 4.842 | 7.984 | 17.286 | 129.906 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.015 | 4.103 | 1277 | 0 | 254.633 | 19.269 | 31.188 | 35.407 | 83.992 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.004 | 4932 | 0 | 984.99 | 4.347 | 8.578 | 18.171 | 76.566 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 4928 | 0 | 984.844 | 4.376 | 8.402 | 18.605 | 76.633 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.011 | 2.011 | 2605 | 0 | 519.828 | 9.532 | 14.947 | 16.924 | 113.766 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.546 | 7.689 | 1000 | 0 | 132.524 | 37.509 | 59.329 | 68.239 | 87.191 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 3484 | 0 | 696.021 | 6.652 | 12.016 | 13.425 | 89.387 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 3518 | 0 | 702.804 | 6.704 | 12.076 | 13.318 | 89.453 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.851 | 50.881 | 360 | 0 | 7.079 | 2578.491 | 2611.579 | 2621.861 | 108.426 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.915 | 33.901 | 240 | 0 | 7.076 | 1713.784 | 1744.494 | 1765.913 | 113.016 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.437 | 25.431 | 180 | 0 | 7.076 | 1282.256 | 1310.769 | 1318.459 | 115.684 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.949 | 16.943 | 120 | 0 | 7.08 | 854.838 | 879.523 | 885.097 | 115.813 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.138 | 14.121 | 100 | 0 | 7.073 | 749.643 | 835.958 | 838.69 | 115.813 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.474 | 8.472 | 60 | 0 | 7.081 | 423.122 | 442.823 | 452.337 | 106.477 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.651 | 5.644 | 40 | 0 | 7.078 | 282.596 | 288.907 | 294.786 | 106.477 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.0 | 3568 | 0 | 713.401 | 1.36 | 1.505 | 1.757 | 120.484 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.0 | 940 | 0 | 187.942 | 5.28 | 5.393 | 5.582 | 120.484 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.007 | 2.01 | 480 | 0 | 95.866 | 10.377 | 10.503 | 10.706 | 122.984 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.007 | 2.026 | 99 | 0 | 19.773 | 50.521 | 50.615 | 50.7 | 122.984 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.031 | 2.015 | 50 | 0 | 9.938 | 100.541 | 100.663 | 100.751 | 122.988 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.016 | 2.007 | 25 | 0 | 4.984 | 200.566 | 200.678 | 200.705 | 122.988 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17403 | 0 | 3479.806 | 1.356 | 1.96 | 2.403 | 63.809 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17304 | 0 | 3460.01 | 1.364 | 1.972 | 2.483 | 63.902 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 18071 | 0 | 3613.379 | 1.31 | 1.899 | 2.308 | 64.035 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17001 | 0 | 3399.321 | 1.391 | 2.187 | 2.635 | 64.512 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16970 | 0 | 3393.428 | 1.388 | 2.07 | 2.532 | 66.047 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15259 | 0 | 3051.193 | 1.544 | 2.337 | 2.862 | 66.184 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17112 | 0 | 3421.774 | 1.37 | 2.082 | 2.535 | 66.219 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16491 | 0 | 3297.299 | 1.423 | 2.254 | 2.755 | 68.363 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13515 | 0 | 2702.274 | 1.722 | 2.796 | 3.323 | 77.863 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7240 | 0 | 1447.207 | 3.25 | 5.667 | 6.512 | 71.582 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13440 | 0 | 2687.276 | 1.712 | 2.93 | 3.385 | 76.945 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 13670 | 0 | 2733.195 | 1.691 | 2.805 | 3.297 | 66.531 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9830 | 0 | 1965.32 | 2.223 | 3.943 | 7.036 | 100.051 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 4067 | 0 | 812.483 | 5.81 | 10.218 | 11.315 | 79.371 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9864 | 0 | 1972.028 | 2.166 | 4.096 | 5.955 | 71.84 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 10271 | 0 | 2053.462 | 2.086 | 3.948 | 5.992 | 71.715 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8114 | 0 | 1622.212 | 2.788 | 4.638 | 7.441 | 134.047 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.056 | 2437 | 0 | 486.534 | 9.876 | 17.307 | 19.061 | 82.543 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7848 | 0 | 1568.873 | 2.681 | 5.185 | 14.396 | 78.301 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7661 | 0 | 1531.492 | 2.717 | 5.387 | 14.758 | 78.301 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.004 | 5055 | 0 | 1010.089 | 4.629 | 7.728 | 17.333 | 131.555 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.018 | 3.788 | 1289 | 0 | 256.895 | 18.983 | 31.8 | 35.333 | 87.012 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.003 | 5202 | 0 | 1039.432 | 4.057 | 8.009 | 18.883 | 80.316 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 5283 | 0 | 1055.665 | 4.059 | 7.763 | 17.768 | 80.324 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.01 | 2715 | 0 | 542.155 | 9.115 | 14.353 | 16.302 | 105.758 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.468 | 7.315 | 1000 | 0 | 133.898 | 37.113 | 60.621 | 67.811 | 88.34 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.007 | 3516 | 0 | 702.206 | 6.573 | 12.15 | 13.623 | 87.648 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3587 | 0 | 716.606 | 6.453 | 11.871 | 13.108 | 87.648 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.963 | 50.939 | 360 | 0 | 7.064 | 2548.238 | 2569.975 | 2579.269 | 103.367 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.964 | 33.968 | 240 | 0 | 7.066 | 1697.722 | 1708.536 | 1721.698 | 112.465 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.485 | 25.487 | 180 | 0 | 7.063 | 1274.011 | 1289.273 | 1295.913 | 106.949 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.984 | 16.992 | 120 | 0 | 7.065 | 849.027 | 863.533 | 866.295 | 107.453 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.165 | 14.227 | 100 | 0 | 7.06 | 817.054 | 849.444 | 849.616 | 111.91 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.496 | 8.494 | 60 | 0 | 7.062 | 424.612 | 427.953 | 430.983 | 111.91 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.662 | 5.66 | 40 | 0 | 7.065 | 283.142 | 285.806 | 285.84 | 111.914 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.0 | 3502 | 0 | 700.213 | 1.381 | 1.539 | 1.826 | 121.75 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.001 | 936 | 0 | 187.116 | 5.299 | 5.449 | 5.705 | 121.75 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.009 | 2.005 | 482 | 0 | 96.22 | 10.348 | 10.475 | 10.754 | 124.5 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.008 | 2.026 | 99 | 0 | 19.769 | 50.527 | 50.654 | 50.751 | 124.625 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.035 | 2.015 | 50 | 0 | 9.93 | 100.606 | 100.949 | 101.141 | 124.625 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.019 | 2.007 | 25 | 0 | 4.981 | 200.599 | 201.13 | 201.186 | 124.625 | 20 |
| yjit-off | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17556 | 0 | 3510.475 | 1.342 | 1.955 | 2.419 | 63.582 | 20 |
| yjit-off | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16672 | 0 | 3333.679 | 1.415 | 2.062 | 2.533 | 64.164 | 20 |
| yjit-off | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16738 | 0 | 3346.648 | 1.408 | 2.067 | 2.564 | 63.613 | 20 |
| yjit-off | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17024 | 0 | 3403.983 | 1.392 | 2.155 | 2.586 | 63.813 | 20 |
| yjit-off | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17457 | 0 | 3490.586 | 1.355 | 1.938 | 2.437 | 65.18 | 20 |
| yjit-off | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14898 | 0 | 2978.859 | 1.589 | 2.358 | 2.954 | 65.391 | 20 |
| yjit-off | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 16546 | 0 | 3308.059 | 1.423 | 2.115 | 2.62 | 66.23 | 20 |
| yjit-off | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 15751 | 0 | 3149.564 | 1.491 | 2.351 | 2.836 | 66.836 | 20 |
| yjit-off | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 13050 | 0 | 2609.18 | 1.78 | 2.897 | 3.456 | 74.254 | 20 |
| yjit-off | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 7067 | 0 | 1412.541 | 3.324 | 5.813 | 6.638 | 69.988 | 20 |
| yjit-off | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12624 | 0 | 2523.826 | 1.82 | 3.134 | 3.657 | 73.824 | 20 |
| yjit-off | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 12845 | 0 | 2568.377 | 1.734 | 2.892 | 3.56 | 65.895 | 20 |
| yjit-off | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9852 | 0 | 1969.496 | 2.24 | 3.867 | 5.878 | 95.902 | 20 |
| yjit-off | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 3915 | 0 | 782.096 | 6.177 | 10.552 | 11.929 | 74.703 | 20 |
| yjit-off | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9004 | 0 | 1800.147 | 2.336 | 4.478 | 6.954 | 72.207 | 20 |
| yjit-off | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.002 | 9498 | 0 | 1897.609 | 2.23 | 4.208 | 6.566 | 72.207 | 20 |
| yjit-off | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7614 | 0 | 1521.879 | 2.924 | 4.955 | 8.416 | 124.363 | 20 |
| yjit-off | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.011 | 2.102 | 2286 | 0 | 456.231 | 10.729 | 18.042 | 20.302 | 78.789 | 20 |
| yjit-off | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7045 | 0 | 1408.171 | 2.99 | 5.779 | 11.308 | 76.23 | 20 |
| yjit-off | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 6898 | 0 | 1378.799 | 3.033 | 5.983 | 15.622 | 76.23 | 20 |
| yjit-off | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4700 | 0 | 939.263 | 4.964 | 8.15 | 19.871 | 125.262 | 20 |
| yjit-off | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.019 | 4.055 | 1199 | 0 | 238.897 | 20.688 | 23.586 | 37.835 | 81.609 | 20 |
| yjit-off | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4670 | 0 | 933.279 | 4.621 | 8.859 | 21.241 | 78.773 | 20 |
| yjit-off | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.015 | 2.004 | 4851 | 0 | 967.366 | 4.441 | 8.451 | 20.213 | 78.773 | 20 |
| yjit-off | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.009 | 2495 | 0 | 498.117 | 9.994 | 15.697 | 17.591 | 97.781 | 20 |
| yjit-off | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.842 | 7.558 | 1000 | 0 | 127.521 | 38.705 | 62.69 | 70.719 | 80.41 | 20 |
| yjit-off | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.008 | 2.007 | 2741 | 0 | 547.372 | 8.513 | 15.466 | 17.454 | 82.762 | 20 |
| yjit-off | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.007 | 3029 | 0 | 604.947 | 7.645 | 14.019 | 16.133 | 82.762 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 51.022 | 51.063 | 360 | 0 | 7.056 | 2550.384 | 2565.347 | 2569.947 | 101.18 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 34.022 | 34.028 | 240 | 0 | 7.054 | 1701.479 | 1716.403 | 1728.07 | 103.945 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.522 | 25.511 | 180 | 0 | 7.053 | 1275.448 | 1289.984 | 1295.638 | 104.012 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 17.016 | 17.016 | 120 | 0 | 7.052 | 850.672 | 864.909 | 873.227 | 104.078 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.184 | 14.202 | 100 | 0 | 7.05 | 818.715 | 851.845 | 852.817 | 112.516 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.502 | 8.513 | 60 | 0 | 7.057 | 425.161 | 429.983 | 436.589 | 112.52 | 20 |
| yjit-off | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.671 | 5.671 | 40 | 0 | 7.053 | 283.433 | 285.663 | 289.991 | 112.52 | 20 |
| yjit-off | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.0 | 3511 | 0 | 702.115 | 1.373 | 1.557 | 1.84 | 114.73 | 20 |
| yjit-off | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.001 | 930 | 0 | 185.95 | 5.329 | 5.471 | 5.687 | 117.23 | 20 |
| yjit-off | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.007 | 2.002 | 478 | 0 | 95.462 | 10.412 | 10.681 | 10.922 | 117.418 | 20 |
| yjit-off | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.006 | 2.026 | 99 | 0 | 19.775 | 50.505 | 50.657 | 50.78 | 117.422 | 20 |
| yjit-off | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.032 | 2.016 | 50 | 0 | 9.936 | 100.564 | 100.705 | 100.875 | 117.422 | 20 |
| yjit-off | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.016 | 2.008 | 25 | 0 | 4.984 | 200.561 | 200.673 | 200.685 | 117.422 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.115 | 16.136 | 1000 | 0 | 62.054 | 40.975 | 41.968 | 42.286 | 29.078 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.114 | 16.115 | 1000 | 0 | 62.059 | 40.975 | 41.962 | 42.34 | 29.406 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.101 | 1000 | 0 | 62.068 | 40.974 | 41.954 | 42.256 | 29.688 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.112 | 16.112 | 1000 | 0 | 62.066 | 40.975 | 41.964 | 42.132 | 29.813 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.105 | 1000 | 0 | 62.081 | 40.977 | 41.942 | 42.332 | 29.883 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.116 | 16.104 | 1000 | 0 | 62.052 | 40.974 | 41.973 | 42.269 | 29.883 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.101 | 1000 | 0 | 62.078 | 40.972 | 41.969 | 42.199 | 29.914 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.108 | 16.106 | 1000 | 0 | 62.08 | 40.974 | 41.968 | 42.14 | 30.605 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.079 | 14.523 | 1000 | 0 | 66.318 | 40.966 | 41.966 | 42.258 | 30.633 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.847 | 15.16 | 1000 | 0 | 67.353 | 40.962 | 41.955 | 42.304 | 30.633 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 12075 | 0 | 2414.095 | 1.101 | 2.191 | 8.979 | 30.887 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.168 | 14.701 | 1000 | 0 | 65.93 | 40.97 | 41.981 | 42.776 | 35.145 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.851 | 10.236 | 1000 | 0 | 84.378 | 40.976 | 42.214 | 43.122 | 35.145 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.703 | 9.885 | 1000 | 0 | 85.45 | 41.033 | 42.361 | 43.349 | 35.148 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.002 | 9005 | 0 | 1799.262 | 1.396 | 2.944 | 20.7 | 35.234 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.916 | 13.231 | 1000 | 0 | 71.858 | 41.923 | 42.88 | 44.153 | 44.094 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.085 | 13.685 | 1000 | 0 | 76.423 | 41.929 | 42.935 | 43.831 | 41.223 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.997 | 14.251 | 1000 | 0 | 76.938 | 41.934 | 42.972 | 54.18 | 41.223 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.003 | 7125 | 0 | 1423.67 | 1.794 | 3.806 | 28.034 | 41.598 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.924 | 14.433 | 1000 | 0 | 67.006 | 41.969 | 43.496 | 45.695 | 47.938 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.097 | 15.402 | 1000 | 0 | 66.238 | 41.993 | 43.972 | 46.292 | 47.938 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.175 | 15.167 | 1000 | 0 | 70.545 | 42.02 | 44.186 | 46.276 | 47.938 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.005 | 4975 | 0 | 994.139 | 2.587 | 5.354 | 22.262 | 50.766 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.558 | 16.052 | 1000 | 0 | 64.276 | 43.241 | 45.395 | 47.79 | 58.875 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.621 | 15.94 | 1000 | 0 | 64.017 | 43.934 | 46.305 | 49.293 | 58.883 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.762 | 15.985 | 1000 | 0 | 63.442 | 43.955 | 46.126 | 53.995 | 58.883 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.006 | 3546 | 0 | 708.45 | 3.87 | 7.228 | 22.563 | 62.891 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.61 | 17.164 | 1000 | 0 | 60.204 | 45.332 | 49.693 | 51.893 | 85.867 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 28.983 | 28.76 | 363 | 0 | 12.524 | 241.518 | 242.62 | 19603.462 | 86.309 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.406 | 19.165 | 243 | 0 | 12.522 | 241.527 | 242.484 | 12802.884 | 86.352 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.62 | 14.374 | 183 | 0 | 12.517 | 241.729 | 242.658 | 10020.927 | 86.359 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.826 | 9.586 | 123 | 0 | 12.518 | 241.568 | 242.417 | 5233.046 | 86.363 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.83 | 9.586 | 103 | 0 | 10.478 | 241.894 | 242.852 | 5133.618 | 86.363 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.033 | 4.79 | 63 | 0 | 12.517 | 241.454 | 242.38 | 242.859 | 86.367 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.033 | 4.789 | 42 | 0 | 8.345 | 241.691 | 242.23 | 242.247 | 86.371 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.01 | 2.019 | 122 | 0 | 24.352 | 41.968 | 42.065 | 43.003 | 86.453 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.015 | 2.032 | 114 | 0 | 22.732 | 44.965 | 45.454 | 45.929 | 86.488 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.039 | 97 | 0 | 19.374 | 51.964 | 52.091 | 52.963 | 86.508 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.059 | 2.054 | 56 | 0 | 11.07 | 90.966 | 91.099 | 91.949 | 86.523 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.045 | 2.084 | 36 | 0 | 7.136 | 140.968 | 141.982 | 141.999 | 86.523 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.038 | 2.376 | 21 | 0 | 4.169 | 241.901 | 242.137 | 242.823 | 86.523 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.102 | 16.117 | 1000 | 0 | 62.105 | 40.977 | 41.973 | 42.277 | 29.262 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.12 | 16.118 | 1000 | 0 | 62.036 | 40.98 | 41.975 | 42.521 | 29.555 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.104 | 16.114 | 1000 | 0 | 62.097 | 40.978 | 41.979 | 42.189 | 29.641 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.101 | 16.101 | 1000 | 0 | 62.108 | 40.979 | 41.963 | 42.208 | 29.695 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.107 | 16.102 | 1000 | 0 | 62.084 | 40.979 | 41.968 | 42.3 | 29.793 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.106 | 16.095 | 1000 | 0 | 62.089 | 40.979 | 41.955 | 42.214 | 29.84 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.101 | 16.098 | 1000 | 0 | 62.11 | 40.979 | 41.958 | 42.314 | 29.844 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.109 | 16.097 | 1000 | 0 | 62.076 | 40.978 | 41.961 | 42.448 | 30.563 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.319 | 15.103 | 1000 | 0 | 65.278 | 40.958 | 41.957 | 42.495 | 30.613 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.288 | 15.117 | 1000 | 0 | 65.409 | 40.959 | 41.965 | 42.185 | 30.637 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 11940 | 0 | 2387.109 | 1.116 | 2.187 | 7.244 | 31.004 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.496 | 14.459 | 1000 | 0 | 68.985 | 40.968 | 41.998 | 42.937 | 37.039 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.331 | 11.323 | 1000 | 0 | 88.257 | 41.007 | 42.376 | 43.353 | 37.047 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.195 | 10.891 | 1000 | 0 | 82.004 | 41.012 | 42.493 | 43.886 | 37.047 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.003 | 9048 | 0 | 1808.77 | 1.391 | 2.853 | 41.273 | 37.266 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.408 | 11.854 | 1000 | 0 | 74.58 | 41.918 | 42.908 | 43.741 | 41.434 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.592 | 13.959 | 1000 | 0 | 73.572 | 41.932 | 42.939 | 43.815 | 41.434 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 12.438 | 13.825 | 1000 | 0 | 80.4 | 41.937 | 43.062 | 55.334 | 41.441 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.003 | 7129 | 0 | 1424.561 | 1.775 | 3.707 | 21.844 | 42.586 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.201 | 15.307 | 1000 | 0 | 70.42 | 41.968 | 43.27 | 44.522 | 47.996 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.057 | 14.97 | 1000 | 0 | 71.137 | 41.995 | 44.132 | 45.842 | 47.996 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.763 | 15.184 | 1000 | 0 | 67.738 | 42.033 | 44.033 | 56.23 | 47.996 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.005 | 2.005 | 3944 | 0 | 787.966 | 3.241 | 7.167 | 28.374 | 50.746 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.193 | 16.069 | 1000 | 0 | 65.82 | 43.824 | 45.742 | 53.129 | 54.082 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.95 | 15.265 | 1000 | 0 | 66.889 | 43.993 | 47.431 | 50.666 | 53.906 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.268 | 15.511 | 1000 | 0 | 65.496 | 43.942 | 46.714 | 50.036 | 53.906 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.007 | 2.147 | 2657 | 0 | 530.668 | 5.222 | 9.63 | 29.532 | 59.918 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.276 | 16.765 | 1000 | 0 | 61.442 | 45.941 | 50.62 | 63.142 | 68.68 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.001 | 28.768 | 363 | 0 | 12.517 | 241.736 | 242.843 | 19609.711 | 66.75 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.419 | 19.169 | 243 | 0 | 12.514 | 241.724 | 242.875 | 12805.208 | 66.766 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.622 | 14.375 | 183 | 0 | 12.516 | 241.758 | 242.643 | 10020.41 | 66.773 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.826 | 9.583 | 123 | 0 | 12.518 | 241.574 | 242.451 | 5233.233 | 66.781 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.826 | 9.587 | 103 | 0 | 10.482 | 241.674 | 242.368 | 5132.268 | 66.785 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.039 | 4.793 | 63 | 0 | 12.502 | 241.887 | 242.458 | 242.687 | 66.785 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 4.792 | 42 | 0 | 8.338 | 241.905 | 242.262 | 242.633 | 66.785 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.009 | 2.018 | 122 | 0 | 24.357 | 41.967 | 42.422 | 42.962 | 66.836 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.015 | 2.031 | 114 | 0 | 22.733 | 44.969 | 45.26 | 46.014 | 66.863 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.007 | 2.04 | 97 | 0 | 19.373 | 51.963 | 52.052 | 52.929 | 66.863 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.066 | 2.058 | 56 | 0 | 11.054 | 90.972 | 91.97 | 92.431 | 66.863 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.042 | 2.087 | 36 | 0 | 7.14 | 140.959 | 141.667 | 142.48 | 66.863 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.042 | 2.377 | 21 | 0 | 4.165 | 241.948 | 242.979 | 242.997 | 66.863 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.105 | 16.132 | 1000 | 0 | 62.093 | 40.973 | 41.962 | 42.279 | 29.059 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.115 | 16.103 | 1000 | 0 | 62.055 | 40.977 | 41.96 | 42.371 | 29.535 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.103 | 16.106 | 1000 | 0 | 62.102 | 40.972 | 41.963 | 42.324 | 29.609 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.104 | 1000 | 0 | 62.063 | 40.976 | 41.969 | 42.293 | 29.73 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.111 | 16.11 | 1000 | 0 | 62.069 | 40.977 | 41.966 | 42.333 | 29.816 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.11 | 16.1 | 1000 | 0 | 62.073 | 40.971 | 41.969 | 42.159 | 29.828 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.113 | 16.095 | 1000 | 0 | 62.061 | 40.973 | 41.972 | 42.288 | 29.836 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.118 | 16.127 | 1000 | 0 | 62.041 | 40.971 | 41.969 | 42.33 | 30.551 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.2 | 15.398 | 1000 | 0 | 65.791 | 40.959 | 41.958 | 42.456 | 30.551 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.0 | 15.711 | 1000 | 0 | 66.667 | 40.955 | 41.95 | 42.276 | 30.57 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 12013 | 0 | 2401.799 | 1.103 | 2.181 | 7.861 | 30.926 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.114 | 14.812 | 1000 | 0 | 66.164 | 40.972 | 41.974 | 42.936 | 35.066 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 11.355 | 11.859 | 1000 | 0 | 88.067 | 40.966 | 42.038 | 42.949 | 35.074 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.031 | 11.398 | 1000 | 0 | 76.741 | 40.988 | 42.168 | 43.342 | 35.074 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.002 | 2.002 | 9353 | 0 | 1869.68 | 1.309 | 2.755 | 41.84 | 35.305 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.097 | 13.344 | 1000 | 0 | 76.354 | 41.916 | 42.947 | 43.339 | 40.926 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 13.124 | 14.333 | 1000 | 0 | 76.196 | 41.931 | 42.909 | 44.625 | 40.926 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.026 | 13.364 | 1000 | 0 | 71.299 | 41.94 | 42.973 | 48.684 | 40.926 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.002 | 7373 | 0 | 1473.549 | 1.712 | 3.483 | 21.94 | 40.926 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.368 | 14.753 | 1000 | 0 | 69.599 | 41.958 | 43.172 | 44.568 | 48.758 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.623 | 15.189 | 1000 | 0 | 68.387 | 41.977 | 44.005 | 47.067 | 45.719 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 14.385 | 15.048 | 1000 | 0 | 69.518 | 42.13 | 44.576 | 57.323 | 45.719 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.004 | 2.004 | 4846 | 0 | 968.39 | 2.626 | 5.544 | 23.268 | 46.59 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.411 | 16.046 | 1000 | 0 | 64.887 | 43.572 | 46.135 | 54.923 | 58.234 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.101 | 15.599 | 1000 | 0 | 66.221 | 43.931 | 46.397 | 48.625 | 58.234 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 15.408 | 15.861 | 1000 | 0 | 64.899 | 43.959 | 47.172 | 57.572 | 58.234 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 5.006 | 2.006 | 3278 | 0 | 654.761 | 4.17 | 7.97 | 24.815 | 62.242 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | raptor-3r | 3 | 16.641 | 16.932 | 1000 | 0 | 60.093 | 45.946 | 50.296 | 65.28 | 85.137 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 29.002 | 28.759 | 363 | 0 | 12.517 | 241.753 | 243.027 | 19606.339 | 85.645 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 19.42 | 19.167 | 243 | 0 | 12.513 | 241.78 | 242.952 | 12804.455 | 85.648 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 14.623 | 14.382 | 183 | 0 | 12.515 | 241.735 | 242.611 | 10023.039 | 85.66 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.832 | 9.587 | 123 | 0 | 12.511 | 241.733 | 242.735 | 5230.565 | 85.66 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 9.823 | 9.582 | 103 | 0 | 10.486 | 241.5 | 242.39 | 5129.946 | 85.664 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.037 | 4.792 | 63 | 0 | 12.508 | 241.719 | 242.237 | 242.4 | 85.664 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.031 | 4.795 | 42 | 0 | 8.349 | 241.112 | 242.2 | 242.244 | 85.668 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.011 | 2.019 | 122 | 0 | 24.347 | 41.96 | 42.695 | 42.963 | 85.727 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.019 | 2.031 | 114 | 0 | 22.714 | 44.962 | 45.926 | 45.965 | 85.758 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.008 | 2.041 | 97 | 0 | 19.369 | 51.962 | 52.254 | 52.964 | 85.777 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.076 | 2.061 | 56 | 0 | 11.033 | 91.002 | 91.977 | 92.005 | 85.813 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.047 | 2.084 | 36 | 0 | 7.133 | 140.982 | 141.963 | 141.978 | 85.816 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | raptor-3r | 3 | 5.04 | 2.378 | 21 | 0 | 4.167 | 241.955 | 242.367 | 242.486 | 85.816 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16451 | 0 | 3289.403 | 1.41 | 2.277 | 2.781 | 68.164 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16060 | 0 | 3211.349 | 1.45 | 2.323 | 2.826 | 68.414 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16441 | 0 | 3287.529 | 1.415 | 2.259 | 2.784 | 68.73 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16200 | 0 | 3239.234 | 1.454 | 2.201 | 2.738 | 68.953 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16398 | 0 | 3278.905 | 1.412 | 2.331 | 2.826 | 70.57 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 14688 | 0 | 2936.755 | 1.576 | 2.662 | 3.165 | 70.852 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16757 | 0 | 3350.628 | 1.382 | 2.291 | 2.744 | 70.898 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 15352 | 0 | 3069.627 | 1.52 | 2.393 | 2.961 | 73.289 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 11830 | 0 | 2365.258 | 1.92 | 3.444 | 3.944 | 82.875 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6494 | 0 | 1298.07 | 3.62 | 6.418 | 7.28 | 77.152 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 11587 | 0 | 2316.688 | 1.964 | 3.538 | 4.033 | 82.141 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 11889 | 0 | 2376.961 | 1.89 | 3.362 | 3.968 | 72.059 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9195 | 0 | 1838.241 | 2.319 | 4.26 | 5.999 | 98.699 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 3755 | 0 | 750.058 | 6.375 | 11.277 | 12.545 | 80.473 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9199 | 0 | 1839.161 | 2.28 | 4.34 | 6.414 | 74.762 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.021 | 9524 | 0 | 1904.102 | 2.218 | 4.202 | 5.912 | 74.262 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 7422 | 0 | 1483.664 | 2.817 | 5.305 | 20.706 | 116.93 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.011 | 2.105 | 2311 | 0 | 461.151 | 10.229 | 18.249 | 20.376 | 86.91 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.024 | 2.003 | 7005 | 0 | 1394.365 | 2.936 | 5.863 | 21.793 | 82.191 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.003 | 6935 | 0 | 1385.464 | 2.989 | 5.893 | 21.694 | 82.27 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 4767 | 0 | 952.729 | 4.414 | 8.449 | 24.813 | 125.051 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.018 | 4.011 | 1234 | 0 | 245.919 | 20.067 | 27.753 | 36.997 | 87.457 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 4973 | 0 | 993.755 | 4.176 | 8.419 | 23.958 | 87.758 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.004 | 4895 | 0 | 978.458 | 4.316 | 8.349 | 24.185 | 87.758 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.006 | 3252 | 0 | 649.766 | 7.468 | 11.968 | 13.715 | 123.66 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.792 | 7.617 | 1000 | 0 | 128.334 | 38.377 | 62.692 | 70.474 | 88.73 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.007 | 3187 | 0 | 636.498 | 7.173 | 13.244 | 14.654 | 91.039 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 3315 | 0 | 662.2 | 6.968 | 12.731 | 14.041 | 91.039 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.88 | 50.892 | 360 | 0 | 7.076 | 2543.543 | 2548.539 | 2549.461 | 109.641 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.921 | 33.919 | 240 | 0 | 7.075 | 1695.668 | 1700.429 | 1702.191 | 109.828 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.443 | 25.437 | 180 | 0 | 7.075 | 1271.918 | 1276.439 | 1277.026 | 109.832 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.96 | 16.955 | 120 | 0 | 7.076 | 847.824 | 852.099 | 852.454 | 109.895 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.193 | 14.132 | 100 | 0 | 7.046 | 839.722 | 848.105 | 848.423 | 109.957 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.478 | 8.478 | 60 | 0 | 7.077 | 423.785 | 425.701 | 425.856 | 109.957 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.652 | 5.652 | 40 | 0 | 7.077 | 282.481 | 282.953 | 283.718 | 109.957 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.003 | 1942 | 0 | 388.311 | 2.533 | 2.664 | 2.941 | 112.199 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.006 | 2.006 | 576 | 0 | 115.06 | 8.626 | 8.852 | 9.048 | 119.66 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.005 | 411 | 0 | 82.141 | 12.132 | 12.307 | 12.435 | 118.598 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.022 | 99 | 0 | 19.794 | 50.462 | 50.537 | 50.863 | 118.598 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.028 | 2.014 | 50 | 0 | 9.945 | 100.489 | 100.582 | 100.672 | 118.598 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.014 | 2.007 | 25 | 0 | 4.986 | 200.48 | 200.623 | 200.722 | 118.598 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16850 | 0 | 3369.335 | 1.384 | 2.168 | 2.698 | 68.066 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 16507 | 0 | 3300.726 | 1.414 | 2.239 | 2.748 | 68.242 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16936 | 0 | 3386.485 | 1.371 | 2.231 | 2.694 | 68.395 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16820 | 0 | 3363.117 | 1.396 | 2.156 | 2.619 | 68.633 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16814 | 0 | 3362.062 | 1.38 | 2.254 | 2.719 | 70.285 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 14752 | 0 | 2949.508 | 1.569 | 2.667 | 3.119 | 70.465 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16856 | 0 | 3370.453 | 1.386 | 2.202 | 2.686 | 70.934 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16742 | 0 | 3347.8 | 1.404 | 2.149 | 2.593 | 71.695 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.002 | 12630 | 0 | 2525.358 | 1.81 | 3.214 | 3.687 | 79.813 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6844 | 0 | 1367.863 | 3.483 | 5.945 | 6.76 | 75.504 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 12652 | 0 | 2529.495 | 1.815 | 3.215 | 3.673 | 79.121 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.032 | 2.002 | 13374 | 0 | 2657.883 | 1.479 | 2.59 | 3.579 | 69.977 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9489 | 0 | 1896.947 | 2.236 | 4.101 | 5.916 | 106.477 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.005 | 2.005 | 3882 | 0 | 775.614 | 6.201 | 10.777 | 12.072 | 81.535 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9486 | 0 | 1896.595 | 2.23 | 4.224 | 5.677 | 74.02 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9683 | 0 | 1935.881 | 2.193 | 4.132 | 5.669 | 73.703 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7518 | 0 | 1502.702 | 2.775 | 5.099 | 21.886 | 123.402 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.462 | 2125 | 0 | 424.14 | 11.346 | 17.338 | 21.801 | 87.391 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7393 | 0 | 1477.819 | 2.789 | 5.417 | 22.332 | 82.59 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 7222 | 0 | 1443.593 | 2.865 | 5.583 | 22.605 | 82.68 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.018 | 2.024 | 4987 | 0 | 993.78 | 4.236 | 8.033 | 25.043 | 125.219 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.018 | 3.909 | 1268 | 0 | 252.679 | 19.271 | 32.246 | 36.069 | 92.246 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.003 | 5063 | 0 | 1011.814 | 4.139 | 8.09 | 24.538 | 89.563 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.004 | 2.004 | 4915 | 0 | 982.25 | 4.288 | 8.259 | 24.935 | 89.563 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.009 | 2.006 | 3189 | 0 | 636.625 | 7.606 | 12.294 | 14.187 | 122.465 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.714 | 7.758 | 1000 | 0 | 129.632 | 38.164 | 60.705 | 70.181 | 96.941 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.006 | 3402 | 0 | 679.635 | 6.792 | 12.388 | 13.691 | 95.801 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.007 | 3473 | 0 | 693.726 | 6.729 | 12.167 | 13.393 | 95.863 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.904 | 50.891 | 360 | 0 | 7.072 | 2544.472 | 2551.645 | 2554.354 | 115.875 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.936 | 33.921 | 240 | 0 | 7.072 | 1696.562 | 1701.886 | 1702.988 | 121.758 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.445 | 25.443 | 180 | 0 | 7.074 | 1272.122 | 1277.33 | 1278.888 | 121.781 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.967 | 16.96 | 120 | 0 | 7.073 | 848.436 | 852.775 | 853.848 | 116.293 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.182 | 14.13 | 100 | 0 | 7.051 | 831.61 | 844.552 | 845.742 | 116.484 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.481 | 8.478 | 60 | 0 | 7.074 | 423.896 | 426.095 | 427.683 | 116.484 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.653 | 5.651 | 40 | 0 | 7.076 | 282.515 | 283.009 | 283.216 | 116.484 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.0 | 2.001 | 1898 | 0 | 379.588 | 2.569 | 2.803 | 3.018 | 118.359 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.005 | 2.004 | 564 | 0 | 112.694 | 8.83 | 8.973 | 9.143 | 118.359 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.007 | 2.004 | 406 | 0 | 81.086 | 12.305 | 12.428 | 12.546 | 118.359 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.002 | 2.019 | 99 | 0 | 19.79 | 50.472 | 50.638 | 50.679 | 118.359 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.031 | 2.013 | 50 | 0 | 9.939 | 100.539 | 100.7 | 100.87 | 119.047 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.018 | 2.008 | 25 | 0 | 4.982 | 200.584 | 201.156 | 201.55 | 120.883 | 20 |
| yjit-on | puma-response-array-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16797 | 0 | 3358.693 | 1.389 | 2.17 | 2.713 | 68.105 | 20 |
| yjit-on | puma-response-chunk-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17438 | 0 | 3486.951 | 1.337 | 2.135 | 2.625 | 68.281 | 20 |
| yjit-on | puma-response-string-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 17355 | 0 | 3470.246 | 1.35 | 2.104 | 2.593 | 68.227 | 20 |
| yjit-on | puma-response-io-1kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16295 | 0 | 3258.206 | 1.443 | 2.201 | 2.709 | 68.508 | 20 |
| yjit-on | puma-response-array-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16234 | 0 | 3246.054 | 1.435 | 2.321 | 2.805 | 70.434 | 20 |
| yjit-on | puma-response-chunk-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 14262 | 0 | 2851.464 | 1.624 | 2.703 | 3.256 | 70.039 | 20 |
| yjit-on | puma-response-string-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16760 | 0 | 3351.116 | 1.387 | 2.257 | 2.735 | 70.336 | 20 |
| yjit-on | puma-response-io-10kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.001 | 2.001 | 16514 | 0 | 3301.983 | 1.416 | 2.19 | 2.701 | 72.566 | 20 |
| yjit-on | puma-response-array-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12587 | 0 | 2516.559 | 1.821 | 3.233 | 3.639 | 81.977 | 20 |
| yjit-on | puma-response-chunk-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.002 | 6942 | 0 | 1387.532 | 3.393 | 5.873 | 6.819 | 76.633 | 20 |
| yjit-on | puma-response-string-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.001 | 12844 | 0 | 2567.873 | 1.791 | 3.155 | 3.665 | 82.238 | 20 |
| yjit-on | puma-response-io-100kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.04 | 12534 | 0 | 2505.986 | 1.776 | 3.175 | 3.754 | 75.988 | 20 |
| yjit-on | puma-response-array-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8435 | 0 | 1686.219 | 2.493 | 4.65 | 7.475 | 108.422 | 20 |
| yjit-on | puma-response-chunk-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.006 | 3718 | 0 | 742.634 | 6.526 | 11.124 | 12.716 | 80.043 | 20 |
| yjit-on | puma-response-string-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 8737 | 0 | 1746.872 | 2.4 | 4.554 | 7.472 | 77.805 | 20 |
| yjit-on | puma-response-io-256kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.002 | 2.002 | 9028 | 0 | 1804.798 | 2.325 | 4.447 | 7.065 | 77.938 | 20 |
| yjit-on | puma-response-array-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6997 | 0 | 1398.652 | 2.96 | 5.62 | 24.181 | 116.234 | 20 |
| yjit-on | puma-response-chunk-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.01 | 2.196 | 2311 | 0 | 461.261 | 10.572 | 18.24 | 20.223 | 85.391 | 20 |
| yjit-on | puma-response-string-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 6796 | 0 | 1358.492 | 2.992 | 5.947 | 24.459 | 80.961 | 20 |
| yjit-on | puma-response-io-512kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.003 | 6582 | 0 | 1314.84 | 3.108 | 6.21 | 24.682 | 81.031 | 20 |
| yjit-on | puma-response-array-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 4955 | 0 | 990.352 | 4.228 | 7.983 | 27.102 | 123.215 | 20 |
| yjit-on | puma-response-chunk-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.018 | 4.046 | 1194 | 0 | 237.953 | 20.884 | 23.041 | 38.008 | 89.078 | 20 |
| yjit-on | puma-response-string-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.006 | 2.005 | 4481 | 0 | 895.123 | 4.742 | 9.017 | 28.251 | 84.023 | 20 |
| yjit-on | puma-response-io-1024kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.003 | 2.003 | 4481 | 0 | 895.62 | 4.706 | 9.009 | 28.467 | 84.023 | 20 |
| yjit-on | puma-response-array-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.008 | 3087 | 0 | 616.48 | 7.95 | 12.456 | 14.08 | 130.711 | 20 |
| yjit-on | puma-response-chunk-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 7.818 | 7.755 | 1000 | 0 | 127.904 | 38.235 | 67.992 | 71.022 | 95.523 | 20 |
| yjit-on | puma-response-string-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.006 | 2982 | 0 | 595.518 | 7.86 | 14.273 | 16.27 | 95.449 | 20 |
| yjit-on | puma-response-io-2048kb | puma/benchmarks/local/response_time_wrk | puma-1w-3t | 3 | 5.007 | 2.007 | 2934 | 0 | 586.01 | 7.97 | 14.637 | 16.335 | 95.449 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x6p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 50.892 | 50.899 | 360 | 0 | 7.074 | 2543.956 | 2551.651 | 2555.536 | 114.738 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x4p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 33.928 | 33.922 | 240 | 0 | 7.074 | 1695.868 | 1700.469 | 1701.598 | 115.18 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x3p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 25.447 | 25.439 | 180 | 0 | 7.074 | 1271.765 | 1276.305 | 1277.343 | 115.18 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x2p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 16.964 | 16.957 | 120 | 0 | 7.074 | 847.813 | 854.247 | 856.105 | 115.18 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 14.191 | 14.176 | 100 | 0 | 7.047 | 839.245 | 848.078 | 851.784 | 115.25 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x1p0 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 8.483 | 8.478 | 60 | 0 | 7.073 | 424.124 | 426.278 | 429.092 | 115.254 | 20 |
| yjit-on | puma-long-tail-fib-200ms-x0p5 | puma/benchmarks/local/long_tail_hey + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.653 | 5.652 | 40 | 0 | 7.076 | 282.45 | 284.6 | 284.815 | 115.254 | 20 |
| yjit-on | puma-sleep-fibonacci-1ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.002 | 1931 | 0 | 386.153 | 2.536 | 2.723 | 2.961 | 115.254 | 20 |
| yjit-on | puma-sleep-fibonacci-5ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.004 | 2.003 | 568 | 0 | 113.514 | 8.771 | 8.909 | 9.111 | 115.254 | 20 |
| yjit-on | puma-sleep-fibonacci-10ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.003 | 2.008 | 409 | 0 | 81.755 | 12.22 | 12.358 | 12.454 | 115.254 | 20 |
| yjit-on | puma-sleep-fibonacci-50ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.001 | 2.024 | 99 | 0 | 19.794 | 50.451 | 50.556 | 50.704 | 115.254 | 20 |
| yjit-on | puma-sleep-fibonacci-100ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.029 | 2.015 | 50 | 0 | 9.943 | 100.484 | 100.715 | 100.902 | 115.254 | 20 |
| yjit-on | puma-sleep-fibonacci-200ms | puma/benchmarks/local/sleep_fibonacci_test + test/rackup/sleep_fibonacci | puma-1w-3t | 3 | 5.015 | 2.007 | 25 | 0 | 4.985 | 200.502 | 200.575 | 200.596 | 115.258 | 20 |

## Caveats

- This harness uses a built-in Ruby HTTP client, so it is a practical local simulation rather than a replacement for wrk/wrk2.
- Latency is closed-loop request latency. Use a constant-rate load tool before making production tail-latency claims.
- RSS sampling depends on `ps`; sandboxed environments may mark memory metrics unavailable.
- GC deltas are reported only when before/after probes hit the same worker. Puma cluster rows keep raw sampled metrics but leave aggregate GC deltas blank until per-worker aggregation exists.
- Compare absolute values first. Percent deltas are only meaningful with the raw latency, throughput, CPU, RSS, and GC numbers beside them.
