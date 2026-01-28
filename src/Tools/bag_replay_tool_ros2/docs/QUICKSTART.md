# Bag Replay Tool ROS2 - 빠른 시작 가이드

## 5분 안에 시작하기

### 1. 설치

```bash
# 작업 공간으로 이동
cd ~/ros2_ws

# 빌드
colcon build --packages-select bag_replay_tool_ros2

# 환경 설정 로드
source install/setup.bash
```

### 2. 실행

```bash
# 방법 1: 런치 파일 사용 (권장)
ros2 launch bag_replay_tool_ros2 bag_replay_tool.launch.py

# 방법 2: 직접 실행
ros2 run bag_replay_tool_ros2 bag_replay_tool_node
```

### 3. 백 파일 재생

```
1. "Browse..." 버튼 클릭 또는 File → Open Bag File
2. ROS2 백 디렉토리 선택
3. Topic List에서 원하는 토픽 체크
4. ▶ Play 버튼 클릭
5. ⏸ Pause / ⏹ Stop 으로 제어
```

---

## 일반적인 사용 시나리오

### 시나리오 1: 백 파일 재생 및 모니터링

```bash
# 터미널 1: Bag Replay Tool 시작
ros2 launch bag_replay_tool_ros2 bag_replay_tool.launch.py

# 터미널 2: 토픽 모니터링
ros2 topic echo /dss/sensor/imu

# 터미널 3: 토픽 주파수 확인
ros2 topic hz /dss/sensor/imu
```

### 시나리오 2: 느린 속도로 재생 (디버깅)

```
1. Bag Replay Tool에서 백 선택
2. Playback Rate: 0.25 설정 (1/4 속도)
3. Play 클릭
4. 다른 터미널에서 자세히 분석
```

### 시나리오 3: 반복 재생

```
1. 백 선택
2. ☑ Loop 체크박스 활성화
3. Play 클릭
→ 백이 끝나면 자동으로 처음부터 재시작
```

### 시나리오 4: 시뮬레이션 시간 사용

```bash
# 터미널 1: 시뮬레이션 시간 활성화
export ROS_DOMAIN_ID=0
rosparam set use_sim_time true

# 터미널 2: Bag Replay Tool 시작
ros2 launch bag_replay_tool_ros2 bag_replay_tool.launch.py

# Tool에서:
1. 백 선택
2. ☑ Publish Clock 활성화
3. Play 클릭
→ /clock 토픽으로 시뮬레이션 시간 발행
```

---

## 키보드 단축키

| 단축키 | 기능 |
|--------|------|
| `Ctrl+O` | 백 파일 열기 |
| `Ctrl+Q` | 애플리케이션 종료 |
| (UI에서 정의된 단축키) | - |

---

## 파일 선택 팁

### ROS2 백 파일 인식하기

✅ 올바른 ROS2 백 (디렉토리):
```
my_recording/
├── metadata.yaml
└── my_recording_0.db3
```

❌ 잘못된 선택:
- 단일 파일 (metadata.yaml)
- ROS1 백 파일 (.bag)
- 임의의 디렉토리

### 최근 파일 빠른 접근

```
File → Recent Files → [원하는 백 선택]
```

또는:
```
File → Recent Files → Clear Recent Files
(최근 파일 목록 초기화)
```

---

## 토픽 선택 가이드

### 모든 토픽 선택
```
Topic List 위의 "Select All" 버튼 (있으면)
또는 각 토픽 개별 체크
```

### 특정 토픽만 선택
```
원하는 토픽만 ☑ 체크
나머지는 ☐ 언체크
```

### 토픽 정보 확인
```
Topic List에 마우스 오버
→ 메시지 타입, 메시지 수 등 표시
```

---

## 재생 옵션 설정

### Loop (반복 재생)

**기본값**: ✓ 활성화

**효과**:
- 활성화: 백 재생 종료 후 처음부터 다시 시작
- 비활성화: 백 재생 종료 후 정지

### Playback Rate (재생 속도)

**기본값**: 1.0 (정상 속도)

**사용 예시**:
```
0.1   → 1/10 속도 (느린 분석)
0.5   → 1/2 속도
1.0   → 정상 속도
2.0   → 2배 속도 (빠른 확인)
10.0  → 10배 속도 (매우 빠름)
```

**주의**: Play를 다시 클릭해야 새 속도가 적용됩니다.

### Publish Clock (시뮬레이션 시간)

**기본값**: ☐ 비활성화

**효과**:
- 활성화: `/clock` 토픽으로 백의 시간 발행
- 사용처: ROS2 시스템이 시뮬레이션 시간과 동기화 필요할 때

**사전 설정**:
```bash
rosparam set use_sim_time true
```

---

## 문제 해결

### 문제: "Invalid Bag" 오류

