>> 최종 확인: 2020년 8월 20일 15시 28분

[lizard](https://pypi.org/project/lizard/)를 통해서 각 폴더들의 파일에 대한 CC를 확인해보았습니다.

# 결과 요약

trace-replay를 제외하곤 추가적인 조치를 취할 필요가 없는 것으로 보입니다.

# Web

```bash
================================================
  NLOC    CCN   token  PARAM  length  location
------------------------------------------------
      10      1     63      1      13 (anonymous)@11-23@web/package/static/js/index.js
       8      1     64      1       8 (anonymous)@26-33@web/package/static/js/index.js
       3      1     11      0       3 (anonymous)@36-38@web/package/static/js/index.js
       6      1     34      1       6 (anonymous)@41-46@web/package/static/js/index.js
       3      1     10      1       3 (anonymous)@48-50@web/package/static/js/index.js
       6      1     42      0       6 (anonymous)@52-57@web/package/static/js/index.js
      13      1    104      0      56 (anonymous)@3-58@web/package/static/js/index.js
      30      1    107      1      33 Array.fill@22-54@web/package/static/js/result.js
      12      3    107      1      13 addDataInChart@57-69@web/package/static/js/result.js
       3      1     15      0       3 (anonymous)@8-10@web/package/static/js/common.js
      16      5     85      0      18 $.fn.serializeObject@1-18@web/package/static/js/common.js
      17      2     83      1      17 addOptions@20-36@web/package/static/js/common.js
      15      6     73      0      16 noRefresh@38-53@web/package/static/js/common.js
       2      1      9      0       2 info@6-7@web/package/main/routes.py
       5      2     23      0       5 connect@13-17@web/package/main/events.py
       2      1      9      0       2 disconnect@21-22@web/package/main/events.py
       3      1     17      1       3 set_driver@26-28@web/package/main/events.py
       6      1     47      2       6 set_options@32-37@web/package/main/events.py
       4      1     33      2       4 test_set_options@41-44@web/package/main/events.py
       9      3     72      1       9 add_data@47-55@web/package/main/events.py
       2      1     26      0       2 get_data@58-59@web/package/main/events.py
       2      1     12      1       2 __init__@8-9@web/package/__init__.py
      19      8    149      3      21 store@11-31@web/package/__init__.py
       2      1      9      1       2 get_config_data@33-34@web/package/__init__.py
       8      1     44      1       8 create_app@37-44@web/package/__init__.py
       2      1      9      1       2 setUp@11-12@web/test/backend-module-test.py
       2      1      9      1       2 test_something@14-15@web/test/backend-module-test.py
      59      1    217      1      59 setUp@13-71@web/test/unit-test.py
       2      1     17      1       2 test_connect@73-74@web/test/unit-test.py
       3      1     24      1       3 test_disconnect@76-78@web/test/unit-test.py
       5      1     62      1       5 test_set_config@80-84@web/test/unit-test.py
10 file analyzed.
==============================================================
NLOC    Avg.NLOC  AvgCCN  Avg.token  function_cnt    file
--------------------------------------------------------------
     44       7.0     1.0       46.9         7     web/package/static/js/index.js
     60      21.0     2.0      107.0         2     web/package/static/js/result.js
     51      12.8     3.5       64.0         4     web/package/static/js/common.js
      5       2.0     1.0        9.0         1     web/package/main/routes.py
      3       0.0     0.0        0.0         0     web/package/main/__init__.py
     44       4.4     1.4       32.4         7     web/package/main/events.py
     35       7.8     2.8       53.5         4     web/package/__init__.py
     12       2.0     1.0        9.0         2     web/test/backend-module-test.py
     78      17.2     1.0       80.0         4     web/test/unit-test.py
      4       0.0     0.0        0.0         0     web/run.py

===============================================================================================================
No thresholds exceeded (cyclomatic_complexity > 15 or length > 1000 or nloc > 1000000 or parameter_count > 100)
==========================================================================================
Total nloc   Avg.NLOC  AvgCCN  Avg.token   Fun Cnt  Warning cnt   Fun Rt   nloc Rt
------------------------------------------------------------------------------------------
       336       9.0     1.7       51.2       31            0      0.00    0.00
```

# Trace-replay

```bash
================================================
  NLOC    CCN   token  PARAM  length  location
------------------------------------------------
       3      1      6      1       3 setUp@4-6@trace-replay/test/trace-replay-test.c
       3      1      6      1       3 tearDown@8-10@trace-replay/test/trace-replay-test.c
       4      1     13      1       4 test@12-15@trace-replay/test/trace-replay-test.c
       6      1     20      1       8 main@17-24@trace-replay/test/trace-replay-test.c
      25      5    188      4      26 tf_init@61-86@trace-replay/sgio.c
      13      2    120      1      14 tf_to_lba@88-101@trace-replay/sgio.c
       9      3     65      3      10 dump_bytes@103-112@trace-replay/sgio.c
       5      1     24      2       5 bad_sense@114-118@trace-replay/sgio.c
      87     24    697      6      92 sg16@133-224@trace-replay/sgio.c
      43      9    282      2      50 do_drive_cmd@226-275@trace-replay/sgio.c
      16      3    140      3      23 timeval_subtract@74-96@trace-replay/trace_replay.c
      15      4     87      2      15 time_since_ms@99-113@trace-replay/trace_replay.c
      15      4     85      2      15 time_since@115-129@trace-replay/trace_replay.c
      11      2     46      1      14 allocate_aligned_buffer@132-145@trace-replay/trace_replay.c
      19      4    118      3      23 align_sector@147-169@trace-replay/trace_replay.c
      36      9    239      2      48 update_iostat@171-218@trace-replay/trace_replay.c
       4      1     15      1       4 trace_reset@227-230@trace-replay/trace_replay.c
      11      1     60      1      13 trace_set_eof@232-244@trace-replay/trace_replay.c
      16      6     82      1      18 trace_eof@246-263@trace-replay/trace_replay.c
      22      7    125      2      23 try_trace_reset@265-287@trace-replay/trace_replay.c
      22      5    161      7      27 trace_io_get@289-315@trace-replay/trace_replay.c
       4      1     23      4       5 io_done@317-321@trace-replay/trace_replay.c
      69      9    529      4      85 make_jobs@323-407@trace-replay/trace_replay.c
      39      6    272      1      46 wait_arrive@410-455@trace-replay/trace_replay.c
      22      4    124      2      24 wait_completion@457-480@trace-replay/trace_replay.c
      73     20    480      1      82 sub_worker@482-563@trace-replay/trace_replay.c
     325     40   2091      4     368 print_result@565-932@trace-replay/trace_replay.c
      16      1     70      0      17 usage_help@942-958@trace-replay/trace_replay.c
       8      1     44      2      10 remove_lastchars@960-969@trace-replay/trace_replay.c
      60     10    424      0      70 finalize@971-1040@trace-replay/trace_replay.c
      69     18    476      3      72 trace_io_put@1042-1113@trace-replay/trace_replay.c
      20      4    101      0      26 main_worker@1115-1140@trace-replay/trace_replay.c
      24      5    161      1      30 synthetic_mix@1142-1171@trace-replay/trace_replay.c
      28      5    184      1      33 synthetic_gen@1173-1205@trace-replay/trace_replay.c
      29      6    244      2      35 destroy@1207-1241@trace-replay/trace_replay.c
       7      1     33      1       9 sig_handler@1243-1251@trace-replay/trace_replay.c
      15      4     87      0      17 fill_rand_buf@1254-1270@trace-replay/trace_replay.c
      13      4     67      1      15 trace_loader@1273-1287@trace-replay/trace_replay.c
     266     47   1938      2     314 main@1291-1604@trace-replay/trace_replay.c
      11      2     71      1      12 sgenrand@1625-1636@trace-replay/trace_replay.c
      27      5    275      0      34 genrand@1638-1671@trace-replay/trace_replay.c
       8      2     38      2      12 disk_open@39-50@trace-replay/disk_io.c
       9      6     54      1      10 flush_buffer_cache@52-61@trace-replay/disk_io.c
       5      1     17      1       5 disk_close@63-67@trace-replay/disk_io.c
4 file analyzed.
==============================================================
NLOC    Avg.NLOC  AvgCCN  Avg.token  function_cnt    file
--------------------------------------------------------------
     18       4.0     1.0       11.2         4     trace-replay/test/trace-replay-test.c
    205      30.3     7.3      229.3         6     trace-replay/sgio.c
   1363      42.3     7.7      285.5        31     trace-replay/trace_replay.c
     36       7.3     3.0       36.3         3     trace-replay/disk_io.c

===========================================================================================================
!!!! Warnings (cyclomatic_complexity > 15 or length > 1000 or nloc > 1000000 or parameter_count > 100) !!!!
================================================
  NLOC    CCN   token  PARAM  length  location
------------------------------------------------
      87     24    697      6      92 sg16@133-224@trace-replay/sgio.c
      73     20    480      1      82 sub_worker@482-563@trace-replay/trace_replay.c
     325     40   2091      4     368 print_result@565-932@trace-replay/trace_replay.c
      69     18    476      3      72 trace_io_put@1042-1113@trace-replay/trace_replay.c
     266     47   1938      2     314 main@1291-1604@trace-replay/trace_replay.c
==========================================================================================
Total nloc   Avg.NLOC  AvgCCN  Avg.token   Fun Cnt  Warning cnt   Fun Rt   nloc Rt
------------------------------------------------------------------------------------------
      1622      34.8     6.7      236.0       44            5      0.11    0.54
```

# Include

```bash
================================================
  NLOC    CCN   token  PARAM  length  location
------------------------------------------------
       8      3     40      1       8 TELL_WAIT@26-33@include/sync.h
       8      2     40      1       8 TELL_PARENT@41-48@include/sync.h
      14      3     67      1      16 WAIT_PARENT@55-70@include/sync.h
       8      2     40      1       8 TELL_CHILD@78-85@include/sync.h
      14      3     67      1      16 WAIT_CHILD@92-107@include/sync.h
      11      4     63      2      11 generic_strip_string@48-58@include/generic.h
       8      1     43      3       8 __flist_add@52-59@include/flist.h
       5      1     25      2       5 flist_add@69-73@include/flist.h
       5      1     25      2       5 flist_add_tail@75-79@include/flist.h
       5      1     26      2       5 __flist_del@88-92@include/flist.h
       6      1     32      1       6 flist_del@100-105@include/flist.h
       5      1     25      1       5 flist_del_init@111-115@include/flist.h
       4      1     17      1       4 flist_empty@121-124@include/flist.h
      11      1     62      3      13 __flist_splice@126-138@include/flist.h
       6      2     34      2       6 flist_splice@140-145@include/flist.h
       8      2     40      2       8 flist_splice_init@147-154@include/flist.h
12 file analyzed.
==============================================================
NLOC    Avg.NLOC  AvgCCN  Avg.token  function_cnt    file
--------------------------------------------------------------
     74       0.0     0.0        0.0         0     include/driver/tr-driver.h
      2       0.0     0.0        0.0         0     include/disk_io.h
      1       0.0     0.0        0.0         0     include/sgio.h
      5       0.0     0.0        0.0         0     include/log.h
     56      10.4     2.6       50.8         5     include/sync.h
      9       0.0     0.0        0.0         0     include/unity.h
     29      11.0     4.0       63.0         1     include/generic.h
    204       0.0     0.0        0.0         0     include/unity_internals.h
     26       0.0     0.0        0.0         0     include/runner.h
    173       0.0     0.0        0.0         0     include/trace_replay.h
    148       0.0     0.0        0.0         0     include/hdparm.h
     70       6.3     1.2       32.9        10     include/flist.h

===============================================================================================================
No thresholds exceeded (cyclomatic_complexity > 15 or length > 1000 or nloc > 1000000 or parameter_count > 100)
==========================================================================================
Total nloc   Avg.NLOC  AvgCCN  Avg.token   Fun Cnt  Warning cnt   Fun Rt   nloc Rt
------------------------------------------------------------------------------------------
       797       7.9     1.8       40.4       16            0      0.00    0.00
```

# Runner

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
