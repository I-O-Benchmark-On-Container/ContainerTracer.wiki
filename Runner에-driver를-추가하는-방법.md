Runner에 driver 추가하는 방법은 아래와 같이 진행해주시길 바랍니다. 예를 들어, `bench-driver`를 만든다고 가정하겠습니다. (되도록 `<BENCHMARK>-driver` 식으로 작성해주시길 바랍니다.)

# 드라이버 생성 준비 절차

**"드라이버 생성 준비 절차"**에서는 드라이버를 위한 폴더 및 파일을 생성하는 절차에 관해서 기술합니다.

1. 먼저, `runner/driver`와 `include/driver`의 하위 폴더로 `bench-driver`라는 폴더를 만들어줍니다.
2. 그리고 `include/driver/bench-driver`에는 `bench-driver.h` 파일을 만들어주고, `runner/driver/bench-driver`에는 `bench-driver.c`를 만들어줍니다.
3. 각각의 템플릿은 아래의 `bench-driver.h`와 `bench-driver.c`를 확인해주시길 바랍니다.

## `bench-driver.h`

```c
#include <generic.h>

int bench_init(void *object);
int bench_runner(void);
int bench_get_interval(const char *key, char *buffer);
int bench_get_total(const char *key, char *buffer);
void bench_free(void);
```

## `bench-driver.c`

```c
#include <generic.h>
#include <runner.h>
#include <driver/bench-driver.h>

int bench_init(void *object)
{
	struct runner_config *config = (struct runner_config *)object;
    struct generic_driver_op *op = &config->op;
    
    op->runner = bench_runner;
    op->get_interval = bench_get_interval;
    op->get_total = bench_get_total;
    op->free = bench_free;
}
```

# 드라이버 등록 절차

**드라이버 등록 절차**에서는 드라이버가 Runner에서 돌아갈 수 있도록 등록하는 절차에 관해서 기술합니다.

1. 먼저, `generic.h`의 `TRACE_REPLAY_DRIVER=0`를 가진 열거형에 `BENCH_DRIVER=1`를 추가해주도록 합니다. 숫자는 열거형 안에 있는 값과 중복되는 값을 가져서는 절대 안됩니다.
2. 그리고 `generic.c`의 `driver_name_tbl`에 사용자가 입력한 JSON 값에서 "driver" 키에 대응되는 문자열을 만들어주도록 합니다. 이를 테면, `[BENCH_DRIVER] = "bench"`와 같이 해주도록 합니다.
3. 마지막으로 `generic.c`의 `driver_init_tbl`에 `[BENCH_DRIVER] = bench_init`를 추가해주도록 합니다.

# 드라이버 개발 관련 참고사항

1. `<BENCHMARK>_init`은 기본적인 메모리 확보와 같은 초기 설정만을 담당하고, 실제 동작은 `<BENCHMAKR>_runner`가 수행하도록 제작해주시면 됩니다.
2. 드라이버를 개발을 할 때에는 `tr-driver`를 기반하여 작성을 하시면 되실 것 같습니다. 하지만 `tr-driver`의 경우에는 `trace-replay`에 IPC 기능을 추가하여 IPC 통신을 하도록 만들었기 때문에 일반적인 개발과는 약간 상이할 수 있습니다.
3. 벤치마크 별로 [Control Group(cgroup)](https://access.redhat.com/documentation/ko-kr/red_hat_enterprise_linux/6/html/resource_management_guide/ch01)에서 사용되는 서브시스템이 다를 수 있으므로 기본적으로 드라이버 자체에서 fork 및 각종 cgroup 설정을 하도록 제작되어 있습니다.
4. `bench_get_interval`과 `bench_get_total`은 `key`라는 
5. 기본적으로 `scons`를 실행(`scons test` 아닙니다.)하면 `compile_commands.json`이 자동으로 생성됩니다. 이를 [coc](https://github.com/neoclide/coc.nvim)에 [ccls](https://github.com/MaskRay/ccls)를 사용하면 [neovim](https://github.com/neovim/neovim)에서 좀 더 쉽게 개발을 하실 수 있을 겁니다.

3. 만약 소스 코드 전체를 분석하고자 하신다면 [링크]()를 확인하시거나 `compile_commands.json`과 [Sourcetrail](https://www.sourcetrail.com/)을 활용하시면 됩니다.