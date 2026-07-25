# 팜가드봇 포트폴리오 컨텍스트

이 문서는 현재 저장소의 코드, 실행 설정, 문서, 발표자료, 이미지 자료를 기준으로 작성했다.  
사용자가 확인한 프로젝트 기간, 팀 구성, 개인 담당 역할, 실제 장비 검증 범위는 확정 정보로 반영했다.  
최종 시연 영상 구간, 팀 공동 500회 시뮬레이션 검증, 중간 로그 영상의 실제 통합 이슈 분석까지 반영했다.

## 1. 프로젝트 기본 정보

* 프로젝트명: 팜가드봇(FarmGuard Bot) / 유해 조수 퇴치 로봇
* 한 줄 소개: 고정 웹캠, AMR 인식, ROS2 제어, 웹 관제 UI를 연결해 유해동물 감지부터 출동, 추적, 복귀, 보고서 저장까지 구성한 로봇 시스템 통합 프로젝트
* 프로젝트 기간: 2026.07.06 ~ 2026.07.13
  * 기획 및 환경 구축: 2026.07.06 ~ 2026.07.07
  * 기능 개발: 2026.07.07 ~ 2026.07.11
  * 시스템 통합 및 실기기 검증: 2026.07.11 ~ 2026.07.13
* 팀명: FarmGuardBot
* 참여 인원: 8명
  * `docs/portfolio/source/프로젝트제안서.docx` 기준 팀원: 박진우, 전현준, 김윤식, 유동우, 김승주, 임동욱, 배철규, 이재권
  * 역할 분배: 웹 UI 1명, 고정형 카메라 인식 2명, ROS2 AMR 제어 3명, 시뮬레이션 및 시스템 통합 1명, 문서 작업 1명
* 프로젝트 유형: ROS2 기반 AMR 시스템 통합, 웹 관제 시스템, 객체 인식, 시뮬레이션 검증
* GitHub: `https://github.com/CGBae/ROKEY-Project-F3-4-2.git`
* 담당 역할: 배철규 / 시뮬레이션 및 시스템 통합
  * 시스템 구조 설계
  * 객체 인식 결과를 로봇 제어 입력으로 연결하는 데이터 통신 흐름 구현
  * 학습된 YOLO 모델의 추론 코드를 ROS2 환경에 적용
  * 탐지 결과를 Depth, TF 처리와 연결해 Nav2 목표점으로 변환
  * ROS2 AMR 제어의 유해동물 몰이 로직 구현 지원
  * 결과 상태를 웹 UI의 `/status_event` 흐름으로 전달
  * PPT 등 문서 작업 지원
* 주요 기술
  * ROS2 `rclpy`, 토픽, QoS, Nav2, TurtleBot4Navigator
  * `std_msgs`, `geometry_msgs`, `sensor_msgs`, `nav_msgs`
  * YOLO, ByteTrack, OpenCV, OAK-D RGB/Depth, homography
  * FastAPI, React, Vite, SQLite, MJPEG 스트리밍
  * PGM map, A* path planning, Gymnasium 기반 시뮬레이션 구조

## 2. 프로젝트 배경과 목표

농작물 피해를 유발하는 유해 조수를 사람이 지속적으로 감시하고 대응하는 방식은 부담이 크다.  
프로젝트 제안서에서는 농지 감시, 유해동물 감지, AMR 출동, 비살상 퇴치, 관제 기록을 하나의 자동화 시나리오로 구성하는 것을 목표로 제시한다.

저장소에서 확인되는 최종 구현 방향은 다음과 같다.

* 고정 웹캠 또는 OAK-D 카메라로 동물을 감지한다.
* 감지 결과를 ROS2 토픽으로 전달한다.
* AMR은 출동, 순찰, 추적, 복귀 흐름을 상태 기반으로 수행한다.
* 웹 UI는 이벤트 상태, 카메라 화면, 보고서, 녹화 파일을 관제한다.
* 시뮬레이션 모듈은 지도 기반 유도 경로와 제어 정책을 검증한다.

기존 방식의 한계는 단일 기능 구현만으로는 최종 로봇 동작이 완성되지 않는다는 점이다.  
이 프로젝트의 핵심은 인식, 좌표 변환, ROS2 인터페이스, Nav2 제어, 웹 보고서 저장을 연결해 하나의 동작 흐름으로 만드는 데 있다.

## 3. 전체 시스템 구성

### 하드웨어와 센서

* 고정 웹캠
  * `farmguard_bot/src/webcam/webcam/tower_world_detector.py`
  * YOLO 검출 결과를 지면 homography로 변환해 `map` 좌표계의 동물 위치로 발행한다.
* TurtleBot4 계열 AMR
  * `farmguard_bot/amr/amr/patrol_waypoints_config.py`에서 기본 네임스페이스는 `/robot11`로 설정되어 있다.
  * Nav2 waypoint 순찰, dock/undock, `cmd_vel` 기반 추적 제어가 사용된다.
* OAK-D RGB/Depth 카메라
  * `farmguard_bot/amr/amr/animal_depth_detector_bytetrack.py`
  * RGB와 Depth 이미지를 동기화해 동물 중심 오차, 신뢰도, 보정 depth를 발행한다.

### ROS2 노드와 인터페이스

* 고정 카메라 인식 노드
  * 노드: `tower_world_detector`
  * 발행:
    * `/world/animal_pose`: `geometry_msgs/PoseStamped`
    * `/undock_signal`: `std_msgs/Bool`
    * `/status_event`: `std_msgs/String` JSON
