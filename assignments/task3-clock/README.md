# Task 3 – Interactive Clock (Battery + Alarm)

## 요구사항(FR)
- FR1: 배터리 100% 시작, 1초마다 1% 감소
- FR2: 배터리 0% 시 시간 미표시 + 화면 검은색
- FR3: 시/분/초 알람 추가 및 현황 업데이트 (최대 3개)
- FR4(추가기능): 알람 발생 시 Snooze(5분) 제공

## 알람 확인하기

1. [데모](https://cxo-ca.github.io/commento-frontend-intro/assignments/task3-clock/) 또는 [index.html](index.html)을 열고 화면에 표시된 시각보다 약 30초 뒤의 시·분·초를 입력합니다.
2. **알람 추가**를 누른 뒤 같은 시각으로 한 번 더 등록해 보세요. 중복 안내가 나오고 목록에는 하나만 남습니다.
3. 탭을 열어 둔 채 해당 시각을 기다립니다. 알람 창에서 **끄기**를 누르면 목록에서 삭제되고, **Snooze 5분**을 누르면 원래 등록 시각에 5분이 더해집니다.

배터리는 정상적으로 1초마다 갱신될 때 약 100초 만에 소진됩니다. 스누즈를 눌러도 배터리가 충전되지 않아 보통 두 번째 알람 전에 시계가 멈춥니다. 스누즈를 테스트할 때는 **목록에서 바뀐 시각을 확인하세요.** 새로고침하면 배터리는 100%로, 알람 목록은 빈 상태로 돌아갑니다.

## 피드백 반영 사항
- label/input: `for`와 `id`로 연결하고, label 내부에 input을 중첩하지 않도록 수정
- form: submit 동작이 의미 있는 영역에서만 사용하며 `preventDefault()`로 기본 새로고침 방지
- `createElement`와 `textContent`로 알람 항목을 만들고 `DocumentFragment`에 모아 목록에 추가
- 설계: 상태(State)와 UI 렌더링을 분리하고 Observer 형태로 UI가 상태를 구독하도록 구성
- SRP: tick 내부 로직(시간/알람/배터리)을 컨트롤러 단위로 분리

## 파일 구성
- [index.html](index.html) · 시계, 알람 입력 폼, 알람 창
- [style.css](style.css) · 배터리 표시와 방전 화면
- [main.js](main.js) · 시간 표시, 알람 검사, 배터리 차감 순서로 매초 실행
