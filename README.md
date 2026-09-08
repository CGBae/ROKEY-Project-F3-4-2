# FarmGuard Bot · TurtleBot4

고정 카메라의 탐지 위치를 두 TurtleBot4의 이동 목표로 연결하고, 실내 모형 환경에서 접근·유도 배치·복귀를 시연한 팀 프로젝트입니다.

[시연과 기술 설명 ↗](https://cgbae.github.io/projects/turtlebot4/) · [배철규 포트폴리오 ↗](https://cgbae.github.io/)

## 프로젝트와 담당 역할

- 기간: 2026.06.30–2026.07.14 · 8인 팀 · TurtleBot4 2대
- 배철규 담당: ROS2 인터페이스 통합, 전달받은 모델의 추론 결과를 제어 입력에 연결, 몰이 구현 지원, 시뮬레이션·실기기 통합 검증
- 인식 모델 학습, 몰이 목표 생성과 AMR 제어는 팀 구현입니다. 아래 코드는 통합한 전체 시스템의 연결을 설명합니다.

## 핵심 코드 안내

| 확인할 내용 | 구현 위치 |
| --- | --- |
| 탐지·추적 → 지도 위 목표 위치 | [tower_world_detector.py](farmguard_bot/src/webcam/webcam/tower_world_detector.py) |
| 고정 카메라의 픽셀 → map 평면 보정 | [calibrate_homography.py](farmguard_bot/src/webcam/webcam/calibrate_homography.py) |
| 두 로봇의 상대 위치를 반영한 몰이 목표 | [designator.py](farmguard_bot/src/amr/amr/designator.py) |
| Nav2 action·목표 갱신·복귀·도킹 상태 | [robot_controller.py](farmguard_bot/src/amr/amr/robot_controller.py) |
| 관제 화면과 상태 이벤트 | [UI 안내](farmguard_bot/src/ui/README.md), [ROS 연결 안내](farmguard_bot/src/ui/backend/ros_bridge/README.md) |

## 통합 데이터 흐름

| 단계 | 메시지·인터페이스 | 역할 |
| --- | --- | --- |
| 탐지 위치 전달 | /world/animal_pose · PoseStamped(map) | 탐지 박스 하단점을 homography로 지도 좌표에 투영 |
| 출동 확정 | /undock_signal · Bool | 연속 감지 조건을 만족하면 출동 요청 |
| 로봇 위치 수신 | /robot8/amcl_pose · /robot11/amcl_pose | 두 로봇의 현재 위치를 목표 배정에 사용 |
| 주행 목표 전달 | /robot8/flank_goal · /robot11/flank_goal | 로봇별 위치·방향 목표를 실행 노드에 전달 |
| 이동 실행 | NavigateToPose action | 수락·결과 callback을 처리하고 이전 목표의 늦은 결과를 순번으로 구분 |
| 미션 종료 | /mission_complete · Bool | 미션 종료 판단을 복귀와 도킹 요청에 연결 |

주행 목표 도달과 미션 완료는 별도 상태입니다. 미션 완료는 마지막 목표 위치의 fence 이탈 조건을 사용하며, 특정 출구 통과나 충전 시작을 모두 검증하는 조건은 아닙니다.

## 실행 환경과 코드 구분

주요 환경은 ROS2·Nav2·TurtleBot4, Python·OpenCV·Ultralytics입니다. 실기 실행에는 로봇별 namespace·지도·도크 위치·DDS 통신과 카메라 보정이 준비되어야 합니다.

- **두 로봇 몰이의 핵심 경로:** farmguard_bot/src/webcam/ → farmguard_bot/src/amr/. 위 코드 안내 순서로 추론·판단·실행의 연결을 확인할 수 있습니다.
- **입력 설정:** 검출기의 CAMERA_INDEX, MODEL_PATH, HOMOGRAPHY_PATH를 사용 환경에 맞춰 설정합니다. 상대 경로는 실행 디렉터리 기준이며, 저장된 보정 행렬은 원래 카메라 배치를 전제로 합니다.
- **실행 패키징:** 현재 amr/setup.py에는 정리가 필요한 구문이 있고, 저장소 상단의 launch/bringup.launch.py는 초기 골격입니다. 이를 현재 두 로봇 몰이를 한 번에 실행하는 검증된 launch로 사용하지 않습니다.
- **로봇 없이 관제 화면 확인:** [UI README](farmguard_bot/src/ui/README.md)의 설치·실행 안내를 참고할 수 있습니다. 웹 화면 확인과 실제 ROS2 데이터 연결은 별도입니다.

## 함께 보관된 별도 구현

| 경로 | 범위 |
| --- | --- |
| [farmguard_bot/amr/](farmguard_bot/amr/) | OAK-D를 사용하는 단일 로봇 순찰·탐지·접근. [구조](farmguard_bot/amr/patrol_architecture.md)와 [실행 안내](farmguard_bot/amr/patrol_run_commands.md) |
| [farmguard_bot/src/map_simul/](farmguard_bot/src/map_simul/) | 지도·동물 운동 가정에 기반한 별도 몰이 시뮬레이션. [설명](farmguard_bot/src/map_simul/README.md)과 [시험 보고서](farmguard_bot/src/map_simul/REPORT.md) |
| [docs/portfolio/](docs/portfolio/) | 보존된 발표자료·시연 및 포트폴리오 참고 자료 |

별도 시뮬레이션 보고서의 474/500 결과는 해당 조건의 기록이며, 실기기 성공률로 사용하지 않습니다.

## 확인한 결과와 남은 검증

실내 모형 환경에서 두 로봇의 접근·유도 배치·복귀를 시연했습니다. 포트폴리오 영상은 원본 3배속을 유지한 32초 발췌이며 중간 구간이 생략되어 있습니다.

실기 시험에는 로봇 간 근접과 TF·scan 시각 오류가 관찰되었습니다. 현재 근접 대응 코드는 goal 취소 후 기본 0.1초 대기 뒤 거리 회복 확인 없이 재출발하므로, 충돌 문제가 해결됐다고 단정할 수 없습니다. 동일 조건의 재출발 시험, 위치 오차·관측 지연 측정과 실행 패키징 정리가 후속 과제입니다.

발췌 영상만으로 도킹·충전 완료를 입증하지 않으며, 시연 버전과 모든 공개 코드의 동일성을 확인한 것은 아닙니다.