* AMR 출동 노드
  * 노드: `amr_undock`
  * 구독: `/undock_signal`
  * 발행: `/patrol_start`
* AMR 순찰 노드
  * 노드: `patrol_node`
  * 구독: `/patrol_start`, `/robot11/animal_detected`, `/robot11/yolo/animal_target`, `/tracking_done`, `/tracking_failed`, `/dock_done`
  * 발행: `/tracking_start`, `/dock_start`
  * 제어: Nav2 `followWaypoints`, `cancelTask`
* AMR 추적 노드
  * 노드: `patrol_tracking`
  * 구독: `/tracking_start`, `/robot11/yolo/animal_target`, `/robot11/animal_detected`, `/robot11/odom`
  * 발행: `/robot11/cmd_vel`, `/tracking_done`, `/tracking_failed`
* AMR 도킹 노드
  * 노드: `amr_dock`
  * 구독: `/dock_start`
  * 발행: `/dock_done`
* 웹 서버 ROS bridge
  * `farmguard_bot/src/ui/backend/main.py`
  * `/status_event`와 AMR 카메라 압축 이미지 토픽을 FastAPI 프로세스 내부의 `rclpy` bridge에서 구독한다.

### 웹과 서버

* React/Vite 프론트엔드
  * `farmguard_bot/src/ui/frontend/src/App.jsx`
  * 대시보드, 실시간 카메라, 통합 보고서, 저장된 보고서, 분석 화면을 제공한다.
* FastAPI 백엔드
  * `farmguard_bot/src/ui/backend/main.py`
  * 상태 API, 보고서 API, 카메라 스트리밍, 시뮬레이션 이벤트 API, SQLite 저장을 담당한다.
* SQLite 저장
  * `farmguard_bot/src/ui/docs/database-erd.md`
  * `saved_reports` 테이블에 5단계 이벤트 시각, 보고서 JSON, 녹화 파일 경로를 저장한다.

### 시뮬레이션과 경로 계획

* `farmguard_bot/src/map_simul`
* PGM 지도, A* 경로 계획, 두 로봇 유도 대형, 강화학습/행동복제 실험 구조가 포함되어 있다.
* `farmguard_bot/src/map_simul/REPORT.md`에는 500회 시뮬레이션 결과가 정리되어 있다.

## 4. 전체 동작 흐름

1. 고정 웹캠 또는 외부 시스템에서 동물 감지가 발생한다.
2. `tower_world_detector`가 YOLO 검출 bbox의 하단 중심점을 지면 접점으로 사용한다.
3. `ground_homography.npy`를 적용해 픽셀 좌표를 `map` 좌표로 변환한다.
4. 변환된 위치를 `/world/animal_pose`로 발행하고, 감지 이벤트를 `/status_event`로 발행한다.
5. 같은 노드가 `/undock_signal`을 발행해 AMR 출동 흐름을 시작한다.
6. `amr_undock`가 신호를 수신하고 TurtleBot4Navigator로 undock을 수행한 뒤 `/patrol_start`를 발행한다.
7. `patrol_node`가 waypoint 순찰을 시작한다.
8. AMR의 OAK-D 인식 노드가 RGB·Depth 프레임을 수신하고 YOLO 탐지를 수행한다.
9. 탐지 결과와 Depth를 이용해 객체의 3차원 위치를 계산한다.
10. TF를 이용해 객체 위치를 `map` 좌표로 변환한다.
11. 객체 앞 안전거리 목표점을 생성한다.
12. Nav2 목표점으로 접근 동작을 수행한다.
13. 복귀 명령을 수신하면 초기 위치로 복귀한다.
14. AMR이 docking을 수행한다.
15. 언도킹, 탐색, 객체 접근, 복귀, 도킹 상태가 변경될 때 `/status_event`를 발행한다.
16. FastAPI/React UI는 `/status_event` 기반 5단계 상태를 보고서와 녹화 파일로 저장한다.

실제 TurtleBot4와 OAK-D 환경에서는 웹 카메라 시작 명령, TurtleBot4 언도킹, OAK-D RGB·Depth 프레임 수신, YOLO 객체 탐지, Depth 기반 3차원 위치 계산, TF 기반 `map` 좌표 변환, 안전거리 목표점 생성, Nav2 접근, 복귀 명령, 초기 위치 복귀와 도킹까지 검증했다.

## 5. 담당 역할

배철규의 주 역할은 시스템 통합이다.  
단일 기능 구현보다, 객체 인식 결과가 로봇 제어와 웹 보고서까지 이어지도록 데이터 흐름과 상태 전환을 연결한 경험을 중심으로 정리한다.

* 시스템 구조 설계와 ROS2 데이터 흐름 통합
  * 근거: `farmguard_bot/src/webcam/webcam/tower_world_detector.py`, `farmguard_bot/amr/amr/patrol_waypoints_config.py`
  * 연결 내용: `/undock_signal`, `/world/animal_pose`, `/robot11/animal_detected`, `/robot11/yolo/animal_target`
* 학습된 YOLO 모델의 ROS2 추론 적용과 제어 입력 변환
  * 근거: `farmguard_bot/amr/amr/animal_depth_detector_bytetrack.py`, `farmguard_bot/src/webcam/webcam/tower_world_detector.py`
  * 연결 내용: YOLO 탐지 결과 → Depth/TF 처리 → Nav2 안전거리 목표점
