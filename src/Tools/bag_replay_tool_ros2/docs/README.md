# Bag Replay Tool ROS2 - 상세 분석 문서

## 프로젝트 개요

`bag_replay_tool_ros2`는 ROS2 백(bag) 파일 재생을 위한 GUI 도구입니다. ROS1 버전에서 ROS2로 전환되었으며, 토픽 선택과 재생 제어 기능을 제공합니다.

| 속성 | 내용 |
|------|------|
| **Package Name** | bag_replay_tool_ros2 |
| **Version** | 2.0.0 |
| **Build Type** | ament_python (Python package) |
| **License** | MIT |
| **Description** | GUI tool for replaying ROS2 bag files with topic selection and playback control |

---

## 주요 기능

### 1. 파일 관리
- **파일 선택**: GUI를 통한 ROS2 백 디렉토리 탐색 및 선택
- **최근 파일**: 최근 열었던 파일 최대 10개를 메뉴에서 빠른 접근
- **파일 검증**: 선택된 디렉토리가 유효한 ROS2 백인지 확인 (metadata.yaml 포함 여부)
- **최근 파일 관리**:
  - 저장 위치: `~/.ros2/bag_replay_tool_recent.json`
  - 영구 저장: 세션을 넘어 최근 파일 유지
  - 동적 메뉴 업데이트: 삭제된 파일 자동 제거

### 2. 토픽 관리
- **토픽 목록**: 백 파일에 포함된 모든 토픽 표시
- **토픽 선택**: 재생할 토픽을 선택/해제
- **토픽 타입**: 각 토픽의 메시지 타입 표시

### 3. 재생 제어
| 제어 | 기능 |
|------|------|
| **Play** | 선택된 토픽을 재생 시작 |
| **Pause** | 재생 일시 중지 |
| **Stop** | 재생 중지 및 초기화 |

### 4. 재생 옵션
| 옵션 | 기본값 | 범위 | 설명 |
|------|-------|------|------|
| **Loop** | Enabled (✓) | - | 백 파일을 반복 재생 |
| **Playback Rate** | 1.0 | 0.1x ~ 10x | 재생 속도 조절 |
| **Publish Clock** | Disabled (✗) | - | `/clock` 토픽 발행 여부 |

### 5. 정보 표시
- **백 파일 정보**: 선택된 백의 상세 정보 표시
  - 파일 크기
  - 생성 시간
  - 메시지 수
  - 저장 포맷 등

---

## 프로젝트 구조

```
bag_replay_tool_ros2/
├── bag_replay_tool_ros2/
│   ├── __init__.py
│   └── bag_replay_tool_node.py      # 메인 애플리케이션 (655줄)
├── launch/
│   └── bag_replay_tool.launch.py    # ROS2 런치 파일
├── ui/
│   └── bag_replay_tool.ui           # PyQt5 UI 파일
├── docs/
│   └── README.md                     # 이 문서
├── package.xml                       # ROS2 패키지 메타데이터
├── setup.py                          # Python 패키지 설정
└── README.md                         # 간단한 사용 설명서
```

---

## 기술 스택

### 의존성
```
Core:
- Python 3.6+
- ROS2 (Foxy 이상)
- PyQt5 (GUI)

ROS2 Libraries:
- rclpy: ROS2 Python 클라이언트
- rosbag2_py: 백 파일 재생
- rosidl_runtime_py: 메시지 직렬화/역직렬화
- ament_index_python: 패키지 리소스 관리
- sensor_msgs, std_msgs: 표준 메시지 타입

Database:
- sqlite3: 백 파일 메타데이터 읽기
```

### Entry Point
```python
console_scripts:
  bag_replay_tool_node = bag_replay_tool_ros2.bag_replay_tool_node:main
```

---

## 핵심 클래스 및 메서드

### BagReplayTool 클래스

#### 초기화 및 UI
| 메서드 | 기능 |
|--------|------|
| `__init__(node)` | GUI 초기화, UI 로드, 신호 연결 |
| `set_default_values()` | UI 기본값 설정 (Loop:ON, Rate:1.0, Clock:OFF) |
| `setup_menu_actions()` | 메뉴바 액션 연결 |
| `connect_signals()` | UI 신호와 슬롯 연결 |

