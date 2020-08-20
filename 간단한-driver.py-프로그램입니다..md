`librunner.so`를 실행시키는 간단한 driver.py 프로그램은 아래와 같이 작성할 수 있습니다. ***설정 내용은 반드시 자신의 환경에 맞게 수정해주시길 바랍니다.***

```python
#!/usr/bin/python3

import os, sys
import copy
import ctypes
import threading
import json
import pprint

LIB_PATH = "librunner.so"
TRACE_REPLAY_PATH = "trace-replay"
BLK_DEVICE_PATH = "sda"  # /dev/ 붙이지 말 것!!!
RUNNING_TIME = 10  # 초 단위 입니다.
Q_DEPTH = 32  # CPU 갯수와 동일
NR_THREAD = 2
SCHEDULER = "bfq"  # "none", "bfq" 중에 고르시면 됩니다.

# 현재 디렉터리가 프로젝트의 루트 디렉터리라고 가정합니다.
libc = ctypes.CDLL(LIB_PATH)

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
    if os.getuid() != 0:
        print("반드시 superuser로 실행시켜야 합니다.")
        sys.exit(0)

    config = {
        "driver": "trace-replay",
        "setting": {
            "trace_replay_path": None,
            "device": None,
            "nr_tasks": 4,
            "time": None,
            "q_depth": None,
            "nr_thread": None,
            "prefix_cgroup_name": "tester.trace.",
            "scheduler": "{}",
            "task_option": [
                {
                    "cgroup_id": "cgroup-1",
                    "weight": 100,
                    "trace_data_path": "rand_mixed",
                    "wss": 128,
                    "utilization": 10,
                    "iosize": 4,
                },
                {
                    "cgroup_id": "cgroup-2",
                    "weight": 250,
                    "trace_data_path": "rand_mixed",
                    "wss": 128,
                    "utilization": 10,
                    "iosize": 4,
                },
                {
                    "cgroup_id": "cgroup-3",
                    "weight": 500,
                    "trace_data_path": "rand_mixed",
                    "wss": 128,
                    "utilization": 10,
                    "iosize": 4,
                },
                {
                    "cgroup_id": "cgroup-4",
                    "weight": 1000,
                    "trace_data_path": "rand_mixed",
                    "wss": 128,
                    "utilization": 10,
                    "iosize": 4,
                },
            ],
        },
    }
    config["setting"]["trace_replay_path"] = TRACE_REPLAY_PATH
    config["setting"]["device"] = BLK_DEVICE_PATH
    config["setting"]["time"] = RUNNING_TIME
    config["setting"]["q_depth"] = Q_DEPTH
    config["setting"]["nr_thread"] = NR_THREAD
    config["setting"]["scheduler"] = SCHEDULER

    pprint.pprint(config)

    is_run = input(
        "\n\n[중요] /dev/{}의 파일 시스템을 붕괴시킬 수 있습니다. 정말 실행시키길 원하시나요?(Y/n)".format(
            config["setting"]["device"]
        )
    )
    if is_run == "Y":
        init(str(config))

        key_set = set(["cgroup-1", "cgroup-2", "cgroup-3", "cgroup-4"])
        remain_set = copy.copy(key_set)
        while True:
            current = copy.copy(remain_set)
            for key in current:
                data = get_interval_result(key)
                data = data.decode()
                current = json.loads(data)
                pprint.pprint(current)
                if current["data"]["type"] == 3:
                    remain_set.remove(key)
            if len(remain_set) == 0:
                break

        for key in key_set:
            data = get_total_result(key)
            data = data.decode()
            current = json.loads(data)
            pprint.pprint(current)

        free()
    else:
        print("종료합니다...")
```