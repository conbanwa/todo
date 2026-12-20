# Benchmark Comparison
Generated: 2026-12-20 03:20 UTC

## Changes vs previous run
goos: linux
goarch: amd64
pkg: github.com/conbanwa/todo/internal/transport
cpu: AMD EPYC 9V74 80-Core Processor                
                         │ bench-raw.txt │
                         │    sec/op     │
Service_Create-4             47.70µ ± 1%
Service_List_Empty-4         22.84µ ± 1%
Service_List_1000Items-4     1.812m ± 0%
Service_Get-4                23.52µ ± 2%
Service_Update-4             63.22µ ± 2%
Service_Delete-4             39.08µ ± 1%
geomean                      69.70µ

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

cpu: INTEL(R) XEON(R) PLATINUM 8573C
                         │ docs/bench-last.txt │
                         │       sec/op        │
Service_Create-4                   37.56µ ± 1%
Service_List_Empty-4               20.49µ ± 2%
Service_List_1000Items-4           2.944m ± 1%
Service_Get-4                      23.38µ ± 7%
Service_Update-4                   52.64µ ± 2%
Service_Delete-4                   30.81µ ± 2%
geomean                            66.42µ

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