* 복수 ROS2 노드의 실행 순서와 상태 전환 로직 통합
  * 근거: `farmguard_bot/amr/amr/farmguard_patrol_system.py`, `farmguard_bot/amr/amr/patrol_node.py`, `farmguard_bot/amr/amr/patrol_tracking.py`, `farmguard_bot/amr/amr/amr_dock.py`
  * 연결 내용: undock → patrol → tracking → dock
* 웹 입력과 ROS2 상태 이벤트를 관제 UI로 연결
  * 근거: `farmguard_bot/src/ui/backend/main.py`, `farmguard_bot/src/ui/frontend/src/api/statusApi.js`, `farmguard_bot/src/ui/frontend/src/App.jsx`
  * 연결 내용: AMR 상태 전환 → `/status_event` → FastAPI ROS bridge → React UI → SQLite 보고서
* 시뮬레이션과 실기기 통합 검증
  * 근거: `farmguard_bot/src/map_simul/REPORT.md`, `farmguard_bot/src/map_simul/test_control_function.py`
  * 연결 내용: 지도 기반 유해동물 몰이 로직 검토, TurtleBot4/OAK-D 환경의 통합 흐름 검증
* ROS2 AMR 제어의 유해동물 몰이 모듈 구현 지원
  * 근거: `farmguard_bot/src/map_simul/herding_control/controller.py`, `farmguard_bot/src/map_simul/planner.py`, `farmguard_bot/src/map_simul/simulation.py`
  * 연결 내용: 유도 대형, 목표점 생성, 경로 계획, 실제 AMR 제어 흐름과의 연결 검토
* 프로젝트 문서와 발표자료 작성 지원
  * 근거: `docs/portfolio/source/최종.pptx`, `docs/portfolio/source/프로젝트제안서.docx`
  * 연결 내용: 시스템 구조, 구현 흐름, 결과 정리

## 6. 핵심 구현

### 6.1 고정 웹캠 감지와 map 좌표 변환

* 구현 목적: 고정 카메라에서 감지한 동물 위치를 로봇이 이해할 수 있는 `map` 좌표의 이벤트로 변환한다.
* 입력: 웹캠 프레임, YOLO 검출 bbox, `ground_homography.npy`
* 처리 과정:
  * YOLO+ByteTrack으로 객체를 추적한다.
  * bbox 중심이 아니라 하단 중심점을 지면 접점으로 사용한다.
  * homography 행렬로 픽셀 좌표를 world/map 좌표로 변환한다.
  * 연속 감지 프레임 수가 기준을 넘으면 출동 신호를 발행한다.
* 출력:
  * `/world/animal_pose`: `PoseStamped`, `frame_id='map'`
  * `/undock_signal`: `Bool`
  * `/status_event`: JSON 문자열
* 다른 모듈과 연결되는 지점: AMR 출동 노드와 UI 상태 이벤트가 같은 감지 결과를 시작점으로 사용한다.
* 관련 코드: `farmguard_bot/src/webcam/webcam/tower_world_detector.py`
* 기술적으로 중요한 판단:
  * 지면 위 목표를 다루기 위해 bbox 하단 중심점을 사용했다.
  * one-shot 출동 신호가 늦게 시작한 노드에서 누락되지 않도록 transient local QoS와 반복 발행 구조를 사용했다.

### 6.2 AMR 출동, 순찰, 추적, 복귀 상태 흐름

* 구현 목적: 단일 노드가 모든 동작을 직접 처리하지 않고, 출동·순찰·추적·복귀를 기능별 노드로 나눈다.
* 입력:
  * `/undock_signal`
  * `/robot11/animal_detected`
  * `/robot11/yolo/animal_target`
  * `/robot11/odom`
* 처리 과정:
  * `amr_undock`가 undock 후 `/patrol_start`를 발행한다.
  * `patrol_node`가 Nav2 waypoint 순찰을 수행한다.
  * 감지와 target 데이터가 유효하면 waypoint를 취소하고 `/tracking_start`를 발행한다.
  * `patrol_tracking`이 정렬, depth lock, odom 기반 접근, target clear 확인을 수행한다.
  * 실기기 통합에서는 탐지 객체의 3차원 위치를 TF로 `map` 좌표에 맞추고, 객체 앞 안전거리 목표점을 Nav2 goal로 생성하는 흐름을 검증했다.
  * 순찰 완료 또는 추적 종료 후 dock 흐름으로 전환한다.
* 출력:
  * `/tracking_start`, `/tracking_done`, `/tracking_failed`, `/dock_start`, `/dock_done`
  * `/robot11/cmd_vel`
  * Nav2 접근 목표점
  * `/status_event`
* 다른 모듈과 연결되는 지점: 인식 노드의 target 데이터가 Nav2 순찰 취소와 직접 연결된다.
* 관련 코드:
  * `farmguard_bot/amr/amr/amr_undock.py`
  * `farmguard_bot/amr/amr/patrol_node.py`
  * `farmguard_bot/amr/amr/patrol_tracking.py`
  * `farmguard_bot/amr/amr/amr_dock.py`
  * `farmguard_bot/amr/patrol_architecture.md`
* 기술적으로 중요한 판단:
  * Nav2 waypoint 이동과 근거리 추적 제어를 분리했다.
  * 오래된 target 데이터로 순찰을 취소하지 않도록 freshness 조건을 두었다.
  * 추적 실패와 완료를 별도 토픽으로 나눠 복귀 흐름을 판단할 수 있게 했다.

