# cub3D

> 42 Seoul · 레이 캐스팅으로 만든 1인칭 3D 미로 렌더러 (C, MiniLibX) · 팀 프로젝트

Wolfenstein 3D처럼 2D 격자 맵을 레이 캐스팅으로 1인칭 3D 화면에 그립니다.
`.cub` 설정 파일에서 벽 텍스처, 바닥·천장 색, 맵을 읽어 렌더링합니다.

## 주요 기능

### Mandatory
- **`.cub` 파서**: 방향별 벽 텍스처(NO/SO/WE/EA), 바닥·천장 RGB, 맵 파싱
- **맵 검증**: 허용 문자 검사, 벽으로 닫힌 맵인지 검사, 플레이어 시작 위치와 방향
- **레이 캐스팅**: DDA로 벽 충돌 지점을 찾고, 거리에 따라 벽 높이와 텍스처 좌표 계산
- **이동과 회전**: 키 입력(W/A/S/D, ←/→)으로 이동과 시점 회전, 벽 충돌 처리

### Bonus
- **미니맵**
- **문**: 열린 문과 닫힌 문 텍스처
- **스프라이트**: 거리순 정렬과 깊이 버퍼를 이용한 스프라이트 렌더링
- **마우스 시점 회전**

## 빌드 및 실행

```bash
make          # mandatory
make bonus    # bonus
./cub3D cub3d.cub
```

## 구조

```
mandatory/   필수 파트 (parser, map validator, dda, draw_window, key 입력)
bonus/       보너스 파트 (minimap, door, sprite, mouse 추가)
libft/       자체 C 표준 라이브러리
```

| 파일 | 역할 |
|---|---|
| `parser*.c`, `set_texture_path*.c`, `color*.c` | `.cub` 파일 파싱 |
| `map_line_validator.c`, `map_structure_validator.c` | 맵 유효성 검사 |
| `dda.c` | DDA 레이 캐스팅 |
| `draw_window*.c` | 벽·바닥·천장 그리기, 텍스처 매핑 |
| `key_press.c`, `move_command.c` | 입력과 이동 |
| `sprite_*_bonus.c` | 스프라이트 정렬과 그리기 |
