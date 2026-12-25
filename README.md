# haconfig — Home Assistant 설정 백업

Home Assistant 인스턴스의 설정(`configuration.yaml`, `automations.yaml`, `scripts.yaml`, `scenes.yaml`, 테마, 이미지)과 Lovelace 대시보드 4개(신원아파트·라디오·TV 리모컨·Matter 지도)를 백업·버전관리하기 위한 저장소입니다. 실제 설정은 Home Assistant 본체(`192.168.219.113:8022`)에서 관리되고, 이 저장소는 그 스냅샷을 주기적으로 받아와 git으로 이력을 추적하는 용도입니다.

## 폴더 구조

```
configuration.yaml     # HA 메인 설정 (SSH 모드로만 받을 수 있음)
automations.yaml       # 자동화 전체 (API로 재구성)
scripts.yaml           # 스크립트 전체 (API로 재구성)
scenes.yaml            # 씬 전체 (API로 재구성)
dashboards/            # 대시보드: main.yaml(신원아파트), radio.yaml, tv_remote.yaml, matter.yaml
themes/                # 테마 정의
www/images/            # 대시보드에서 쓰는 이미지 (floor1.png, floor2.png 등)
getDashboard.sh        # 대시보드 4개를 받아서 dashboards/*.yaml 생성
getCode.sh             # configuration/automations/scripts/scenes/themes/images 다운로드 (SSH, 대시보드 제외)
.agents/skills/        # Claude용 Home Assistant 베스트 프랙티스 스킬 참고 자료
```

## 동기화 스크립트

용도가 다른 두 스크립트를 **각각 따로** 실행합니다.

```bash
./getCode.sh        # configuration/automations/scripts/scenes/themes/www\/images (SSH, 비밀번호 필요)
./getDashboard.sh   # 대시보드 4개 → dashboards/*.yaml (API, 비밀번호 불필요)
```

- `getCode.sh`는 SSH(scp)로 HA 본체의 원본 파일을 그대로 받아옵니다. 그래서 `automations.yaml`/`scripts.yaml`이 HA가 직접 쓰는 YAML 형식 그대로 유지되어, `git diff`에 실제 변경만 나타납니다. **대시보드(`dashboards/`)는 받지 않습니다.** HA 본체의 `dashboards/` 폴더는 오래된 파일이라 덮어쓰면 최신 `main.yaml`이 옛 내용으로 되돌아갑니다.
- `getDashboard.sh`는 WebSocket API로 storage 모드 대시보드를 받아 YAML로 변환합니다. 대시보드는 항상 이 스크립트로만 받습니다. 받는 대시보드는 스크립트 맨 위 `DASHBOARDS` 목록에 있고, 대시보드를 새로 만들면 여기에 한 줄 추가합니다.

  | 대시보드 | url_path | 저장 파일 |
  |---|---|---|
  | 신원아파트 | `dashboard-2nd` | `dashboards/main.yaml` |
  | 라디오 | `dashboard-radio` | `dashboards/radio.yaml` |
  | TV 리모컨 | `tv-remote` | `dashboards/tv_remote.yaml` |
  | Matter 지도 | `dashboard-matter` | `dashboards/matter.yaml` |

  하나만 받을 때는 `DASHBOARD_URL_PATH=dashboard-radio ./getDashboard.sh`처럼 지정합니다(`DASHBOARD_ID`, `OUTPUT_FILE`도 함께 바꿀 수 있습니다).
- `dashboards/Dashboards_20260618.yaml`, `dashboards/dashboard.txt`는 예전 백업으로, 스크립트가 갱신하지 않습니다.

## 대시보드(dashboard-2nd) 구조

Lovelace storage 모드로 관리되며, 메인 뷰 하나(`sections`)에 방별 `custom:bubble-card` 팝업과 공용 팝업들이 나열되어 있습니다.

