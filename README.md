# lebai-unity-template

Lebai 협동로봇(LM3)을 Unity에서 JSON 파일 기반으로 제어하는 템플릿입니다.
Unity를 재빌드하지 않고 JSON 파일만 수정해서 로봇 동작(티칭)을 바꿀 수 있습니다.

---

## 시작하기

### 1. 요구사항

- Unity 2022.3 LTS 이상
- TextMeshPro 패키지
- Lebai LM3 로봇 + 동일 네트워크 환경

### 2. 프로젝트 클론 후 씬 열기

```
Assets/Scenes/SampleScene.unity
```

### 3. Inspector 설정

`LebaiRobotController` 오브젝트 선택 → **Robot IP** 입력
(비워두면 `192.168.0.1~20` 범위 자동 스캔)

### 4. 티칭 JSON 배치

| 환경 | 파일 위치 |
|------|-----------|
| Unity 에디터 | 프로젝트 루트 폴더 (`/` ) |
| 빌드(exe) | exe 파일과 같은 폴더 |

파일명 규칙:
```
robot_teaching_1.json         ← 티칭 1번
robot_teaching_1_reverse.json ← 리버스 1번
robot_teaching_2.json
...
```

### 5. 다른 스크립트에서 호출

```csharp
LebaiRobotController robot = FindObjectOfType<LebaiRobotController>();

// 티칭 실행
robot.StartTeachingByNumber(1);          // robot_teaching_1.json
robot.StartTeachingByFileName("custom.json"); // 특정 파일

// 리버스 실행
robot.StartTeaching1Reverse();           // robot_teaching_1_reverse.json

// 중지 / 상태 확인
robot.StopTeaching();
bool connected = robot.IsRobotConnected();
```

---

## JSON 구조

`robot_teaching_template.json` 참고

```json
{
  "name": "티칭 이름",
  "description": "설명",
  "totalDuration": 10.0,
  "steps": [
    {
      "stepNumber": 1,
      "name": "스텝 이름",
      "time": 0.0,
      "duration": 3.0,
      "action": { ... }
    }
  ]
}
```

### time / duration 규칙

```
다음 스텝 time = 현재 스텝 time + 현재 스텝 duration
```

| 스텝 | time | duration | 의미 |
|------|------|----------|------|
| 1 | 0.0 | 3.0 | 0초에 시작, 3초 동안 |
| 2 | 3.0 | 2.0 | 3초에 시작 (스텝1 완료 직후) |
| 3 | 5.0 | 5.0 | 5초에 시작 |

### 액션 타입

#### move_joint — 관절 이동
```json
{
  "type": "move_joint",
  "joints": [J1, J2, J3, J4, J5, J6],
  "velocity": 0.8,
  "acceleration": 1.2
}
```
- `joints`: 도 단위 (-175 ~ +175)
- `velocity`, `acceleration`: 생략하면 기본값 사용
- `duration`이 로봇 `t` 파라미터로 전달됨

#### set_gripper — 그리퍼 제어 (핑거형)
```json
{
  "type": "set_gripper",
  "gripperPosition": 80,
  "gripperForce": 50
}
```
- `gripperPosition`: 0=닫힘, 100=완전히 열림
- `gripperForce`: 0~100

#### set_do — 디지털 출력 (버큠 그리퍼 등)
```json
{
  "type": "set_do",
  "pin": 0,
  "value": 1
}
```
- `pin`: 핀 번호 (0부터 시작)
- `value`: 0=OFF, 1=ON

#### wait — 대기
```json
{
  "type": "wait"
}
```
`duration` 시간만큼 대기

---

## 속도 설정 가이드

| 상황 | velocity | acceleration | duration |
|------|----------|--------------|----------|
| 빠른 이동 | 1.5~2.0 | 2.0~3.0 | 2~3초 |
| 일반 이동 | 0.8~1.2 | 1.0~1.5 | 3~5초 |
| 정밀 작업 | 0.3~0.5 | 0.5~0.8 | 5~10초 |

> 처음엔 낮은 값으로 테스트하고 점점 올리세요.

---

## Lebai JSON-RPC API 요약

통신: `HTTP POST` + `JSON-RPC 2.0` / 기본 포트: `3021`

| 메소드 | 용도 |
|--------|------|
| `start_sys` | 로봇 시작 |
| `stop_sys` | 로봇 정지 |
| `move_joint` | 관절 이동 |
| `stop_move` | 모션 정지 |
| `get_robot_state` | 상태 확인 (`IDLE` / `RUNNING`) |
| `get_kin_data` | 현재 관절 위치 (라디안) |
| `init_claw` | 그리퍼 초기화 |
| `set_claw` | 그리퍼 제어 |
| `set_do` | 디지털 출력 |

요청 예시:
```json
{
  "jsonrpc": "2.0",
  "method": "move_joint",
  "params": [{
    "pose": { "kind": 1, "joint": { "joint": [0, 0, 0, 0, 0, 0] } },
    "param": { "velocity": 0.5, "acc": 1.0, "t": 3.0 }
  }],
  "id": 1
}
```

공식 문서:
- [Motion API](https://help.lebai.ltd/en/sdk/motion.html)
- [Gripper API](https://help.lebai.ltd/en/sdk/claw.html)

---

## 로그

실행 시 자동 생성: `LebaiRobotLog.txt`
(에디터: 프로젝트 루트 / 빌드: exe 옆)