#### 파일 관리
| 메서드 | 기능 |
|--------|------|
| `on_browse_clicked()` | 파일 선택 다이얼로그 열기 |
| `load_recent_files()` | `~/.ros2/bag_replay_tool_recent.json` 로드 |
| `save_recent_files()` | 최근 파일 목록 저장 |
| `add_recent_file(file_path)` | 최근 파일에 추가 (중복 제거, 최대 10개) |
| `update_recent_files_menu()` | 메뉴 업데이트 |
| `open_recent_file(file_path)` | 최근 파일 열기 |
| `clear_recent_files()` | 최근 파일 목록 비우기 |

#### 백 파일 처리
| 메서드 | 기능 |
|--------|------|
| `display_bag_info(file_path)` | 백 정보 UI에 표시 |
| `load_bag_topics(file_path)` | 백의 토픽 목록 읽어서 UI에 표시 |
| `read_bag_metadata(file_path)` | metadata.yaml 파일 읽기 |

#### 재생 제어
| 메서드 | 기능 |
|--------|------|
| `on_play_clicked()` | 재생 시작 |
| `on_pause_clicked()` | 재생 일시 중지 |
| `on_stop_clicked()` | 재생 중지 |
| `playback_worker()` | 백그라운드 재생 스레드 |

#### 토픽/메시지 처리
| 메서드 | 기능 |
|--------|------|
| `create_publisher(topic_name, message_type)` | 선택된 토픽의 퍼블리셔 생성 |
| `publish_message(topic_name, message)` | 메시지 발행 |
| `deserialize_message(topic_type, data)` | 직렬화된 메시지 역직렬화 |

---

## 데이터 흐름

```
┌─────────────────┐
│  User selects   │
│   bag file      │
└────────┬────────┘
         │
         v
┌─────────────────────────────┐
│ Validate ROS2 bag           │
│ (check metadata.yaml)       │
└────────┬────────────────────┘
         │
         v
┌─────────────────────────────┐
│ Read bag metadata           │
│ Load topic list             │
│ Update UI (info & topics)   │
└────────┬────────────────────┘
         │
         v
┌─────────────────────────────┐
│ User selects topics         │
│ & adjusts playback options  │
└────────┬────────────────────┘
         │
         v
┌─────────────────────────────┐
│ User clicks Play            │
│ Create publishers           │
│ Start playback thread       │
└────────┬────────────────────┘
         │
         v
┌──────────────────────────────────────┐
│ Background Thread (playback_worker)  │
│ - Read messages from DB              │
│ - Deserialize messages               │
│ - Publish to selected topics         │
│ - Apply playback rate                │
│ - Repeat if loop enabled             │
└──────────────────────────────────────┘
```

---

## ROS2 백 파일 구조

ROS2 백은 디렉토리 기반 저장소입니다:

```
my_bag_2024/
├── metadata.yaml              # 백 메타데이터 (버전, 파일 수)
├── my_bag_2024_0.db3          # SQLite3 데이터베이스 (메시지 저장)
└── my_bag_2024_0.db3-shm      # SQLite 공유 메모리 파일 (선택)
```

### metadata.yaml 예시
```yaml
rosbag2_bagfile_information:
  version: 5
  storage_identifier: sqlite3
  duration:
    nsec: 123456789
    sec: 10
  message_count: 1234
  topics_with_data:
  - topic_metadata:
      name: /dss/sensor/imu
      type: sensor_msgs/msg/Imu
      serialization_format: cdr
      message_count: 100
  compression_format: ''
  compression_mode: ''
  relative_file_paths:
  - my_bag_2024_0.db3
  files:
  - path: my_bag_2024_0.db3
    ...
```

---

## 설치 및 실행

### 설치
```bash
cd ~/ros2_ws
colcon build --packages-select bag_replay_tool_ros2
source install/setup.bash
```

### 실행 방법 1: 런치 파일 사용
```bash
ros2 launch bag_replay_tool_ros2 bag_replay_tool.launch.py
```

### 실행 방법 2: 직접 실행
```bash
ros2 run bag_replay_tool_ros2 bag_replay_tool_node
```

---

## 사용 워크플로우

### 1. 백 파일 선택
```
File → Open Bag File... (Ctrl+O)
또는 File → Recent Files → [파일명]
또는 Browse... 버튼 클릭
```

### 2. 토픽 선택
```
Topic List에서 재생할 토픽 체크
(체크되지 않은 토픽은 발행되지 않음)
```

### 3. 옵션 설정
```
□ Loop               # 반복 재생 여부
▼ Playback Rate: 1.0 # 재생 속도 (0.1x ~ 10x)
□ Publish Clock      # /clock 토픽 발행
```

