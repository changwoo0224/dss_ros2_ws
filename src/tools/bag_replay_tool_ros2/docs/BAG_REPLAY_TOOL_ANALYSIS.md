# Bag Replay Tool ROS2 - 상세 분석 문서

**작성일**: 2026-01-28  
**버전**: 2.0.0 (ROS1 → ROS2 변환)  
**유지보수자**: amap

---

## 📋 프로젝트 개요

`bag_replay_tool_ros2`는 ROS2 백(bag) 파일을 재생하기 위한 **GUI 기반의 사용자 친화적 도구**입니다. ROS1 버전에서 마이그레이션되었으며, ROS2의 백 파일 형식(SQLite 기반)과 API를 완벽히 지원합니다.

### 주요 특징
- ✅ **직관적 UI**: PyQt5 기반의 그래픽 사용자 인터페이스
- ✅ **토픽 선택**: 백 파일의 모든 토픽을 확인하고 선택적으로 발행 가능
- ✅ **재생 제어**: 재생, 일시정지, 중지 기능
- ✅ **고급 옵션**: 재생 속도 조절(0.1x ~ 10x), 반복 재생, 클록 발행 옵션
- ✅ **최근 파일 관리**: 자주 사용하는 백 파일에 빠르게 접근
- ✅ **백 정보 표시**: 선택된 백 파일의 상세 정보 시각화

---

## 📁 프로젝트 구조

```
bag_replay_tool_ros2/
├── bag_replay_tool_ros2/                    # Python 패키지
│   ├── __init__.py
│   └── bag_replay_tool_node.py              # 메인 애플리케이션 로직 (655줄)
├── ui/
│   └── bag_replay_tool.ui                   # Qt Designer UI 파일
├── launch/
│   └── bag_replay_tool.launch.py            # ROS2 런치 파일
├── docs/
│   └── (추가 문서)
├── test/
│   └── (테스트 코드)
├── resource/
│   └── bag_replay_tool_ros2                 # 패키지 마커
├── package.xml                              # ROS2 패키지 메타데이터
├── setup.py                                 # Python 설치 스크립트
├── setup.cfg                                # 설치 설정
└── README.md                                # 사용자 가이드
```

---

## 🔧 기술 스택

### 의존성
| 라이브러리 | 용도 | 버전 |
|-----------|------|------|
| **rclpy** | ROS2 Python 클라이언트 | - |
| **rosbag2_py** | 백 파일 읽기 및 메타데이터 조회 | - |
| **PyQt5** | GUI 프레임워크 | - |
| **sensor_msgs** | 센서 메시지 타입 | - |
| **std_msgs** | 기본 메시지 타입 | - |
| **python-yaml** | YAML 파일 파싱 (메타데이터) | - |

### 빌드 시스템
- **빌드 타입**: ament_python (ROS2 표준)
- **Python 버전**: Python 3.x
- **라이선스**: MIT

---

## 🏗️ 핵심 컴포넌트

### 1. **메인 노드: BagReplayTool 클래스**
📄 [`bag_replay_tool_node.py`](src/tools/bag_replay_tool_ros2/bag_replay_tool_ros2/bag_replay_tool_node.py)

#### 주요 기능
```python
class BagReplayTool(QtWidgets.QMainWindow):
    - __init__(node)                 # GUI 초기화
    - connect_signals()              # 신호 연결
    - on_browse_clicked()            # 백 파일 선택
    - load_bag_file(bag_path)        # 백 파일 로드 및 토픽 추출
    - play_bag()                     # 재생 시작
    - pause_playback()               # 일시정지
    - stop_playback()                # 중지
    - handle_slider_change()         # 시간 슬라이더
```

#### 작동 흐름
1. **UI 로드**: `bag_replay_tool.ui` 파일을 PyQt5로 로드
2. **백 파일 선택**: 사용자가 ROS2 백 디렉토리 선택 (메타데이터 + .db3 파일)
3. **메타데이터 추출**: `metadata.yaml` 및 SQLite 데이터베이스에서 토픽 정보 조회
4. **토픽 표시**: UI의 체크박스로 모든 토픽을 나열
5. **옵션 설정**: 재생 속도, 반복 여부, 클록 발행 선택
6. **재생 실행**: `ros2 bag play` 서브프로세스 명령 실행
7. **제어**: 일시정지(SIGSTOP) / 재개(SIGCONT) / 중지(SIGTERM)

