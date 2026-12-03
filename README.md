# haconfig — Home Assistant 설정 백업

Home Assistant 인스턴스의 설정(`configuration.yaml`, `automations.yaml`, `scripts.yaml`, `scenes.yaml`, 테마, 이미지)과 `dashboard-2nd`("신원아파트") Lovelace 대시보드를 백업·버전관리하기 위한 저장소입니다. 실제 설정은 Home Assistant 본체(`192.168.219.113:8022`)에서 관리되고, 이 저장소는 그 스냅샷을 주기적으로 받아와 git으로 이력을 추적하는 용도입니다.

## 폴더 구조

```
configuration.yaml     # HA 메인 설정 (SSH 모드로만 받을 수 있음)
automations.yaml       # 자동화 전체 (API로 재구성)
scripts.yaml           # 스크립트 전체 (API로 재구성)
scenes.yaml            # 씬 전체 (API로 재구성)
dashboards/            # dashboard-2nd 스냅샷들 (main.yaml이 최신)
themes/                # 테마 정의
www/images/            # 대시보드에서 쓰는 이미지 (floor1.png, floor2.png 등)
getDashboard.sh        # 대시보드만 받아서 dashboards/main.yaml 생성
getCode.sh             # configuration/automations/scripts/scenes/themes/images 다운로드 (SSH, 대시보드 제외)
.agents/skills/        # Claude용 Home Assistant 베스트 프랙티스 스킬 참고 자료
```

## 동기화 스크립트

용도가 다른 두 스크립트를 **각각 따로** 실행합니다.

```bash
./getCode.sh        # configuration/automations/scripts/scenes/themes/www\/images (SSH, 비밀번호 필요)
./getDashboard.sh   # dashboard-2nd → dashboards/main.yaml (API, 비밀번호 불필요)
```

- `getCode.sh`는 SSH(scp)로 HA 본체의 원본 파일을 그대로 받아옵니다. 그래서 `automations.yaml`/`scripts.yaml`이 HA가 직접 쓰는 YAML 형식 그대로 유지되어, `git diff`에 실제 변경만 나타납니다. **대시보드(`dashboards/`)는 받지 않습니다.** HA 본체의 `dashboards/` 폴더는 오래된 파일이라 덮어쓰면 최신 `main.yaml`이 옛 내용으로 되돌아갑니다.
- `getDashboard.sh`는 WebSocket API로 현재 쓰는 `dashboard-2nd`(storage 모드)를 받아 `dashboards/main.yaml`로 변환합니다. 대시보드는 항상 이 스크립트로만 받습니다.

## 대시보드(dashboard-2nd) 구조

Lovelace storage 모드로 관리되며, 메인 뷰 하나(`sections`)에 방별 `custom:bubble-card` 팝업과 공용 팝업들이 나열되어 있습니다.

- **방별 팝업** (1층: 거실, 주방, 안방, 준호방, 나경방, 옷방, 거실화장실, 안방화장실, 1층복도, 창고, 실외기실, 세탁실 / 2층: 공부방, 지하방, cafe, 복층화장실, 2층복도): 각각 `room_switch_panel`(스위치 버튼 패널)과 `room_temp_card`(온습도 그래프 + 난방/에어컨/팬/문/재실 아이콘) decluttering 템플릿을 사용합니다. 온습도계가 없는 방(1층복도, 창고, 실외기실, 세탁실, 2층복도)은 `room_temp_card` 없이 스위치 패널만 보입니다.
- **팝업 아래쪽 카드**(난방, 에어컨, 커튼, 세탁기 등)는 `custom:layout-card` grid로 묶여 있습니다. PC·패드에서는 한 줄에 두 개(5:7 비율), 화면 폭 600px 이하(핸드폰)에서는 한 줄에 하나씩 가로 전체를 씁니다.
- 온도 글자는 `clamp(30px, 8vw, 44px)`로 핸드폰에서 작아지고, 습도는 온도의 80% 크기입니다. 온도 그래프는 20°C 아래면 파란색, 20~30°C는 초록색으로 채워집니다.
- **공용 팝업**: `#aircon`(에어컨), `#heater`(난방), `#fan`(팬) — 전체 방의 `mushroom-climate-card`/`mushroom-fan-card`를 한 화면에 모아 보여줍니다. `#flash`(조명) — 방별 조명 스위치를 한 화면에서 켜고 끌 수 있는 팝업입니다.
- **decluttering_templates**: `light_slider`, `room_switch_panel`, `room_temp_card`, `room_overview_card` 네 가지가 대시보드 상단에 정의되어 있고, 각 카드는 여기에 `variables`만 바꿔 넣어 재사용합니다.