### 4. 재생
```
▶ Play   → 재생 시작
⏸ Pause  → 일시 중지 (다시 Play 클릭으로 재개)
⏹ Stop   → 중지 및 초기화
```

### 5. 모니터링
다른 터미널에서 토픽 모니터링:
```bash
# 토픽 목록 확인
ros2 topic list

# 특정 토픽 구독
ros2 topic echo /dss/sensor/imu
ros2 topic hz /dss/sensor/imu
```

---

## 설정 파일

### 최근 파일 설정
**경로**: `~/.ros2/bag_replay_tool_recent.json`

**형식**:
```json
[
  "/path/to/bag1",
  "/path/to/bag2",
  "/path/to/bag3"
]
```

- 최대 10개 파일 저장
- 최신 파일이 맨 위에 위치
- 자동 저장 및 로드
- 존재하지 않는 파일은 자동 제거

---

## 로깅 및 디버깅

### 로그 출력
애플리케이션은 `rclpy` 로거를 사용하여 모든 동작을 로깅합니다:

```python
self.node.get_logger().info("✅ 성공 메시지")
self.node.get_logger().error("❌ 에러 메시지")
```

### 로그 확인
```bash
# ROS2 로그 보기
ros2 run bag_replay_tool_ros2 bag_replay_tool_node

# 또는 런치 파일로 실행 시 콘솔에 출력
```

### 주요 로그 메시지
```
🎬 Bag Replay Tool starting...
✅ UI loaded from: ...
✅ Bag Replay Tool initialized
📂 Opening bag file: ...
📋 Updated recent files menu with X items
💾 Saved X recent files
✅ Loaded X recent files
📂 Opening recent file: ...
```

---

## 주의사항 및 제한사항

### 주의사항
1. **ROS2 백 형식**: 반드시 디렉토리 형식의 ROS2 백을 선택해야 함
   - `metadata.yaml` 파일 필수
   - `.db3` SQLite 데이터베이스 파일 필수

2. **메시지 타입**: 발행되는 메시지 타입은 백에 포함된 타입으로 자동 결정됨

3. **시간 동기화**: Clock 발행 옵션 사용 시 ROS2 시스템이 시뮬레이션 시간을 사용하도록 설정 필요
   ```bash
   rosparam set use_sim_time true
   ```

### 제한사항
- PyQt5 기반이므로 GUI 디스플레이 필요
- 단일 프로세스로 한 번에 하나의 백만 재생
- 대용량 백 파일은 로딩 시간이 오래 걸릴 수 있음

---

## 개발 노트

### 코드 구조
- **총 줄수**: 655줄 (bag_replay_tool_node.py)
- **주요 패턴**: PyQt5 + ROS2 Event Loop 통합
- **스레드**: 백그라운드 재생을 위해 `threading` 사용

### 에러 처리
```python
try:
    # 파일 작업
except Exception as e:
    self.node.get_logger().error(f"❌ 에러: {e}")
    # UI에 에러 메시지 표시
    QMessageBox.warning(self, "Error", str(e))
```

### UI 파일 로딩
```python
# Package 설치 경로에서 UI 파일 찾기
pkg_share = get_package_share_directory('bag_replay_tool_ros2')
ui_file_path = os.path.join(pkg_share, 'ui', 'bag_replay_tool.ui')

# 개발 중 상대 경로 폴백
if not os.path.exists(ui_file_path):
    pkg_dir = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
    ui_file_path = os.path.join(pkg_dir, 'ui', 'bag_replay_tool.ui')
```

---

## FAQ

**Q: 백 파일을 열 수 없습니다.**
- A: ROS2 백은 디렉토리입니다. 폴더를 선택하세요. metadata.yaml 파일이 포함되어 있는지 확인하세요.

**Q: 일부 토픽이 발행되지 않습니다.**
- A: Topic List에서 해당 토픽이 체크되어 있는지 확인하세요.

**Q: 재생 속도를 조절해도 효과가 없습니다.**
- A: Play 버튼을 다시 클릭하여 새로운 재생 속도로 재시작하세요.

**Q: Clock 토픽을 발행하려고 하는데 ROS2 시스템이 반응하지 않습니다.**
- A: `rosparam set use_sim_time true` 명령으로 시뮬레이션 시간을 활성화하세요.

---

## 라이선스
MIT License - 자유롭게 사용, 수정, 배포 가능

## 관리자
- Maintainer: amap
- Email: amap@todo.todo