---

### 2. **백 파일 재생 메커니즘**

#### ROS2 Bag Play 서브프로세스
```python
# 기본 명령 구조
ros2 bag play <bag_path> \
    --topics /topic1 /topic2 ... \
    --rate <playback_rate> \
    --loop \
    --clock
```

#### 프로세스 제어
| 작업 | 신호 | 설명 |
|------|------|------|
| 일시정지 | SIGSTOP | 프로세스 일시정지 |
| 재개 | SIGCONT | 일시정지된 프로세스 재개 |
| 중지 | SIGTERM | 프로세스 종료 |

---

### 3. **최근 파일 관리**

#### 저장 위치
- **경로**: `~/.ros2/bag_replay_tool_recent.json`
- **형식**: JSON 배열
- **크기**: 최대 10개 파일

#### 관리 메서드
```python
load_recent_files()              # 시작 시 로드
add_recent_file(file_path)       # 새 파일 추가 (중복 제거, 상위 10개 유지)
save_recent_files()              # 디스크에 저장
clear_recent_files()             # 목록 초기화
update_recent_files_menu()       # UI 메뉴 갱신
```

#### 동작 원리
1. 사용자가 백 파일을 선택하면 목록에 추가
2. 같은 파일을 다시 선택하면 상위로 이동 (중복 제거)
3. 최대 10개 유지, 초과분은 자동 제거
4. 파일 존재 여부 자동 검증 (없는 파일은 제거)

---

### 4. **UI 파일 구조**
📄 [`bag_replay_tool.ui`](src/tools/bag_replay_tool_ros2/ui/bag_replay_tool.ui)

#### 주요 UI 요소
| 요소 | 타입 | 기능 |
|------|------|------|
| `button_browse` | QPushButton | 백 파일 선택 |
| `list_topics` | QListWidget | 토픽 목록 (체크박스) |
| `label_bag_info` | QLabel | 백 파일 정보 표시 |
| `checkbox_loop` | QCheckBox | 반복 재생 (기본값: 체크) |
| `spinbox_rate` | QDoubleSpinBox | 재생 속도 0.1 ~ 10.0 (기본값: 1.0) |
| `checkbox_clock` | QCheckBox | /clock 토픽 발행 (기본값: 미체크) |
| `button_play` | QPushButton | 재생 시작 |
| `button_pause` | QPushButton | 일시정지 |
| `button_stop` | QPushButton | 재생 중지 |
| `slider_time` | QSlider | 재생 시간 이동 |
| `menu_file` | QMenu | File 메뉴 (Open, Recent Files, Clear Recent, Exit) |

---

## 🚀 사용 방법

### 설치
```bash
# 1. 패키지 빌드
cd ~/ros2_ws
colcon build --packages-select bag_replay_tool_ros2

# 2. 환경 설정
source install/setup.bash

# 3. PyQt5 설치 (필요시)
pip3 install PyQt5
```

### 실행
```bash
# 방법 1: 런치 파일 사용 (권장)
ros2 launch bag_replay_tool_ros2 bag_replay_tool.launch.py

# 방법 2: 직접 실행
ros2 run bag_replay_tool_ros2 bag_replay_tool_node
```

### 사용 절차
1. **백 파일 선택**
   - "Browse..." 버튼 클릭 → ROS2 백 디렉토리 선택
   - 또는 File 메뉴 → Open Bag File (Ctrl+O)
   - 또는 File → Recent Files에서 최근 파일 선택

2. **토픽 확인 및 선택**
   - 왼쪽 패널에 모든 토픽 표시
   - 체크박스로 필요한 토픽만 선택 (기본: 모두 선택)

3. **옵션 설정**
   - **Loop Playback**: 계속 반복 재생 (기본: ✓)
   - **Playback Rate**: 속도 조절 (기본: 1.0x)
   - **Publish Clock Time**: /clock 토픽 발행 (기본: ✗)