**원인**: 선택한 디렉토리에 metadata.yaml이 없음

**해결책**:
1. ROS2 백 디렉토리 확인 (폴더여야 함)
2. `metadata.yaml` 파일 존재 여부 확인
3. 다른 백 파일 선택

```bash
# 올바른 백 확인
ls -la my_bag/metadata.yaml
```

### 문제: 토픽이 발행되지 않음

**원인**:
1. Topic List에서 토픽이 체크되지 않음
2. 백 파일이 해당 토픽을 포함하지 않음

**해결책**:
```bash
# 1. Topic List에서 토픽 체크 확인
# 2. 백 파일의 토픽 목록 확인
ros2 bag info /path/to/bag
```

### 문제: 재생 속도 조절이 작동하지 않음

**원인**: 이전 재생 중인 상태

**해결책**:
1. ⏹ Stop 클릭
2. Playback Rate 값 변경
3. ▶ Play 다시 클릭

### 문제: UI가 표시되지 않음

**원인**: UI 파일 경로 문제

**해결책**:
```bash
# 패키지 설치 확인
colcon build --packages-select bag_replay_tool_ros2
source install/setup.bash

# 로그 확인
ros2 run bag_replay_tool_ros2 bag_replay_tool_node
# "UI loaded from..." 메시지 확인
```

### 문제: 시뮬레이션 시간이 동기화되지 않음

**원인**: `use_sim_time` 파라미터가 설정되지 않음

**해결책**:
```bash
# 시뮬레이션 시간 활성화
rosparam set use_sim_time true

# 또는 런치 파일에 추가
<param name="use_sim_time" value="true"/>
```

---

## 고급 기능

### 최근 파일 수동 관리

최근 파일은 자동으로 저장됩니다:

```bash
# 저장 위치 확인
cat ~/.ros2/bag_replay_tool_recent.json

# 형식
[
  "/path/to/most/recent/bag",
  "/path/to/recent/bag",
  ...
]

# 수동으로 편집 후 저장하면 다음 시작 시 반영
```

### 명령줄에서 백 파일 확인

```bash
# ROS2 백 정보 확인
ros2 bag info /path/to/bag

# 토픽 목록만 보기
ros2 bag info /path/to/bag | grep "Topic"

# 모든 메시지 읽기 (대용량 주의!)
ros2 bag play /path/to/bag
```

### 스크립트에서 사용

```bash
#!/bin/bash

# 여러 백 파일 순차 재생
for bag in /path/to/bags/*; do
    ros2 launch bag_replay_tool_ros2 bag_replay_tool.launch.py &
    sleep 2
    # GUI 조작...
done
```

---

## 성능 팁

### 1. 대용량 백 파일 처리

```
- Playback Rate을 낮춰서 시스템 부하 감소
- 필요한 토픽만 선택 (불필요한 토픽 언체크)
- 다른 무거운 프로세스는 중지
```

### 2. 실시간 성능 모니터링

```bash
# 터미널에서 실시간 모니터링
watch -n 0.5 'ros2 topic hz /dss/sensor/imu'

# CPU/메모리 사용률
top -p $(pgrep -f bag_replay_tool_node)
```

### 3. 여러 토픽 동시 구독

```bash
# 각 터미널에서 다른 토픽 모니터링
ros2 topic echo /dss/sensor/imu &
ros2 topic echo /dss/sensor/gps/fix &
ros2 topic echo /dss/sensor/camera/rgb &
```

---

## 자주 묻는 질문 (FAQ)

**Q: 백 파일을 편집할 수 있나요?**
- A: 이 도구는 읽기 전용입니다. 편집하려면 rosbag2 CLI를 사용하세요.

**Q: 여러 백을 동시에 재생할 수 있나요?**
- A: 여러 창을 열어서 가능합니다: `ros2 run ... &` 또는 `ros2 launch ... &`

**Q: 특정 시간부터 재생을 시작할 수 있나요?**
- A: 현재 버전에서는 처음부터만 재생됩니다. 처음부터 원하는 위치까지 Pause/Play로 확인하세요.

**Q: 토픽을 변환/필터링할 수 있나요?**
- A: 이 도구는 있는 그대로 발행합니다. 필터링은 다른 ROS2 노드를 사용하세요.

**Q: 최근 파일 목록을 완전히 초기화하려면?**
- A: File → Clear Recent Files 또는 `rm ~/.ros2/bag_replay_tool_recent.json`

---

## 다음 단계

- [API 문서](API.md) - 상세 API 참고
- [전체 분석](README.md) - 전체 프로젝트 분석
- [ROS2 공식 문서](https://docs.ros.org/) - ROS2 학습

---

## 지원 및 문의

**버그 리포트**: 이슈 기록
**기능 제안**: 토론 게시판
**라이선스**: MIT License