### 6.3 AMR OAK-D RGB/Depth 기반 위치 계산과 Nav2 목표점 연결

* 구현 목적: AMR 전방 카메라의 RGB/Depth 데이터를 이용해 추적 제어와 Nav2 접근에 필요한 target 정보를 만든다.
* 입력:
  * `/robot11/oakd/rgb/preview/image_raw`
  * `/robot11/oakd/stereo/image_raw`
* 처리 과정:
  * `message_filters.ApproximateTimeSynchronizer`로 RGB와 Depth를 근사 동기화한다.
  * YOLO+ByteTrack으로 동물을 검출한다.
  * bbox 주변 depth patch를 사용해 보정 depth를 계산한다.
  * 화면 중심 대비 x 오차, confidence, depth를 `PointStamped`로 발행한다.
  * 실기기 통합에서는 학습된 YOLO 모델의 추론 결과를 Depth 및 TF 처리와 연결했다.
  * 객체의 `map` 좌표를 기준으로 안전거리 목표점을 만들고 Nav2 접근 goal로 사용했다.
* 출력:
  * `/robot11/animal_detected`: `Bool`
  * `/robot11/yolo/animal_target`: `PointStamped`
  * Nav2 접근 목표점
* 다른 모듈과 연결되는 지점: `patrol_node`와 `patrol_tracking`이 이 target을 이용해 waypoint 취소, 객체 접근, 복귀 상태 전환을 수행한다.
* 관련 코드: `farmguard_bot/amr/amr/animal_depth_detector_bytetrack.py`
* 기술적으로 중요한 판단:
  * RGB와 Depth timestamp 차이를 줄이기 위해 ApproximateTimeSynchronizer를 사용했다.
  * YOLO 학습 자체는 팀원이 담당했고, 배철규는 학습된 모델의 추론 결과를 ROS2 제어 입력으로 연결하는 통합을 담당했다.
  * 추적 제어에 필요한 값만 간단한 메시지로 전달해 제어 노드와 인식 노드의 결합도를 낮췄다.

### 6.4 웹 관제, 보고서, 녹화 저장 통합

* 구현 목적: 로봇 이벤트와 카메라 화면을 비개발자도 확인할 수 있는 관제 화면과 보고서로 연결한다.
* 입력:
  * `/status_event` JSON
  * AMR 카메라 `sensor_msgs/CompressedImage`
  * USB 웹캠 또는 공유 프레임 파일
  * 프론트엔드 API 요청
* 처리 과정:
  * FastAPI 내부에서 ROS2 bridge를 실행한다.
  * 이벤트를 5단계 타임라인으로 정규화한다.
  * `TOWER_DETECTED` 시점부터 녹화를 시작하고, `DOCK_COMPLETE` 시점에 보고서를 저장한다.
  * React UI가 상태, 카메라, 보고서, 저장 목록, 분석 화면을 제공한다.
* 출력:
  * `/api/status`, `/api/report`, `/api/reports`
  * SQLite `saved_reports`
  * MP4 녹화 파일
* 다른 모듈과 연결되는 지점: ROS2 이벤트가 웹 상태와 데이터 저장으로 연결된다.
* 관련 코드:
  * `farmguard_bot/src/ui/backend/main.py`
  * `farmguard_bot/src/ui/frontend/src/api/statusApi.js`
  * `farmguard_bot/src/ui/docs/database-erd.md`
* 기술적으로 중요한 판단:
  * 별도 rosbridge 서버 대신 FastAPI 프로세스에서 `rclpy` bridge를 구성했다.
  * UI용 이벤트 단계를 5개로 정규화해 보고서 저장 구조와 화면 구성을 맞췄다.

### 6.5 지도 기반 유도 시뮬레이션

* 구현 목적: 실제 AMR 통합 전에 지도, 경로, 대형, 성공 조건을 시뮬레이션으로 검증한다.
* 입력: PGM 지도, 출구 위치, 장애물 마스크, 동물 시작 위치, 제어 파라미터
* 처리 과정:
  * PGM 지도를 처리해 통과 가능 영역과 장애물을 만든다.
  * A* 기반 경로와 두 로봇 유도 대형을 계산한다.
  * 성공, timeout, 대형 실패, quiet-zone 위반 등을 평가한다.
* 출력: trial 결과, 성공률, timeout 수, 실행 시간
* 다른 모듈과 연결되는 지점: 실제 ROS2 적용 전 waypoint, 간격, 유도 전략을 검토하는 근거로 사용할 수 있다.
* 관련 코드:
  * `farmguard_bot/src/map_simul/herding_control/controller.py`
  * `farmguard_bot/src/map_simul/planner.py`
  * `farmguard_bot/src/map_simul/simulation.py`
  * `farmguard_bot/src/map_simul/REPORT.md`
* 기술적으로 중요한 판단:
  * 실제 로봇 제어에는 raw 30Hz 목표 갱신보다 Nav2 목표 갱신 주기와 충돌 회피 계층이 필요하다고 보고서에 명시되어 있다.

## 7. 핵심 문제 해결

### 7.1 one-shot ROS2 신호 누락 방지

### 문제

출동, 순찰 시작, 추적 시작, 도킹 시작 같은 mission trigger는 한 번만 발행되면 늦게 시작한 노드가 신호를 놓칠 수 있다.

### 원인 분석