4. **재생 제어**
   - **Play**: 선택된 토픽으로 재생 시작
   - **Pause**: 일시정지 (재개 가능)
   - **Stop**: 완전 정지

---

## 🔄 ROS1 → ROS2 마이그레이션 주요 변경사항

### 1. **백 파일 형식**
| 항목 | ROS1 | ROS2 |
|------|------|------|
| 형식 | 단일 `.bag` 파일 | 디렉토리 (메타데이터 + .db3) |
| 메타데이터 | 별도 정보 | `metadata.yaml` |
| 데이터베이스 | N/A | `*.db3` (SQLite) |

### 2. **Python API**
| 기능 | ROS1 | ROS2 |
|------|------|------|
| 클라이언트 | `rospy` | `rclpy` |
| 백 처리 | `rosbag` | `rosbag2_py` |
| 노드 생성 | `rospy.init_node()` | `rclpy.create_node()` |

### 3. **재생 방식**
| 방식 | ROS1 | ROS2 |
|------|------|------|
| 메서드 | Python rosbag API | `ros2 bag play` 서브프로세스 |
| 일시정지 | API 직접 제어 | SIGSTOP/SIGCONT |
| 토픽 필터링 | Python 코드 | `--topics` 플래그 |

### 4. **빌드 시스템**
| 항목 | ROS1 | ROS2 |
|------|------|------|
| 빌드 도구 | catkin + CMakeLists.txt | ament_python + setup.py |
| 패키지 타입 | ament_cmake | ament_python |

### 5. **파일 선택**
| 항목 | ROS1 | ROS2 |
|------|------|------|
| 선택 대상 | `.bag` 파일 | 백 디렉토리 |
| 검증 방법 | 파일 확장자 | `metadata.yaml` 존재 여부 |

---

## ⚙️ 런치 파일 분석

📄 [`launch/bag_replay_tool.launch.py`](src/tools/bag_replay_tool_ros2/launch/bag_replay_tool.launch.py)

```python
def generate_launch_description():
    """백 재생 도구 런치 생성"""
    return LaunchDescription([
        Node(
            package='bag_replay_tool_ros2',
            executable='bag_replay_tool_node',  # main() 함수 실행
            name='bag_replay_tool',
            output='screen',                    # 터미널에 로그 출력
            parameters=[],                      # 추가 파라미터 없음
        ),
    ])
```

### 노드 정보
- **패키지**: bag_replay_tool_ros2
- **실행 파일**: bag_replay_tool_node (setup.py의 entry_points에 정의)
- **노드 이름**: bag_replay_tool
- **로그 출력**: 터미널 화면

---

## 🔌 설정 및 엔트리 포인트

### `setup.py` - 설치 및 실행 정의

```python
entry_points={
    'console_scripts': [
        'bag_replay_tool_node = bag_replay_tool_ros2.bag_replay_tool_node:main',
    ],
}
```

**의미**: 
- `ros2 run bag_replay_tool_ros2 bag_replay_tool_node` 실행 시
- `bag_replay_tool_ros2/bag_replay_tool_node.py`의 `main()` 함수 호출

### `package.xml` - 메타데이터

```xml
<depend>rclpy</depend>                    <!-- ROS2 Python 바인딩 -->
<depend>rosbag2_py</depend>              <!-- 백 파일 접근 -->
<depend>sensor_msgs, std_msgs</depend>   <!-- 메시지 타입 -->

<test_depend>ament_copyright</test_depend>      <!-- 코드 검사 -->
<test_depend>ament_flake8</test_depend>         <!-- 스타일 검사 -->
<test_depend>ament_pep257</test_depend>         <!-- 문서 검사 -->
```

---

## 🐛 트러블슈팅

### 1. **UI 파일을 찾을 수 없습니다 (`❌ UI file not found`)**
**원인**: 패키지가 제대로 빌드/설치되지 않음  
**해결**:
```bash
colcon build --packages-select bag_replay_tool_ros2 --symlink-install
source install/setup.bash
```

