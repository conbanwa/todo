# Benchmark Comparison
Generated: 2026-12-06 05:26 UTC

## Changes vs previous run
goos: linux
goarch: amd64
pkg: github.com/conbanwa/todo/internal/transport
cpu: INTEL(R) XEON(R) PLATINUM 8573C
                         │ docs/bench-last.txt │
                         │       sec/op        │
Service_Create-4                   44.23µ ± 2%
Service_List_Empty-4               24.59µ ± 2%
Service_List_1000Items-4           3.480m ± 2%
Service_Get-4                      27.67µ ± 1%
Service_Update-4                   62.75µ ± 2%
Service_Delete-4                   35.81µ ± 1%
geomean                            78.58µ

                         │ docs/bench-last.txt │
                         │        B/op         │
Service_Create-4                    680.0 ± 0%
Service_List_Empty-4                720.0 ± 0%
Service_List_1000Items-4          955.9Ki ± 0%
Service_Get-4                     1.102Ki ± 0%
Service_Update-4                  1.797Ki ± 0%
Service_Delete-4                    144.0 ± 0%
geomean                           2.234Ki

                         │ docs/bench-last.txt │
                         │      allocs/op      │
Service_Create-4                    27.00 ± 0%
Service_List_Empty-4                20.00 ± 0%
Service_List_1000Items-4           19.78k ± 0%
Service_Get-4                       39.00 ± 0%
Service_Update-4                    67.00 ± 0%
Service_Delete-4                    7.000 ± 0%
geomean                             76.18

cpu: Intel(R) Xeon(R) 6973P-C
                         │ bench-raw.txt │
                         │    sec/op     │
Service_Create-4            32.24µ ±  1%
Service_List_Empty-4        18.50µ ± 12%
Service_List_1000Items-4    2.323m ±  3%
Service_Get-4               20.36µ ±  8%
Service_Update-4            45.57µ ± 10%
Service_Delete-4            26.54µ ±  3%
geomean                     56.95µ

                         │ bench-raw.txt │
                         │     B/op      │
Service_Create-4              680.0 ± 0%
Service_List_Empty-4          720.0 ± 0%
Service_List_1000Items-4    955.9Ki ± 0%
Service_Get-4               1.102Ki ± 0%
Service_Update-4            1.797Ki ± 0%
Service_Delete-4              144.0 ± 0%
geomean                     2.234Ki

                         │ bench-raw.txt │
                         │   allocs/op   │
Service_Create-4              27.00 ± 0%
Service_List_Empty-4          20.00 ± 0%
Service_List_1000Items-4     19.78k ± 0%
Service_Get-4                 39.00 ± 0%
Service_Update-4              67.00 ± 0%
Service_Delete-4              7.000 ± 0%
geomean                       76.18