ROS2 기본 volatile QoS에서는 subscriber가 연결되기 전에 발행된 메시지를 나중에 받을 수 없다.  
저장소의 AMR 구조 문서도 mission one-shot topic에 대해 별도 QoS 정책을 정리하고 있다.

### 시도한 방법

단순 Bool 토픽만 사용하는 방식은 노드 실행 순서가 조금만 달라져도 통합 테스트에서 불안정해질 수 있다.

### 해결 방법

* mission trigger 계열 토픽에 `TRANSIENT_LOCAL` QoS를 적용했다.
* 고정 웹캠의 `/undock_signal`은 감지 후 여러 번 반복 발행하도록 구성했다.
* AMR 노드들은 `mission_qos()`를 사용해 상태 전환용 Bool 토픽의 전달 안정성을 높였다.

### 결과

노드가 동시에 정확히 시작되지 않아도 최근 mission trigger를 받을 가능성이 높아졌다.  
출동, 순찰, 추적, 도킹처럼 상태 전환이 중요한 흐름에서 통합 안정성을 높이는 구조가 확인된다.

### 관련 근거

* `farmguard_bot/src/webcam/webcam/tower_world_detector.py`
* `farmguard_bot/amr/amr/amr_undock.py`
* `farmguard_bot/amr/amr/patrol_node.py`
* `farmguard_bot/amr/amr/patrol_tracking.py`
* `farmguard_bot/amr/amr/amr_dock.py`
* `farmguard_bot/amr/patrol_architecture.md`

### 7.2 카메라 장치 점유와 웹 표시 분리

### 문제

고정 웹캠 인식 프로세스와 웹 서버가 같은 `/dev/video*` 장치를 동시에 열면 장치 점유 문제가 발생할 수 있다.

### 원인 분석

USB 카메라는 환경에 따라 한 프로세스만 안정적으로 접근할 수 있다.  
FastAPI 백엔드 코드에는 이 문제를 피하기 위해 `file:<path>` 입력을 사용하는 공유 프레임 방식이 구현되어 있다.

### 시도한 방법

웹 서버에서 직접 OpenCV로 장치를 여는 방식은 단순하지만, 인식 프로세스와 동시에 사용할 때 충돌 가능성이 있다.

### 해결 방법

* 인식 프로세스가 최신 프레임 이미지를 파일로 갱신한다.
* FastAPI는 `SharedFrameFileWebcamCapture`를 통해 같은 프레임 파일을 읽어 MJPEG 스트림으로 제공한다.
* UI는 카메라 장치에 직접 접근하지 않고 백엔드 API를 통해 화면을 표시한다.

### 결과

인식과 관제를 같은 카메라 소스에 연결하면서도 장치 점유 문제를 줄일 수 있는 구조가 마련되었다.  
공유 프레임 방식은 코드에 구현되어 있으며, 실제 포트폴리오에는 파일 경로보다 카메라 점유 문제를 분리한 구조를 중심으로 설명한다.

### 관련 근거

* `farmguard_bot/src/ui/backend/main.py`
* `docs/portfolio/assets/실시간 화면 관제 페이지.png`

### 7.3 오래된 target 데이터로 인한 잘못된 추적 전환 방지

### 문제

AMR이 순찰 중일 때 이전 프레임의 인식 결과나 오래된 depth 값으로 waypoint를 취소하면, 실제 target이 없는 상황에서도 추적 상태로 전환될 수 있다.

### 원인 분석

인식, depth, odom은 서로 다른 주기로 들어온다.  
특히 추적 제어는 최신 target과 현재 odom이 모두 유효해야 안전하게 수행할 수 있다.

### 시도한 방법

단순히 `animal_detected=True`만 보고 추적을 시작하는 방식은 target 유효 시간과 odom 상태를 반영하지 못한다.

### 해결 방법

* `patrol_node`는 target timestamp가 최근인지 확인한 뒤 waypoint를 취소한다.
* `patrol_tracking`은 target, depth, odom timeout을 별도로 검사한다.
* 실패 조건이 발생하면 `/tracking_failed`를 발행해 정상 완료와 구분한다.

### 결과

순찰, 추적, 실패 복귀의 상태 경계가 분리되었다.  
개별 인식 결과가 아니라 시스템 전체 상태를 기준으로 다음 행동을 결정하는 구조가 확인된다.

### 관련 근거

* `farmguard_bot/amr/amr/patrol_node.py`
* `farmguard_bot/amr/amr/patrol_tracking.py`
* `farmguard_bot/amr/amr/patrol_waypoints_config.py`

### 7.4 실기기 통합 로그 기반 TF, DDS, Nav2 문제 확인

### 문제

`docs/portfolio/assets/중간로그.webm`에서 실제 통합 실행 중 다음 문제가 확인된다.

* RViz와 costmap에서 `rplidar_link` 메시지가 queue full로 drop된다.
* `rplidar_link → map`, `base_link → odom` 변환에서 “extrapolation into the future” 오류가 발생한다.
* FastDDS shared memory transport에서 `open_and_lock_file failed` 오류가 반복된다.
* Nav2 local planner가 일시적으로 `No valid trajectories out of 419`, `Trajectory Hits Obstacle`를 출력한다.
* `192.168.101.111` ping 결과에서 약 0.96% packet loss와 높은 최대 RTT가 확인된다.

### 원인 분석

개별 노드 오류라기보다 실기기 통합 환경의 시간, TF, DDS, 네트워크, costmap 갱신이 동시에 얽힌 문제로 볼 수 있다.