## 엔티티 네이밍 규칙

벽 스위치(Zemismart 등) 채널은 `<area>_switch_<N>_<역할>` 형식으로 통일되어 있습니다. `<area>`는 영역 이름(로마자), `N`은 스위치 번호입니다. 엔티티 이름만 보고 역할을 알 수 있게 맞춘 규칙입니다.

| 역할 | 접미어 | 예시 |
|---|---|---|
| 조명 채널 | `_jomyeong_K` | `light.geosil_switch_1_jomyeong_1` |
| 실링팬·환풍기·선풍기 | `_fanswitch` | `light.anbang_switch_11_fanswitch` |
| 에어컨 | `_eeswitch` | `light.junhobang_switch_10_eeswitch` |
| 전체(일괄) 채널 | `_allswitch` | `light.geosilhwajangsil_switch_5_allswitch` |
| 가전 콘센트(제습기 등) | `_outlet` | `light.osbang_switch_7_outlet` |

- `_fanswitch`, `_eeswitch`를 켜고 끄면 방별 "에어컨/실링팬 스위치 연동" 자동화가 실제 `fan.*`, `climate.*`를 따라 켜고 끕니다. 리모컨·스크립트는 기기를 직접 부르지 않고 이 스위치를 토글해서 대시보드 상태와 항상 일치하게 합니다.
- 공부방(`switch.gongbubang_switch_6_*`)과 현관(`switch.1ceungbogdo_switch_3_*`) 스위치는 `light`가 아니라 `switch` 도메인입니다.
- 센서는 `<area>_<종류>_sensor_<N>_<값>` 형식입니다. Zigbee2MQTT 센서는 `zb_`를 붙여 구분합니다(예: `binary_sensor.bogceunghwajangsil_zb_pir_sensor_occupancy`).

## 버튼 리모컨 (IKEA BILRESA 듀얼 버튼)

Matter/Thread로 연결된 BILRESA 듀얼 버튼 4개가 거실·안방·준호방·주방에 있습니다. 네 자동화 모두 구조가 같습니다. 버튼 1은 켜기, 버튼 2는 끄기이고, 누르는 방식으로 대상을 고릅니다. `mode: queued`(최대 5)입니다.

| 입력 | 거실 | 안방 | 준호방 | 주방 |
|---|---|---|---|---|
| 클릭 | 메인등 | 메인등 | 메인등 | 메인등 |
| 더블클릭 | 실링팬 | 실링팬 | 실링팬 | 식탁등 |
| 길게 누르기 | 에어컨 | 에어컨 | 에어컨 | 에어컨 |

| 방 | 자동화 | 버튼 이벤트 엔티티 | 연동 스위치 |
|---|---|---|---|
| 거실 | `automation.geosil_beoteun_rimokeon` | `event.geosil_button_4_beoteun_1/2` | Switch 1 |
| 안방 | `automation.anbang_beoteun_rimokeon` | `event.anbang_button_3_beoteun_1/2` | Switch 11 |
| 준호방 | `automation.junhobang_beoteun_rimokeon` | `event.junhobang_button_5_beoteun_1/2` | Switch 10 |
| 주방 | `automation.jubang_beoteun_rimokeon` | `event.jubang_button_6_beoteun_1/2` | Switch 2 |

