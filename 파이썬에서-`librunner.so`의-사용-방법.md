파이썬에서 `librunner.so`의 실행은 아래와 같은 방식으로 진행을 하면 됩니다.

```python
import os
import ctypes
import threading
import json

# 현재 디렉터리가 프로젝트의 루트 디렉터리라고 가정합니다.
libc = ctypes.CDLL("./build/release/librunner.so")

# libc는 전역 변수로 선언되므로 접근 시에 Lock을 설정해줘야 합니다.
lock = threading.Lock()
ticket = 0


def init(json):  # 쓰레드로 실행하면 안됩니다.
    ret = libc.runner_init(json.encode())
    if ret != 0:
        raise Exception

    ret = libc.runner_run()
    if ret != 0:
        raise Exception


def get_interval_result(key):
    global libc
    libc.runner_get_interval_result.restype = ctypes.POINTER(ctypes.c_char)
    ptr = libc.runner_get_interval_result(key.encode())
    if ptr == 0:
        raise Exception
    ret = ctypes.cast(ptr, ctypes.c_char_p).value
    libc.runner_put_result_string(ptr)

    return ret


def get_total_result(key):
    global libc
    libc.runner_get_total_result.restype = ctypes.POINTER(ctypes.c_char)
    ptr = libc.runner_get_total_result(key.encode())
    if ptr == 0:
        raise Exception
    ret = ctypes.cast(ptr, ctypes.c_char_p).value
    libc.runner_put_result_string(ptr)

    return ret


def free():  # 쓰레드로 실행해도 됩니다.
    global libc
    libc.runner_free()


if __name__ == "__main__":
    sample = """
{
   "driver":"trace-replay",
   "setting":{
      "trace_replay_path":"./build/release/trace-replay",
      "device":"sdb",
      "nr_tasks":4,
      "time":5,
      "q_depth":32,
      "nr_thread":2,
      "prefix_cgroup_name":"tester.trace.",
      "scheduler":"none",
      "task_option":[
         {
            "cgroup_id":"cgroup-1",
            "weight":100,
            "trace_data_path":"./sample/sample1.dat",
         },
         {
            "cgroup_id":"cgroup-2",
            "weight":250,
            "trace_data_path":"./sample/sample2.dat",
         },
         {
            "cgroup_id":"cgroup-3",
            "weight":500,
            "trace_data_path":"./sample/sample1.dat",
         },
         {
            "cgroup_id":"cgroup-4",
            "weight":1000,
            "trace_data_path":"rand_read",
            "wss":128,
            "utilization":10,
            "iosize":4
         },
      ]
   }
}
    """

    init(sample)

    while True:
        data = get_interval_result("cgroup-1")
        data = data.decode()
        current = json.loads(data)
        print(str(current))
        if current["data"]["type"] == 3:
            break
    free()
```