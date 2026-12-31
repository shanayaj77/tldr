# pmap

> 프로세스 또는 프로세스들의 메모리 맵을 보고.
> 더 많은 정보: <https://manned.org/pmap>.

- 특정 프로세스 ID (PID)의 메모리 맵 출력:

`pmap {{process_id}}`

- 확장된 형식 표시:

`pmap --extended {{process_id}}`

- 장치 형식 표시:

`pmap --device {{process_id}}`

- `low`와 `high`로 지정된 메모리 주소 범위로 결과 제한:

`pmap --range {{low}},{{high}} {{process_id}}`

- 여러 프로세스의 메모리 맵 출력:

`pmap {{pid1 pid2 ...}}`