- **방별 팝업** (1층: 거실, 주방, 안방, 준호방, 나경방, 옷방, 거실화장실, 안방화장실, 1층복도, 창고, 실외기실, 세탁실 / 2층: 공부방, 지하방, cafe, 복층화장실, 2층복도): 각각 `room_switch_panel`(스위치 버튼 패널 + 문·창문 아이콘)과 `room_temp_card`(온습도 그래프 + 난방/에어컨/팬/재실 아이콘) decluttering 템플릿을 사용합니다. 온습도계가 없는 방(1층복도, 창고, 실외기실, 세탁실, 2층복도)은 `room_temp_card` 없이 스위치 패널만 보입니다.
- **문·창문 아이콘**은 스위치 패널 왼쪽(방 이름 아래)에 있습니다. `room_switch_panel`의 `door_entity`, `window_entity`로 지정하고, 없으면 `none`입니다. 현재 공부방(문+창문), cafe, 복층화장실, 2층복도(발코니 문)에 있습니다.
- **재실 아이콘**은 `room_temp_card`의 `presence_a`/`presence_b`/`presence_c` 중 하나라도 감지면 켜집니다. 공부방·복층화장실은 PIR+mmWave 두 개, cafe는 PIR 하나와 mmWave 두 개(좌·우), 모두 세 개를 씁니다.
- **PIR/mmWave 상태 카드**는 공부방·cafe·2층창고·복층화장실 팝업 맨 아래에 있습니다.
- **팝업 아래쪽 카드**(난방, 에어컨, 커튼, 세탁기 등)는 `custom:layout-card` grid로 묶여 있습니다. PC·패드에서는 한 줄에 두 개(5:7 비율), 화면 폭 600px 이하(핸드폰)에서는 한 줄에 하나씩 가로 전체를 씁니다.
- 온도 글자는 `clamp(30px, 8vw, 44px)`로 핸드폰에서 작아지고, 습도는 온도의 80% 크기입니다. 온도 그래프는 20°C 아래면 파란색, 20~30°C는 초록색으로 채워집니다.
- **공용 팝업**: `#aircon`(에어컨), `#heater`(난방), `#fan`(팬) — 전체 방의 `mushroom-climate-card`/`mushroom-fan-card`를 한 화면에 모아 보여줍니다. `#flash`(조명) — 켜져 있는 등만 방별로 보여줍니다(꺼진 등과 켜진 등이 없는 방은 숨김). 맨 위에 "켜진 조명 N개"와 "전체 끄기", 방마다 방 아이콘(스위치 패널과 같은 아이콘·색)과 "모두 끄기"가 있고, 등을 누르면 꺼집니다. PC·패드(화면 폭 768px 이상)에서는 한 줄에 방 두 개씩, 폰에서는 한 줄에 하나씩 나옵니다. 방별 스위치 패널과 같은 이름을 쓰고, 실링팬·환풍기·에어컨·콘센트·외출·취침 채널은 넣지 않습니다. `#electro`(전원) — 플러그(Plug 3~6), 벽 스위치 콘센트 채널(`_outlet`, 현재 cafe), 세탁기·건조기·식기세척기를 "켜진 제품/꺼진 제품"으로 나눠 보여줍니다. 서로 연동되는 cafe 우측방 전원(`light.cafe_switch_17_outlet`)과 Plug 6은 한 줄("cafe 우측방 전원 + 플러그")로 보여줍니다. Switch 3·6처럼 콘센트로 분류된 조명 스위치는 넣지 않도록 목록을 직접 지정합니다. `#calendar`(캘린더) — 왼쪽 위 날짜를 누르면 열립니다(오른쪽 날씨를 누르면 `#weather`). 구글 캘린더 `calendar.gugeul`("구글", Remote Calendar 통합으로 비공개 iCal 주소를 읽어 와서 보기 전용)과 로컬 캘린더 `calendar.urijib`("우리집"), 한국 공휴일 `calendar.daehanmingug`("대한민국", Holiday 통합 — 설날·추석·대체공휴일 포함)을 함께 월 달력과 이번 주 일정 목록으로 보여줍니다. 가족 기념일(준호 8/7, 지하 6/11, 나경 11/25 생일, 결혼기념일 1/19)은 `calendar.urijib`에 매년 반복 일정으로, 음력 생일(5.21, 2.11)은 양력으로 바꿔 2027~2036년 개별 일정으로 들어 있습니다. 구글 일정은 폰의 구글 캘린더에서 추가하고, 로컬 일정은 달력에서 날짜를 눌러 추가합니다.
- **decluttering_templates**: `light_slider`, `room_switch_panel`, `room_temp_card`, `room_overview_card` 네 가지가 대시보드 상단에 정의되어 있고, 각 카드는 여기에 `variables`만 바꿔 넣어 재사용합니다.

