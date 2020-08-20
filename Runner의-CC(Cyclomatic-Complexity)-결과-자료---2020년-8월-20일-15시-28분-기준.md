[pmccabe](https://people.debian.org/~bame/pmccabe/pmccabe.1)를 통해서 아래와 같은 명령을 쳐서 CC를 확인해 보았습니다.

```bash
find runner -name '*.[ch]' -print0 | xargs -0 pmccabe | sort -nr
```

수행 결과 Runner의 세부적인 CC 정도는 아래와 같습니다. (헤더는 `pmccabe`에 `-v` 옵션을 주어 출력했습니다)

```bash
Modified McCabe Cyclomatic Complexity
|   Traditional McCabe Cyclomatic Complexity
|       |    # Statements in function
|       |        |   First line of function
|       |        |       |   # lines in function
|       |        |       |       |  filename(definition line number):function
|       |        |       |       |           |
10      10      52      106     95      runner/driver/tr-driver/tr-info.c(106): __tr_info_init
9       9       50      145     74      runner/driver/tr-driver/tr-driver.c(145): tr_init
8       8       40      335     72      runner/driver/tr-driver/tr-driver.c(335): tr_runner
7       7       42      70      60      runner/runner.c(70): runner_init
7       7       36      120     51      runner/test/runner-test.c(120): test
7       7       33      30      58      runner/driver/tr-driver/tr-shm.c(30): __tr_sem_init
6       6       40      210     74      runner/driver/tr-driver/tr-info.c(210): tr_info_init
6       6       27      96      45      runner/driver/tr-driver/tr-shm.c(96): __tr_shm_init
6       6       27      29      44      runner/driver/tr-driver/tr-mq.c(29): __tr_mq_init
6       6       14      31      29      runner/runner.c(31): runner_config_free
5       5       24      227     43      runner/driver/tr-driver/tr-driver.c(227): tr_set_cgroup_state
5       5       15      73      44      runner/driver/tr-driver/tr-driver.c(73): __tr_free
5       5       11      249     25      runner/driver/tr-driver/tr-shm.c(249): tr_shm_free
4       4       19      417     31      runner/driver/tr-driver/tr-driver.c(417): tr_get_interval
4       4       18      457     30      runner/driver/tr-driver/tr-driver.c(457): tr_get_total
3       3       8       64      14      runner/driver/tr-driver/tr-info.c(64): tr_info_str_value_set
3       3       7       86      10      runner/driver/tr-driver/tr-info.c(86): tr_is_synth_type
3       3       7       38      13      runner/driver/tr-driver/tr-info.c(38): tr_info_int_value_set
3       3       6       28      11      runner/generic.c(28): get_generic_driver_index
3       3       6       134     14      runner/driver/tr-driver/tr-mq.c(134): tr_mq_free
3       3       6       125     11      runner/driver/tr-driver/tr-driver.c(125): tr_valid_scheduler_test
3       3       32      278     51      runner/driver/tr-driver/tr-driver.c(278): tr_do_exec
3       3       26      259     50      runner/driver/tr-driver/tr-serializer.c(260): tr_total_per_trace_serializer
3       3       23      56      54      runner/test/runner-test.c(56): setUp
3       3       15      184     31      runner/driver/tr-driver/tr-shm.c(184): tr_shm_init
3       3       14      227     23      runner/runner.c(227): runner_get_total_result
3       3       14      192     23      runner/runner.c(192): runner_get_interval_result
2       2       9       172     17      runner/test/runner-test.c(172): main
2       2       9       111     16      runner/driver/tr-driver/tr-mq.c(111): tr_mq_get
2       2       7       55      13      runner/driver/tr-driver/tr-driver.c(55): tr_kill_handle
2       2       5       159     9       runner/runner.c(159): runner_get_result_string
2       2       4       49      9       runner/generic.c(49): generic_driver_init
2       2       2       174     6       runner/runner.c(174): runner_put_result_string
2       2       21      133     36      runner/driver/tr-driver/tr-serializer.c(134): tr_total_config_serializer
2       2       12      224     18      runner/driver/tr-driver/tr-shm.c(224): tr_shm_get
2       2       10      81      21      runner/driver/tr-driver/tr-mq.c(81): tr_mq_init
1       1       9       381     18      runner/driver/tr-driver/tr-serializer.c(381): tr_realtime_serializer
1       1       7       179     17      runner/driver/tr-driver/tr-serializer.c(180): tr_synthetic_serializer
1       1       7       108     14      runner/driver/tr-driver/tr-serializer.c(108): tr_total_trace_serializer
1       1       6       45      10      runner/test/runner-test.c(45): print_json_string
1       1       5       359     12      runner/driver/tr-driver/tr-serializer.c(360): tr_total_results_serializer
1       1       5       335     13      runner/driver/tr-driver/tr-serializer.c(336): tr_total_result_serializer
1       1       4       111     8       runner/test/runner-test.c(111): tearDown
1       1       3       165     11      runner/driver/tr-driver/tr-shm.c(165): tr_sem_post
1       1       3       147     12      runner/driver/tr-driver/tr-shm.c(147): tr_sem_wait
1       1       3       144     6       runner/runner.c(144): runner_free
1       1       2       491     5       runner/driver/tr-driver/tr-driver.c(491): tr_free
1       1       21      27      37      runner/driver/tr-driver/tr-serializer.c(27): tr_info_serializer
1       1       17      409     30      runner/driver/tr-driver/tr-serializer.c(409): tr_total_serializer
1       1       15      206     42      runner/driver/tr-driver/tr-serializer.c(206): tr_stats_serializer
1       1       1       319     5       runner/driver/tr-driver/tr-serializer.c(320): tr_total_aggr_serializer
1       1       12      74      24      runner/driver/tr-driver/tr-serializer.c(75): tr_realtime_log_serializer
1       1       1       257     4       runner/runner.c(257): runner_get_global_config
1       1       1       136     4       runner/runner.c(136): runner_run
```