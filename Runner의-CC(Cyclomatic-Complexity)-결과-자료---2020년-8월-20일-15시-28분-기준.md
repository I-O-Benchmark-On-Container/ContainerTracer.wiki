[lizard](https://pypi.org/project/lizard/)를 통해서 아래와 같은 명령을 쳐서 CC를 확인해 보았습니다.

```bash
lizard runner
```

수행 결과 Runner의 세부적인 CC 정도는 아래와 같습니다.

```bash
================================================
  NLOC    CCN   token  PARAM  length  location
------------------------------------------------
      49      7    273      1      58 __tr_sem_init@30-87@runner/driver/tr-driver/tr-shm.c
      39      6    220      1      45 __tr_shm_init@96-140@runner/driver/tr-driver/tr-shm.c
      10      1     62      1      12 tr_sem_wait@147-158@runner/driver/tr-driver/tr-shm.c
      10      1     61      1      11 tr_sem_post@165-175@runner/driver/tr-driver/tr-shm.c
      26      3    144      1      31 tr_shm_init@184-214@runner/driver/tr-driver/tr-shm.c
      16      2    117      2      18 tr_shm_get@224-241@runner/driver/tr-driver/tr-shm.c
      19      5    110      2      25 tr_shm_free@249-273@runner/driver/tr-driver/tr-shm.c
      12      2     61      1      13 tr_kill_handle@55-67@runner/driver/tr-driver/tr-driver.c
      25      5    139      1      44 __tr_free@73-116@runner/driver/tr-driver/tr-driver.c
      11      3     50      1      11 tr_valid_scheduler_test@125-135@runner/driver/tr-driver/tr-driver.c
      64      9    366      1      74 tr_init@145-218@runner/driver/tr-driver/tr-driver.c
      37      5    228      1      43 tr_set_cgroup_state@227-269@runner/driver/tr-driver/tr-driver.c
      44      4    379      1      51 tr_do_exec@278-328@runner/driver/tr-driver/tr-driver.c
      62      8    328      1      72 tr_runner@335-406@runner/driver/tr-driver/tr-driver.c
      26      4    178      2      31 tr_get_interval@417-447@runner/driver/tr-driver/tr-driver.c
      25      4    172      2      30 tr_get_total@457-486@runner/driver/tr-driver/tr-driver.c
       5      1     14      1       5 tr_free@491-495@runner/driver/tr-driver/tr-driver.c
      13      3     76      4      13 tr_info_int_value_set@38-50@runner/driver/tr-driver/tr-info.c
      14      3     91      5      14 tr_info_str_value_set@64-77@runner/driver/tr-driver/tr-info.c
      10      3     53      1      10 tr_is_synth_type@86-95@runner/driver/tr-driver/tr-info.c
      83     10    553      3      95 __tr_info_init@106-200@runner/driver/tr-driver/tr-info.c
      64      6    435      2      74 tr_info_init@210-283@runner/driver/tr-driver/tr-info.c
      38      6    214      1      44 __tr_mq_init@29-72@runner/driver/tr-driver/tr-mq.c
      17      2     89      1      21 tr_mq_init@81-101@runner/driver/tr-driver/tr-mq.c
      14      2    102      2      16 tr_mq_get@111-126@runner/driver/tr-driver/tr-mq.c
      10      3     58      2      14 tr_mq_free@134-147@runner/driver/tr-driver/tr-mq.c
      35      1    269      1      37 tr_info_serializer@27-63@runner/driver/tr-driver/tr-serializer.c
      21      1    143      1      23 tr_realtime_log_serializer@75-97@runner/driver/tr-driver/tr-serializer.c
      14      1     80      1      14 tr_total_trace_serializer@108-121@runner/driver/tr-driver/tr-serializer.c
      31      2    218      2      35 tr_total_config_serializer@134-168@runner/driver/tr-driver/tr-serializer.c
      16      1     80      1      16 tr_synthetic_serializer@180-195@runner/driver/tr-driver/tr-serializer.c
      38      1    278      1      42 tr_stats_serializer@206-247@runner/driver/tr-driver/tr-serializer.c
      42      3    278      2      49 tr_total_per_trace_serializer@260-308@runner/driver/tr-driver/tr-serializer.c
       4      1     23      1       4 tr_total_aggr_serializer@320-323@runner/driver/tr-driver/tr-serializer.c
      11      1     55      2      12 tr_total_result_serializer@336-347@runner/driver/tr-driver/tr-serializer.c
      11      1     57      2      11 tr_total_results_serializer@360-370@runner/driver/tr-driver/tr-serializer.c
      14      1     95      3      18 tr_realtime_serializer@381-398@runner/driver/tr-driver/tr-serializer.c
      23      1    165      3      30 tr_total_serializer@409-438@runner/driver/tr-driver/tr-serializer.c
      10      1     64      2      10 print_json_string@45-54@runner/test/runner-test.c
      46      3    253      1      54 setUp@56-109@runner/test/runner-test.c
       7      1     26      1       8 tearDown@111-118@runner/test/runner-test.c
      44      7    245      1      51 test@120-170@runner/test/runner-test.c
      15      2     56      1      17 main@172-188@runner/test/runner-test.c
      11      3     50      1      11 get_generic_driver_index@28-38@runner/generic.c
       8      2     44      2       9 generic_driver_init@49-57@runner/generic.c
      25      6    133      2      29 runner_config_free@31-59@runner/runner.c
      53      7    319      1      60 runner_init@70-129@runner/runner.c
       4      1     17      1       4 runner_run@136-139@runner/runner.c
       6      1     26      1       6 runner_free@144-149@runner/runner.c
       9      2     47      2       9 runner_get_result_string@159-167@runner/runner.c
       6      2     21      1       6 runner_put_result_string@174-179@runner/runner.c
      20      3     94      1      23 runner_get_interval_result@192-214@runner/runner.c
      20      3     94      1      23 runner_get_total_result@227-249@runner/runner.c
       4      1      9      1       4 runner_get_global_config@257-260@runner/runner.c
8 file analyzed.
==============================================================
NLOC    Avg.NLOC  AvgCCN  Avg.token  function_cnt    file
--------------------------------------------------------------
    181      24.1     3.6      141.0         7     runner/driver/tr-driver/tr-shm.c
    341      31.1     4.5      191.5        10     runner/driver/tr-driver/tr-driver.c
    195      36.8     5.0      241.6         5     runner/driver/tr-driver/tr-info.c
     90      19.8     3.2      115.8         4     runner/driver/tr-driver/tr-mq.c
    273      21.7     1.2      145.1        12     runner/driver/tr-driver/tr-serializer.c
    143      24.4     2.8      128.8         5     runner/test/runner-test.c
     26       9.5     2.5       47.0         2     runner/generic.c
    159      16.3     2.9       84.4         9     runner/runner.c

===============================================================================================================
No thresholds exceeded (cyclomatic_complexity > 15 or length > 1000 or nloc > 1000000 or parameter_count > 100)
==========================================================================================
Total nloc   Avg.NLOC  AvgCCN  Avg.token   Fun Cnt  Warning cnt   Fun Rt   nloc Rt
------------------------------------------------------------------------------------------
      1408      23.9     3.1      144.7       54            0      0.00    0.00
```
