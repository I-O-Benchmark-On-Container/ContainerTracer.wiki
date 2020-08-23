[flawfinder](https://dwheeler.com/flawfinder/)와 아래 명령을 사용하여 확인을 진행하면 됩니다. 반드시, 프로젝트의 루트에서 수행해주시길 바랍니다.

```bash
find -name '*.[ch]' -print0 | xargs -0 flawfinder
```