### 2. **PyQt5 모듈을 찾을 수 없습니다 (`ModuleNotFoundError: No module named 'PyQt5'`)**
**원인**: PyQt5 미설치  
**해결**:
```bash
pip3 install PyQt5
```

### 3. **유효하지 않은 백 디렉토리 (`Invalid bag directory`)**
**원인**: 일반 폴더를 선택했거나 ROS2 백이 아님  
**해결**:
- ROS2 백은 다음을 포함해야 함:
  - `metadata.yaml`: 백 메타데이터
  - `*.db3`: SQLite 데이터베이스 파일

### 4. **재생이 시작되지 않습니다**
**원인**: ROS2 환경 설정 누락  
**해결**:
```bash
source /opt/ros/<distro>/setup.bash
source ~/ros2_ws/install/setup.bash
```

### 5. **최근 파일 메뉴가 없습니다**
**원인**: `~/.ros2` 디렉토리 권한 문제  
**해결**:
```bash
mkdir -p ~/.ros2
chmod 755 ~/.ros2
```

---

## 📊 데이터 흐름

```
┌─────────────────────┐
│   사용자 인터페이스  │  (PyQt5 GUI)
├─────────────────────┤
│  1. 백 파일 선택    │
│  2. 토픽 선택       │
│  3. 재생 옵션 설정  │
│  4. 재생/일시정지   │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  BagReplayTool 로직 │  (bag_replay_tool_node.py)
├─────────────────────┤
│  메타데이터 추출    │  (metadata.yaml)
│  토픽 정보 추출     │  (SQLite .db3)
│  명령 생성          │  (ros2 bag play ...)
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  ros2 bag play      │  (서브프로세스)
├─────────────────────┤
│  백 파일 읽기       │
│  메시지 디시리얼화 │
│  토픽 발행          │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   ROS2 토픽 발행    │  (/dss/sensor/*, /clock 등)
└─────────────────────┘
```

---

## 💾 최근 파일 저장소

### 위치
```
~/.ros2/bag_replay_tool_recent.json
```

### 형식
```json
[
  "/home/user/ros2_bags/bag_20260128_150000",
  "/home/user/ros2_bags/bag_20260128_140000",
  "/home/user/ros2_bags/bag_20260128_130000"
]
```

### 관리 규칙
- **최대 10개 파일** 유지
- **중복 자동 제거** (같은 파일 선택 시 상위로 이동)
- **존재 여부 검증** (없는 파일은 자동 제거)
- **메뉴에 파일명만 표시**, 툴팁에 전체 경로 표시

---

## 🔍 핵심 메서드 요약

| 메서드 | 역할 | 호출 시점 |
|--------|------|----------|
| `__init__` | GUI 초기화, 신호 연결 | 애플리케이션 시작 |
| `load_bag_file` | 메타데이터 추출, 토픽 로드 | 백 파일 선택 후 |
| `connect_signals` | PyQt5 신호-슬롯 연결 | 초기화 중 |
| `on_browse_clicked` | 파일 선택 대화 열기 | Browse 버튼 클릭 |
| `play_bag` | ros2 bag play 서브프로세스 시작 | Play 버튼 클릭 |
| `pause_playback` | SIGSTOP 신호 전송 | Pause 버튼 클릭 |
| `stop_playback` | 프로세스 종료 | Stop 버튼 클릭 |
| `add_recent_file` | 최근 파일 목록 업데이트 | 백 파일 로드 후 |

---

## 📝 라이선스

**MIT License**

---

## 🎯 개선 제안 (향후)

1. **재생 진행도 표시** (현재 시간 / 전체 시간)
2. **토픽별 메시지 통계** (메시지 수, 빈도)
3. **토픽 메시지 미리보기** (첫 번째 메시지 샘플)
4. **재생 속도 실시간 조정** (슬라이더)
5. **다중 백 파일 순차 재생**
6. **백 파일 병합 기능**
7. **저장 및 재생 설정 프로필** 저장
8. **ROS1 백 자동 변환** 기능

---

**문서 버전**: 1.0  
**마지막 업데이트**: 2026-01-28