- 실링팬·에어컨은 `_fanswitch`/`_eeswitch`를 켜고 끕니다. 에어컨은 연동 자동화가 냉방(cool)으로 켭니다.
- 트리거는 모두 `to: null`입니다. 이걸 빼면 기기 이름을 바꿀 때 friendly_name 속성 변경에도 트리거가 걸려 마지막 버튼 동작이 다시 실행됩니다(실제로 이름 변경 중 전등이 꺼지고 실링팬이 켜진 적이 있습니다).
- 이전 상태나 새 상태가 `unavailable`/`unknown`이면 무시해서, 기기가 오프라인이 됐다 돌아올 때 오동작하지 않습니다.

## 휠 리모컨 (공부방, IKEA BILRESA 스크롤 휠)

공부방의 BILRESA 스크롤 휠(Matter/Thread)로 공부방 조명·실링팬·에어컨을 조작합니다. 자동화는 **"공부방 휠 리모컨"**(`automation.gongbubang_hwil_rimokeon`), `mode: queued`(최대 10)입니다.

하단 버튼으로 그룹(LED 1~3)을 바꾸고, 그룹마다 이벤트 엔티티 3개를 씁니다(`event.gongbubang_wheel_beoteun_1` ~ `_9`). 방향은 어느 엔티티에서 이벤트가 왔는지로 구분하고, 돌린 칸 수는 `totalNumberOfPressesCounted` 속성으로 들어옵니다.

| 그룹(LED) | 시계방향 | 반시계방향 | 클릭 | 길게 누르기 |
|---|---|---|---|---|
| 1 조명 (`_1`/`_2`/`_3`) | 메인등+보조등 켜기 | 메인등+보조등 끄기 | 메인등 토글 | 보조등 토글 |
| 2 실링팬 (`_4`/`_5`/`_6`) | 꺼져 있으면 켜기, 켜져 있으면 속도 올리기 | 속도 내리기(20% 아래로는 안 내림) | 팬 켜기/끄기 | — |
| 3 에어컨 (`_7`/`_8`/`_9`) | 설정온도 올리기(최대 30°C) | 설정온도 내리기(최소 16°C) | 에어컨 켜기/끄기 | — |

- 조명은 `switch.gongbubang_switch_6_jomyeong_1`(메인등), `_2`(보조등)입니다.
- 팬 속도는 칸 수 × 1단계(6단 기준 약 16.7%), 에어컨 온도는 칸 수 × 1°C씩 바뀝니다. 에어컨이 꺼져 있으면 돌려도 온도는 안 바뀝니다.
- 공부방 실링팬은 RF 리모컨으로 속도를 조절할 예정이라, RF 코드가 준비되면 그룹 2를 다시 연결합니다.
- **한계:** HA Matter 연동에 `multi_press_ongoing`이 없어서 휠을 다 돌리고 멈춘 뒤에 이벤트가 한 번에 들어옵니다. 더블클릭은 클릭과 구분이 안 될 때가 있어 쓰지 않고, 길게 누르기는 `long_press`에만 반응합니다.

## 수면·외출 버튼 (대시보드 맨 위 줄)

대시보드 상단 아이콘 줄에 있는 일괄 끄기 버튼입니다. 줄 순서는 `zzz1 · zzz2 · 외출(1+2) · 외출(2) ··· 집 찾기 · 1층 · 2층`입니다. 아이콘 크기는 `clamp()`로 핸드폰에서만 작아지고(약 26px), PC·패드에서는 33px입니다.

| 버튼 | 아이콘 | 스크립트 | 끄는 것 |
|---|---|---|---|
| zzz1 (1층 취침) | `mdi:sleep` + "1" | `script.night_mode_1f` | 1층 조명 + 현관 스위치(`switch.1ceungbogdo_switch_3_jomyeong_1~3`) |
| zzz2 (2층 취침) | `mdi:sleep` + "2" | `script.night_mode_2f` | 2층 조명 + 공부방 조명(`switch.gongbubang_switch_6_jomyeong_1/2`) |
| 외출(1+2) | `mdi:door-closed-lock` + "1+2" | `script.away_mode_all` | 1층 + 2층의 조명·실링팬·환풍기·에어컨 |
| 외출(2) | `mdi:door-closed-lock` + "2" | `script.away_mode_2f` | 2층(공부방·지하방·cafe·복층화장실·2층복도)의 조명·실링팬·환풍기·에어컨 |

