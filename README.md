# 스터디 책상 매니저 (기말과제)

## 폴더 구성

```
final_project/
├─ circuit.html          ← 빵판 배치도 + 회로도 + 단계별 연결 순서 (브라우저로 열기)
├─ breadboard.png        ← 빵판 배치도 그림 (구멍 위치)
├─ wiring.png            ← 전체 연결도 그림
├─ motor_circuit.png     ← 선풍기 회로 확대 그림
├─ study_desk_manager/   ← 최종 코드 (아두이노 IDE로 study_desk_manager.ino 열기)
│   ├─ study_desk_manager.ino   메인 코드 (시분할 스케줄러)
│   └─ LCD_I2C.ino              LCD 드라이버 (15장 수업 코드)
└─ tests/                ← 부품 하나씩 확인하는 테스트 코드
    ├─ test1_led_button
    ├─ test2_ultrasonic
    ├─ test3_pot_cds
    ├─ test4_lcd
    └─ test5_fan_buzzer
```

## 진행 순서

1. `circuit.html`을 열고 빵판 배치도·구멍 위치 표대로, 1번 부품부터 차례로 꽂는다.
2. 하나 연결할 때마다 같은 번호의 테스트 코드를 올려서 확인한다.
3. 다 되면 `study_desk_manager`를 올린다.
   - 같은 폴더 안의 `LCD_I2C.ino`는 IDE에서 탭으로 같이 열린다. 따로 열 필요 없음.
   - 보드는 **Arduino Uno**로 선택. 시리얼 모니터는 **9600**.

## 직접 맞춰야 하는 값 (study_desk_manager.ino 위쪽)

| 이름 | 기본값 | 맞추는 방법 |
| --- | --- | --- |
| `SEAT_DISTANCE_CM` | 60 | test2로 앉았을 때 거리를 보고 정하기 |
| `FAN_MIN_DUTY` | 60 | test5로 모터가 돌기 시작하는 duty 값 |
| `LIGHT_LOW_VALUE` | 300 | test3로 스탠드 켰을 때/껐을 때 cds 값 사이로 정하기 |
| `STUDY_SEC` | 25분 | 시연 영상 찍을 때는 `(1 * 60UL)`로 줄이면 편함 |
| `LCD_I2C_ADDR` (LCD_I2C.ino) | 0x27 | LCD가 안 나오면 0x3F |

## 사용법

| 버튼 | 짧게 | 길게 (1.5초) |
| --- | --- | --- |
| 버튼1 (D2) | 시작 / 일시정지 / 휴식 건너뛰기 | 이번 공부 끝 (READY로) |
| 버튼2 (D3) | LCD 화면 바꾸기 | 오늘 기록 전체 초기화 |

시리얼 모니터 명령: `s` 상태 보기, `r` 초기화, `d` 센서값 계속 보기 (켜기/끄기)

## 코드에서 수업 내용이 들어간 곳

| 수업 내용 | 코드 |
| --- | --- |
| 디지털 입출력 | `Task_LED`, `Task_Ultrasonic` |
| 시리얼 통신 | `Task_Serial` |
| ADC | `Task_ADC` (A0 가변저항, A1 조도센서, 2채널) |
| 인터럽트 | `attachInterrupt` + `ISR_btn1`, `ISR_btn2` |
| 타이머 (millis) | 스케줄러, `Task_Study` |
| PWM | `Task_Fan` (analogWrite D9, 가변저항 값으로 세기 조절) |
| 시분할 처리 | `tasks[]` 테이블 + `Scheduler_RunOnce()` |
| 텍스트 LCD, I2C | `LCD_I2C.ino`, `Task_LCD` |

참고: 모터는 USB 5V로 돌린다. 모터가 돌 때 LCD가 깨지거나 보드가 리셋되면 모터 쪽 +5V만 건전지로 따로 주고 GND는 서로 연결한다.
