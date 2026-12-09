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

| | 영⁠역 | 내⁠가 한 일 |
|:---:|---|---|
| 🔦 | **렌⁠더⁠링** | DDA 레⁠이 캐⁠스⁠팅, 방⁠향⁠별 벽 텍⁠스⁠처, 바⁠닥 · 천⁠장, 어⁠안 왜⁠곡 보⁠정 |
| 🎮 | **이⁠동 · 입⁠력** | 키 입⁠력(동⁠시 입⁠력 지⁠연 제⁠거), 벽 충⁠돌, 초⁠기 방⁠향 설⁠정, 창 닫⁠기 버⁠튼 |
| 🧱 | **맵 검⁠증** | 맵 테⁠두⁠리 검⁠사, 맵 마⁠지⁠막 줄 오⁠류 처⁠리, `.cub` 확⁠장⁠자 검⁠사 |
| 🎁 | **Bonus** | 미⁠니⁠맵, 문, 스⁠프⁠라⁠이⁠트, 마⁠우⁠스 시⁠점 회⁠전 |

> 팀원은 `.cub` 파서, 텍스처 경로 · 색 파싱, 예외 처리를 주로 맡았습니다.

## ✨ 주요 기능

<table>
<tr>
<th width="50%">🧩 Mandatory</th>
<th width="50%">🎁 Bonus</th>
</tr>
<tr>
<td valign="top">

- 📄 **`.cub` 파⁠서**: 방⁠향⁠별 벽 텍⁠스⁠처(NO/SO/WE/EA), 바⁠닥·천⁠장 RGB
- 🧱 **맵 검⁠증**: 허⁠용 문⁠자, 벽⁠으⁠로 닫⁠힌 맵, 시⁠작 위⁠치⁠와 방⁠향
- 🔦 **DDA 레⁠이 캐⁠스⁠팅**: 벽 충⁠돌 지⁠점, 거⁠리, 벽 높⁠이 계⁠산
- 🖼️ **텍⁠스⁠처 매⁠핑**: 맞⁠은 면⁠과 위⁠치⁠에 맞⁠는 텍⁠셀 샘⁠플⁠링
- 🎮 **이⁠동·회⁠전**: `W` `A` `S` `D` 이⁠동, `←` `→` 회⁠전, 벽 충⁠돌

</td>
<td valign="top">

- 🗺️ **미⁠니⁠맵**
- 🚪 **문**: 열⁠린 문 / 닫⁠힌 문 텍⁠스⁠처
- 🐦 **스⁠프⁠라⁠이⁠트**: 거⁠리⁠순 정⁠렬 + 깊⁠이 버⁠퍼⁠로 가⁠림 처⁠리
- 🖱️ **마⁠우⁠스 시⁠점 회⁠전**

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

| 키 | 동⁠작 |
|:---:|---|
| `W` `A` `S` `D` | 앞 · 왼⁠쪽 · 뒤 · 오⁠른⁠쪽 이⁠동 |
| `←` `→` | 시⁠점 회⁠전 |
| 🖱️ 마⁠우⁠스 | 시⁠점 회⁠전 (bonus) |
| `ESC` | 종⁠료 |

## 🗂️ 구조

```
cub3d/
├── mandatory/    필수 파트
├── bonus/        미니맵 · 문 · 스프라이트 · 마우스
└── libft/        자체 C 표준 라이브러리
```

<details>
<summary><b>파일별 역할 보기</b></summary>

| 파⁠일 | 역⁠할 |
|---|---|
| `parser*.c`, `set_texture_path*.c`, `color*.c` | `.cub` 파⁠일 파⁠싱 |
| `map_line_validator.c`, `map_structure_validator.c` | 맵 유⁠효⁠성 검⁠사 |
| `dda.c` | DDA 레⁠이 캐⁠스⁠팅 |
| `draw_window*.c` | 벽 · 바⁠닥 · 천⁠장 그⁠리⁠기, 텍⁠스⁠처 매⁠핑 |
| `key_press.c`, `key_release.c`, `move_command.c` | 입⁠력⁠과 이⁠동 |
| `minimap_utils_bonus.c` | 미⁠니⁠맵 |
| `sprite_*_bonus.c` | 스⁠프⁠라⁠이⁠트 정⁠렬⁠과 그⁠리⁠기 |
| `mouse_bonus.c` | 마⁠우⁠스 시⁠점 회⁠전 |

</details>