| | 조명 | `_fanswitch` (팬) | `_eeswitch` (에어컨) | `_outlet` (콘센트) | `_allswitch` | 난방 |
|---|---|---|---|---|---|---|
| 수면 | 끔 | 그대로 | 그대로 | 그대로 | 그대로 | 그대로 |
| 외출 | 끔 | 끔 | 끔 | 그대로 | 그대로 | 그대로 |

- 대상은 `floor_entities('1ceung' / '2ceung')`로 층별 `light.*`를 모은 뒤 접미어로 걸러냅니다. 방이나 스위치가 늘어나도 층과 영역만 맞게 지정하면 자동으로 포함됩니다.
- **`_allswitch`는 수면·외출 모두에서 끄지 않습니다.** 스위치 전체 채널(환풍기 포함)을 묶거나 현관 "외출복귀"처럼 특수 기능이 걸린 채널이라, 끄면 의도하지 않은 동작이 생깁니다.
- **난방은 건드리지 않습니다.** 우리엘 URC02 온도조절기의 "외출" 모드는 SmartThings/HA로 전달되지 않습니다. 그래서 HA에서는 외출 중인 방이 `heat` + 예전 설정온도로 보이고, HA에서 제어하면 외출이 풀려 그 온도로 난방될 수 있습니다. 외출 설정은 우리엘 앱에서 합니다.
- 전체 외출(`away_mode_all`)은 1층을 끈 뒤 `script.away_mode_2f`를 불러 2층을 끕니다.

## 알아두어야 할 함정

**1. YAML `platform: template` 엔티티는 entity_id를 API로 못 바꿉니다.**
일부 `fan:`/`climate:` 엔티티는 `configuration.yaml`에 `platform: template`으로 정의되어 있고, Jinja(`value_template`, `turn_on`/`turn_off`)에 참조할 entity_id가 문자열로 박혀 있습니다. 엔티티 레지스트리에서 이름을 바꿔도(`ha_set_entity`의 `new_entity_id`) 이 템플릿 내부 참조는 안 바뀌어서, 겉보기엔 성공한 것 같지만 상태가 `unknown`이 되고 on/off가 먹통이 됩니다. 진짜로 이름을 통일하려면 `configuration.yaml`에서 **입력 엔티티 정의와 템플릿의 Jinja 참조 두 곳을 모두** 고치고 HA를 재시작해야 합니다. (`geosilhwajangsil_hwanpunggi_switch`, `bogceunghwajangsil_hwanpunggi_switch`가 이 방식으로 통일된 사례입니다.)

**2. automations.yaml/scripts.yaml은 편집할 때마다 전체가 재포맷됩니다.**
HA UI나 API(`ha_config_set_script` 등)로 스크립트/자동화를 한 번이라도 저장하면, HA가 파일 전체를 자기 YAML 직렬화기로 다시 씁니다. 리스트 들여쓰기 스타일(부모 키와 같은 레벨 vs 한 칸 더 들여쓰기)이 바뀌면서 실제 내용 변경이 없어도 git diff가 크게 잡힐 수 있습니다. `git diff -w`(공백 무시)로 보거나, 로컬 파일을 HA가 쓰는 스타일로 맞춰두면 이후 diff가 깨끗하게 유지됩니다.

**3. 대시보드 수정은 반드시 Home Assistant API로.**
`dashboards/*.yaml`은 참고/백업용 스냅샷이며, 직접 수정해서 다시 올리는 방식이 아니라 Home Assistant 쪽에서 수정 → `getDashboard.sh`로 재추출하는 흐름입니다. 가상 스위치나 automation도 마찬가지로 HA API를 통해서만 변경하고, 이 저장소의 YAML은 기록용으로 받아두는 것입니다.

## 히스토리

`dashboards/` 안의 날짜가 붙은 파일들(`0814.yaml`, `0826.yaml`, ...)은 각 시점의 대시보드 스냅샷이고, `main.yaml`이 가장 최근 상태입니다. 대시보드를 크게 바꾸기 전에는 `getDashboard.sh`로 현재 상태를 한 번 더 저장해두는 걸 권장합니다.