### 다른 대시보드

- **라디오**(`dashboard-radio`): 위쪽에 "셋톱으로 라디오 켜기"·"셋톱 끄기" 버튼, 아래에 Korea Radio for HA 앱의 웹 플레이어(`http://192.168.219.113:3005/`, iframe)가 있습니다. 집 와이파이에서만 열립니다. 자세한 내용은 [셋톱 라디오](#셋톱-라디오) 참고.
- **TV 리모컨**(`tv-remote`): U+tv 셋톱(`remote.geosil_u_tv_uhd3`) 리모컨입니다.
- **Matter 지도**(`dashboard-matter`): HA의 Matter 네트워크 지도 화면(`/config/matter/visualization`)을 그대로 띄웁니다.

## 엔티티 네이밍 규칙

벽 스위치(Zemismart 등) 채널은 `<area>_switch_<N>_<역할>` 형식으로 통일되어 있습니다. `<area>`는 영역 이름(로마자), `N`은 스위치 번호입니다. 엔티티 이름만 보고 역할을 알 수 있게 맞춘 규칙입니다.

| 역할 | 접미어 | 예시 |
|---|---|---|
| 조명 채널 | `_jomyeong_K` | `light.geosil_switch_1_jomyeong_1` |
| 실링팬·환풍기·선풍기 | `_fanswitch` | `light.anbang_switch_11_fanswitch` |
| 에어컨 | `_eeswitch` | `light.junhobang_switch_10_eeswitch` |
| 화장실 "전체" 버튼 | `_allswitch` | `light.geosilhwajangsil_switch_5_allswitch` |
| 외출 버튼 | `_exit` | `switch.1ceungbogdo_switch_3_exit` |
| 취침 버튼 (zzz) | `_sleep` | `light.2ceungbogdo_switch_13_sleep` |
| 안 쓰는 채널 (대시보드 버튼 이름 "비움") | `_none` | `light.setagsil_switch_18_none` |
| 가전 콘센트(제습기 등) | `_outlet` | `light.cafe_switch_17_outlet` (현재 cafe 하나뿐) |

- `_fanswitch`, `_eeswitch`를 켜고 끄면 방별 "에어컨/실링팬 스위치 연동" 자동화가 실제 `fan.*`, `climate.*`를 따라 켜고 끕니다. 리모컨·스크립트는 기기를 직접 부르지 않고 이 스위치를 토글해서 대시보드 상태와 항상 일치하게 합니다.
- 공부방(`switch.gongbubang_switch_6_*`)과 현관(`switch.1ceungbogdo_switch_3_*`) 스위치는 `light`가 아니라 `switch` 도메인입니다.
- 센서는 `<area>_<종류>_sensor_<N>_<값>` 형식입니다. Zigbee2MQTT 센서는 `zb_`를 붙여 구분합니다(예: `binary_sensor.bogceunghwajangsil_zb_pir_sensor_occupancy`).

## 버튼 리모컨 (IKEA BILRESA 듀얼 버튼)

Matter/Thread로 연결된 BILRESA 듀얼 버튼 4개가 거실·안방·준호방·주방에 있습니다. 네 자동화 모두 구조가 같습니다. 버튼 1은 켜기, 버튼 2는 끄기이고, 누르는 방식으로 대상을 고릅니다. `mode: queued`(최대 5)입니다.

| 입력 | 거실 | 안방 | 준호방 | 주방 |
|---|---|---|---|---|
| 클릭 | 메인등 | 간접등 | 메인등 | 메인등 |
| 더블클릭 | 실링팬 | 실링팬 | 실링팬 | 식탁등+홈바등 |
| 길게 누르기 | 에어컨 | 에어컨 | 에어컨 | 에어컨 |

| 방 | 자동화 | 버튼 이벤트 엔티티 | 연동 스위치 |
|---|---|---|---|
| 거실 | `automation.geosil_beoteun_rimokeon` | `event.geosil_button_4_beoteun_1/2` | Switch 1 |
| 안방 | `automation.anbang_beoteun_rimokeon` | `event.anbang_button_3_beoteun_1/2` | Switch 11 |
| 준호방 | `automation.junhobang_beoteun_rimokeon` | `event.junhobang_button_5_beoteun_1/2` | Switch 10 |
| 주방 | `automation.jubang_beoteun_rimokeon` | `event.jubang_button_6_beoteun_1/2` | Switch 2 |

- 주방 더블클릭은 식탁등(`light.jubang_switch_2_jomyeong_3`)과 홈바등(`_jomyeong_2`)을 함께 켜고 끕니다. 식탁 쪽이 어두워서 두 등을 같이 씁니다.
- 실링팬·에어컨은 `_fanswitch`/`_eeswitch`를 켜고 끕니다. 에어컨은 연동 자동화가 냉방(cool)으로 켭니다.
- 트리거는 모두 `to: null`입니다. 이걸 빼면 기기 이름을 바꿀 때 friendly_name 속성 변경에도 트리거가 걸려 마지막 버튼 동작이 다시 실행됩니다(실제로 이름 변경 중 전등이 꺼지고 실링팬이 켜진 적이 있습니다).
- 이전 상태나 새 상태가 `unavailable`/`unknown`이면 무시해서, 기기가 오프라인이 됐다 돌아올 때 오동작하지 않습니다.

## 휠 리모컨 (공부방, IKEA BILRESA 스크롤 휠)

공부방의 BILRESA 스크롤 휠(Matter/Thread)로 공부방 조명·실링팬·에어컨을 조작합니다. 자동화는 **"공부방 휠 리모컨"**(`automation.gongbubang_hwil_rimokeon`), `mode: queued`(최대 10)입니다.

하단 버튼으로 그룹(LED 1~3)을 바꾸고, 그룹마다 이벤트 엔티티 3개를 씁니다(`event.gongbubang_wheel_beoteun_1` ~ `_9`). 방향은 어느 엔티티에서 이벤트가 왔는지로 구분하고, 돌린 칸 수는 `totalNumberOfPressesCounted` 속성으로 들어옵니다.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#8288;그&#8288;룹&#8288;(&#8288;L&#8288;E&#8288;D&#8288;)&#8288;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 시계방향 | 반시계방향 | 클릭 | 길게 누르기 |
|---|---|---|---|---|
| 1 조명 (`_1`/`_2`/`_3`) | 메인등+보조등 켜기 | 메인등+보조등 끄기 | 메인등 토글 | 보조등 토글 |
| 2 실링팬 (`_4`/`_5`/`_6`) | 꺼져 있으면 켜기, 켜져 있으면 속도 올리기 | 속도 내리기(20% 아래로는 안 내림) | 팬 켜기/끄기 | — |
| 3 에어컨 (`_7`/`_8`/`_9`) | 설정온도 올리기(최대 30°C) | 설정온도 내리기(최소 16°C) | 에어컨 켜기/끄기 | — |

- 조명은 `switch.gongbubang_switch_6_jomyeong_1`(메인등), `_2`(보조등)입니다.
- 팬 속도는 칸 수 × 1단계(6단 기준 약 16.7%), 에어컨 온도는 칸 수 × 1°C씩 바뀝니다. 에어컨이 꺼져 있으면 돌려도 온도는 안 바뀝니다.
- 그룹 2는 `fan.gongbubang_silringpaen`(공부방 실링팬)을 조절합니다. 서재 SOVE 실링팬(`fan.seojae_silringpaen`)은 Sonoff RF 브리지(`tasmota_F580DF`)로 제어하려고 리모컨 코드를 `configuration.yaml`에 적어 두었지만, 지금 브리지(R2 V2.2, 기본 RF 펌웨어)로는 리모컨 신호를 재생하지 못해 아직 동작하지 않습니다.
- **한계:** HA Matter 연동에 `multi_press_ongoing`이 없어서 휠을 다 돌리고 멈춘 뒤에 이벤트가 한 번에 들어옵니다. 더블클릭은 클릭과 구분이 안 될 때가 있어 쓰지 않고, 길게 누르기는 `long_press`에만 반응합니다.

## 수면·외출 버튼 (대시보드 맨 위 줄)

대시보드 상단 아이콘 줄에 있는 일괄 끄기 버튼입니다. 줄 순서는 `zzz1 · zzz2 · 외출(2) · 외출(1+2) ··· 집 찾기 · 1층 · 2층`입니다. 아이콘 크기는 `clamp()`로 핸드폰에서만 작아지고(약 26px), PC·패드에서는 33px입니다.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#8288;버&#8288;튼&#8288;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 아이콘 | 스크립트 | 끄는 것 |
|---|---|---|---|
| zzz1 (1층 취침) | `mdi:sleep` + "1" | `script.night_mode_1f` | 1층 조명 + 현관 스위치(`switch.1ceungbogdo_switch_3_jomyeong_1~3`) |
| zzz2 (2층 취침) | `mdi:sleep` + "2" | `script.night_mode_2f` | 2층 조명 + 공부방 조명(`switch.gongbubang_switch_6_jomyeong_1/2`) |
| 외출(2) | `mdi:door-closed-lock` + "2" | `script.away_mode_2f` | 2층(공부방·지하방·cafe·복층화장실·2층복도)의 조명·실링팬·환풍기·에어컨·콘센트·난방 |
| 외출(1+2) | `mdi:door-closed-lock` + "1+2" | `script.away_mode_all` | 1층 + 2층의 조명·실링팬·환풍기·에어컨·콘센트·난방 |

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 조명 | `_fanswitch` (팬) | `_eeswitch` (에어컨) | `_outlet` (콘센트) | `_allswitch` | `_exit`·`_sleep` (외출·취침 버튼) | 난방 |
|---|---|---|---|---|---|---|---|
| 수면 | 끔 | 그대로 | 그대로 | 그대로 | 그대로 | 그대로 | 그대로 |
| 외출 | 끔 | 끔 | 끔 | 끔 | 그대로 | 그대로 | 끔 |

- 대상은 `floor_entities('1ceung' / '2ceung')`로 층별 `light.*`를 모은 뒤 접미어로 걸러냅니다. 방이나 스위치가 늘어나도 층과 영역만 맞게 지정하면 자동으로 포함됩니다.
- **`_allswitch`, `_exit`, `_sleep`는 수면·외출 모두에서 끄지 않습니다.** `_allswitch`는 화장실 스위치의 "전체" 버튼이고(아래 [화장실 전체 버튼](#화장실-전체-버튼) 참고), `_exit`·`_sleep`는 벽 스위치의 "외출"·"zzz" 버튼이라 끄면 의도하지 않은 동작이 생깁니다(아래 [벽 스위치 외출 버튼](#벽-스위치-외출-버튼) 참고). 안 쓰는 채널(`_none`)은 따로 제외하지 않아 조명과 함께 꺼집니다.
- **난방은 외출에서만 끕니다.** 층별 `climate.*_nanbang`에 `climate.turn_off`를 보내고, 실패해도 나머지 동작은 계속합니다(`continue_on_error`). 수면에서는 건드리지 않습니다.
  - 우리엘 URC02의 "외출" 모드는 SmartThings/HA로 전달되지 않습니다. 그래서 우리엘 앱에서 외출로 둔 방도 HA에서 끄면 외출 대신 꺼짐(off)이 됩니다. 외출 모드(동파 방지 온도 유지)가 필요하면 우리엘 앱에서 설정합니다.
- 전체 외출(`away_mode_all`)은 1층을 끈 뒤 `script.away_mode_2f`를 불러 2층을 끕니다.

### 벽 스위치 외출 버튼

1층복도의 현관 스위치와 계단 스위치에 있는 "외출" 버튼으로도 외출 스크립트를 실행합니다. 두 버튼 모두 `_exit`입니다.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#8288;버&#8288;튼&#8288;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 엔티티 | 직접 눌러 끄면 | 자동화 |
|---|---|---|---|
| 현관 스위치 맨 아래 | `switch.1ceungbogdo_switch_3_exit` | 전체 외출 (`script.away_mode_all`) | `automation.hyeongwan_seuwici_oecul_beoteun_yeondong` |
| 계단 스위치 아래 | `light.1ceungbogdo_switch_19_exit` | 2층 외출 (`script.away_mode_2f`) | `automation.gyedan_seuwici_oecul_beoteun_yeondong` |

- **끄기에만 기능이 있고, 켜기에는 없습니다.** 버튼이 꺼지고 5초 뒤 자동화가 다시 켜서, 버튼은 늘 켜진 채로 대기합니다. 그래서 언제 눌러도 한 번에 외출이 실행됩니다. 대신 버튼 LED로 외출 중인지는 알 수 없습니다.
- **직접 누른 경우에만 외출을 실행합니다.** 상태 변경의 `context.parent_id`가 비어 있을 때만 실행하므로, 벽에서 누르거나 대시보드에서 끈 경우는 실행되고, 스크립트나 자동화가 끈 경우는 실행되지 않습니다(5초 뒤 다시 켜지기만 합니다).

### 벽 스위치 취침 버튼

2층복도의 두 스위치에 있는 "zzz" 버튼으로 2층 취침(`script.night_mode_2f`)을 실행합니다. 자동화는 `automation.2ceungbogdo_cwicim_beoteun_yeondong` 하나가 두 버튼을 함께 맡습니다.

| 버튼 | 엔티티 |
|---|---|
| 2층복도 스위치 (Switch 13) 3번 | `light.2ceungbogdo_switch_13_sleep` |
| 2층 발코니 스위치 (Switch 15) 4번 | `light.2ceungbogdo_switch_15_sleep` |

- 외출 버튼과 같은 방식입니다. 직접 눌러 끄면 취침이 실행되고, 5초 뒤 자동화가 버튼을 다시 켜서 대기시킵니다. 스크립트나 자동화가 끈 경우에는 실행하지 않습니다.

### 화장실 전체 버튼

화장실 세 곳 스위치의 마지막 버튼("전체")을 누르면 그 화장실의 1·2·3번 버튼(메인등·간접등·환풍기)을 모두 끕니다. 자동화는 `automation.hwajangsil_jeonce_beoteun_yeondong` 하나가 세 버튼을 함께 맡습니다(`mode: parallel`).

| 화장실 | 전체 버튼 |
|---|---|
| 거실화장실 | `light.geosilhwajangsil_switch_5_allswitch` |
| 안방화장실 | `light.anbanghwajangsil_switch_4_allswitch` |
| 복층화장실 | `light.bogceunghwajangsil_switch_12_allswitch` |

- 외출·취침 버튼과 같은 방식입니다. 버튼은 늘 켜진 채로 대기하고, 직접 눌러 끄면(`context.parent_id`가 비어 있을 때) 세 채널을 끈 뒤 5초 뒤 다시 켜집니다.
- 끌 대상은 버튼 엔티티 이름에서 `_allswitch`를 떼고 `_jomyeong_1`·`_jomyeong_2`·`_fanswitch`를 붙여 만듭니다. 그래서 세 화장실 스위치 채널 이름이 이 규칙을 지켜야 합니다.

## 자동 조명 (문·움직임 센서)

문이 열리거나 움직임이 감지될 때, 그 방의 조명이 모두 꺼져 있으면 조명을 켭니다.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#8288;방&#8288;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 자동화 | 켜는 등 | 자동 끄기 |
|---|---|---|---|
| 복층화장실 | `automation.bogceunghwajangsil_jaesil_jomyeong` | 22:00~06:00 간접등, 그 외 메인등 | 재실 센서 둘 다 10초간 꺼지면 끔 |
| 공부방 | `automation.gongbubang_jadong_jomyeong_kyeogi` | 메인등 | 꺼 둠 (아래 참고) |
| cafe | `automation.cafe_jadong_jomyeong_kyeogi` | 좌측등+우측등 | 꺼 둠 (아래 참고) |
| 복층창고 | `automation.bogceungcanggo_jadong_jomyeong_kyeogi` | 창고등 | 없음 |

- 공부방·cafe는 재실이 없으면 조명을 끄는 자동화(`automation.gongbubang_jaesil_eobseumyeon_jomyeong_ggeugi`, `automation.cafe_jaesil_eobseumyeon_jomyeong_ggeugi`)가 있지만 **지금은 꺼 두었습니다.** mmWave 센서가 빈 방에서도 감지로 바뀌는 문제가 있어서, 감도를 19→12로 낮추고 지켜보는 중입니다. 켜면 mmWave와 PIR가 모두 1분 이상 감지 없음일 때(센서 유지 시간 5분이라 마지막 움직임 후 약 6분) 조명을 끕니다.
- 공부방 창문 센서(`binary_sensor.gongbubang_window_sensor_1_cangmun`)는 원래 거실화장실 문 센서였습니다. 그래서 거실화장실 자동 조명은 없어졌습니다.

## 셋톱 라디오

Korea Radio for HA 앱(포트 3005)으로 라디오를 듣습니다. 갤럭시 패드 등에서 라디오 대시보드를 열고 플레이어의 출력 기기를 "이 웹 브라우저"로 두면 그 기기에서 바로 나오고, 셋톱(U+ STB)으로도 보낼 수 있습니다.

| 스크립트 | 하는 일 |
|---|---|
| `script.settop_radio_play` (셋톱 라디오 켜기) | 셋톱 전원(`remote.geosil_u_tv_uhd3`)을 켜고, 캐스트(`media_player.u_tv_uhd3`)가 준비되면(최대 40초 + 3초) 방송을 재생. 기본 방송은 MBC FM4U(`station: mbc_fm4u`) |
| `script.settop_radio_stop` (셋톱 라디오 끄기) | 재생을 멈추고 셋톱 전원을 끔 |

- 다른 방송을 셋톱으로 들으려면: 셋톱을 켜고(버튼 또는 리모컨) → 플레이어의 출력 기기를 U+ STB로 → 방송 선택. 방송을 누르는 순간 재생되므로 출력 기기를 먼저 고릅니다.
- 셋톱이 꺼져 있으면 캐스트 대상이 없어서 플레이어만으로는 재생되지 않습니다.

## 알아두어야 할 함정

**1. YAML `platform: template` 엔티티는 entity_id를 API로 못 바꿉니다.**
일부 `fan:`/`climate:` 엔티티는 `configuration.yaml`에 `platform: template`으로 정의되어 있고, Jinja(`value_template`, `turn_on`/`turn_off`)에 참조할 entity_id가 문자열로 박혀 있습니다. 엔티티 레지스트리에서 이름을 바꿔도(`ha_set_entity`의 `new_entity_id`) 이 템플릿 내부 참조는 안 바뀌어서, 겉보기엔 성공한 것 같지만 상태가 `unknown`이 되고 on/off가 먹통이 됩니다. 진짜로 이름을 통일하려면 `configuration.yaml`에서 **입력 엔티티 정의와 템플릿의 Jinja 참조 두 곳을 모두** 고치고 HA를 재시작해야 합니다. (`geosilhwajangsil_hwanpunggi_switch`, `bogceunghwajangsil_hwanpunggi_switch`가 이 방식으로 통일된 사례입니다.)

**2. automations.yaml/scripts.yaml은 편집할 때마다 전체가 재포맷됩니다.**
HA UI나 API(`ha_config_set_script` 등)로 스크립트/자동화를 한 번이라도 저장하면, HA가 파일 전체를 자기 YAML 직렬화기로 다시 씁니다. 리스트 들여쓰기 스타일(부모 키와 같은 레벨 vs 한 칸 더 들여쓰기)이 바뀌면서 실제 내용 변경이 없어도 git diff가 크게 잡힐 수 있습니다. `git diff -w`(공백 무시)로 보거나, 로컬 파일을 HA가 쓰는 스타일로 맞춰두면 이후 diff가 깨끗하게 유지됩니다.

**3. 대시보드 수정은 반드시 Home Assistant API로.**
`dashboards/*.yaml`은 참고/백업용 스냅샷이며, 직접 수정해서 다시 올리는 방식이 아니라 Home Assistant 쪽에서 수정 → `getDashboard.sh`로 재추출하는 흐름입니다. 가상 스위치나 automation도 마찬가지로 HA API를 통해서만 변경하고, 이 저장소의 YAML은 기록용으로 받아두는 것입니다.

## 히스토리

대시보드를 크게 바꾸기 전에는 `getDashboard.sh`로 현재 상태를 한 번 더 저장해두는 걸 권장합니다.
