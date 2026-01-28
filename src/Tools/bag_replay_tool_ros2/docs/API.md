# Bag Replay Tool ROS2 - API 문서

## 목차
1. [모듈 구조](#모듈-구조)
2. [클래스 API](#클래스-api)
3. [메서드 상세](#메서드-상세)
4. [속성](#속성)
5. [신호 및 슬롯](#신호-및-슬롯)

---

## 모듈 구조

### bag_replay_tool_node.py

메인 애플리케이션 파일입니다.

```python
#!/usr/bin/env python3
"""
Bag Replay Tool - GUI for playing ROS2 bag files
Converted from ROS1 to ROS2
"""

import sys
import os
import subprocess
import signal
import yaml
import json
import threading
import time
from datetime import datetime
from pathlib import Path

import rclpy
from rclpy.node import Node
from rclpy.serialization import deserialize_message
from rosidl_runtime_py.utilities import get_message
from ament_index_python.packages import get_package_share_directory
import sqlite3

from PyQt5 import QtWidgets, QtCore, uic
from PyQt5.QtWidgets import QFileDialog, QMessageBox, QListWidgetItem, QAction
```

---

## 클래스 API

### BagReplayTool

ROS2 백 파일 재생을 위한 메인 GUI 클래스입니다.

#### 클래스 정의

```python
class BagReplayTool(QtWidgets.QMainWindow):
    """GUI tool for replaying ROS2 bag files with playback control"""
    
    def __init__(self, node):
        """
        BagReplayTool 초기화
        
        Args:
            node (rclpy.node.Node): ROS2 노드 객체
        """
```

#### 상속 관계
```
QtWidgets.QMainWindow
    └─ BagReplayTool
```

---

## 메서드 상세

### 초기화 메서드

#### `__init__(self, node)`

**설명**: BagReplayTool 인스턴스 초기화

**파라미터**:
- `node` (rclpy.node.Node): ROS2 노드 객체

**수행 작업**:
1. UI 파일 로드 (package share 또는 상대 경로)
2. 최근 파일 로드
3. 신호 연결
4. 메뉴 액션 설정
5. 기본값 설정

**예외**:
- UI 파일이 없으면 `sys.exit(1)` 호출

**예시**:
```python
def main(args=None):
    rclpy.init(args=args)
    node = rclpy.create_node('bag_replay_tool')
    app = QtWidgets.QApplication(sys.argv)
    
    gui = BagReplayTool(node)
    
    sys.exit(app.exec_())
```

---

### 초기 설정 메서드

#### `set_default_values(self)`

**설명**: UI 컨트롤의 기본값 설정

**작업 항목**:
- Loop 체크박스: 활성화 (체크)
- Playback Rate 스핀박스: 1.0
- Clock 체크박스: 비활성화 (언체크)

**반환값**: None

**로그**:
```
✅ Loop checkbox set to checked by default
✅ Playback rate set to 1.0
✅ Clock checkbox set to unchecked
```

---

#### `setup_menu_actions(self)`

**설명**: 메뉴바 액션 연결

**연결 액션**:
- `action_open.triggered` → `on_browse_clicked`
- `action_clear_recent.triggered` → `clear_recent_files`

**반환값**: None

---

#### `connect_signals(self)`

**설명**: PyQt5 UI 신호를 슬롯에 연결

**연결 신호**:
```python
self.btn_browse.clicked.connect(self.on_browse_clicked)
self.btn_play.clicked.connect(self.on_play_clicked)
self.btn_pause.clicked.connect(self.on_pause_clicked)
self.btn_stop.clicked.connect(self.on_stop_clicked)
```

**반환값**: None

---

### 파일 관리 메서드

#### `on_browse_clicked(self)`

**설명**: 백 파일 선택 다이얼로그 열기

**동작**:
1. `QFileDialog.getExistingDirectory()` 표시
2. 선택된 경로의 `metadata.yaml` 존재 여부 확인
3. 유효한 ROS2 백이면:
   - `self.current_bag_file` 설정
   - UI 업데이트
   - 백 정보 표시
   - 토픽 로드

**예외 처리**:
- `metadata.yaml` 없으면: "Invalid Bag" 경고 표시

**반환값**: None

**예시**:
```python
# 사용자가 Browse 버튼을 클릭하면
# 다이얼로그 표시 → 파일 선택 → 백 정보 로드
```

---

#### `load_recent_files(self)`

**설명**: 저장된 최근 파일 목록 로드

**저장 경로**: `~/.ros2/bag_replay_tool_recent.json`

**동작**:
1. 설정 파일 존재 여부 확인
2. JSON 파일 읽기
3. 존재하지 않는 파일 필터링
4. `self.recent_files` 리스트에 저장

**반환값**: None

**로그**:
```
✅ Loaded {n} recent files
📋 No recent files config found, starting fresh
❌ Error loading recent files: {error}
```

---

#### `save_recent_files(self)`

**설명**: 최근 파일 목록을 파일에 저장

**동작**:
1. `~/.ros2` 디렉토리 생성 (없으면)
2. JSON 형식으로 저장
3. 인덱스 2 들여쓰기

**반환값**: None

**로그**:
```
💾 Saved {n} recent files
❌ Error saving recent files: {error}
```

**저장 형식**:
```json
[
  "/path/to/most/recent/bag",
  "/path/to/recent/bag",
  "/path/to/old/bag"
]
```

---

#### `add_recent_file(self, file_path)`

**설명**: 최근 파일 목록에 파일 추가

**파라미터**:
- `file_path` (str): 추가할 파일의 전체 경로

**동작**:
1. 이미 존재하면 제거 (중복 방지)
2. 목록 맨 앞에 추가
3. 최대 10개 파일만 유지
4. `save_recent_files()` 호출
5. `update_recent_files_menu()` 호출

**반환값**: None

**예시**:
```python
self.add_recent_file("/home/user/bag_2024_01_28")
# 결과:
# self.recent_files = [
#     "/home/user/bag_2024_01_28",
#     "/home/user/bag_2024_01_27",
#     ...
# ]
```

---

#### `update_recent_files_menu(self)`

**설명**: File 메뉴의 Recent Files 서브메뉴 업데이트

**동작**:
1. 기존 Recent Files 메뉴 제거
2. 새로운 메뉴 생성
3. 각 파일에 대해:
   - 액션 생성 (파일명 표시, 전체 경로는 툴팁)
   - 클릭 시 `open_recent_file()` 호출 연결
4. 메뉴에 액션 추가

**반환값**: None

**UI 구조**:
```
File
├── Open Bag File... (Ctrl+O)
├── Recent Files ┐
│   ├── bag_2024_01_28
│   ├── bag_2024_01_27
│   └── ...
├── Clear Recent Files
└── Exit
```

---

#### `open_recent_file(self, file_path)`

**설명**: 최근 파일 목록에서 파일 열기

**파라미터**:
- `file_path` (str): 열 파일의 전체 경로

**동작**:
1. 파일 존재 여부 확인
2. 없으면:
   - 경고 메시지 표시
   - 최근 파일에서 제거
   - 목록 저장
   - 메뉴 업데이트
   - 반환
3. 파일이 존재하면:
   - `self.current_bag_file` 설정
   - UI 경로 업데이트
   - 백 정보 표시
   - 토픽 로드
   - 최근 파일 목록 맨 앞으로 이동

**반환값**: None

**로그**:
```
📂 Opening recent file: /path/to/bag
```

---

#### `clear_recent_files(self)`

**설명**: 최근 파일 목록 전체 삭제

**동작**:
1. "Are you sure?" 확인 다이얼로그 표시
2. Yes 선택 시:
   - `self.recent_files = []`
   - 파일에 저장
   - 메뉴 업데이트

**반환값**: None

**로그**:
```
🗑️ Cleared recent files list
```

---

### 백 파일 처리 메서드

#### `display_bag_info(self, file_path)`

**설명**: 선택된 백 파일의 정보를 UI에 표시

**파라미터**:
- `file_path` (str): 백 파일 경로

**표시 정보**:
- 파일 경로
- 파일 크기
- 생성/수정 시간
- 메시지 수
- 저장 포맷
- 기간 (시작-종료 시간)

**반환값**: None

---

#### `load_bag_topics(self, file_path)`

**설명**: 백 파일에서 토픽 목록 로드 및 UI에 표시

**파라미터**:
- `file_path` (str): 백 파일 경로

**동작**:
1. `metadata.yaml` 읽기
2. `topics_with_data` 섹션에서 토픽 추출
3. 각 토픽에 대해:
   - 토픽명 추출
   - 메시지 타입 추출
   - `self.bag_topics[topic_name] = topic_type` 저장
4. 토픽 목록 위젯에 표시
5. 모든 토픽을 기본으로 체크

**반환값**: None

**저장 형식**:
```python
self.bag_topics = {
    '/dss/sensor/imu': 'sensor_msgs/msg/Imu',
    '/dss/sensor/gps/fix': 'sensor_msgs/msg/NavSatFix',
    '/dss/sensor/camera/rgb': 'sensor_msgs/msg/Image',
}
```

---

#### `read_bag_metadata(self, file_path)`

**설명**: ROS2 백의 metadata.yaml 파일 읽기

**파라미터**:
- `file_path` (str): 백 파일 디렉토리 경로

**반환값**: 
- `dict`: 메타데이터 (또는 `{}` if 파일 없음)

**메타데이터 구조**:
```python
{
    'version': 5,
    'storage_identifier': 'sqlite3',
    'duration': {'nsec': 123456789, 'sec': 10},
    'message_count': 1234,
    'topics_with_data': [
        {
            'topic_metadata': {
                'name': '/dss/sensor/imu',
                'type': 'sensor_msgs/msg/Imu',
                'serialization_format': 'cdr',
                'message_count': 100
            }
        },
        ...
    ],
    ...
}
```

---

### 재생 제어 메서드

#### `on_play_clicked(self)`

**설명**: Play 버튼 클릭 시 호출

**동작**:
1. 백 파일 선택 확인
2. 토픽 선택 확인
3. `self.playback_thread` 생성 및 시작
4. 백그라운드에서 `playback_worker()` 실행
5. 재생 상태 업데이트

**반환값**: None

**예외 처리**:
```python
if self.current_bag_file is None:
    QMessageBox.warning(self, "Error", "Please select a bag file")
    return

selected_topics = [
    self.list_topics.item(i).text()
    for i in range(self.list_topics.count())
    if self.list_topics.item(i).checkState() == QtCore.Qt.Checked
]

if not selected_topics:
    QMessageBox.warning(self, "Error", "Please select at least one topic")
    return
```

---

#### `on_pause_clicked(self)`

**설명**: Pause 버튼 클릭 시 호출

**동작**:
1. `self.pause_playback_flag` 토글
2. `self.is_paused` 상태 업데이트
3. UI 버튼 상태 업데이트 (Play 버튼으로 변경)

**반환값**: None

---

#### `on_stop_clicked(self)`

**설명**: Stop 버튼 클릭 시 호출

**동작**:
1. `self.stop_playback_flag` 설정
2. `playback_thread` 종료 대기
3. 퍼블리셔 정리
4. UI 초기화
5. `self.is_paused = False` 설정

**반환값**: None

---

#### `playback_worker(self)`

**설명**: 백그라운드 재생 스레드에서 실행되는 메인 루프

**동작**:
1. 백 데이터베이스 열기
2. 선택된 토픽의 퍼블리셔 생성
3. 데이터베이스에서 메시지 읽기:
   - 각 메시지에 대해:
     - 역직렬화
     - 퍼블리시
     - 재생 속도 적용 (sleep)
     - 일시 중지 플래그 확인
4. 루프 옵션에 따라 반복 재생
5. 재생 종료 후 정리

**반환값**: None

**재생 속도 계산**:
```python
playback_rate = self.spinbox_rate.value()  # 1.0 = 정상 속도
sleep_time = message_interval / playback_rate
time.sleep(sleep_time)
```

---

### 토픽/메시지 처리 메서드

#### `create_publisher(self, topic_name, message_type)`

**설명**: 주어진 토픽에 대한 퍼블리셔 생성

**파라미터**:
- `topic_name` (str): ROS2 토픽명 (예: `/dss/sensor/imu`)
- `message_type` (str): 메시지 타입 (예: `sensor_msgs/msg/Imu`)

**반환값**:
- `rclpy.publisher.Publisher`: 생성된 퍼블리셔

**동작**:
1. 메시지 클래스 가져오기:
   ```python
   msg_class = get_message(message_type)
   ```
2. 퍼블리셔 생성:
   ```python
   pub = self.node.create_publisher(msg_class, topic_name, 10)
   ```
3. `self.publishers[topic_name] = pub` 저장

**예시**:
```python
pub = self.create_publisher(
    '/dss/sensor/imu',
    'sensor_msgs/msg/Imu'
)
# 이후 pub.publish(message_obj) 사용 가능
```

---

#### `publish_message(self, topic_name, message)`

**설명**: 메시지를 토픽에 발행

**파라미터**:
- `topic_name` (str): 발행할 토픽명
- `message` (object): 메시지 객체

**동작**:
1. `self.publishers[topic_name]` 확인
2. `publisher.publish(message)` 호출
3. 에러 처리

**반환값**: None

---

#### `deserialize_message(self, topic_type, data)`

**설명**: SQLite3 데이터베이스에서 읽은 바이너리 데이터를 ROS2 메시지로 역직렬화

**파라미터**:
- `topic_type` (str): 메시지 타입 (예: `sensor_msgs/msg/Imu`)
- `data` (bytes): 직렬화된 메시지 데이터

**반환값**:
- `object`: 역직렬화된 메시지 객체

**동작**:
1. 메시지 클래스 가져오기
2. `deserialize_message()` 사용하여 역직렬화
3. 메시지 객체 반환

**예시**:
```python
msg = self.deserialize_message(
    'sensor_msgs/msg/Imu',
    db_row['data']
)
# msg는 이제 Imu 객체로 사용 가능
```

---

## 속성

### 인스턴스 속성

| 속성 | 타입 | 설명 |
|------|------|------|
| `node` | `rclpy.node.Node` | ROS2 노드 객체 |
| `playback_thread` | `threading.Thread` | 백그라운드 재생 스레드 |
| `stop_playback_flag` | `threading.Event` | 재생 중지 플래그 |
| `pause_playback_flag` | `threading.Event` | 일시 중지 플래그 |
| `current_bag_file` | `str` | 현재 선택된 백 파일 경로 |
| `bag_topics` | `dict` | 토픽명 → 타입 맵핑 |
| `publishers` | `dict` | 토픽명 → 퍼블리셔 맵핑 |
| `is_paused` | `bool` | 일시 중지 상태 |
| `max_recent_files` | `int` | 최근 파일 최대 개수 (10) |
| `recent_files` | `list` | 최근 파일 경로 목록 |
| `recent_files_config_path` | `str` | 최근 파일 설정 파일 경로 |

---

## 신호 및 슬롯

### PyQt5 신호-슬롯 연결

```python
# 파일 버튼
self.btn_browse.clicked.connect(self.on_browse_clicked)

# 재생 버튼
self.btn_play.clicked.connect(self.on_play_clicked)
self.btn_pause.clicked.connect(self.on_pause_clicked)
self.btn_stop.clicked.connect(self.on_stop_clicked)

# 메뉴 액션
self.action_open.triggered.connect(self.on_browse_clicked)
self.action_clear_recent.triggered.connect(self.clear_recent_files)
```

### 스레딩 플래그

```python
# 일시 중지 플래그
self.pause_playback_flag = threading.Event()

# 중지 플래그
self.stop_playback_flag = threading.Event()

# 사용 예시
if self.stop_playback_flag.is_set():
    break  # 재생 루프 종료

while self.pause_playback_flag.is_set():
    time.sleep(0.1)  # 일시 중지 중
```

---

## 데이터 형식

### metadata.yaml 파일 예시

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
  - topic_metadata:
      name: /dss/sensor/gps/fix
      type: sensor_msgs/msg/NavSatFix
      serialization_format: cdr
      message_count: 100
  compression_format: ''
  compression_mode: ''
  relative_file_paths:
  - bag_2024_01_28_0.db3
  files:
  - path: bag_2024_01_28_0.db3
    message_count: 200
    creation_time: 2024-01-28T10:30:00
```

### 최근 파일 설정 형식

```json
[
  "/home/user/bags/bag_2024_01_28",
  "/home/user/bags/bag_2024_01_27",
  "/home/user/bags/bag_2024_01_26"
]
```

---

## 예외 처리

### 주요 예외 상황

```python
# UI 파일 로드 실패
if not os.path.exists(ui_file_path):
    self.node.get_logger().error(f"❌ UI file not found: {ui_file_path}")
    sys.exit(1)

# 최근 파일 로드 실패
try:
    self.recent_files = json.load(f)
except Exception as e:
    self.node.get_logger().error(f"❌ Error loading recent files: {e}")
    self.recent_files = []

# 파일이 없을 때
if not os.path.exists(file_path):
    QMessageBox.warning(self, "File Not Found",
                      f"The file no longer exists:\n{file_path}")
    return

# 유효하지 않은 백 파일
if not os.path.exists(metadata_path):
    QMessageBox.warning(self, "Invalid Bag",
                      "Selected directory is not a valid ROS2 bag.\nMissing metadata.yaml")
    return
```

---

## 성능 고려사항

### 메모리 사용
- 토픽 목록: O(n), n = 토픽 수
- 최근 파일: O(1), 최대 10개 파일
- 활성 퍼블리셔: O(m), m = 선택된 토픽 수

### 처리 시간
- 백 파일 로드: O(n), n = 메타데이터 크기
- 메시지 역직렬화: O(1) per message
- 재생 속도: 제어 가능 (0.1x ~ 10x)

### 스레드 관리
- 메인 스레드: PyQt5 GUI 이벤트 루프
- 재생 스레드: 백그라운드 메시지 재생
- 동기화: `threading.Event` 사용

---

## 참고 자료

- [ROS2 Bag Documentation](https://github.com/ros2/rosbag2)
- [ROS2 Python Client Library](https://docs.ros.org/en/humble/p/rclpy/)
- [PyQt5 Documentation](https://www.riverbankcomputing.com/static/Docs/PyQt5/)