* TF timestamp가 센서 메시지 시각보다 늦게 들어오면 RViz와 costmap이 LiDAR 데이터를 처리하지 못한다.
* DDS shared memory port lock 문제는 같은 장비에서 ROS2 프로세스가 여러 개 실행되거나 이전 프로세스가 비정상 종료된 경우 발생할 수 있다.
* 네트워크 packet loss와 RTT 편차는 로봇 상태, 센서 데이터, goal 처리 지연을 유발할 수 있다.
* costmap에 장애물이 강하게 반영되는 순간에는 local planner가 유효한 속도 궤적을 찾지 못한다.

### 시도한 방법

영상에서는 터미널 로그, RViz 지도, 고정형 카메라 화면, ping 결과를 동시에 띄워 원인을 분리해 확인했다.

* `tower_world_detector` 로그로 homography 로드, `/world/animal_pose`, `/status_event`, `/undock_signal` 발행을 확인했다.
* `robot_controller_robot11` 로그로 `/undock_signal` 수신, undock action 전송, undock 완료, Nav2 goal 전송을 확인했다.
* RViz에서 map, LiDAR, robot pose, Nav2 goal 진행 상태를 같이 확인했다.
* ping으로 로봇 네트워크 상태를 확인했다.

### 해결 방법

영상만으로 최종 설정 변경까지 확정할 수는 없지만, 통합 흐름에서는 다음 대응 구조가 확인된다.

* `/undock_signal`을 10회 반복 발행해 감지 이벤트가 일회성 신호 누락으로 끝나지 않게 했다.
* Nav2 local planner가 일시적으로 유효 궤적을 찾지 못한 뒤에도 새 path를 controller에 전달하고 goal succeeded까지 진행한 로그가 확인된다.
* 문제를 TF, DDS, network, costmap/planner로 분류해 후속 개선 항목으로 정리했다.

### 결과

중간 로그는 “개별 기능은 동작하지만 통합 환경에서 시간·통신·좌표계 문제가 함께 발생한다”는 점을 보여주는 실제 근거다.  
포트폴리오에서는 이 사례를 통해 단순 알고리즘 구현보다 전체 시스템 관점의 원인 분리와 재현 로그 확인 역량을 강조한다.

### 관련 근거

* `docs/portfolio/assets/중간로그.webm`
* `farmguard_bot/src/webcam/webcam/tower_world_detector.py`
* `farmguard_bot/src/ui/backend/main.py`
* `farmguard_bot/amr/amr/patrol_node.py`
* `farmguard_bot/amr/amr/patrol_tracking.py`
* `farmguard_bot/src/amr/amr/robot_controller.py`

## 8. 기술 선택과 변경 이유

* YOLO 기반 객체 인식
  * 발표자료에는 YOLO11n이 속도와 안정성 관점에서 선택된 것으로 정리되어 있다.
  * 현재 코드에는 `best.pt`, `yolo11n.pt`, 하드코딩된 외부 모델 경로가 함께 확인된다.
  * YOLO 데이터 수집과 모델 학습은 팀원이 담당했다.
  * 배철규는 학습된 모델의 추론 코드를 ROS2 환경에 적용하고, 탐지 결과를 Depth/TF/Nav2 흐름으로 연결했다.
* ByteTrack 사용
  * 고정 웹캠과 AMR 인식 코드 모두 추적 ID 기반 처리를 사용한다.
  * 단일 프레임 검출보다 연속 감지와 target 유지에 유리한 구조다.
* homography 기반 좌표 변환
  * 고정 카메라에서 본 픽셀 좌표를 지면 `map` 좌표로 변환하기 위해 사용했다.
  * bbox 하단 중심점을 사용한 점은 지면 위 물체 위치 추정에 맞는 판단이다.
* TurtleBot4Navigator와 Nav2 waypoint 사용
  * waypoint 순찰과 dock/undock은 Nav2/TurtleBot4 기능을 사용한다.
  * 실기기 통합에서는 객체 앞 안전거리 목표점을 생성해 Nav2 접근 goal로 연결했다.
  * 일부 추적 제어 구조에서는 target 정렬과 근거리 접근을 `/robot11/cmd_vel` 직접 제어로 분리한다.
* FastAPI 내부 ROS2 bridge
  * 웹 UI가 ROS2 토픽을 직접 다루지 않고, FastAPI가 상태와 카메라 스트림을 정리해 API로 제공한다.
  * 웹, 서버, ROS2의 책임 경계를 분리한 구조다.
* SQLite 보고서 저장
  * 이벤트 타임라인과 녹화 경로를 lightweight하게 저장하기 위해 사용했다.
  * 운영용 DB라기보다 프로젝트 시연과 보고서 조회에 적합한 선택이다.

## 9. 구현 결과

### 최종적으로 동작한 것으로 확인되는 기능

* 고정 웹캠 YOLO 검출 결과를 `map` 좌표와 출동 신호로 변환하는 ROS2 노드
* AMR의 undock, 탐색, 객체 접근, 복귀, dock 흐름을 분리한 ROS2 상태 구조
* OAK-D RGB/Depth 기반 target 발행과 Depth/TF/Nav2 목표점 변환
* React/FastAPI 기반 관제 UI, 보고서 저장, 녹화 파일 관리 구조
* AMR 상태 전환을 `/status_event`로 발행해 UI의 5단계 상태와 연결한 통합 흐름
* 시뮬레이션 환경에서 지도 기반 herding controller 검증

### 검증한 시나리오

