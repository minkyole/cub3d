<div align="center">

# 🧭 cub3D

**레이 캐스팅으로 그리는 1인칭 3D 미로**

![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white)
![MiniLibX](https://img.shields.io/badge/MiniLibX-4B4B4B?style=for-the-badge)
![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![42 Seoul](https://img.shields.io/badge/42_Seoul-000000?style=for-the-badge&logo=42&logoColor=white)

*Wolfenstein 3D에서 영감을 받은 레이 캐스팅 렌더러 · 팀 프로젝트*

</div>

---

## 📖 소개

2D 격자 맵을 **DDA 레이 캐스팅**으로 1인칭 3D 화면에 그립니다.
`.cub` 설정 파일에서 벽 텍스처, 바닥·천장 색, 맵을 읽어 실시간으로 렌더링합니다.

## 🙋 내가 맡은 부분

2인 팀에서 **레이 캐스팅 렌더링, 이동, 보너스 기능 전부**를 맡았습니다.

| | 영역 | 내가 한 일 |
|:---:|---|---|
| 🔦 | **렌더링** | DDA 레이 캐스팅, 방향별 벽 텍스처, 바닥 · 천장, 어안 왜곡 보정 |
| 🎮 | **이동 · 입력** | 키 입력(동시 입력 지연 제거), 벽 충돌, 초기 방향 설정, 창 닫기 버튼 |
| 🧱 | **맵 검증** | 맵 테두리 검사, 맵 마지막 줄 오류 처리, `.cub` 확장자 검사 |
| 🎁 | **Bonus** | 미니맵, 문, 스프라이트, 마우스 시점 회전 |

> 팀원은 `.cub` 파서, 텍스처 경로 · 색 파싱, 예외 처리를 주로 맡았습니다.

## ✨ 주요 기능

<table>
<tr>
<th width="50%">🧩 Mandatory</th>
<th width="50%">🎁 Bonus</th>
</tr>
<tr>
<td valign="top">

- 📄 **`.cub` 파서**: 방향별 벽 텍스처(NO/SO/WE/EA), 바닥·천장 RGB
- 🧱 **맵 검증**: 허용 문자, 벽으로 닫힌 맵, 시작 위치와 방향
- 🔦 **DDA 레이 캐스팅**: 벽 충돌 지점, 거리, 벽 높이 계산
- 🖼️ **텍스처 매핑**: 맞은 면과 위치에 맞는 텍셀 샘플링
- 🎮 **이동·회전**: `W` `A` `S` `D` 이동, `←` `→` 회전, 벽 충돌

</td>
<td valign="top">

- 🗺️ **미니맵**
- 🚪 **문**: 열린 문 / 닫힌 문 텍스처
- 🐦 **스프라이트**: 거리순 정렬 + 깊이 버퍼로 가림 처리
- 🖱️ **마우스 시점 회전**

</td>
</tr>
</table>

## 🔁 렌더링 흐름

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD
    A[.cub 파일] --> B[파서]
    B --> C[맵 검증]
    C --> D{게임 루프}
    D --> E[키 · 마우스<br/>입력]
    E --> F[이동 · 회전]
    F --> G[화면 열마다<br/>광선 발사]
    G --> H[DDA로 벽 충돌]
    H --> I[거리로 벽 높이<br/>계산]
    I --> J[텍스처 매핑 후<br/>그리기]
    J --> D
```

## 🚀 빌드 및 실행

```bash
make          # mandatory
make bonus    # bonus
./cub3D cub3d.cub
```

| 키 | 동작 |
|:---:|---|
| `W` `A` `S` `D` | 앞 · 왼쪽 · 뒤 · 오른쪽 이동 |
| `←` `→` | 시점 회전 |
| 🖱️ 마우스 | 시점 회전 (bonus) |
| `ESC` | 종료 |

## 🗂️ 구조

```
cub3d/
├── mandatory/    필수 파트
├── bonus/        미니맵 · 문 · 스프라이트 · 마우스
└── libft/        자체 C 표준 라이브러리
```

<details>
<summary><b>파일별 역할 보기</b></summary>

| 파일 | 역할 |
|---|---|
| `parser*.c`, `set_texture_path*.c`, `color*.c` | `.cub` 파일 파싱 |
| `map_line_validator.c`, `map_structure_validator.c` | 맵 유효성 검사 |
| `dda.c` | DDA 레이 캐스팅 |
| `draw_window*.c` | 벽 · 바닥 · 천장 그리기, 텍스처 매핑 |
| `key_press.c`, `key_release.c`, `move_command.c` | 입력과 이동 |
| `minimap_utils_bonus.c` | 미니맵 |
| `sprite_*_bonus.c` | 스프라이트 정렬과 그리기 |
| `mouse_bonus.c` | 마우스 시점 회전 |

</details>