* 실제 TurtleBot4와 OAK-D 환경에서 다음 흐름을 검증했다.
  * 웹 카메라를 통한 이미지 ROS2 토픽 기반 시작 명령 수신
  * TurtleBot4 언도킹
  * OAK-D RGB·Depth 프레임 수신
  * YOLO 객체 탐지
  * Depth 기반 3차원 위치 계산
  * TF를 이용한 `map` 좌표 변환
  * 객체 앞 안전거리 목표점 생성
  * Nav2를 통한 접근
  * 복귀 명령 수신
  * 초기 위치 복귀 및 도킹
* 팀 공동으로 `farmguard_bot/src/map_simul/REPORT.md` 기준 500회 시뮬레이션 검증을 수행했다.
  * 결과: 474회 성공, 26회 timeout, 성공률 94.8%
  * 배철규 담당: 통합 시나리오 정의, 실행 로그 확인, 실패 사례 분류
* 현재 환경에서 `farmguard_bot/src/map_simul/test_control_function.py` 실행은 통과했다.
* `docs/portfolio/assets/최종시연영상.MP4`의 포트폴리오 핵심 구간
  * 00:00~00:07: 목표 몰이 위치까지 자율주행
  * 00:07~00:14: 목표 몰이 수행
  * 00:42~01:00: 복귀 명령 수신 및 도킹
* `docs/portfolio/assets/최종UI시뮬레이션영상.webm`에서 확인되는 UI 증거
  * 00:59 부근: 대시보드에 발 경계선 웹캠 감지 상태와 Robot11 “충전 도크 분리 및 출동” 상태 표시
  * 01:30~02:40 부근: 실시간 카메라 화면에 `file:/tmp/tower_shared_frame.jpg`, YOLO bbox, foot pixel, `map` 좌표, 사건 영상 녹화 상태 표시
  * 03:19 부근: 저장된 보고서에 5/5 타임라인 저장 확인
  * 확인 한계: 실제 TurtleBot4 물리 undocking 장면은 UI 시뮬레이션 영상이 아니라 최종 시연 영상 또는 별도 실기기 영상에서 보여줘야 한다.
* `docs/portfolio/assets/중간로그.webm`에서 확인되는 실기기 통합 로그
  * `tower_world_detector`: homography 로드, `/world/animal_pose`, `/status_event`, `/undock_signal` 반복 발행
  * `robot_controller_robot11`: `/undock_signal` 수신, undock action 전송, undock 완료, Nav2 goal 전송
  * RViz: map, LiDAR, robot pose, Nav2 goal 진행 상태 확인
  * 문제 로그: TF extrapolation, message filter drop, FastDDS shared memory port lock, Nav2 local planner 일시 실패, 네트워크 packet loss

### 구현하지 못했거나 현재 코드와 연결이 불명확한 기능

* TF 기반 `map` 좌표 변환과 안전거리 Nav2 goal 생성 흐름의 코드 경로 정리
* 최신 `launch/bringup.launch.py` 기반 전체 시스템 실행
* 모델 파일 경로와 실행 환경을 모두 config로 분리한 구조
* 실제 농지 환경의 장기 주행 검증
* 사람, 보호종, 통신 장애 같은 예외 시나리오의 완성된 코드 흐름
* 전체 ROS2 통합 테스트 자동화

### 시뮬레이션과 실제 환경의 차이

시뮬레이션은 지도, 장애물, 목표, 제어 조건이 명확하다.  
실제 환경은 조명, 카메라 위치, depth 노이즈, 네트워크 지연, dock 상태, Nav2 localization 상태가 추가 변수로 작용한다.  
따라서 시뮬레이션 성공률은 제어 전략의 검토 근거로는 사용할 수 있지만, 실제 로봇 성능 수치로 직접 표현하면 안 된다.

### 결과를 보여줄 이미지와 영상

* `docs/portfolio/assets/실시간 화면 관제 페이지.png`
* `docs/portfolio/assets/UI 시스템 구성도.png`
* `docs/portfolio/assets/통합 보고서 화면 1.png`
* `docs/portfolio/assets/저장된 보고서 화면 1.png`
* `docs/portfolio/assets/최종시연영상.MP4`
* `docs/portfolio/assets/최종UI시뮬레이션영상.webm`
* `docs/portfolio/assets/중간로그.webm`

### 현재 코드와 기존 문서 사이의 불일치 기록

* UI 이벤트 단계
  * 현재 `farmguard_bot/src/ui/README.md`, `database-erd.md`, `backend/main.py`는 5단계 이벤트를 기준으로 한다.
  * 일부 기존 UI 구조 설명 문서에는 과거 6단계 이벤트명과 `RETURN_DONE` 기준 저장 흐름이 남아 있다.
  * 포트폴리오는 현재 코드 기준 5단계로 작성해야 한다.
* AMR과 UI 상태 이벤트 연결
  * UI는 `/status_event` 5단계 이벤트를 기준으로 보고서를 만든다.
  * 사용자 확인 기준, 실기기 통합에서는 언도킹, 탐색, 객체 접근, 복귀, 도킹 상태 변경 시 `/status_event`를 발행해 UI에 반영했다.
  * 현재 저장소 코드에서는 고정형 카메라의 `TOWER_DETECTED` 발행과 UI 수신/정규화가 명확히 확인되고, 전체 AMR 상태 발행 위치는 별도 코드 경로 정리가 필요하다.
* launch 파일
  * 루트 `launch/bringup.launch.py`는 현재 패키지 구조와 맞지 않는 `farmguard_bot` 실행 파일명을 사용한다.
  * 현재 실행 경로는 각 ROS2 패키지의 `setup.py` console script와 개별 실행 문서에 더 가깝다.
* AMR 패키지 혼재
  * `farmguard_bot/amr`에는 현재 순찰·추적·도킹 흐름이 정리되어 있다.
  * `farmguard_bot/src/amr`에는 두 로봇 제어와 역할 배정 구조가 있으나 `setup.py`에 실행 시 문제가 될 수 있는 구문이 확인된다.
  * 포트폴리오에서는 실기기 검증 흐름을 중심으로 설명하고, 코드 경로는 최종 제출 전 정리하면 좋다.
* YOLO 모델 경로
  * 저장소에는 `farmguard_bot/best.pt`가 있다.
  * 고정 웹캠, AMR detector, UI backend에서 사용하는 모델명과 경로가 서로 다르다.
  * 실제 시연에 사용한 모델 파일과 배포 경로 확인이 필요하다.

## 10. 한계와 개선 방향

* 상태 이벤트 발행 근거 보강
  * 실기기 통합에서는 AMR 상태 전환을 `/status_event`로 UI에 반영했다.
  * 최종 포트폴리오에는 상태 전환별 실제 수신 로그 또는 캡처를 추가하면 설득력이 높아진다.
* 모델 경로와 파라미터 config 분리
  * `best.pt`, `yolo11n.pt`, 외부 절대경로가 혼재한다.
  * launch parameter 또는 YAML config로 분리해야 재현성이 좋아진다.
* launch 파일 최신화
  * 루트 `launch/bringup.launch.py`는 현재 패키지 구조와 맞지 않는 skeleton으로 보인다.
  * 실제 실행 가능한 launch 구성이 필요하다.
* TF와 timestamp 정책 정리
  * 실기기 검증에서는 TF를 이용해 객체 위치를 `map` 좌표로 변환했다.
  * AMCL, odom, camera, map 사이의 TF tree와 timestamp 정책을 문서화해야 한다.
* QoS 정책 표준화
  * mission one-shot topic에는 transient local QoS가 사용된다.
  * detection, target, image, status event별 QoS 정책을 표로 정리하면 통합 테스트 재현성이 높아진다.
* 통합 테스트 자동화
  * `ros2 topic pub`, mock image, mock odom, mock status event를 사용하는 테스트 시나리오가 필요하다.
* 로그 기반 문제 해결 자료 정리
  * `중간로그.webm`에는 TF extrapolation, message filter drop, RTPS shared memory, Nav2 local planner, network packet loss 로그가 확인된다.
  * 최종 포트폴리오에서는 문제별 대표 프레임과 적용한 대응 방법을 함께 정리하면 설득력이 높아진다.
* 실제 환경 검증 보강
  * 조명 변화, 가림, 카메라 설치 높이, depth 노이즈, Wi-Fi 지연, dock 인식 실패를 별도 시나리오로 검증해야 한다.

## 11. 포트폴리오용 핵심 문구

* 프로젝트 한 줄 소개
  * 고정 카메라 인식, AMR 제어, ROS2 상태 흐름, 웹 관제를 연결한 유해동물 대응 로봇 시스템
* 담당 역할 한 줄 요약
  * 인식 결과가 Depth·TF·Nav2 제어와 웹 보고서로 이어지도록 ROS2 인터페이스와 상태 흐름을 통합
* 핵심 구현 3개
  * 학습된 YOLO 추론 결과를 ROS2 환경에 적용하고 Depth/TF 처리와 연결
  * 객체 앞 안전거리 목표점을 생성해 Nav2 접근과 복귀·도킹 흐름으로 연결
  * `/status_event`, 카메라 스트림, SQLite 보고서를 FastAPI/React 관제 UI로 통합
* 핵심 문제 해결 한 줄
  * TF, DDS, Nav2, 네트워크 로그를 함께 확인해 통합 문제를 분류하고, 일회성 출동 신호 누락을 반복 발행과 QoS로 보완
* 프로젝트를 통해 보여주는 역량
  * 센서, 인식, 좌표 변환, 경로 계획, 로봇 제어, 웹 관제를 하나의 동작 시나리오로 연결하는 시스템 통합 역량
* 채용 담당자에게 강조할 문장
  * 개별 알고리즘 구현보다 ROS2 인터페이스, 상태 전환, 데이터 흐름, 예외 조건을 맞춰 실제 로봇 동작으로 연결한 경험을 강조한다.
* 프로젝트 표지에 사용할 60자 이내 설명
  * 센서·인식·제어·웹을 연결한 유해동물 대응 AMR 시스템

## 12. 추가 준비 권장 사항

* `최종시연영상.MP4`의 00:00~00:07, 00:07~00:14, 00:42~01:00에서 대표 프레임을 추출한다.
* `최종UI시뮬레이션영상.webm`의 00:59, 01:30~02:40, 03:19 부근에서 UI 근거 프레임을 추출한다.
* `중간로그.webm`에서 TF extrapolation, RTPS shared memory, Nav2 local planner, ping packet loss 로그가 보이는 프레임을 문제 해결 페이지에 사용한다.
* 가능하면 각 문제에 대해 실제 적용한 설정 변경, 실행 명령, 재실행 후 정상 로그를 별도로 정리한다.
* 공개 제출용 GitHub 링크, 시연 영상 링크 또는 QR 코드를 준비한다.
